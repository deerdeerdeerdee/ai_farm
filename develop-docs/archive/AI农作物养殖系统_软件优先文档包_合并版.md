# AI 农作物养殖系统 - 软件优先文档包

> 注意：第一版 Demo 的冻结方案请以 `07_v0_Demo范围与架构决策.md`、`08_v0_核心领域模型.md`、`09_v0_消息流与接口草案.md` 为准。本合并版主要作为总览与历史整理材料。

本文档包用于支持“先软件、后硬件”的开发路线。目标是先把平台、协议、Agent 工具层、插件 SPI 和仿真体系定义清楚，后续任何真实硬件都通过适配器接入。

## 文档清单

1. `01_软件架构总览.md`  
   软件优先 / contract-first 架构、分层边界、核心服务、运行时职责。

2. `02_设备接入规范.md`  
   Device Manifest、能力模型、命名与单位规范、注册流程、版本管理、接入验收。

3. `03_消息与协议规范.md`  
   MQTT Topic 规范、遥测/事件/命令/回执消息体、幂等与重试、异常语义。

4. `04_Agent工具与控制闭环规范.md`  
   Agent 能做什么、不能做什么，工具接口、结构化输出、审批与安全闸门。

5. `05_插件SDK与仿真规范.md`  
   设备适配器 SPI、Normalizer、Validator、虚拟设备与故障注入。

6. `06_开发里程碑.md`  
   MVP 到试点的建议迭代顺序与交付物。

## 机读规范清单

- `specs/openapi-platform.yaml`
- `specs/asyncapi-device-messaging.yaml`
- `schemas/device-manifest.schema.json`
- `schemas/telemetry.schema.json`
- `schemas/event.schema.json`
- `schemas/command.schema.json`
- `schemas/command-ack.schema.json`
- `schemas/proposed-action.schema.json`

## 建议使用方式

- 先按 `01` + `02` 定义仓库中的核心模型与服务边界
- 再用 `03` + `schemas/` 落 MQTT 与 HTTP 契约
- 然后按 `05` 写第一个 simulator 和第一个 adapter
- 最后按 `04` 接 Agent，并强制走 `propose -> validate -> approve/execute`

## 建议仓库目录

```text
apps/
  dashboard/
  ops-console/

services/
  api-gateway/
  device-registry/
  telemetry-ingest/
  command-center/
  rule-engine/
  agent-orchestrator/
  simulator/
  tracing-eval/

sdk/
  device-plugin-sdk/
  schemas/
  openapi/
  asyncapi/
  mcp-server/
```

7. `99_参考标准与选型依据.md`
   说明本包采用的公开标准与官方文档依据。


---

# 01. 软件架构总览

## 1. 目标

本项目采用 **software-first / contract-first** 方案：先定义平台与设备、平台与 Agent、平台与前端之间的标准契约，再接入真实硬件。这样在无硬件环境下也可以完成：

- 领域模型设计
- 协议与 schema 设计
- API 与消息总线开发
- Agent 工具层开发
- 规则引擎与审批流开发
- 仿真器与回放测试开发

## 2. 核心原则

### 2.1 控制与智能分离
大模型负责：
- 多模态理解
- 诊断与建议
- 任务编排
- 原因解释

规则与控制层负责：
- 参数合法性校验
- 风险拦截
- 自动 / 人工审批分流
- 最终命令执行
- 审计与追踪

### 2.2 平台与硬件解耦
任何真实硬件都必须通过 Adapter 接入。上层服务禁止直接依赖：
- 某厂商私有字段
- 某串口命令格式
- 某 Modbus 地址
- 某摄像头 SDK

### 2.3 语义标准化
平台内部统一使用规范语义名、单位与质量标记，例如：
- `soil_moisture` / `percent`
- `air_temperature` / `celsius`
- `light_intensity` / `lux`
- `quality = good | estimated | invalid | stale`

### 2.4 Agent 只经工具访问外部系统
Agent 不直接读数据库、不直接操控继电器、不直接写设备通道。Agent 只能通过受控工具层访问：
- 传感器快照
- 历史趋势
- 图像分析
- 规则校验
- 命令申请
- 审批结果

### 2.5 事件驱动 + 可恢复执行
系统需要支持：
- 周期巡检
- 异常触发
- 浇水后延时复检
- 人工审批中断后恢复
- 设备离线后续跑

