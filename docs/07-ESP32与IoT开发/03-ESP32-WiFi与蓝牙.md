# ESP32 WiFi 与蓝牙

> 预计阅读：30 分钟 | 前置知识：ESP-IDF 基础、网络协议基础

---

## 1. WiFi 协议栈

### 1.1 ESP32 WiFi 概述

ESP32 支持 IEEE 802.11 b/g/n 协议，工作在 2.4GHz 频段，支持 Station (STA) 和 Access Point (AP) 两种模式。

```mermaid
graph TD
    subgraph ESP32 WiFi 协议栈
        APP[应用程序]
        NETIF[网络接口层 netif]
        LWIP[LwIP 协议栈]
        WIFI_DRV[WiFi 驱动]
        WIFI_HW[WiFi 硬件 MAC/BB/RF]

        APP --> NETIF
        NETIF --> LWIP
        LWIP --> WIFI_DRV
        WIFI_DRV --> WIFI_HW
    end

    subgraph 支持的功能
        STA[Station 模式]
        AP[Access Point 模式]
        SNiffer[抓包模式]
        MESH[Mesh 组网]
    end

    WIFI_DRV --> STA
    WIFI_DRV --> AP
    WIFI_DRV --> SNiffer
    WIFI_DRV --> MESH
```

### 1.2 Station (STA) 模式

STA 模式让 ESP32 连接到已有的 WiFi 网络（如家庭路由器）：

```c
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/event_groups.h"
#include "esp_wifi.h"
#include "esp_log.h"
#include "nvs_flash.h"

static const char *TAG = "wifi_sta";
static EventGroupHandle_t s_wifi_event_group;
#define WIFI_CONNECTED_BIT BIT0

// WiFi 事件处理
static void wifi_event_handler(void *arg, esp_event_base_t event_base,
                               int32_t event_id, void *event_data) {
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (event_base == WIFI_EVENT &&
               event_id == WIFI_EVENT_STA_DISCONNECTED) {
        ESP_LOGW(TAG, "WiFi 断开，重连中...");
        esp_wifi_connect();
    } else if (event_base == IP_EVENT &&
               event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t *event = (ip_event_got_ip_t *)event_data;
        ESP_LOGI(TAG, "获取 IP: " IPSTR, IP2STR(&event->ip_info.ip));
        xEventGroupSetBits(s_wifi_event_group, WIFI_CONNECTED_BIT);
    }
}

void wifi_init_sta(const char *ssid, const char *password) {
    s_wifi_event_group = xEventGroupCreate();

    // 初始化网络接口
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    // 初始化 WiFi
    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    // 注册事件处理
    esp_event_handler_instance_t instance_any_id;
    esp_event_handler_instance_t instance_got_ip;
    ESP_ERROR_CHECK(esp_event_handler_instance_register(
        WIFI_EVENT, ESP_EVENT_ANY_ID, &wifi_event_handler,
        NULL, &instance_any_id));
    ESP_ERROR_CHECK(esp_event_handler_instance_register(
        IP_EVENT, IP_EVENT_STA_GOT_IP, &wifi_event_handler,
        NULL, &instance_got_ip));

    // 配置 WiFi 参数
    wifi_config_t wifi_config = {
        .sta = {
            .threshold.authmode = WIFI_AUTH_WPA2_PSK,
        },
    };
    strncpy((char *)wifi_config.sta.ssid, ssid,
            sizeof(wifi_config.sta.ssid));
    strncpy((char *)wifi_config.sta.password, password,
            sizeof(wifi_config.sta.password));

    // 启动 WiFi
    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_STA, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());

    ESP_LOGI(TAG, "WiFi STA 初始化完成，SSID: %s", ssid);
}
```

### 1.3 Access Point (AP) 模式

AP 模式让 ESP32 自身成为热点，其他设备可以连接它：

```c
void wifi_init_softap(const char *ssid, const char *password) {
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_ap();

    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    wifi_config_t wifi_config = {
        .ap = {
            .ssid_len = strlen(ssid),
            .channel = 1,
            .authmode = WIFI_AUTH_WPA2_PSK,
            .max_connection = 4,
        },
    };
    strncpy((char *)wifi_config.ap.ssid, ssid, sizeof(wifi_config.ap.ssid));
    strncpy((char *)wifi_config.ap.password, password,
            sizeof(wifi_config.ap.password));

    if (strlen(password) == 0) {
        wifi_config.ap.authmode = WIFI_AUTH_OPEN;
    }

    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_AP));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_AP, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());

    ESP_LOGI(TAG, "WiFi AP 已启动，SSID: %s", ssid);
}
```

