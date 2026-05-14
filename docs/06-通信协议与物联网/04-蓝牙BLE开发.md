# 蓝牙 BLE 开发

> 预计阅读：20 分钟 | 前置知识：UART 通信、无线通信基础

---

## 1 BLE 协议概述

### 1.1 经典蓝牙 vs BLE

| 特性 | 经典蓝牙 (BR/EDR) | BLE (低功耗蓝牙) |
|------|-------------------|-----------------|
| 功耗 | 高 (~30mA) | 极低 (~10uA 待机) |
| 数据速率 | 1~3 Mbps | 1 Mbps |
| 连接设备数 | 7 个 | 理论无限 |
| 传输距离 | ~100m | ~100m |
| 典型应用 | 音频、文件传输 | 传感器、穿戴设备 |
| 连接时间 | ~100ms | ~6ms |

### 1.2 BLE 协议栈

```mermaid
graph TD
    subgraph BLE 协议栈
        APP["应用层\n(Application)"]
        GAP["GAP\n通用访问配置\n角色/广播/连接"]
        GATT["GATT\n通用属性配置\n服务/特征值"]
        ATT["ATT\n属性协议\n读/写/通知"]
        SMP["SMP\n安全管理\n配对/加密"]
        L2CAP["L2CAP\n逻辑链路控制"]
        HCI["HCI\n主机控制器接口"]
        LL["链路层\n(Link Layer)\n广播/连接/加密"]
        PHY["物理层\n(PHY)\n2.4GHz ISM"]
    end

    APP --> GAP
    APP --> GATT
    GAP --> ATT
    GATT --> ATT
    ATT --> L2CAP
    SMP --> L2CAP
    L2CAP --> HCI
    HCI --> LL
    LL --> PHY
```

### 1.3 BLE 角色

| 角色 | 说明 | 典型设备 |
|------|------|---------|
| Broadcaster | 只广播，不接受连接 | Beacon、传感器 |
| Observer | 只扫描，不连接 | 手机扫描 |
| Peripheral | 广播 + 可被连接 | BLE 传感器 |
| Central | 扫描 + 发起连接 | 手机、网关 |

## 2 GATT 服务与特征值

### 2.1 GATT 层次结构

```
GATT Server (BLE 设备)
├── Service 1: 服务 (UUID: 0x180F = 电池服务)
│   ├── Characteristic: 电池电量 (UUID: 0x2A19)
│   │   ├── Value: 85%
│   │   ├── Descriptor: 用户描述
│   │   └── Properties: Read, Notify
│   └── Characteristic: 充电状态 (UUID: 0x2A1B)
│       └── Properties: Read
├── Service 2: 自定义服务 (UUID: 0x1234)
│   ├── Characteristic: 温度 (UUID: 0x2A6E)
│   │   └── Properties: Read, Notify
│   └── Characteristic: 控制命令 (UUID: 0x2A6F)
│       └── Properties: Write
```

### 2.2 常用标准 UUID

| 服务 UUID | 名称 | 说明 |
|-----------|------|------|
| 0x1800 | Generic Access | 设备名、外观 |
| 0x1801 | Generic Attribute | 服务变更 |
| 0x180A | Device Information | 厂商、型号 |
| 0x180F | Battery Service | 电池电量 |
| 0x180D | Heart Rate | 心率监测 |

## 3 STM32WB BLE 开发

### 3.1 STM32WB 概述

STM32WB 是 ST 推出的双核无线 MCU：

| 特性 | 说明 |
|------|------|
| Cortex-M4 | 应用处理器，64MHz |
| Cortex-M0+ | 无线处理器，32MHz |
| BLE | BLE 5.0 |
| Thread | 802.15.4 (Zigbee/Thread) |
| Flash | 最大 1MB |
| RAM | 最大 256KB |

### 3.2 CubeMX 配置 BLE

```
1. Pinout:
   - RF: 使能 BLE
   - Middleware: BLE → Application

2. Configuration:
   - 设置设备名、广播参数
   - 配置 GATT 服务和特征值

3. 生成代码
```

### 3.3 BLE 广播配置

