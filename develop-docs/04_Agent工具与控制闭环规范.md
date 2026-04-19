# 04. Agent 工具与控制闭环规范

## 1. 目标

为 Agent 层定义明确边界：Agent 可以“理解、建议、编排”，但不能越过规则与审批直接控制物理设备。

## 2. Agent 角色

第一阶段建议只使用一个 Supervisor Agent，其余能力通过 tools 暴露。第二阶段再将部分 tools 升级为 specialist agents。

### Supervisor Agent 负责
- 读取上下文
- 综合图像与传感器信息
- 生成诊断
- 提出动作建议
- 调用 validate / approval / execute 流程
- 写入可解释说明

## 3. 工具白名单

首批工具建议：

```python
get_latest_sensor_snapshot(zone_id) -> SensorSnapshot
get_device_capabilities(device_id) -> DeviceManifest
query_history(zone_id, metric, start, end) -> TimeSeries
get_latest_image(zone_id) -> MediaRef
run_crop_vision_analysis(zone_id | media_ref) -> VisionAnalysis
propose_action(context) -> ProposedAction
validate_action(action) -> ValidationResult
request_human_approval(action) -> ApprovalTicket
execute_approved_action(action_id) -> CommandResult
list_active_alerts(zone_id) -> list[Alert]
```

### 3.1 与当前 `v0` 平台实体的映射

上述工具名是 Agent 视角下的稳定抽象，不要求与平台内部 HTTP API 或数据库实体一一同名。

当前 `v0` 推荐按以下方式理解：

- `request_human_approval(action) -> ApprovalTicket`
  - 对应平台中的 `approval_ticket`
  - 在控制面上通常映射到 `approval-tickets` 相关接口与状态流转
- `execute_approved_action(action_id) -> CommandResult`
  - 对应平台中的 `run + command` 生命周期
  - 实际执行时应先确认审批通过，再创建 `Command` 并进入 `command/ack` 闭环
- `validate_action(action) -> ValidationResult`
  - 对应平台中的 `validate_action` 结果对象
  - 在 `v0` 中应与 `AutomationRun.validation_result_json` 保持一致
- `get_latest_image(zone_id)` / `run_crop_vision_analysis(...)`
  - 属于长期扩展能力
  - `v0` Demo 可不实现，不影响主控制闭环

也就是说，当前 `v0` 中：

- Agent 工具层是受控抽象接口
- `approval_ticket`、`automation_run`、`command` 是平台中的正式业务对象
- 两者应保持语义映射，而不要求命名完全相同

## 4. 禁止事项

Agent 禁止：
- 直接写数据库
- 直接调用 GPIO / 串口 / Modbus
- 跳过 `validate_action`
- 跳过审批策略
- 构造非 schema 化命令

## 5. 结构化输出

Agent 输出必须严格结构化，例如：

```json
{
  "diagnosis": "mild_water_stress",
  "confidence": 0.83,
  "evidence": [
    "soil moisture stayed below threshold for 20 minutes",
    "latest image indicates mild leaf droop"
  ],
  "proposed_actions": [
    {
      "action": "dispense_water",
      "target_device_id": "pump-001",
      "args": {
        "duration_sec": 8
      }
    }
  ],
  "requires_human_approval": false
}
```

## 6. 标准控制闭环

```text
observe
  -> analyze
  -> propose_action
  -> validate_action
  -> (approve if needed)
  -> execute
  -> await ack/completion
  -> recheck
  -> summarize
```

## 7. 审批策略

以下场景建议强制人工审批：
- 低置信度建议
- 单次浇水时间超过安全阈值
- 24h 累计动作次数超限
- 水位或设备健康状态异常
- 新设备刚接入，尚未完成自动化验收
- 病害 / 施肥 / 药剂相关动作

## 8. 规则引擎职责

`validate_action` 至少校验：
- target device 是否在线
- command 是否支持
- 参数是否在合法范围
- 是否命中冷却时间
- 是否命中联锁
- 是否需要审批
- 是否满足幂等与 TTL 要求

## 9. MCP / Tool Gateway

建议用统一 Tool Gateway 暴露 Agent 工具。无论内部是 HTTP、DB、MQTT 还是工作流引擎，对 Agent 来说都应表现为稳定的工具接口与 schema。

当前 `v0` 应将其理解为长期统一工具层方向，而不是必须首先独立部署的物理组件。

同样地，视觉相关工具如：

- `get_latest_image(zone_id)`
- `run_crop_vision_analysis(zone_id | media_ref)`

应被视为长期扩展能力：

- 长期适合纳入统一工具层
- 当前 `v0` Demo 可不实现
- 不应阻塞单 zone 浇水闭环的落地

## 10. 追踪与评估

每次 Agent run 至少记录：
- 输入上下文摘要
- 使用了哪些 tools
- 每个 tool 的输入 / 输出
- 最终诊断
- 最终候选动作
- validate 结果
- 审批结果
- 执行结果
- 复检结果

## 11. 设计建议

- 不要一开始做完全自治多 Agent
- 先做单主管 + 多工具
- 等工具语义稳定后，再将复杂能力拆成 specialist agents