### 1.4 HTTP 服务器示例

```c
#include "esp_http_server.h"

// GET 请求处理
static esp_err_t root_get_handler(httpd_req_t *req) {
    const char *html = "<html><body>"
                       "<h1>ESP32 Web Server</h1>"
                       "<p>LED: <a href=\"/led/on\">ON</a> | "
                       "<a href=\"/led/off\">OFF</a></p>"
                       "</body></html>";
    httpd_resp_send(req, html, HTTPD_RESP_USE_STRLEN);
    return ESP_OK;
}

// LED 控制处理
static esp_err_t led_handler(httpd_req_t *req) {
    bool on = strstr(req->uri, "/on") != NULL;
    gpio_set_level(GPIO_NUM_2, on ? 1 : 0);
    httpd_resp_send(req, on ? "LED ON" : "LED OFF", HTTPD_RESP_USE_STRLEN);
    return ESP_OK;
}

void start_webserver(void) {
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    httpd_handle_t server = NULL;

    if (httpd_start(&server, &config) == ESP_OK) {
        httpd_uri_t root = {
            .uri = "/", .method = HTTP_GET,
            .handler = root_get_handler
        };
        httpd_uri_t led_on = {
            .uri = "/led/on", .method = HTTP_GET,
            .handler = led_handler
        };
        httpd_uri_t led_off = {
            .uri = "/led/off", .method = HTTP_GET,
            .handler = led_handler
        };
        httpd_register_uri_handler(server, &root);
        httpd_register_uri_handler(server, &led_on);
        httpd_register_uri_handler(server, &led_off);
    }
}
```

---

## 2. WiFi Provisioning (配网)

### 2.1 配网方式对比

| 方式 | 原理 | 用户体验 | 安全性 |
|------|------|----------|--------|
| SmartConfig | 手机 App 发广播包 | 一般 | 中 |
| SoftAP | ESP32 开热点，手机连接配置 | 好 | 高 |
| BLE Provisioning | BLE 传输 WiFi 凭据 | 好 | 高 |
| Web 页面 | AP 模式下打开网页配置 | 最好 | 高 |

### 2.2 SoftAP 配网流程

```mermaid
graph TD
    A[ESP32 启动 AP 模式] --> B[开启 Web 服务器]
    B --> C[用户连接 ESP32 热点]
    C --> D[浏览器打开 192.168.4.1]
    D --> E[输入 WiFi SSID/密码]
    E --> F[ESP32 保存凭据到 NVS]
    F --> G[切换到 STA 模式连接路由器]
    G --> H[连接成功]
```

---

## 3. 蓝牙 BLE

### 3.1 BLE 协议栈

```mermaid
graph TD
    subgraph BLE 协议栈
        APP[应用层 Application]
        GATT[GATT 层<br>属性协议]
        GAP[GAP 层<br>通用访问]
        L2CAP[L2CAP 层<br>逻辑链路]
        HCI[HCI 接口]
        BLE_HW[BLE 硬件]

        APP --> GATT
        GATT --> GAP
        GAP --> L2CAP
        L2CAP --> HCI
        HCI --> BLE_HW
    end

    subgraph 核心概念
        ADV[广播 Advertising]
        CONN[连接 Connection]
        SVC[服务 Service]
        CHAR[特征 Characteristic]
    end
```

### 3.2 GAP 与 GATT

| 概念 | 全称 | 作用 |
|------|------|------|
| GAP | Generic Access Profile | 定义设备如何被发现和连接 |
| GATT | Generic Attribute Profile | 定义数据如何在设备间交换 |
| Service | 服务 | 功能的逻辑分组 (如电池服务) |
| Characteristic | 特征 | 具体的数据点 (如电池电量) |
| UUID | 通用唯一标识符 | 标识服务和特征 |

### 3.3 BLE Beacon 广播

Beacon 是 BLE 最简单的应用——只广播不连接：

