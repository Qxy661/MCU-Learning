# MQTT 协议与云平台

> 预计阅读：22 分钟 | 前置知识：TCP/IP 基础、UART 通信

---

## 1 MQTT 协议概述

### 1.1 什么是 MQTT

MQTT（Message Queuing Telemetry Transport）是 IBM 开发的轻量级发布/订阅消息协议，专为物联网和低带宽网络设计。

| 特性 | 说明 |
|------|------|
| 架构 | 发布/订阅 (Publish/Subscribe) |
| 传输层 | TCP/IP |
| 消息大小 | 最小 2 字节开销 |
| 服务质量 | QoS 0/1/2 |
| 适用场景 | IoT、遥测、移动应用 |

### 1.2 MQTT 架构

```mermaid
graph TD
    subgraph MQTT 发布/订阅架构
        PUB1["发布者1\n温度传感器"]
        PUB2["发布者2\n湿度传感器"]
        BROKER["MQTT Broker\n消息代理\nEMQX/Mosquitto"]
        SUB1["订阅者1\n手机APP"]
        SUB2["订阅者2\n数据存储"]
        SUB3["订阅者3\n报警系统"]
    end

    PUB1 -->|"发布: sensor/temp"| BROKER
    PUB2 -->|"发布: sensor/humi"| BROKER
    BROKER -->|"推送: sensor/temp"| SUB1
    BROKER -->|"推送: sensor/temp"| SUB2
    BROKER -->|"推送: sensor/humi"| SUB1
    BROKER -->|"推送: sensor/humi"| SUB3
```

### 1.3 MQTT vs HTTP

| 特性 | MQTT | HTTP |
|------|------|------|
| 通信模式 | 发布/订阅 | 请求/响应 |
| 连接方式 | 长连接 | 短连接 |
| 消息开销 | 2 字节最小 | 几百字节头部 |
| 实时性 | 高 (推送) | 低 (轮询) |
| 适用场景 | IoT 传感器 | Web 应用 |

## 2 MQTT 核心概念

### 2.1 主题 (Topic)

```
主题是分层的字符串, 使用 / 分隔:

sensor/temperature/room1
sensor/humidity/room1
device/STM32_001/status
cmd/STM32_001/led

通配符:
  # : 多级通配符
    sensor/#  → 匹配 sensor/temperature, sensor/humidity/room1 等
  + : 单级通配符
    sensor/+/room1  → 匹配 sensor/temperature/room1, sensor/humidity/room1
```

### 2.2 服务质量 (QoS)

| QoS | 名称 | 说明 | 应用 |
|-----|------|------|------|
| 0 | At most once | 最多一次，可能丢失 | 传感器周期数据 |
| 1 | At least once | 至少一次，可能重复 | 重要状态更新 |
| 2 | Exactly once | 恰好一次，最可靠 | 计费、关键命令 |

```
QoS 0 (最多一次):
  发布者 ──► Broker ──► 订阅者
  无确认, 可能丢失

QoS 1 (至少一次):
  发布者 ──► Broker ──► 订阅者
            ◄── PUBACK ──
  有确认, 可能重复

QoS 2 (恰好一次):
  发布者 ──► Broker
            ◄── PUBREC ──
            ──► PUBREL ──► 订阅者
                           ◄── PUBCOMP ──
  四次握手, 保证恰好一次
```

### 2.3 遗嘱消息 (Last Will)

```c
/* 遗嘱消息: 设备离线时自动发布 */
const char *will_topic   = "device/STM32_001/status";
const char *will_message = "offline";
uint8_t    will_qos      = 1;
uint8_t    will_retain   = 1;  // 保留消息

/* 连接时设置遗嘱 */
MQTT_Connect(will_topic, will_message, will_qos, will_retain);
```

## 3 MQTT 在 STM32 + ESP8266 上的实现

### 3.1 系统架构

```mermaid
graph LR
    subgraph 硬件架构
        MCU["STM32F103\n主控制器"]
        ESP["ESP8266\nWiFi模块"]
        SENSOR["传感器\nDHT11/ADC"]
    end

    subgraph 网络架构
        ESP <-->|AT指令| MCU
        ESP <-->|WiFi| ROUTER["路由器"]
        ROUTER <-->|Internet| BROKER["MQTT Broker\nEMQX"]
        BROKER <-->|MQTT| APP["手机APP"]
    end

    SENSOR --> MCU
```

