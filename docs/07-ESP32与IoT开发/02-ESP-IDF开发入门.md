# ESP-IDF 开发入门

> 预计阅读：25 分钟 | 前置知识：C 语言基础、CMake 基本概念

---

## 1. ESP-IDF 简介

### 1.1 什么是 ESP-IDF

ESP-IDF (Espressif IoT Development Framework) 是乐鑫官方推出的 ESP32 芯片开发框架，基于 FreeRTOS 实现，提供完整的 WiFi/BLE 协议栈、外设驱动和丰富的组件库。

```mermaid
graph TD
    subgraph ESP-IDF 架构层次
        APP[应用层 Application]
        COMP[组件层 Components]
        MW[中间件 Middleware]
        DRV[驱动层 Drivers]
        HAL[硬件抽象层 HAL]
        IDF_RTOS[FreeRTOS]
        IDF_HW[ESP32 硬件]

        APP --> COMP
        COMP --> MW
        MW --> DRV
        DRV --> HAL
        HAL --> IDF_RTOS
        IDF_RTOS --> IDF_HW
    end
```

### 1.2 ESP-IDF 版本选择

| 版本 | 状态 | 特点 | 推荐 |
|------|------|------|------|
| v5.x | 最新稳定 | 新 API，CMake 原生 | 新项目推荐 |
| v4.4 | LTS 长期支持 | 稳定，文档丰富 | 生产环境 |
| v4.2 | 维护模式 | 兼容性好 | 老项目维护 |

---

## 2. 环境安装

### 2.1 Windows 安装步骤

```mermaid
graph LR
    A[安装 Python 3.8+] --> B[安装 Git]
    B --> C[下载 ESP-IDF 安装器]
    C --> D[运行 install.bat]
    D --> E[配置环境变量]
    E --> F[验证 idf.py version]
```

**详细步骤**：

```bash
# 1. 克隆 ESP-IDF (以 v5.2 为例)
git clone -b v5.2 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf

# 2. 安装工具链 (Windows)
install.bat esp32

# 3. 设置环境变量 (每次打开新终端需执行)
export.bat

# 4. 验证安装
idf.py --version
# 输出: ESP-IDF v5.2.x
```

### 2.2 Linux/macOS 安装

```bash
# 安装依赖
sudo apt-get install git wget flex bison gperf python3 python3-pip \
    python3-venv cmake ninja-build ccache libffi-dev libssl-dev \
    dfu-util libusb-1.0-0

# 克隆并安装
git clone -b v5.2 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh esp32

# 设置环境
. ./export.sh
```

### 2.3 VSCode 扩展安装

推荐使用 VSCode + ESP-IDF 扩展进行开发：

1. 安装 VSCode
2. 扩展商店搜索 "Espressif IDF"
3. 配置 ESP-IDF 路径
4. 使用图形化界面构建、烧录、监控

---

## 3. 项目结构

### 3.1 标准项目目录

```
my_project/
├── CMakeLists.txt          # 项目顶层 CMake 文件
├── main/                   # 主组件目录
│   ├── CMakeLists.txt      # 主组件 CMake 文件
│   ├── main.c              # 应用入口
│   └── Kconfig.projbuild   # 项目配置菜单
├── components/             # 自定义组件目录
│   └── my_component/
│       ├── CMakeLists.txt
│       ├── my_component.c
│       └── include/
│           └── my_component.h
├── sdkconfig               # SDK 配置文件 (自动生成)
├── sdkconfig.defaults      # 默认配置
└── build/                  # 编译输出目录
```

### 3.2 CMakeLists.txt 解析

**项目顶层 CMakeLists.txt**：
```cmake
cmake_minimum_required(VERSION 3.16)

# 包含 ESP-IDF 构建系统
include($ENV{IDF_PATH}/tools/cmake/project.cmake)

# 定义项目名称
project(my_project)
```

**main/CMakeLists.txt**：
```cmake
# 注册主组件的源文件
idf_component_register(SRCS "main.c"
                       INCLUDE_DIRS ".")
```

### 3.3 组件 (Component) 机制

ESP-IDF 采用组件化架构，每个组件是独立的功能模块：