## 3. 分层架构

```text
Apps Layer
  - Dashboard
  - Ops Console
  - Alert Center

Control / Agent Layer
  - Agent Orchestrator
  - Tool Gateway / MCP Server
  - Rule Engine
  - Approval Service

Platform Layer
  - API Gateway
  - Device Registry
  - Telemetry Ingest
  - Command Center
  - Media Service
  - Trace / Eval Service

Edge / Adapter Layer
  - Device Adapters
  - Normalizers
  - Local Cache
  - Health Check
  - Offline Fallback

Device Layer
  - Sensors
  - Cameras
  - Pumps / Valves / Relays
  - Virtual Devices
```

## 4. 核心服务

### 4.1 device-registry
职责：
- 设备注册
- Manifest 存储
- 设备与 zone 绑定
- 驱动版本、固件版本管理
- 当前在线状态、健康状态

### 4.2 telemetry-ingest
职责：
- 接收 MQTT / HTTP 上报
- schema 校验
- 语义标准化
- 写时序库
- 触发异常检测 / 事件分发

### 4.3 command-center
职责：
- 接收受控命令请求
- 执行幂等校验
- 下发命令
- 管理 ACK / completion
- 写入审计日志

### 4.4 rule-engine
职责：
- 阈值策略
- 冷却时间
- 联锁
- 危险动作拦截
- 是否需要人工审批

### 4.5 agent-orchestrator
职责：
- 组装上下文
- 调 Agent 工具
- 生成结构化建议
- 调用 validate / approval / execute 流程
- 写入 tracing 与评估数据

### 4.6 simulator
职责：
- 虚拟设备
- 场景回放
- 故障注入
- 协议回归测试

## 5. 推荐技术栈

- 后端：Python + FastAPI + Pydantic
- HTTP 契约：OpenAPI
- 消息契约：AsyncAPI
- 校验：JSON Schema Draft 2020-12
- 消息总线：MQTT 5.0
- 数据：PostgreSQL + Timeseries DB + Object Storage
- Agent：OpenAI Agents SDK（首版）
- 工作流：LangGraph 或 Temporal（第二阶段）
- 可观测性：OpenTelemetry

## 6. 运行模式

### 6.1 开发模式
- 只有 simulator，没有真实硬件
- 本地 MQTT broker
- 本地 Postgres / SQLite
- Mock media 数据
- 合同测试 + 回放测试

### 6.2 集成模式
- 部分真实硬件 + 部分虚拟设备
- 校准 Normalizer
- 校验命令闭环与 ack

### 6.3 生产模式
- 自动 / 半自动策略分级
- 严格审计
- 低置信度动作强制审批
- 可观测性完整开启

## 7. 非功能要求

- 可扩展：新增设备不改业务主流程
- 健壮：命令幂等、可重试、可追踪
- 安全：Agent 不能绕过规则引擎直接执行
- 可运维：全链路 tracing、日志、指标、告警
- 可演进：支持多作物、多 zone、多设备供应商


---

# 02. 设备接入规范

## 1. 目标

定义“新设备如何无痛接入平台”。接入规范的目标不是描述某一款硬件，而是定义所有设备接入时都必须满足的平台契约。

## 2. 设备抽象模型

平台将设备抽象为以下类型之一：

- `sensor`：只上报遥测
- `actuator`：只接收命令
- `hybrid`：既上报遥测又接收命令
- `camera`：产出图像 / 视频 / 帧
- `gateway`：转发或聚合其他子设备

## 3. Device Manifest

每个设备驱动必须提供 Manifest。Manifest 是平台识别设备能力的主文档。

### 3.1 必填字段

- `schema_version`
- `device_type`
- `model`
- `vendor`
- `transport`
- `capabilities`
- `healthcheck`
- `driver`
- `compatibility`

### 3.2 Manifest 示例