### 3.2 ESP8266 AT 指令配置

```c
/**
 * @brief ESP8266 初始化: 连接 WiFi 和 MQTT Broker
 */
uint8_t ESP8266_MQTT_Init(void)
{
    /* 1. 测试 AT 指令 */
    if (ESP8266_SendCmd("AT\r\n", "OK", 1000) != 0) return 1;

    /* 2. 设置 WiFi 模式 */
    ESP8266_SendCmd("AT+CWMODE=1\r\n", "OK", 1000);

    /* 3. 连接 WiFi */
    ESP8266_SendCmd("AT+CWJAP=\"SSID\",\"PASSWORD\"\r\n", "OK", 10000);

    /* 4. 设置单连接 */
    ESP8266_SendCmd("AT+CIPMUX=0\r\n", "OK", 1000);

    /* 5. 连接 MQTT Broker (TCP) */
    ESP8266_SendCmd("AT+CIPSTART=\"TCP\",\"broker.emqx.io\",1883\r\n",
                    "CONNECT", 10000);

    return 0;
}
```

### 3.3 MQTT 协议实现

```c
/**
 * @brief MQTT 连接包构造
 */
uint16_t MQTT_ConnectPacket(uint8_t *buf, const char *client_id,
                             const char *user, const char *pass,
                             const char *will_topic, const char *will_msg)
{
    uint16_t pos = 0;

    /* 固定头部: CONNECT */
    buf[pos++] = 0x10;  // 类型=CONNECT

    /* 可变头部 */
    buf[pos++] = 0x00; buf[pos++] = 0x04;  // 协议名长度
    buf[pos++] = 'M'; buf[pos++] = 'Q';    // "MQTT"
    buf[pos++] = 'T'; buf[pos++] = 'T';
    buf[pos++] = 0x04;  // 协议级别 (MQTT 3.1.1)

    uint8_t connect_flags = 0x02;  // Clean Session
    if (will_topic) connect_flags |= 0x04 | (1 << 3);  // Will
    if (user)       connect_flags |= 0x80;
    if (pass)       connect_flags |= 0x40;
    buf[pos++] = connect_flags;

    buf[pos++] = 0x00; buf[pos++] = 0x3C;  // Keep Alive: 60s

    /* 载荷 */
    uint16_t client_id_len = strlen(client_id);
    buf[pos++] = client_id_len >> 8;
    buf[pos++] = client_id_len & 0xFF;
    memcpy(&buf[pos], client_id, client_id_len);
    pos += client_id_len;

    /* 填充剩余长度 */
    uint16_t remaining = pos - 2;
    buf[1] = remaining;

    return pos;
}

/**
 * @brief MQTT 发布包构造
 */
uint16_t MQTT_PublishPacket(uint8_t *buf, const char *topic,
                             const char *payload, uint8_t qos, uint8_t retain)
{
    uint16_t pos = 0;
    uint16_t topic_len = strlen(topic);
    uint16_t payload_len = strlen(payload);

    /* 固定头部 */
    uint8_t type_flags = 0x30;  // PUBLISH
    if (retain) type_flags |= 0x01;
    if (qos == 1) type_flags |= 0x02;
    if (qos == 2) type_flags |= 0x04;
    buf[pos++] = type_flags;

    /* 剩余长度 */
    uint16_t remaining = 2 + topic_len + payload_len;
    if (qos > 0) remaining += 2;  // Packet ID
    buf[pos++] = remaining;

    /* 主题 */
    buf[pos++] = topic_len >> 8;
    buf[pos++] = topic_len & 0xFF;
    memcpy(&buf[pos], topic, topic_len);
    pos += topic_len;

    /* Packet ID (QoS > 0) */
    static uint16_t pkt_id = 0;
    if (qos > 0) {
        pkt_id++;
        buf[pos++] = pkt_id >> 8;
        buf[pos++] = pkt_id & 0xFF;
    }

    /* 载荷 */
    memcpy(&buf[pos], payload, payload_len);
    pos += payload_len;

    return pos;
}
```

