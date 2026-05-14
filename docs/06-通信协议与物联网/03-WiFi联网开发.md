# WiFi 联网开发

> 预计阅读：20 分钟 | 前置知识：UART 通信、AT 指令基础

---

## 1 ESP8266/ESP32 概述

### 1.1 ESP 模块对比

| 特性 | ESP8266 | ESP32 |
|------|---------|-------|
| CPU | Xtensa LX106 @ 80MHz | Xtensa LX6 @ 240MHz (双核) |
| RAM | 160KB | 520KB |
| Flash | 最大 16MB | 最大 16MB |
| WiFi | 802.11 b/g/n | 802.11 b/g/n/ac |
| 蓝牙 | 无 | BT 4.2 + BLE |
| GPIO | 17 个 | 34 个 |
| ADC | 1 路 10-bit | 18 路 12-bit |
| 价格 | ~5 元 | ~12 元 |

### 1.2 ESP 作为 WiFi 模块

```
使用模式:
  1. AT 指令模式: STM32 通过 UART 发送 AT 指令控制 ESP
  2. 透传模式:    STM32 UART 数据直接转发到 WiFi
  3. 独立运行:    ESP 自身运行程序 (Arduino/ESP-IDF)

本章重点: AT 指令模式 (STM32 为主控)
```

### 1.3 硬件连接

```
  STM32F103              ESP8266 (ESP-01S)
  ┌─────────┐            ┌─────────┐
  │  PA9 TX ├────────────┤ RX      │
  │ PA10 RX ├────────────┤ TX      │
  │  PA8    ├────────────┤ CH_PD   │ (使能, 上拉)
  │  GND    ├────────────┤ GND     │
  │  3.3V   ├────────────┤ VCC     │ (3.3V, 需独立供电)
  └─────────┘            └─────────┘

  注意: ESP8266 峰值电流 ~300mA, 3.3V 稳压器需单独提供
```

## 2 ESP8266 AT 指令集

### 2.1 常用 AT 指令

| 指令 | 功能 | 响应 |
|------|------|------|
| `AT` | 测试 AT | OK |
| `AT+RST` | 重启模块 | ready |
| `AT+CWMODE=1` | 设置 STA 模式 | OK |
| `AT+CWJAP="SSID","PASS"` | 连接 WiFi | OK |
| `AT+CIFSR` | 查询本机 IP | +CIFSR:STAIP,"x.x.x.x" |
| `AT+CIPMUX=0` | 单连接模式 | OK |
| `AT+CIPSTART="TCP","IP",PORT` | 建立 TCP 连接 | CONNECT |
| `AT+CIPSEND=LEN` | 发送数据 | > (提示输入) |
| `AT+CIPCLOSE` | 关闭连接 | OK |

### 2.2 AT 指令通信流程

```mermaid
sequenceDiagram
    participant MCU as STM32
    participant ESP as ESP8266
    participant AP as WiFi 路由器
    participant SRV as TCP 服务器

    MCU->>ESP: AT\r\n
    ESP->>MCU: OK

    MCU->>ESP: AT+CWMODE=1\r\n
    ESP->>MCU: OK

    MCU->>ESP: AT+CWJAP="MyWiFi","password"\r\n
    ESP->>AP: WiFi 关联
    AP->>ESP: 关联成功
    ESP->>MCU: OK

    MCU->>ESP: AT+CIPSTART="TCP","192.168.1.100",8080\r\n
    ESP->>SRV: TCP 连接
    SRV->>ESP: 连接确认
    ESP->>MCU: CONNECT OK

    MCU->>ESP: AT+CIPSEND=5\r\n
    ESP->>MCU: >
    MCU->>ESP: Hello
    ESP->>SRV: Hello
```

## 3 ESP8266 驱动实现

### 3.1 AT 指令收发

```c
/**
 * @brief 发送 AT 指令并等待响应
 * @param cmd:      AT 指令字符串
 * @param expected: 期望的响应关键字
 * @param timeout:  超时时间 (ms)
 * @return 0=成功, 1=超时
 */
uint8_t ESP8266_SendCmd(const char *cmd, const char *expected, uint32_t timeout)
{
    /* 清空接收缓冲区 */
    ESP8266_ClearRxBuf();

    /* 发送指令 */
    HAL_UART_Transmit(&huart2, (uint8_t *)cmd, strlen(cmd), 1000);

    /* 等待期望响应 */
    uint32_t start = HAL_GetTick();
    while (HAL_GetTick() - start < timeout)
    {
        if (ESP8266_FindStr(expected))
            return 0;
        HAL_Delay(10);
    }

    printf("ESP8266 timeout: %s\r\n", cmd);
    return 1;
}

/**
 * @brief ESP8266 接收缓冲区
 */
#define ESP_RX_BUF_SIZE 512
uint8_t  esp_rx_buf[ESP_RX_BUF_SIZE];
volatile uint16_t esp_rx_len = 0;

/**
 * @brief 在接收缓冲区中查找字符串
 */
uint8_t ESP8266_FindStr(const char *str)
{
    if (esp_rx_len == 0) return 0;
    esp_rx_buf[esp_rx_len] = '\0';
    return (strstr((char *)esp_rx_buf, str) != NULL);
}

/**
 * @brief 清空接收缓冲区
 */
void ESP8266_ClearRxBuf(void)
{
    esp_rx_len = 0;
    memset(esp_rx_buf, 0, ESP_RX_BUF_SIZE);
}
```