```c
#include "esp_bt.h"
#include "esp_gap_ble_api.h"

static const char *TAG = "beacon";

// iBeacon 数据格式
static uint8_t beacon_data[] = {
    0x02, 0x15,  // iBeacon 标识
    // UUID: FDA50693-A4E2-4FB1-AFCF-C6EB07647825
    0xFD, 0xA5, 0x06, 0x93, 0xA4, 0xE2, 0x4F, 0xB1,
    0xAF, 0xCF, 0xC6, 0xEB, 0x07, 0x64, 0x78, 0x25,
    0x00, 0x01,  // Major
    0x00, 0x02,  // Minor
    0xC5         // TX Power
};

static esp_ble_adv_params_t adv_params = {
    .adv_int_min = 0x20,    // 20ms
    .adv_int_max = 0x40,    // 40ms
    .adv_type = ADV_TYPE_NONCONN_IND,
    .own_addr_type = BLE_ADDR_TYPE_PUBLIC,
    .channel_map = ADV_CHNL_ALL,
};

void beacon_init(void) {
    // 初始化 BLE 控制器
    esp_bt_controller_config_t bt_cfg = BT_CONTROLLER_INIT_CONFIG_DEFAULT();
    esp_bt_controller_init(&bt_cfg);
    esp_bt_controller_enable(ESP_BT_MODE_BLE);

    // 初始化 Bluedroid 协议栈
    esp_bluedroid_init();
    esp_bluedroid_enable();

    // 配置广播数据
    esp_ble_adv_data_t adv_data = {
        .set_scan_rsp = false,
        .include_name = false,
        .manufacturer_len = sizeof(beacon_data),
        .p_manufacturer_data = beacon_data,
    };
    esp_ble_gap_config_adv_data(&adv_data);

    // 开始广播
    esp_ble_gap_start_advertising(&adv_params);
    ESP_LOGI(TAG, "BLE Beacon 已启动");
}
```

### 3.4 BLE GATT 服务器

创建一个 BLE GATT 服务器，允许手机连接并读写数据：

```c
#include "esp_gatts_api.h"

// 服务 UUID
#define SERVICE_UUID        0x180A  // Device Information
#define CHAR_UUID           0x2A29  // Manufacturer Name

// GATT 事件处理
static void gatts_event_handler(esp_gatts_cb_event_t event,
                                esp_gatt_if_t gatts_if,
                                esp_ble_gatts_cb_param_t *param) {
    switch (event) {
        case ESP_GATTS_REG_EVT:
            // 创建服务
            esp_ble_gatts_create_service(gatts_if, &service_id, 4);
            break;
        case ESP_GATTS_CREATE_EVT:
            // 添加特征
            esp_ble_gatts_add_char(param->create.service_handle,
                                   &char_uuid,
                                   ESP_GATT_PERM_READ | ESP_GATT_PERM_WRITE,
                                   ESP_GATT_CHAR_PROP_BIT_READ |
                                   ESP_GATT_CHAR_PROP_BIT_WRITE,
                                   &char_value, NULL);
            break;
        case ESP_GATTS_READ_EVT:
            // 处理读请求
            esp_gatt_rsp_t rsp = {0};
            rsp.attr_value.len = strlen("ESP32-UAV");
            memcpy(rsp.attr_value.value, "ESP32-UAV", rsp.attr_value.len);
            esp_ble_gatts_send_response(gatts_if, param->read.trans_id,
                                        param->read.handle,
                                        ESP_GATT_OK, &rsp);
            break;
        default:
            break;
    }
}

void ble_gatts_init(void) {
    // 初始化 BLE (同 beacon 初始化)
    // 注册 GATT 回调
    esp_ble_gatts_register_callback(gatts_event_handler);
    esp_ble_gatts_app_register(0x55);  // 应用 ID
}
```

---

## 4. 蓝牙经典 (Bluetooth Classic)

### 4.1 SPP (Serial Port Profile)

蓝牙经典 SPP 模式模拟串口通信，适合大数据量传输：

