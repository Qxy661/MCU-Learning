# ESP32 与 Home Assistant

> 预计阅读：25 分钟 | 前置知识：ESP32 基础、MQTT 协议

---

## 1. Home Assistant 概述

### 1.1 什么是 Home Assistant

Home Assistant (HA) 是一个开源的智能家居自动化平台，支持数千种设备和集成，运行在本地服务器上，注重隐私和本地控制。

```mermaid
graph TD
    subgraph Home Assistant 生态
        HA[Home Assistant Core]
        ESP[ESPHome 设备]
        MQTT[MQTT 设备]
        ZIGBEE[Zigbee 设备]
        ZWAVE[Z-Wave 设备]
        HUE[Hue/Philips 设备]
        MIJIA[米家设备]

        HA --> ESP
        HA --> MQTT
        HA --> ZIGBEE
        HA --> ZWAVE
        HA --> HUE
        HA --> MIJIA
    end
```

### 1.2 为什么选择 Home Assistant

| 特性 | Home Assistant | 米家/HomeKit | 说明 |
|------|---------------|-------------|------|
| 开源 | 完全开源 | 闭源 | HA 可自由定制 |
| 本地运行 | 支持 | 依赖云端 | HA 隐私更好 |
| 设备兼容 | 2000+ 集成 | 仅自家生态 | HA 跨品牌 |
| 自动化 | Node-RED / YAML | 简单规则 | HA 更灵活 |
| 免费 | 免费 | 部分收费 | HA 无额外费用 |

---

## 2. ESPHome：声明式 ESP32 固件

### 2.1 ESPHome 简介

ESPHome 是 Home Assistant 官方推荐的 ESP32/ESP8266 固件框架，使用 YAML 配置文件描述硬件，自动生成固件。

```mermaid
graph LR
    YAML[YAML 配置文件] -->|ESPHome 编译| FW[固件二进制]
    FW -->|OTA 无线更新| ESP32[ESP32 设备]
    ESP32 -->|MQTT/API| HA[Home Assistant]
```

### 2.2 安装 ESPHome

```bash
# 方式一：pip 安装
pip install esphome

# 方式二：Home Assistant 插件
# 在 HA 中安装 ESPHome 插件，通过网页操作

# 创建新项目
esphome wizard weather_station.yaml
```

### 2.3 YAML 配置示例

```yaml
# weather_station.yaml
esphome:
  name: weather-station
  platform: ESP32
  board: esp32dev

# WiFi 配置
wifi:
  ssid: "MyWiFi"
  password: "mypassword"

# 启用 Home Assistant API
api:
  encryption:
    key: "your_encryption_key"

# OTA 无线更新
ota:
  password: "your_ota_password"

# 日志
logger:
  level: DEBUG

# DHT22 温湿度传感器
sensor:
  - platform: dht
    pin: GPIO4
    model: AM2301
    temperature:
      name: "室内温度"
      id: temp
    humidity:
      name: "室内湿度"
      id: humi
    update_interval: 30s

  # WiFi 信号强度
  - platform: wifi_signal
    name: "WiFi 信号"
    update_interval: 60s

# OLED 显示
display:
  - platform: ssd1306_i2c
    model: "SSD1306 128x64"
    address: 0x3C
    lambda: |-
      it.printf(0, 0, id(font_1), "Temp: %.1f°C", id(temp).state);
      it.printf(0, 16, id(font_1), "Humi: %.1f%%", id(humi).state);

font:
  - file: "gfonts://Roboto"
    id: font_1
    size: 16
```

### 2.4 ESPHome 核心概念

| 概念 | 说明 | 示例 |
|------|------|------|
| sensor | 传感器组件 | DHT22, BMP280, BH1750 |
| switch | 开关组件 | 继电器, LED |
| binary_sensor | 二值传感器 | 按键, 门磁, PIR |
| output | 输出组件 | PWM, DAC |
| display | 显示组件 | OLED, TFT |
| light | 灯光组件 | RGB LED, WS2812 |
| fan | 风扇组件 | 直流风扇, 吊扇 |
| cover | 遮挡组件 | 窗帘, 百叶窗 |

---

## 3. MQTT 集成 Home Assistant

### 3.1 MQTT 自动发现

Home Assistant 支持 MQTT 自动发现，ESP32 只需发布特定格式的 MQTT 消息即可自动注册设备：