### 3.2 WiFi 连接

```c
/**
 * @brief ESP8266 初始化并连接 WiFi
 */
uint8_t ESP8266_ConnectWiFi(const char *ssid, const char *password)
{
    /* 重启模块 */
    ESP8266_SendCmd("AT+RST\r\n", "ready", 5000);
    HAL_Delay(1000);

    /* 测试通信 */
    if (ESP8266_SendCmd("AT\r\n", "OK", 1000) != 0) return 1;

    /* 关闭回显 */
    ESP8266_SendCmd("ATE0\r\n", "OK", 1000);

    /* 设置 STA 模式 */
    if (ESP8266_SendCmd("AT+CWMODE=1\r\n", "OK", 1000) != 0) return 2;

    /* 连接 WiFi */
    char cmd[128];
    sprintf(cmd, "AT+CWJAP=\"%s\",\"%s\"\r\n", ssid, password);
    if (ESP8266_SendCmd(cmd, "OK", 15000) != 0) return 3;

    /* 查询 IP */
    ESP8266_SendCmd("AT+CIFSR\r\n", "OK", 1000);

    printf("WiFi connected!\r\n");
    return 0;
}
```

### 3.3 TCP 连接

```c
/**
 * @brief 建立 TCP 连接
 */
uint8_t ESP8266_TCPConnect(const char *ip, uint16_t port)
{
    char cmd[128];
    sprintf(cmd, "AT+CIPSTART=\"TCP\",\"%s\",%d\r\n", ip, port);
    return ESP8266_SendCmd(cmd, "CONNECT", 10000);
}

/**
 * @brief 通过 TCP 发送数据
 */
uint8_t ESP8266_TCPSend(const uint8_t *data, uint16_t len)
{
    char cmd[32];
    sprintf(cmd, "AT+CIPSEND=%d\r\n", len);

    if (ESP8266_SendCmd(cmd, ">", 1000) != 0) return 1;

    /* 发送实际数据 */
    HAL_UART_Transmit(&huart2, (uint8_t *)data, len, 1000);
    return ESP8266_WaitStr("SEND OK", 3000);
}

/**
 * @brief 关闭 TCP 连接
 */
uint8_t ESP8266_TCPClose(void)
{
    return ESP8266_SendCmd("AT+CIPCLOSE\r\n", "OK", 1000);
}
```

## 4 HTTP 服务器

### 4.1 简单 HTTP 响应

```c
/**
 * @brief 在 STM32 + ESP8266 上实现简单 HTTP 服务器
 */

/* HTML 页面 */
const char html_page[] =
    "HTTP/1.1 200 OK\r\n"
    "Content-Type: text/html\r\n"
    "\r\n"
    "<!DOCTYPE html><html><head>"
    "<title>STM32 IoT</title>"
    "<meta charset='UTF-8'>"
    "</head><body>"
    "<h1>STM32 传感器监控</h1>"
    "<p>温度: %.1f &deg;C</p>"
    "<p>湿度: %.1f %%</p>"
    "<p>光照: %d</p>"
    "<p><a href='/led/on'>开灯</a> | "
    "<a href='/led/off'>关灯</a></p>"
    "</body></html>";

/**
 * @brief HTTP 服务器主循环
 */
void HTTP_Server_Task(void)
{
    ESP8266_ConnectWiFi("MyWiFi", "password");
    ESP8266_SendCmd("AT+CIPMUX=1\r\n", "OK", 1000);  // 多连接
    ESP8266_SendCmd("AT+CIPSERVER=1,80\r\n", "OK", 1000);

    printf("HTTP Server started on port 80\r\n");

    while (1)
    {
        /* 检查是否有新的 HTTP 请求 */
        if (ESP8266_FindStr("+IPD,"))
        {
            /* 解析连接 ID 和数据 */
            int conn_id = esp_rx_buf[5] - '0';

            /* 检查请求路径 */
            if (ESP8266_FindStr("GET /led/on"))
            {
                HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
            }
            else if (ESP8266_FindStr("GET /led/off"))
            {
                HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
            }

            /* 构造响应 */
            char response[512];
            int len = sprintf(response, html_page,
                              ReadTemperature(), ReadHumidity(), ReadLight());

            /* 发送响应 */
            char cmd[32];
            sprintf(cmd, "AT+CIPSEND=%d,%d\r\n", conn_id, len);
            ESP8266_SendCmd(cmd, ">", 1000);
            HAL_UART_Transmit(&huart2, (uint8_t *)response, len, 1000);

            /* 关闭连接 */
            sprintf(cmd, "AT+CIPCLOSE=%d\r\n", conn_id);
            ESP8266_SendCmd(cmd, "OK", 1000);
        }

        HAL_Delay(100);
    }
}
```

