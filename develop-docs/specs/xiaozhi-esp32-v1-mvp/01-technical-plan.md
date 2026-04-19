# 基于当前项目的 V1 技术路线与边界

## 1. 先说结论

如果目标是尽快做出第一版可演示、可控制、可复盘的 AI 农作物养殖闭环，那么最现实的路线不是直接实现你当前 `develop-docs` 里的完整平台，而是：

- 继续使用 `xiaozhi-esp32` 作为设备端固件底座
- 新增一个农作物专用板卡或专用板型变体
- 在设备端通过 MCP Tool 暴露传感器读取和执行器控制能力
- 在 PC 侧做一个极简后端，负责定时巡检、LLM 诊断、规则校验、动作下发和日志记录
- 人机交互先走 Web 控制台里的 AI 对话，不把语音链路放进 V1 主路径

一句话概括：

`V1 = xiaozhi-esp32 固件二次开发 + 极简后端 + 极简控制台 + 单株闭环`

## 2. 为什么当前项目适合作为 V1 底座

基于本地代码的实际情况，当前项目已经具备 V1 最关键的三个基础能力：

### 2.1 已有成熟的板级扩展机制

- `docs/custom-board.md` 已经给出新增板卡的完整路径
- `main/boards/*` 的组织方式适合直接新增一个农作物控制板型
- `main/Kconfig.projbuild` + `main/CMakeLists.txt` 可以把新板型纳入现有构建体系

### 2.2 已有设备端 MCP Tool 机制

- `main/mcp_server.cc` 已经实现 `initialize / tools/list / tools/call`
- 各种板型已经大量通过 `InitializeTools()` 暴露控制能力
- `docs/mcp-usage.md` 已经说明如何注册设备端硬件工具

这意味着你们不需要从零设计“AI 怎么控制硬件”，而是直接复用现有 Tool 机制即可。

### 2.3 已有主循环、定时器和线程安全调度框架

- `main/application.cc` 已有统一主循环
- `Application::Schedule(...)` 已提供线程安全回调执行点
- 项目中已有大量 `esp_timer` 用法，可直接复用到周期采样与状态缓存

这很适合做：

- 30 秒或 60 秒一次的本地传感器采样
- 执行器运行计时
- 超时保护
- 缓存最近一次环境快照

## 3. 当前项目不适合直接照搬的部分

也要明确几个现实边界，否则第一版会很容易失控。

### 3.1 这个项目强在“设备端能力”，不强在“农场平台”

当前仓库没有你长期文档里那套：

- `device-registry`
- `telemetry-ingest`
- `approval service`
- `command-center`
- `run-history`
- `dashboard`

所以第一版不应假装这些都已经存在。

### 3.2 当前 WebSocket 默认不是常驻控制通道

从 `main/protocols/websocket_protocol.cc` 看，WebSocket 当前是按需打开音频通道，不是设备上电后常驻在线的控制连接。

这意味着如果你们想用 WebSocket 做“定时 AI 主动巡检”，需要补一层常驻连接能力。

### 3.3 设备语音交互如果放进 V1，会明显拉高复杂度

如果 V1 还要把“小智设备端语音对话”一起打通，那么你们除了硬件和控制闭环，还要额外处理：

- 兼容 xiaozhi 协议的服务端
- ASR
- TTS
- 会话管理
- 音频流调试

这条链路和“先把作物闭环打通”的目标并不在同一复杂度等级上。

## 4. V1 范围冻结

建议把 V1 明确冻结为以下范围。

### 4.1 目标范围

- 单株或单盆植物
- 单个 ESP32 控制器
- 1 个土壤湿度传感器
- 1 个浇水执行器
- 1 个补光执行器（P1，可选）
- 1 个风扇执行器（P1，可选）
- 1 个 PC 侧后端服务
- 1 个 Web 控制台

### 4.2 V1 必须完成的闭环

1. 定时从设备获取最新作物状态
2. 将状态组织成结构化上下文发送给 LLM
3. LLM 返回结构化诊断和建议动作
4. 本地规则做安全校验
5. 允许的动作通过 MCP Tool 调用设备执行
6. 执行后再次读取状态并写入日志
7. 人可以通过 UI 问状态、下指令、查看执行记录

### 4.3 V1 明确不做

- 多株、多 zone
- 多设备协同
- 完整审批票流
- 完整 `command/ack` 总线
- 多模态图像诊断作为 P0
- 设备端语音对话作为 P0
- 微服务
- 独立数据库集群
- 复杂前端

## 5. 与现有主文档链的折中关系

下面这个表建议作为团队共识先冻结。