### 3.4 完整的 MQTT 发布示例

```c
/**
 * @brief 通过 ESP8266 发布 MQTT 消息
 */
void MQTT_Publish(const char *topic, const char *payload)
{
    uint8_t packet[256];
    uint16_t len = MQTT_PublishPacket(packet, topic, payload, 0, 0);

    /* 通过 ESP8266 发送 */
    char cmd[32];
    sprintf(cmd, "AT+CIPSEND=%d\r\n", len);
    ESP8266_SendCmd(cmd, ">", 1000);
    ESP8266_SendData(packet, len);
}

/**
 * @brief 定时发布传感器数据
 */
void Sensor_Publish_Task(void)
{
    while (1)
    {
        /* 读取传感器 */
        float temp = ReadTemperature();
        float humi = ReadHumidity();

        /* 构造 JSON */
        char payload[128];
        sprintf(payload, "{\"temp\":%.1f,\"humi\":%.1f,\"ts\":%lu}",
                temp, humi, HAL_GetTick());

        /* 发布到 MQTT */
        MQTT_Publish("sensor/STM32_001/data", payload);

        printf("Published: %s\r\n", payload);
        HAL_Delay(5000);  // 5秒一次
    }
}
```

## 4 MQTT 订阅与接收

### 4.1 订阅包构造

```c
/**
 * @brief MQTT 订阅包
 */
uint16_t MQTT_SubscribePacket(uint8_t *buf, const char *topic, uint8_t qos)
{
    uint16_t pos = 0;
    uint16_t topic_len = strlen(topic);

    /* 固定头部 */
    buf[pos++] = 0x82;  // SUBSCRIBE

    /* 剩余长度 */
    uint16_t remaining = 2 + 2 + topic_len + 1;  // PKT_ID + TOPIC_LEN + TOPIC + QOS
    buf[pos++] = remaining;

    /* Packet ID */
    static uint16_t sub_pkt_id = 0;
    sub_pkt_id++;
    buf[pos++] = sub_pkt_id >> 8;
    buf[pos++] = sub_pkt_id & 0xFF;

    /* 主题 */
    buf[pos++] = topic_len >> 8;
    buf[pos++] = topic_len & 0xFF;
    memcpy(&buf[pos], topic, topic_len);
    pos += topic_len;

    /* QoS */
    buf[pos++] = qos;

    return pos;
}

/**
 * @brief 订阅命令主题
 */
void MQTT_Subscribe_Commands(void)
{
    uint8_t packet[128];
    uint16_t len;

    /* 订阅 LED 控制命令 */
    len = MQTT_SubscribePacket(packet, "cmd/STM32_001/led", 1);
    ESP8266_SendMQTTPacket(packet, len);

    /* 订阅电机控制命令 */
    len = MQTT_SubscribePacket(packet, "cmd/STM32_001/motor", 1);
    ESP8266_SendMQTTPacket(packet, len);
}
```

### 4.2 接收消息处理

```c
/**
 * @brief 解析 MQTT 发布消息
 */
void MQTT_HandlePublish(const uint8_t *packet, uint16_t len)
{
    uint16_t topic_len = (packet[2] << 8) | packet[3];
    char topic[64] = {0};
    memcpy(topic, &packet[4], topic_len);

    uint16_t payload_offset = 4 + topic_len;
    uint16_t payload_len = len - payload_offset;
    char payload[128] = {0};
    memcpy(payload, &packet[payload_offset], payload_len);

    printf("Received: topic=%s payload=%s\r\n", topic, payload);

    /* 处理命令 */
    if (strcmp(topic, "cmd/STM32_001/led") == 0)
    {
        if (strcmp(payload, "on") == 0)
            HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
        else if (strcmp(payload, "off") == 0)
            HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
    }
}
```

## 5 云平台对接

### 5.1 阿里云 IoT