```c
// main/mqtt_ha.c
#include "mqtt_client.h"
#include "cJSON.h"

#define HA_DISCOVERY_PREFIX "homeassistant"
#define DEVICE_ID           "esp32_weather"
#define MQTT_BROKER         "mqtt://192.168.1.100:1883"

// 发布温度传感器发现配置
void publish_temp_discovery(esp_mqtt_client_handle_t client) {
    cJSON *config = cJSON_CreateObject();

    // 设备信息
    cJSON *device = cJSON_CreateObject();
    cJSON_AddStringToObject(device, "name", "ESP32 气象站");
    cJSON_AddStringToObject(device, "identifiers", DEVICE_ID);
    cJSON_AddStringToObject(device, "manufacturer", "DIY");
    cJSON_AddItemToObject(config, "device", device);

    // 传感器配置
    cJSON_AddStringToObject(config, "name", "温度");
    cJSON_AddStringToObject(config, "unique_id", "esp32_temp_01");
    cJSON_AddStringToObject(config, "state_topic",
                            "esp32/weather/state");
    cJSON_AddStringToObject(config, "unit_of_measurement", "°C");
    cJSON_AddStringToObject(config, "value_template",
                            "{{ value_json.temperature }}");
    cJSON_AddStringToObject(config, "device_class", "temperature");

    char *json = cJSON_PrintUnformatted(config);
    char topic[128];
    snprintf(topic, sizeof(topic),
             "%s/sensor/%s_temp/config",
             HA_DISCOVERY_PREFIX, DEVICE_ID);

    esp_mqtt_client_publish(client, topic, json, 0, 1, 1);

    free(json);
    cJSON_Delete(config);
}

// 发布传感器数据
void publish_sensor_data(esp_mqtt_client_handle_t client,
                         float temp, float humi) {
    cJSON *data = cJSON_CreateObject();
    cJSON_AddNumberToObject(data, "temperature", temp);
    cJSON_AddNumberToObject(data, "humidity", humi);

    char *json = cJSON_PrintUnformatted(data);
    esp_mqtt_client_publish(client, "esp32/weather/state",
                            json, 0, 1, 0);

    free(json);
    cJSON_Delete(data);
}
```

### 3.2 HA 自动化规则示例

```yaml
# Home Assistant automations.yaml

# 温度过高报警
- alias: "温度过高通知"
  trigger:
    platform: numeric_state
    entity_id: sensor.esp32_temperature
    above: 35
  action:
    service: notify.mobile_app
    data:
      title: "温度报警"
      message: "当前温度 {{ states('sensor.esp32_temperature') }}°C，超过 35°C！"

# 自动开风扇
- alias: "高温自动开风扇"
  trigger:
    platform: numeric_state
    entity_id: sensor.esp32_temperature
    above: 28
  action:
    service: switch.turn_on
    entity_id: switch.esp32_fan
```

---

## 4. 智能家居架构设计

### 4.1 典型架构

```mermaid
graph TD
    subgraph 智能家居系统架构
        subgraph 感知层
            S1[DHT22 温湿度]
            S2[BH1750 光照]
            S3[HC-SR501 人体感应]
            S4[门窗磁传感器]
        end

        subgraph 控制层
            ESP1[ESP32 气象站]
            ESP2[ESP32 灯光控制]
            ESP3[ESP32 继电器模块]
        end

        subgraph 网络层
            WIFI[WiFi 路由器]
            MQTT_B[MQTT Broker]
        end

        subgraph 应用层
            HA[Home Assistant]
            DASH[Grafana 仪表盘]
            APP[手机 App]
        end

        S1 --> ESP1
        S2 --> ESP2
        S3 --> ESP2
        S4 --> ESP3

        ESP1 --> WIFI
        ESP2 --> WIFI
        ESP3 --> WIFI
        WIFI --> MQTT_B
        MQTT_B --> HA
        HA --> DASH
        HA --> APP
    end
```

### 4.2 设备注册与实体

在 Home Assistant 中，每个传感器/开关称为一个"实体" (Entity)：

| 实体类型 | 说明 | 示例 |
|----------|------|------|
| sensor | 传感器数据 | `sensor.esp32_temperature` |
| switch | 开关控制 | `switch.esp32_relay1` |
| binary_sensor | 二值状态 | `binary_sensor.esp32_pir` |
| light | 灯光控制 | `light.esp32_rgb_led` |
| climate | 温控设备 | `climate.esp32_ac` |