```mermaid
graph TD
    subgraph ESP-IDF 组件系统
        PROJ[项目 Project]
        MAIN[main 组件]
        DRV[driver 组件]
        ESPWIFI[esp_wifi 组件]
        FREERTOS[freertos 组件]
        CUSTOM[自定义组件]

        PROJ --> MAIN
        PROJ --> DRV
        PROJ --> ESPWIFI
        PROJ --> FREERTOS
        PROJ --> CUSTOM
    end
```

**创建自定义组件**：
```c
// components/my_sensor/CMakeLists.txt
idf_component_register(SRCS "my_sensor.c"
                       INCLUDE_DIRS "include"
                       REQUIRES driver)  # 依赖 driver 组件
```

---

## 4. 构建、烧录、监控

### 4.1 核心命令

```bash
# 设置目标芯片
idf.py set-target esp32

# 配置 SDK (图形化菜单)
idf.py menuconfig

# 编译项目
idf.py build

# 烧录到开发板
idf.py -p COM3 flash

# 查看串口输出
idf.py -p COM3 monitor

# 一条命令：编译 + 烧录 + 监控
idf.py -p COM3 flash monitor
```

### 4.2 构建流程

```mermaid
graph TD
    A[CMakeLists.txt] --> B[cmake 配置]
    B --> C[组件依赖分析]
    C --> D[编译源文件]
    D --> E[链接 ELF 文件]
    E --> F[生成 bin 文件]
    F --> G[合并固件]

    subgraph 输出文件
        H[project.elf]
        I[project.bin]
        J[bootloader.bin]
        K[partition-table.bin]
    end

    G --> H
    G --> I
    G --> J
    G --> K
```

### 4.3 menuconfig 配置

`idf.py menuconfig` 打开基于 ncurses 的配置菜单：

```
┌─ ESP-IDF SDK Configuration ─────────────────────────┐
│                                                      │
│  (Top) → Component config →                          │
│                                                      │
│  ┌── ESP32 Specific ──────────────────────────────┐  │
│  │  CPU Frequency (240 MHz)                       │  │
│  │  [*] WiFi                                      │  │
│  │  [*] Bluetooth                                 │  │
│  │  [ ] Ethernet                                  │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌── FreeRTOS ────────────────────────────────────┐  │
│  │  Tick rate (1000 Hz)                           │  │
│  │  [*] Enable FreeRTOS trace facility            │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 5. FreeRTOS 集成

### 5.1 ESP-IDF 中的 FreeRTOS

ESP-IDF 深度集成了 FreeRTOS，应用入口 `app_main()` 运行在 FreeRTOS 调度器启动之后：

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"

static const char *TAG = "main";

// 任务函数
void task_hello(void *pvParameters) {
    while (1) {
        ESP_LOGI(TAG, "Hello from FreeRTOS task!");
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

// 应用入口 (相当于 main，但运行在 FreeRTOS 环境)
void app_main(void) {
    ESP_LOGI(TAG, "ESP-IDF FreeRTOS Demo");

    // 创建任务
    xTaskCreate(
        task_hello,       // 任务函数
        "hello_task",     // 任务名称
        2048,             // 栈大小 (字节)
        NULL,             // 参数
        5,                // 优先级
        NULL              // 任务句柄
    );
}
```

### 5.2 双核任务分配

ESP32 有两个核心，可以将任务绑定到指定核心：

```c
// 创建任务并绑定到核心 0
xTaskCreatePinnedToCore(
    task_wifi,          // 任务函数
    "wifi_task",        // 任务名称
    4096,               // 栈大小
    NULL,               // 参数
    5,                  // 优先级
    NULL,               // 任务句柄
    0                   // 核心编号 (0 或 1)
);

// 创建任务并绑定到核心 1
xTaskCreatePinnedToCore(
    task_sensor,
    "sensor_task",
    2048,
    NULL,
    3,
    NULL,
    1                   // 核心 1
);
```

### 5.3 常用 API 速查

