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
    async def read_state(self) -> dict:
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

    @abstractmethod
    def normalize_state(self, raw: dict) -> dict:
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
      "name": "air_temperature",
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
- 定时或按事件上报 state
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
- state schema test（如设备上报状态）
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