```c
/**
 * @brief BLE 广播数据配置
 */
static const uint8_t adv_data[] = {
    0x02, 0x01, 0x06,       // Flags: LE General Discoverable
    0x0B, 0x09,             // Complete Local Name
    'S', 'T', 'M', '3', '2', '_', 'S', 'e', 'n', 's', 'o', 'r',
    0x03, 0x03, 0x0F, 0x18  // Complete 16-bit UUID List
};

/**
 * @brief 启动 BLE 广播
 */
void BLE_StartAdvertising(void)
{
    aci_gap_set_discoverable(
        ADV_IND,                    // 广播类型
        0x00A0,                     // 最小间隔 (100ms)
        0x00A0,                     // 最大间隔 (100ms)
        PUBLIC_ADDR,                // 地址类型
        NO_WHITE_LIST_USE,          // 白名单
        sizeof(adv_data),
        adv_data,
        0, NULL,                    // 扫描响应数据
        0, 0                        // 通道映射
    );
}
```

## 4 ESP32 BLE 开发

### 4.1 ESP32 BLE 优势

```
ESP32 BLE 优势:
  - 内置 BLE 5.0
  - Arduino 框架支持完善
  - 丰富的示例代码
  - 同时支持 WiFi + BLE
  - 价格低廉
```

### 4.2 ESP32 BLE 传感器广播 (Arduino)

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

/* 自定义服务和特征值 UUID */
#define SERVICE_UUID        "12345678-1234-1234-1234-123456789abc"
#define TEMP_CHAR_UUID      "12345678-1234-1234-1234-123456789abd"
#define HUMI_CHAR_UUID      "12345678-1234-1234-1234-123456789abe"

BLEServer *pServer = NULL;
BLECharacteristic *pTempChar = NULL;
BLECharacteristic *pHumiChar = NULL;
bool deviceConnected = false;

/**
 * @brief 连接状态回调
 */
class MyServerCallbacks : public BLEServerCallbacks {
    void onConnect(BLEServer* pServer) {
        deviceConnected = true;
        Serial.println("Client connected");
    }
    void onDisconnect(BLEServer* pServer) {
        deviceConnected = false;
        Serial.println("Client disconnected");
        BLE_StartAdvertising();  // 重新广播
    }
};

/**
 * @brief BLE 初始化
 */
void BLE_Init(void)
{
    BLEDevice::init("STM32_Sensor");

    pServer = BLEDevice::createServer();
    pServer->setCallbacks(new MyServerCallbacks());

    /* 创建服务 */
    BLEService *pService = pServer->createService(SERVICE_UUID);

    /* 温度特征值 */
    pTempChar = pService->createCharacteristic(
        TEMP_CHAR_UUID,
        BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_NOTIFY
    );
    pTempChar->addDescriptor(new BLE2902());

    /* 湿度特征值 */
    pHumiChar = pService->createCharacteristic(
        HUMI_CHAR_UUID,
        BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_NOTIFY
    );
    pHumiChar->addDescriptor(new BLE2902());

    pService->start();

    /* 开始广播 */
    BLE_StartAdvertising();
}

/**
 * @brief 发送传感器数据
 */
void BLE_SendSensorData(float temp, float humi)
{
    if (!deviceConnected) return;

    /* 更新温度 */
    char temp_str[8];
    sprintf(temp_str, "%.1f", temp);
    pTempChar->setValue(temp_str);
    pTempChar->notify();

    /* 更新湿度 */
    char humi_str[8];
    sprintf(humi_str, "%.1f", humi);
    pHumiChar->setValue(humi_str);
    pHumiChar->notify();
}

void setup()
{
    Serial.begin(115200);
    BLE_Init();
}