| API | 功能 | 示例 |
|-----|------|------|
| `xTaskCreate()` | 创建任务 | `xTaskCreate(fn, "name", 2048, NULL, 5, NULL)` |
| `vTaskDelay()` | 延时 | `vTaskDelay(pdMS_TO_TICKS(100))` |
| `xQueueCreate()` | 创建队列 | `xQueueCreate(10, sizeof(int))` |
| `xSemaphoreCreateMutex()` | 创建互斥锁 | 保护共享资源 |
| `xSemaphoreCreateBinary()` | 创建二值信号量 | 任务同步 |
| `xEventGroupCreate()` | 创建事件组 | 多事件同步 |
| `esp_timer_create()` | 创建高精度定时器 | 微秒级定时 |

---

## 6. 第一个程序：Hello World

### 6.1 代码示例

```c
// main/main.c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_log.h"
#include "esp_system.h"

static const char *TAG = "hello";

void app_main(void) {
    // 打印系统信息
    ESP_LOGI(TAG, "=== ESP32 Hello World ===");
    ESP_LOGI(TAG, "芯片: %s", CONFIG_IDF_TARGET);
    ESP_LOGI(TAG, "FreeRTOS tick rate: %d Hz", configTICK_RATE_HZ);

    // 获取芯片信息
    esp_chip_info_t chip_info;
    esp_chip_info(&chip_info);
    ESP_LOGI(TAG, "CPU 核心数: %d", chip_info.cores);
    ESP_LOGI(TAG, "Flash: %dMB %s",
             spi_flash_get_chip_size() / (1024 * 1024),
             (chip_info.features & CHIP_FEATURE_EMB_FLASH) ? "内置" : "外置");

    // 主循环
    int count = 0;
    while (1) {
        ESP_LOGI(TAG, "计数: %d, 空闲堆内存: %lu bytes",
                 count++, esp_get_free_heap_size());
        vTaskDelay(pdMS_TO_TICKS(2000));
    }
}
```

### 6.2 GPIO LED 闪烁

```c
// main/main.c - LED 闪烁
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO    GPIO_NUM_2   // 板载 LED
#define BLINK_MS    500          // 闪烁间隔

static const char *TAG = "blink";

void app_main(void) {
    ESP_LOGI(TAG, "GPIO LED Blink Demo");

    // 配置 GPIO
    gpio_config_t io_conf = {
        .pin_bit_mask = (1ULL << LED_GPIO),  // 选择引脚
        .mode = GPIO_MODE_OUTPUT,              // 输出模式
        .pull_up_en = GPIO_PULLUP_DISABLE,     // 不使能上拉
        .pull_down_en = GPIO_PULLDOWN_DISABLE, // 不使能下拉
        .intr_type = GPIO_INTR_DISABLE         // 不使能中断
    };
    gpio_config(&io_conf);

    // 闪烁循环
    int state = 0;
    while (1) {
        gpio_set_level(LED_GPIO, state);
        ESP_LOGI(TAG, "LED: %s", state ? "ON" : "OFF");
        state = !state;
        vTaskDelay(pdMS_TO_TICKS(BLINK_MS));
    }
}
```

---

## 7. 日志系统

ESP-IDF 提供分级日志系统：

```c
#include "esp_log.h"

// 设置当前模块日志级别
static const char *TAG = "my_module";

ESP_LOGE(TAG, "错误信息");     // Error - 红色
ESP_LOGW(TAG, "警告信息");     // Warning - 黄色
ESP_LOGI(TAG, "信息");         // Info - 绿色
ESP_LOGD(TAG, "调试信息");     // Debug - 默认关闭
ESP_LOGV(TAG, "详细信息");     // Verbose - 默认关闭
```

**日志级别配置** (在 menuconfig 或 sdkconfig.defaults 中)：
```
CONFIG_LOG_DEFAULT_LEVEL_INFO=y
CONFIG_LOG_MAXIMUM_LEVEL_DEBUG=y
```

---

## 8. 无人机应用：ESP32 串口遥测桥

将 ESP32 作为 WiFi 遥测桥，将飞控的 UART 输出通过 WiFi 转发：

```mermaid
graph LR
    FC[飞控 STM32] -->|UART TX/RX| ESP[ESP32]
    ESP -->|WiFi UDP| GCS[地面站]
```