| 长期文档方向 | V1 折中做法 | 原因 |
| --- | --- | --- |
| 核心控制走 `command/ack` | V1 临时走 MCP Tool 调用 | 直接复用现有固件能力，最快闭环 |
| 正式 `ApprovalTicket` | V1 仅做“高风险动作二次确认” | 单株单人演示阶段没必要先做完整审批域模型 |
| PostgreSQL + Dashboard | V1 用 FastAPI + SQLite + 简单 Web 页面 | 运维最轻，便于快速落地 |
| 多模态视觉分析 | V1 先用结构化传感器诊断，摄像头做 P1 | 先保证可执行闭环 |
| 设备端语音对话 | V1.1 再接入 | 不让 ASR/TTS 拖慢主路径 |

这不是否定现有文档，而是把“长期正确”与“眼下可交付”拆开。

## 6. 推荐的 V1 架构

## 6.1 总体结构

```text
Plant Device Layer
  xiaozhi-esp32 custom board
    - soil moisture sensor
    - pump relay / MOSFET
    - fill light relay / MOSFET (P1 optional)
    - fan relay / MOSFET (P1 optional)
    - MCP tools

Control Backend Layer
  FastAPI app
    - device session manager
    - scheduler
    - LLM decision service
    - guardrail validator
    - run logger
    - web console

Operator Layer
  Browser
    - status page
    - AI chat page
    - action history page
```

## 6.2 推荐数据流

```mermaid
flowchart LR
  A["Scheduler"] --> B["Call self.crop.get_snapshot"]
  B --> C["Build structured context"]
  C --> D["LLM returns diagnosis JSON"]
  D --> E["Local validator / cooldown / limits"]
  E -->|allowed| F["Call actuator MCP tool"]
  E -->|blocked| G["Write blocked run log"]
  F --> H["Delay and recheck snapshot"]
  H --> I["Persist run summary"]
  J["Operator Web Chat"] --> C
  J --> E
```

## 7. 设备端怎么改

## 7.1 新建一个专用板型，不改现有通用板

建议不要硬改某个已有板型，直接新增一个板目录，例如：

```text
main/boards/ai-farm-v1/
  config.h
  config.json
  ai_farm_v1_board.cc
  README.md
```

这样做的原因：

- 不污染现有板型
- 烧录、编译、OTA 标识更清楚
- 后续如果换一套管脚，不会影响现在的原型

## 7.2 设备端建议新增的模块

建议在 `main/boards/common/` 或新板目录下新增三个控制模块：

### `crop_sensor_controller`

职责：

- 周期采样传感器
- 做简单滤波
- 做干湿标定换算
- 维护最近一次环境快照

建议输出字段：

```json
{
  "ts": "2026-04-18T10:30:00+08:00",
  "soil_moisture_percent": 37,
  "air_temperature_c": 24.6,
  "air_humidity_percent": 61.2,
  "light_lux": 8300,
  "water_level_ok": true
}
```

### `crop_actuator_controller`

职责：

- 控制水泵
- 控制补光（P1）
- 控制风扇（P1）
- 维护执行器状态
- 做超时保护和默认断电保护

### `crop_mcp_tools`

职责：

- 把传感器和执行器能力暴露成 MCP Tool

## 7.3 设备端 MCP Tool 建议

第一版只保留最小工具集：

### 查询类

- `self.crop.get_snapshot`
  - 返回当前环境快照 JSON

### 控制类

- `self.crop.irrigate`
  - 参数：`duration_sec`
- `self.crop.stop_all`
  - 无参数，全部关闭

### P1 再加入

- `self.crop.get_actuator_state`
  - 返回泵、灯、风扇当前状态
- `self.crop.set_fill_light`
  - 参数：`enabled`
- `self.crop.set_ventilation`
  - 参数：`enabled`

### 可选配置类

- `self.crop.set_thresholds`
  - 用户侧调试工具，不暴露给 AI
- `self.crop.set_calibration`
  - 用户侧调试工具，不暴露给 AI

## 7.4 设备端本地状态建议

建议在 NVS 里保存：

- 土壤湿度干点校准值
- 土壤湿度湿点校准值
- 默认浇水上限秒数

如果后续进入 P1，再增加：

- 默认补光时长上限
- 默认通风时长上限

这样后端挂掉时，你们依然能保留本地配置。

## 8. 通信层建议

## 8.1 主推荐方案：持久化 WebSocket 控制通道

从现有仓库可控性角度看，我更建议 V1 直接做一个“轻量自定义 WebSocket 兼容服务”，并在固件里做一个很小的改动，让 WebSocket 在设备联网后就常驻在线。

建议的改法：

- 保持现有 `type: "mcp"` 消息格式不变
- 在 `WebsocketProtocol::Start()` 中建立常驻连接
- 服务器最少支持：
  - `hello`
  - `mcp`
  - 可选 `custom`

这样做的优点：

- 不需要先啃 MQTT 上下行 topic 细节
- 后端实现更直观
- 后面如果你们要接语音，只是继续补 server 能力，不是推翻协议

## 8.2 备选方案：MQTT

如果你们团队已经有现成的 xiaozhi MQTT 侧经验，或者准备直接复用现有服务端实现，那么 MQTT 也可以作为 V1 方案。