```json
{
  "schema_version": "1.0.0",
  "device_type": "soil_moisture_sensor",
  "model": "generic-v1",
  "vendor": "internal",
  "transport": {
    "kind": "serial",
    "config_schema_ref": "serial://generic-soil-moisture"
  },
  "capabilities": {
    "telemetry": [
      {
        "name": "soil_moisture",
        "value_type": "number",
        "unit": "percent",
        "range": [0, 100],
        "sampling_hint_sec": 30
      }
    ],
    "commands": [],
    "events": [
      {
        "name": "device_fault",
        "severity": ["warning", "critical"]
      }
    ]
  },
  "healthcheck": {
    "kind": "heartbeat",
    "timeout_sec": 120
  },
  "driver": {
    "name": "serial_generic_moisture",
    "version": "0.1.0"
  },
  "compatibility": {
    "platform_manifest_min": "1.0.0"
  }
}
```

## 4. 规范语义名

平台内禁止直接使用厂商私有字段名。所有遥测点必须映射到规范语义名。

首批建议字典：

- `soil_moisture`
- `air_temperature`
- `air_humidity`
- `light_intensity`
- `water_level`
- `ph`
- `ec`
- `co2`
- `leaf_temperature`
- `pump_status`
- `camera_frame`

## 5. 单位规范

建议统一：
- 温度：`celsius`
- 相对湿度：`percent`
- 土壤湿度：`percent`
- 光照：`lux`
- 水量：`ml`
- 时长：`sec`
- pH：`ph`
- 电导率：`uS_cm`
- CO₂：`ppm`

## 6. 质量标记

每个 measurement 都必须带 `quality`：

- `good`
- `estimated`
- `invalid`
- `stale`
- `calibration_required`

## 7. 接入流程

1. 编写 Manifest
2. 编写 Adapter
3. 编写 Normalizer
4. 编写 contract tests
5. 在 simulator 中接入
6. 注册到 device-registry
7. 绑定 zone / crop profile
8. 通过接入验收后方可进入自动化链路

## 8. 接入验收清单

### 必须通过
- Manifest schema 校验通过
- Telemetry schema 校验通过
- Event schema 校验通过
- Command / Ack schema 校验通过（如设备支持命令）
- heartbeat 正常
- 断连 / 超时 / 无效数据场景有明确语义

### 自动化前额外要求
- 完成校准策略
- 完成质量标记逻辑
- 完成命令安全边界测试
- 完成幂等与重试测试

## 9. 版本管理

每个驱动至少有三类版本：
- `manifest_version`
- `driver_version`
- `firmware_version`（如适用）

兼容性变化分级：
- patch：补充非破坏性字段
- minor：新增可选能力
- major：破坏性修改，需要迁移

## 10. 设计约束

新增设备时，允许新增：
- adapter
- manifest
- normalizer
- tests

不允许为了接设备而直接修改：
- Agent prompt
- 业务主流程
- 数据主模型
- 命令审批模型


---

# 03. 消息与协议规范

## 1. 目标

定义平台的消息协议与数据合同，使真实设备、虚拟设备、平台服务、Agent 工具层之间采用同一套语义。

## 2. 协议选择

- 设备到平台消息：MQTT 5.0
- 平台控制 API：HTTP / REST
- 消息文档：AsyncAPI
- HTTP 文档：OpenAPI
- 数据约束：JSON Schema Draft 2020-12

## 3. Topic 规范

```text
farm/{site_id}/{zone_id}/{device_id}/telemetry
farm/{site_id}/{zone_id}/{device_id}/event
farm/{site_id}/{zone_id}/{device_id}/state
farm/{site_id}/{zone_id}/{device_id}/media
farm/{site_id}/{zone_id}/{device_id}/command
farm/{site_id}/{zone_id}/{device_id}/command/ack
```

## 4. Telemetry 消息

```json
{
  "schema_version": "1.0.0",
  "message_id": "01HXXX",
  "ts": "2026-04-15T14:30:00+08:00",
  "site_id": "demo-site",
  "zone_id": "rack-a",
  "device_id": "sensor-001",
  "device_type": "soil_moisture_sensor",
  "measurements": [
    {
      "name": "soil_moisture",
      "value": 37.2,
      "unit": "percent",
      "quality": "good"
    }
  ]
}
```

### 设计要求
- `message_id` 必填
- `schema_version` 必填
- `ts` 必须使用 ISO 8601
- `measurements[].name` 必须来自规范语义字典
- `quality` 必填

## 5. Event 消息

建议采用 CloudEvents 风格外壳。