## 5 WiFi 模式

### 5.1 STA 模式 (Station)

```c
/* STA 模式: 连接到现有 WiFi 网络 */
ESP8266_SendCmd("AT+CWMODE=1\r\n", "OK", 1000);
ESP8266_SendCmd("AT+CWJAP=\"RouterSSID\",\"password\"\r\n", "OK", 15000);
```

### 5.2 AP 模式 (Access Point)

```c
/* AP 模式: 自身作为热点 */
ESP8266_SendCmd("AT+CWMODE=2\r\n", "OK", 1000);
ESP8266_SendCmd("AT+CWSAP=\"STM32_AP\",\"12345678\",5,3\r\n", "OK", 1000);
// 通道5, WPA2-PSK 加密
```

### 5.3 STA+AP 混合模式

```c
/* 混合模式: 同时连接路由器和提供热点 */
ESP8266_SendCmd("AT+CWMODE=3\r\n", "OK", 1000);
ESP8266_SendCmd("AT+CWJAP=\"RouterSSID\",\"password\"\r\n", "OK", 15000);
ESP8266_SendCmd("AT+CWSAP=\"STM32_AP\",\"12345678\",5,3\r\n", "OK", 1000);
```

## 6 WiFi 透传模式

```c
/**
 * @brief 设置透传模式
 * 此后 UART 数据直接转发到 TCP 连接
 */
void ESP8266_EnterTransparentMode(void)
{
    ESP8266_SendCmd("AT+CIPMODE=1\r\n", "OK", 1000);
    ESP8266_SendCmd("AT+CIPSEND\r\n", ">", 1000);

    /* 现在 UART 数据直接发送到 TCP 服务器 */
    /* 退出透传: 发送 +++ (不带回车) */
}

/**
 * @brief 退出透传模式
 */
void ESP8266_ExitTransparentMode(void)
{
    HAL_Delay(1000);  // 需要 1 秒间隔
    HAL_UART_Transmit(&huart2, (uint8_t *)"+++", 3, 100);
    HAL_Delay(1000);
    ESP8266_SendCmd("AT\r\n", "OK", 1000);
}
```

## 7 无人机 WiFi 应用

```mermaid
graph TD
    subgraph 无人机 WiFi 应用场景
        WIFI_AP["WiFi AP 模式\n地面调试\n手机直连配置"]
        WIFI_STA["WiFi STA 模式\n室内飞行\n实时遥测"]
        ESP_NOW["ESP-NOW 协议\n低延迟\n多机通信"]
    end

    PHONE["手机APP"] <-->|WiFi 直连| WIFI_AP
    ROUTER["路由器"] <-->|WiFi| WIFI_STA
    GCS["地面站"] <-->|MQTT/HTTP| WIFI_STA
    DRONE1["无人机1"] <-->|ESP-NOW| DRONE2["无人机2"]
```

---

## 关键资源

- [ESP8266 AT 指令集](https://www.espressif.com/sites/default/files/documentation/4a-esp8266_at_instruction_set_en.pdf)
- [ESP32 AT 指令集](https://www.espressif.com/sites/default/files/documentation/esp32_at_instruction_set_and_examples_en.pdf)
- [ESP8266 Arduino Core](https://github.com/esp8266/Arduino)

## 延伸阅读

- [04-03 UART 串口通信](../04-STM32外设驱动/03-UART串口通信.md) — UART 通信基础
- [06-02 MQTT 协议与云平台](02-MQTT协议与云平台.md) — MQTT over WiFi
- [06-04 蓝牙 BLE 开发](04-蓝牙BLE开发.md) — 近距离替代方案

## 思考题

1. ESP8266 的 STA 模式和 AP 模式有什么区别？在无人机地面调试中应该使用哪种模式？
2. 为什么 ESP8266 的 AT 指令需要设置超时？如果超时设置过短会有什么问题？
3. WiFi 透传模式和 AT 指令模式各有什么优缺点？在什么场景下应该使用透传模式？

<details>
<summary>参考答案</summary>

1. STA 模式连接现有 WiFi 网络，适合有路由器的环境；AP 模式自身作为热点，适合无路由器的野外环境。地面调试通常使用 AP 模式：手机直连无人机 WiFi，通过 Web 页面或 APP 配置参数，无需外部网络。室内飞行可使用 STA 模式连接路由器，实现持续遥测。

2. AT 指令超时是必要的，因为：（1）模块可能未响应（硬件故障、波特率不匹配）；（2）WiFi 连接可能失败（密码错误、信号弱）；（3）避免程序无限阻塞。超时过短会导致：正常响应被误判为超时、WiFi 连接失败（CWJAP 可能需要 10+ 秒）。建议根据指令类型设置不同超时。

3. AT 指令模式优点：灵活控制、可切换连接、支持多连接；缺点：每次发送需 AT+CIPSEND、有指令开销。透传模式优点：数据直接转发、无指令开销、延迟低；缺点：退出透传复杂、无法同时管理多连接。适合使用透传的场景：点对点持续数据流（如 TCP 串口桥接）。

</details>