```c
#include "esp_spp_api.h"

// SPP 事件处理
static void spp_event_handler(esp_spp_cb_event_t event,
                              esp_spp_cb_param_t *param) {
    switch (event) {
        case ESP_SPP_INIT_EVT:
            ESP_LOGI(TAG, "SPP 初始化完成");
            esp_spp_start_srv(ESP_SPP_SEC_NONE, ESP_SPP_ROLE_SLAVE,
                              0, "SPP_Server");
            break;
        case ESP_SPP_DATA_IND_EVT:
            // 收到数据
            ESP_LOGI(TAG, "收到 %d 字节: %.*s",
                     param->data_ind.len,
                     param->data_ind.len,
                     param->data_ind.data);
            break;
        case ESP_SPP_SRV_OPEN_EVT:
            ESP_LOGI(TAG, "客户端已连接");
            break;
    }
}
```

### 4.2 WiFi vs BLE vs BT Classic

| 特性 | WiFi | BLE | BT Classic |
|------|------|-----|------------|
| 功耗 | 高 (~150mA) | 极低 (~10mA) | 中 (~30mA) |
| 传输距离 | 50-100m | 30-50m | 10-30m |
| 数据速率 | 高 (Mbps) | 低 (Kbps) | 中 (Mbps) |
| 连接方式 | 路由器/热点 | 广播/连接 | 配对连接 |
| 典型应用 | 数据上传 | 传感器信标 | 音频/串口 |

---

## 5. 无人机应用：BLE 遥控器

使用手机 BLE 连接 ESP32，实现简易无人机遥控：

```mermaid
graph LR
    PHONE[手机 BLE App] -->|BLE GATT| ESP[ESP32]
    ESP -->|UART| FC[飞控 STM32]
    FC -->|PWM| ESC[电调/电机]
```

**BLE 控制数据格式**：

| 字节 | 含义 | 范围 |
|------|------|------|
| 0 | 油门 (Throttle) | 0-255 |
| 1 | 偏航 (Yaw) | 0-255 |
| 2 | 俯仰 (Pitch) | 0-255 |
| 3 | 横滚 (Roll) | 0-255 |
| 4 | 模式 (Mode) | 0=停机, 1=手动, 2=自稳 |

---

## 关键资源

- [ESP32 WiFi 编程指南](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-guides/wifi.html) — WiFi 开发文档
- [ESP32 BLE 编程指南](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-guides/bluetooth.html) — BLE 开发文档
- [NimBLE vs Bluedroid](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-guides/bluetooth/nimble/index.html) — BLE 协议栈选择
- [MQTT over WiFi](https://github.com/espressif/esp-mqtt) — ESP32 MQTT 组件

## 延伸阅读

- [04-ESP32 项目实战](./04-ESP32项目实战.md) — 综合项目案例
- [../06-通信协议与物联网/02-MQTT 协议与云平台](../06-通信协议与物联网/02-MQTT协议与云平台.md) — MQTT 协议详解
- [../06-通信协议与物联网/04-蓝牙 BLE 开发](../06-通信协议与物联网/04-蓝牙BLE开发.md) — BLE 协议基础

## 思考题

1. WiFi STA 模式和 AP 模式有什么区别？在什么场景下应该使用 AP 模式？

2. BLE 的 GATT 协议中，Service 和 Characteristic 的关系是什么？一个 Service 可以包含多个 Characteristic 吗？

3. 为什么 BLE 适合传输传感器数据（如温度），而不适合传输大文件？蓝牙经典 SPP 呢？

<details>
<summary>参考答案</summary>

1. STA 模式让 ESP32 作为客户端连接到路由器，适合需要联网的场景。AP 模式让 ESP32 自身成为热点，适合无路由器环境下的设备间通信，如配网、点对点控制。典型场景：配网时先开 AP 让用户输入 WiFi 凭据，然后切换到 STA 模式连接路由器。

2. GATT 中，Service 是功能的逻辑容器，Characteristics 是 Service 下的具体数据点。一个 Service 可以包含多个 Characteristics。例如"电池服务"包含"电池电量"、"电池电压"、"充电状态"等多个特征。每个 Characteristic 有属性（读/写/通知）和值。

3. BLE 设计目标是低功耗，单次连接事件传输数据量有限（通常 20-244 字节），且连接间隔较长（7.5ms-4s），因此带宽很低（几十 Kbps）。适合小数据量、低频传输的场景。蓝牙经典 SPP 基于 RFCOMM，支持持续流式传输，带宽可达 2-3Mbps，适合大文件和音频传输。

</details>