```json
{
  "specversion": "1.0",
  "id": "evt_01H...",
  "source": "urn:farm:device:sensor-001",
  "type": "device.fault.detected",
  "time": "2026-04-15T14:35:00+08:00",
  "subject": "sensor-001",
  "datacontenttype": "application/json",
  "data": {
    "severity": "warning",
    "code": "sensor.timeout",
    "message": "No heartbeat for 180 seconds"
  }
}
```

## 6. Command 消息

```json
{
  "schema_version": "1.0.0",
  "command_id": "cmd_01H...",
  "ts": "2026-04-15T14:31:00+08:00",
  "target_device_id": "pump-001",
  "command_name": "dispense_water",
  "args": {
    "duration_sec": 8
  },
  "ttl_sec": 30,
  "requested_by": "rule_engine",
  "reason": "soil_moisture_below_threshold",
  "idempotency_key": "pump-001:dispense_water:2026-04-15T14:31"
}
```

## 7. Command Ack / Completion

### ack
```json
{
  "schema_version": "1.0.0",
  "command_id": "cmd_01H...",
  "device_id": "pump-001",
  "status": "accepted",
  "ts": "2026-04-15T14:31:01+08:00"
}
```

### completion
```json
{
  "schema_version": "1.0.0",
  "command_id": "cmd_01H...",
  "device_id": "pump-001",
  "status": "completed",
  "result": {
    "actual_duration_sec": 8.1
  },
  "ts": "2026-04-15T14:31:09+08:00"
}
```

## 8. 状态消息

`state` 用于设备当前状态，而非单次遥测点，例如：
- relay on/off
- pump running/idle
- camera streaming/idle
- calibration mode
- firmware update progress

## 9. 幂等与重试

所有命令必须：
- 带 `command_id`
- 带 `idempotency_key`
- 带 `ttl_sec`

平台侧要求：
- 对同一 `idempotency_key` 去重
- 命令过期后拒绝执行
- 失败重试要带重试原因与 attempt 次数
- ack 超时触发告警 / 补偿逻辑

## 10. 错误语义

建议错误码分类：
- `validation.*`
- `transport.*`
- `device.*`
- `command.*`
- `authorization.*`
- `timeout.*`

例如：
- `validation.schema_invalid`
- `device.offline`
- `command.ttl_expired`
- `command.rejected_by_device`

## 11. HTTP API 边界

平台 HTTP API 只承载：
- 注册 / 查询
- 历史查询
- 命令申请
- 审批
- 运维
- 管理面配置

实时上报和执行回执不走同步 HTTP 轮询。


---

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


---

# 05. 插件 SDK 与仿真规范

## 1. 目标

让“接入一个新硬件”变成写一个插件，而不是重写上层平台。

## 2. 适配器 SPI

```python
from abc import ABC, abstractmethod
from typing import Any

class DeviceAdapter(ABC):
    @abstractmethod
    async def manifest(self) -> dict:
        ...

    @abstractmethod
    async def connect(self) -> None:
        ...

    @abstractmethod
    async def healthcheck(self) -> dict:
        ...

    @abstractmethod
    async def read_telemetry(self) -> dict:
        ...

    @abstractmethod
    async def execute_command(self, command_name: str, args: dict[str, Any]) -> dict:
        ...

    @abstractmethod
    async def disconnect(self) -> None:
        ...
```

## 3. Normalizer

Normalizer 负责把厂商原始数据转换成平台标准 schema。

```python
class Normalizer(ABC):
    @abstractmethod
    def normalize_telemetry(self, raw: dict) -> dict:
        ...
```

### 示例
原始数据：
```json
{
  "adc": 2481,
  "temp": 24.7
}
```

规范化后：
```json
{
  "measurements": [
    {
      "name": "soil_moisture",
      "value": 36.8,
      "unit": "percent",
      "quality": "estimated",
      "source_field": "adc"
    },
    {
      "name": "temperature",
      "value": 24.7,
      "unit": "celsius",
      "quality": "good",
      "source_field": "temp"
    }
  ]
}
```

## 4. Validator

```python
class Validator(ABC):
    @abstractmethod
    def validate_command(self, command_name: str, args: dict) -> None:
        ...
```

职责：
- 参数范围
- 必填参数
- 命令是否支持
- 设备当前状态约束

## 5. 插件目录建议

```text
plugins/
  soil_moisture_generic/
    adapter.py
    manifest.json
    normalizer.py
    validator.py
    tests/
      test_contracts.py
      test_normalizer.py
```