但从当前本地仓库可见信息来看，WebSocket 改成常驻控制通道的实现风险更低，更可控。

## 9. 后端建议怎么做

## 9.1 技术选型

建议第一版就用最轻的组合：

- Python 3.12
- FastAPI
- SQLite
- APScheduler
- Jinja2 或最简单的前端页面
- 一个结构化输出的 LLM SDK 封装

不建议第一版引入：

- PostgreSQL
- React 前后端分离
- Redis
- Celery
- LangGraph
- Temporal

## 9.2 后端模块

建议只做 6 个模块：

### `device_gateway`

职责：

- 维护设备连接
- 发送 MCP request
- 接收 MCP result
- 对外提供统一 `call_tool(device_id, tool_name, args)` 接口

### `scheduler`

职责：

- 每 5 分钟发起一次巡检
- 执行动作后的延迟复检

### `decision_service`

职责：

- 组装 prompt
- 调用 LLM
- 强制模型返回结构化 JSON

建议模型输出不要直接是“调用哪个 MCP Tool”，而是返回业务意图，例如：

```json
{
  "diagnosis": "soil_moisture_low",
  "confidence": 0.86,
  "suggested_action": {
    "action": "irrigate",
    "duration_sec": 4
  },
  "reason": [
    "soil moisture below threshold",
    "last irrigation was 3 hours ago"
  ]
}
```

### `validator`

职责：

- 限制最大浇水时长
- 限制冷却时间
- 限制每天动作次数
- 防止重复执行
- 决定是否要人工确认

### `run_log`

职责：

- 记录每次巡检
- 记录模型输入摘要
- 记录模型输出
- 记录实际执行动作
- 记录复检结果

### `web_console`

职责：

- 展示最近状态
- 展示动作日志
- 提供 AI 文本对话输入框
- 提供手动控制按钮

## 10. 人和 AI 的交互方式

## 10.1 V1 先做 Web 文本对话

建议 V1 的“人和 AI 主动交互”定义为：

- 人在 Web 页面里问：
  - “现在这株植物状态怎么样？”
  - “土壤湿度低吗？”
  - “帮我浇水 3 秒”
- AI 先读设备状态，再决定是否执行

这个方案已经满足你提的“人与 AI 主动交互获取硬件、操作硬件”。

## 10.2 设备端语音交互放到 V1.1

建议把下面这些放到下一阶段：

- 通过小智设备本体语音问状态
- 通过设备本体语音下发控制
- AI 语音播报诊断结果

原因不是做不到，而是它会把第一版的关键风险从“农业控制”转成“语音服务兼容”，得不偿失。

## 11. 规则和安全闸门建议

第一版不要让 LLM 直接裸控硬件，必须有本地规则。

建议最小规则：

- 单次浇水 `duration_sec <= 8`
- 两次浇水间隔 `>= 30 min`
- 单日浇水次数 `<= 6`
- 如果水位异常，则禁止浇水
- 如果设备离线或最近状态超过超时窗口，则禁止动作
- 如果 AI 置信度低于阈值，只给建议，不自动执行

高风险动作的处理建议：

- 定时巡检触发的动作：只对浇水开放自动执行，且必须命中安全阈值
- 人工发起的动作：允许执行，但超上限时必须二次确认

## 12. 推荐的开发顺序

第一版不要并行做太多线，应该按这个路径推进：

1. 固件新板型能编译并能控制一个 GPIO
2. `self.crop.get_snapshot` 能拿到真实数值
3. `self.crop.irrigate` 能实际控制水泵
4. 后端能手动调用 MCP Tool
5. 后端能定时巡检并写日志
6. LLM 能稳定返回结构化结果
7. 自动浇水闭环跑通
8. Web 页面补上
9. 补光和风扇再接进去

顺序的核心思想是：

- 先做最短控制链路
- 再做 AI
- 最后做 UI 漂亮化

## 13. V1 完成标准

只有满足下面这些，才算第一版真的可交付：

### P0 验收

- 设备上电后能稳定联网并保持可控
- 能读取土壤湿度
- 能控制水泵
- 后端可定时发起一次巡检
- LLM 能输出合法 JSON
- 规则能拦截越界动作
- 自动执行后能复检并记录日志
- Web 页面能查看当前状态和最近 20 次执行

### P1 验收

- 补光和风扇也接入
- Web 页面支持 AI 文本对话
- 支持人工二次确认
- 支持导出简单 run 记录

## 14. 这条路线如何映射回长期平台

即使 V1 是折中的，也要保证未来好迁移。

建议保留以下映射关系：

- 单盆植物 = `zone`
- 一次巡检 + 判断 + 动作 + 复检 = `automation_run`
- AI 输出的建议 = `proposed_action`
- 本地规则输出 = `validation_result`
- 实际 MCP Tool 调用 = 未来的 `command`

也就是说：

- V1 的实现可以简化
- 但命名和日志结构尽量贴近你现有文档
- 这样后续升级时不需要推翻认知模型