void loop()
{
    if (deviceConnected)
    {
        float temp = readTemperature();
        float humi = readHumidity();
        BLE_SendSensorData(temp, humi);
    }
    delay(1000);
}
```

## 5 BLE 通信流程

### 5.1 BLE 连接与数据传输

```mermaid
sequenceDiagram
    participant PER as BLE 外设 (ESP32)
    participant CEN as BLE 中心 (手机)

    PER->>CEN: 广播 (ADV_IND)
    CEN->>PER: 连接请求 (CONNECT_IND)
    PER->>CEN: 连接建立

    Note over PER,CEN: 服务发现

    CEN->>PER: 发现服务 (Discover Services)
    CEN->>PER: 发现特征值 (Discover Characteristics)

    Note over PER,CEN: 数据交互

    PER->>CEN: 通知: 温度 = 25.3°C
    PER->>CEN: 通知: 湿度 = 65.2%
    CEN->>PER: 写入: LED ON
    PER->>CEN: 通知: LED 状态 = ON
```

## 6 无人机 BLE 应用

```mermaid
graph LR
    subgraph 无人机 BLE 应用
        DRONE["无人机\nESP32 BLE"]
        PHONE["手机 APP\nBLE Client"]
        CONFIG["参数配置\nPID/遥控映射"]
        STATUS["状态查看\n电池/信号"]
        CALIB["传感器校准\n加速度计/陀螺仪"]
    end

    DRONE <-->|BLE GATT| PHONE
    PHONE --> CONFIG
    PHONE --> STATUS
    PHONE --> CALIB
```

### 6.1 无人机参数配置

```c
/**
 * @brief BLE 写入回调: 接收手机配置命令
 */
class ConfigCallbacks : public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pCharacteristic) {
        std::string value = pCharacteristic->getValue();
        if (value.length() > 0) {
            /* 解析配置命令 */
            uint8_t cmd = value[0];
            switch (cmd) {
            case 0x01:  // 设置 PID 参数
                SetPIDParams(&value[1]);
                break;
            case 0x02:  // 设置遥控映射
                SetRCMapping(&value[1]);
                break;
            case 0x03:  // 校准传感器
                StartCalibration();
                break;
            }
        }
    }
};
```

---

## 关键资源

- [BLE 规范](https://www.bluetooth.com/specifications/specs/core-specification/)
- [ESP32 BLE Arduino 库](https://github.com/espressif/arduino-esp32/tree/master/libraries/BLE)
- [STM32WB BLE 文档](https://www.st.com/en/microcontrollers-microprocessors/stm32wb-series.html)

## 延伸阅读

- [06-03 WiFi 联网开发](03-WiFi联网开发.md) — WiFi vs BLE 对比
- [06-05 LoRa 远距离通信](05-LoRa远距离通信.md) — 远距离替代方案
- [04-03 UART 串口通信](../04-STM32外设驱动/03-UART串口通信.md) — 串口通信基础

## 思考题

1. BLE 的 GATT 服务和特征值是什么关系？如何设计一个自定义的传感器服务？
2. BLE 广播模式和连接模式各有什么特点？在什么场景下应该使用广播模式而不是连接模式？
3. BLE 和 WiFi 都可以用于物联网数据传输，如何根据功耗、距离、数据量来选择？

<details>
<summary>参考答案</summary>

1. GATT 服务是特征值的容器，一个服务可以包含多个特征值。服务用 UUID 标识功能类别，特征值用 UUID 标识具体数据。设计传感器服务：创建自定义服务 UUID，在服务下创建温度、湿度、光照等特征值，每个特征值设置 Read + Notify 属性，并添加 CCCD 描述符以支持通知订阅。

2. 广播模式：设备周期性广播数据，多个设备可同时接收，功耗低（不需要维护连接），适合 Beacon、传感器数据广播。连接模式：点对点连接，支持双向通信（读/写/通知），适合需要控制命令或确认的场景。纯数据广播（如温度传感器）可用广播模式；需要参数配置（如 PID 调参）必须用连接模式。

3. 选择依据：（1）功耗：BLE << WiFi（BLE 待机 10uA vs WiFi 待机 1mA）；（2）距离：WiFi ~50m vs BLE ~100m（室内差异不大）；（3）数据量：WiFi 适合大数据流（HTTP/OTA），BLE 适合小数据包（传感器值）；（4）延迟：BLE 连接间隔可低至 7.5ms，WiFi 通常更高。传感器周期上报选 BLE，固件升级、视频流选 WiFi。

</details>