## 6. 虚拟设备（Simulator）

无硬件阶段必须提供虚拟设备。

首批建议：
- `virtual_soil_moisture_sensor`
- `virtual_air_temp_humidity_sensor`
- `virtual_pump`
- `virtual_camera`

### simulator 能力
- 定时上报 telemetry
- 接收命令并返回 ack/completion
- 模拟状态变化
- 注入故障

## 7. 回放测试

支持从 CSV / JSON / 图片序列回放：
- 土壤逐渐变干
- 温度突升
- 摄像头黑屏
- 水泵执行失败
- 传感器心跳丢失

## 8. 故障注入

建议内置：
- 随机延迟
- 丢包
- 重复 ack
- schema 错误
- 过期命令
- 设备离线
- 质量标记切换为 invalid/stale

## 9. Contract Tests

每个插件至少应提供：
- manifest schema test
- telemetry schema test
- event schema test
- command schema test
- idempotency behavior test
- timeout behavior test

## 10. 合格接入的标准

一个新设备驱动接入完成后，业务层应该完全不用修改。允许变化的地方仅限：
- 新增插件目录
- 注册 manifest
- 新增设备实例配置
- 新增少量 UI 显示映射


---

# 06. 开发里程碑

## 阶段 1：平台骨架

交付物：
- device-registry
- telemetry-ingest
- command-center
- rule-engine
- simulator
- OpenAPI / AsyncAPI / JSON Schemas
- 第一版 dashboard

完成标准：
- 可以用虚拟设备跑通 telemetry -> rule -> command -> ack 闭环

## 阶段 2：Agent 接入

交付物：
- Tool Gateway / MCP Server
- Supervisor Agent
- 结构化输出
- validate_action 接口
- 审批流草案
- tracing 与 run history

完成标准：
- Agent 可以基于模拟数据提出建议，但不能绕过规则执行

## 阶段 3：复检与工作流

交付物：
- 巡检工作流
- 延时复检
- checkpoint / resume
- 故障注入测试集

完成标准：
- 可以完成 observe -> act -> recheck -> summarize 的闭环

## 阶段 4：真实硬件接入

交付物：
- 第一个真实传感器 adapter
- 第一个真实执行器 adapter
- 校准策略
- 自动 / 半自动策略分级

完成标准：
- 接入真实硬件时，不需要修改业务主流程，只补 adapter / manifest / tests

## 阶段 5：多 zone / 多作物

交付物：
- crop profile
- zone policy
- 多设备拓扑
- 运维与告警增强

完成标准：
- 可支持多个种植单元并共享平台与 Agent 层


---

# 99. 参考标准与选型依据

本项目文档包使用了以下公开标准或官方文档作为设计依据：

1. **OpenAI Agents SDK**
   - Agent 核心抽象：instructions、tools、guardrails、structured outputs、handoffs、tracing
   - 适用于第一阶段的单主管 Agent + 工具模式

2. **LangGraph**
   - 适用于第二阶段的 durable execution、interrupt、checkpoint、human-in-the-loop
   - 适合“浇水后等待复检”这类长流程

3. **Model Context Protocol (MCP)**
   - 适合作为 Agent Tool Gateway 的标准对外接口
   - 支持稳定的工具 schema 与能力协商思路

4. **MQTT 5.0**
   - 作为设备到平台的轻量 publish/subscribe 消息传输协议

5. **AsyncAPI**
   - 用于描述 MQTT / 事件驱动接口契约

6. **JSON Schema Draft 2020-12**
   - 用于消息与 manifest 的结构化校验

7. **OpenAPI**
   - 用于 HTTP 控制面接口契约

8. **CloudEvents**
   - 用于统一事件外壳

9. **OpenTelemetry Semantic Conventions**
   - 用于 traces / metrics / logs 的命名与语义统一

10. **W3C WoT Thing Description 1.1**
    - 用于 Device Manifest / Thing metadata / capability model 的抽象参考

## 为什么不是“让 Agent 直接控硬件”

因为当前成熟 Agent 工程模式更强调：
- 工具调用
- 结构化输出
- 守卫规则
- 审批与中断
- 持久化执行
- tracing 与回放

对物理世界系统，必须在 Agent 和执行器之间插入规则层与审批层。


---