---

## 5. 实战：ESP32 多传感器节点

### 5.1 ESPHome 完整配置

```yaml
# multi_sensor.yaml
esphome:
  name: multi-sensor-node
  platform: ESP32
  board: esp32dev

wifi:
  ssid: "HomeNetwork"
  password: "password123"

api:
ota:

# I2C 总线
i2c:
  sda: GPIO21
  scl: GPIO22

# 传感器
sensor:
  # DHT22 温湿度
  - platform: dht
    pin: GPIO4
    model: AM2301
    temperature:
      name: "客厅温度"
    humidity:
      name: "客厅湿度"
    update_interval: 30s

  # BMP280 气压
  - platform: bmp280_i2c
    address: 0x76
    temperature:
      name: "BMP280 温度"
    pressure:
      name: "气压"
    update_interval: 60s

  # BH1750 光照
  - platform: bh1750
    address: 0x23
    name: "光照强度"
    update_interval: 30s

# 二值传感器
binary_sensor:
  # PIR 人体感应
  - platform: gpio
    pin: GPIO27
    name: "客厅人体感应"
    device_class: motion

  # 门窗磁
  - platform: gpio
    pin: GPIO26
    name: "大门开关"
    device_class: door

# 开关
switch:
  # 继电器
  - platform: gpio
    pin: GPIO25
    name: "客厅灯光"
    id: living_room_light

# LED 状态指示
light:
  - platform: status_led
    name: "状态 LED"
    pin: GPIO2
```

### 5.2 Home Assistant 仪表盘

配置完成后，可以在 HA 中创建自定义仪表盘：

```yaml
# Home Assistant 仪表盘配置
views:
  - title: 家庭概览
    cards:
      - type: entities
        title: 传感器数据
        entities:
          - sensor.living_room_temperature
          - sensor.living_room_humidity
          - sensor.pressure
          - sensor.light_intensity

      - type: entities
        title: 设备控制
        entities:
          - switch.living_room_light
          - binary_sensor.living_room_motion
          - binary_sensor.front_door
```

---

## 关键资源

- [Home Assistant 官网](https://www.home-assistant.io/) — 智能家居平台
- [ESPHome 官网](https://esphome.io/) — ESP32 声明式固件
- [HA MQTT 集成](https://www.home-assistant.io/integrations/mqtt/) — MQTT 文档
- [HA ESPHome 集成](https://www.home-assistant.io/integrations/esphome/) — ESPHome 文档
- [HA 自动化文档](https://www.home-assistant.io/docs/automation/) — 自动化规则

## 延伸阅读

- [04-ESP32 项目实战](./04-ESP32项目实战.md) — ESP32 综合项目
- [../06-通信协议与物联网/02-MQTT 协议与云平台](../06-通信协议与物联网/02-MQTT协议与云平台.md) — MQTT 协议详解
- [01-ESP32 平台概述](./01-ESP32平台概述.md) — ESP32 芯片选型

## 思考题

1. ESPHome 的 YAML 配置方式相比直接用 ESP-IDF 写 C 代码有什么优势和劣势？

2. 在 MQTT 自动发现机制中，retained 消息的作用是什么？如果不用 retained 会怎样？

3. 设计一个智能家居系统时，应该优先考虑哪些安全因素？

<details>
<summary>参考答案</summary>

1. ESPHome 优势：(1) 声明式配置，开发速度快；(2) 自动集成 Home Assistant，无需写协议代码；(3) OTA 更新方便；(4) 社区组件丰富。劣势：(1) 灵活性不如原生 ESP-IDF；(2) 无法精细控制底层；(3) 固件体积较大；(4) 对自定义协议支持有限。简单传感器节点推荐 ESPHome，复杂项目推荐 ESP-IDF。

2. retained 消息会被 MQTT Broker 保存，新订阅者连接后立即收到最后一条消息。对于设备发现至关重要：如果不用 retained，HA 重启后需要等待 ESP32 重新发布发现消息才能识别设备。使用 retained 后，HA 重启即可立即加载所有设备配置。

3. 安全因素：(1) WiFi 使用 WPA2/WPA3 加密；(2) MQTT 使用认证和 TLS 加密；(3) OTA 更新需要密码保护；(4) API 使用加密密钥；(5) 避免将控制端口暴露到公网；(6) 使用 VLAN 隔离 IoT 设备；(7) 定期更新固件修复漏洞。

</details>