```c
// main/telemetry_bridge.c
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/uart.h"
#include "esp_wifi.h"
#include "esp_log.h"

#define UART_NUM    UART_NUM_2
#define BUF_SIZE    1024
#define WIFI_SSID   "Drone_GCS"
#define WIFI_PASS   "12345678"

static const char *TAG = "telemetry";

// UART 接收任务
void uart_rx_task(void *pvParameters) {
    uint8_t *data = malloc(BUF_SIZE);
    while (1) {
        int len = uart_read_bytes(UART_NUM, data, BUF_SIZE,
                                  pdMS_TO_TICKS(100));
        if (len > 0) {
            // 通过 WiFi UDP 发送到地面站
            ESP_LOGD(TAG, "UART RX: %d bytes", len);
            // udp_send(data, len);  // UDP 发送函数
        }
    }
}

void app_main(void) {
    // 初始化 UART
    uart_config_t uart_config = {
        .baud_rate = 57600,
        .data_bits = UART_DATA_8_BITS,
        .parity = UART_PARITY_DISABLE,
        .stop_bits = UART_STOP_BITS_1,
        .flow_ctrl = UART_HW_FLOWCTRL_DISABLE,
    };
    uart_param_config(UART_NUM, &uart_config);
    uart_set_pin(UART_NUM, 17, 16, -1, -1);  // TX=17, RX=16
    uart_driver_install(UART_NUM, BUF_SIZE * 2, 0, 0, NULL, 0);

    // 初始化 WiFi (STA 模式)
    // wifi_init_sta(WIFI_SSID, WIFI_PASS);

    // 创建接收任务
    xTaskCreate(uart_rx_task, "uart_rx", 4096, NULL, 5, NULL);

    ESP_LOGI(TAG, "Telemetry bridge started");
}
```

---

## 关键资源

- [ESP-IDF 编程指南](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/api-reference/) — 官方 API 文档
- [ESP-IDF GitHub](https://github.com/espressif/esp-idf) — 源码仓库
- [ESP-IDF 示例代码](https://github.com/espressif/esp-idf/tree/master/examples) — 官方示例
- [乐鑫文档中心](https://docs.espressif.com/) — 全部文档

## 延伸阅读

- [01-ESP32 平台概述](./01-ESP32平台概述.md) — ESP32 芯片选型
- [03-ESP32 WiFi 与蓝牙](./03-ESP32-WiFi与蓝牙.md) — WiFi 和 BLE 开发
- [../05-RTOS实战/02-FreeRTOS 任务管理](../05-RTOS实战/02-FreeRTOS任务管理.md) — FreeRTOS 深入学习

## 思考题

1. ESP-IDF 项目中的 `main/CMakeLists.txt` 和项目根目录的 `CMakeLists.txt` 各自的作用是什么？

2. 为什么 ESP-IDF 的入口函数是 `app_main()` 而不是标准 C 的 `main()`？这与 FreeRTOS 有什么关系？

3. 在 ESP32 双核系统中，将 WiFi 任务固定到核心 0、传感器任务固定到核心 1 有什么好处？

<details>
<summary>参考答案</summary>

1. 根目录 `CMakeLists.txt` 是项目顶层构建文件，包含 ESP-IDF 构建系统并定义项目名称。`main/CMakeLists.txt` 定义主组件的源文件和头文件路径。ESP-IDF 的构建系统会自动扫描所有组件目录，每个组件都需要自己的 `CMakeLists.txt`。

2. ESP-IDF 启动流程：ROM bootloader → 二级 bootloader → 加载分区 → FreeRTOS 调度器启动 → 在默认任务中调用 `app_main()`。`app_main()` 运行在 FreeRTOS 环境中，可以使用所有 RTOS API。标准 `main()` 在 ESP-IDF 中被隐藏，实际在 `startup.c` 中定义。

3. WiFi 协议栈对时序敏感，固定到核心 0 可以避免任务迁移带来的缓存失效。传感器任务固定到核心 1 可以避免被 WiFi 中断抢占，保证采集的实时性。这种分离也便于调试——如果传感器任务卡死，WiFi 通信不受影响。

</details>