```c
/**
 * @brief 阿里云 MQTT 连接参数
 * ClientID: 设备名
 * Username: 设备名&产品Key
 * Password: HMAC-SHA256(设备密钥, "clientId设备名productKey产品Key")
 */
#define ALIYUN_PRODUCT_KEY    "your_product_key"
#define ALIYUN_DEVICE_NAME    "your_device_name"
#define ALIYUN_DEVICE_SECRET  "your_device_secret"
#define ALIYUN_BROKER         ALIYUN_PRODUCT_KEY ".iot-as-mqtt.cn-shanghai.aliyuncs.com"

/* 阿里云 MQTT 主题格式 */
#define ALIYUN_TOPIC_DATA    "/sys/" ALIYUN_PRODUCT_KEY "/" ALIYUN_DEVICE_NAME "/thing/event/property/post"
#define ALIYUN_TOPIC_CMD     "/sys/" ALIYUN_PRODUCT_KEY "/" ALIYUN_device_NAME "/thing/service/property/set"
```

### 5.2 ThingsBoard

```c
/**
 * @brief ThingsBoard MQTT 配置
 * 使用 Access Token 认证
 */
#define TB_BROKER   "demo.thingsboard.io"
#define TB_PORT     1883
#define TB_TOKEN    "your_access_token"

/* ThingsBoard 数据上报 */
void TB_SendTelemetry(float temp, float humi)
{
    char payload[128];
    sprintf(payload, "{\"temperature\":%.1f,\"humidity\":%.1f}", temp, humi);
    MQTT_Publish("v1/devices/me/telemetry", payload);
}
```

## 6 无人机 MQTT 应用

```mermaid
graph TD
    subgraph 无人机远程遥测系统
        DRONE["无人机\nSTM32 + ESP8266"]
        BROKER["MQTT Broker\nEMQX"]
        GCS["地面站\nQGroundControl"]
        DASH["数据大屏\nGrafana"]
        ALERT["报警系统\n短信/邮件"]
    end

    DRONE -->|"发布: drone/telemetry\nGPS/姿态/电池"| BROKER
    BROKE -->|"订阅"| GCS
    BROKER -->|"订阅"| DASH
    BROKER -->|"订阅"| ALERT

    GCS -->|"发布: drone/cmd\n航点/油门"| BROKER
    BROKER -->|"订阅"| DRONE
```

---

## 关键资源

- [MQTT 协议规范 v5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [EMQX 免费 MQTT Broker](https://www.emqx.com/)
- [阿里云 IoT 平台](https://www.aliyun.com/product/iot)
- [ThingsBoard IoT 平台](https://thingsboard.io/)

## 延伸阅读

- [06-03 WiFi 联网开发](03-WiFi联网开发.md) — ESP8266 WiFi 连接
- [06-05 LoRa 远距离通信](05-LoRa远距离通信.md) — 远距离替代方案
- [04-03 UART 串口通信](../04-STM32外设驱动/03-UART串口通信.md) — ESP8266 通信基础

## 思考题

1. MQTT 的 QoS 0、1、2 分别适用于什么场景？在无人机遥测中，电池电压数据应该使用哪个 QoS？
2. 为什么 MQTT 使用"遗嘱消息"机制？在无人机场景中，遗嘱消息有什么用途？
3. 如果 MQTT Broker 突然断开连接，STM32 端应该如何处理？如何实现自动重连？

<details>
<summary>参考答案</summary>

1. QoS 0 适用于高频、允许丢失的数据（如每秒的 GPS 坐标）；QoS 1 适用于重要状态更新（如电池电压、模式切换）；QoS 2 适用于关键命令（如紧急降落指令）。电池电压数据应使用 QoS 1：太重要不能丢（排除 QoS 0），但偶尔重复不影响（排除 QoS 2 的额外开销）。

2. 遗嘱消息用于通知其他客户端设备异常离线。无人机场景：设置遗嘱主题为 "drone/status"，消息为 "offline"。当无人机突然断电或网络中断时，Broker 自动发布遗嘱消息，地面站收到后知道无人机失联，可以触发报警或自动执行搜索程序。

3. 自动重连策略：（1）检测 TCP 连接断开（AT 指令返回 ERROR 或超时）；（2）重新连接 WiFi（AT+CWJAP）；（3）重新建立 TCP 连接（AT+CIPSTART）；（4）重新发送 MQTT CONNECT 包；（5）重新订阅所有主题；（6）使用指数退避策略，避免频繁重连。关键数据在断连期间应缓存到本地，重连后补发。

</details>
