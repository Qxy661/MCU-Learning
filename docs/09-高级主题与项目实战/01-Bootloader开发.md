# Bootloader 开发

> 预计阅读：30 分钟 | 前置知识：STM32 Flash 操作、UART 通信

---

## 1. Bootloader 概述

### 1.1 什么是 Bootloader

Bootloader 是系统上电后运行的第一段程序，负责初始化硬件、加载应用程序，以及支持固件升级。

```mermaid
graph TD
    subgraph Bootloader 启动流程
        POWER[上电/复位] --> BOOT[Bootloader]
        BOOT --> CHECK{检查升级标志?}
        CHECK -->|是| UPGRADE[接收新固件]
        CHECK -->|否| VALID{固件有效?}
        VALID -->|是| APP[跳转到应用程序]
        VALID -->|否| WAIT[等待升级]

        UPGRADE --> WRITE[写入 Flash]
        WRITE --> VERIFY[校验固件]
        VERIFY -->|成功| RESET[复位重启]
        VERIFY -->|失败| WAIT
    end
```

### 1.2 为什么需要 Bootloader

| 需求 | 说明 |
|------|------|
| 固件升级 | 无需拆机即可更新程序 |
| OTA 更新 | 通过 WiFi/蓝牙无线升级 |
| 故障恢复 | 应用程序损坏时可恢复 |
| 多固件选择 | 支持 A/B 双固件切换 |
| 安全启动 | 验证固件签名防止篡改 |

### 1.3 Bootloader 类型

| 类型 | 通信方式 | 复杂度 | 典型应用 |
|------|----------|--------|----------|
| UART Bootloader | 串口 | 低 | 开发调试 |
| USB Bootloader | USB | 中 | 量产烧录 |
| CAN Bootloader | CAN 总线 | 中 | 汽车/无人机 |
| OTA Bootloader | WiFi/BLE | 高 | IoT 设备 |

---

## 2. Flash 存储布局

### 2.1 单 Bank 布局

```mermaid
graph TD
    subgraph 单 Bank Flash 布局
        A[0x08000000<br>Bootloader<br>16KB]
        B[0x08004000<br>应用程序<br>112KB]
        C[0x0801C000<br>配置数据<br>16KB]
    end
```

```
STM32F103C8T6 Flash 布局 (64KB)：
┌─────────────────────────────────────┐  0x08000000
│         Bootloader (16KB)           │
├─────────────────────────────────────┤  0x08004000
│         应用程序 (44KB)             │
├─────────────────────────────────────┤  0x0800F000
│         配置/用户数据 (4KB)         │
└─────────────────────────────────────┘  0x08010000
```

### 2.2 双 Bank 布局 (A/B 方案)

```mermaid
graph TD
    subgraph 双 Bank Flash 布局
        BOOT[Bootloader<br>16KB]
        BANK_A[Bank A<br>当前运行固件]
        BANK_B[Bank B<br>备用固件]
        CONFIG[配置区]

        BOOT --> |选择| BANK_A
        BOOT --> |选择| BANK_B
    end
```

```
双 Bank 布局 (256KB Flash)：
┌─────────────────────────────────────┐  0x08000000
│         Bootloader (16KB)           │
├─────────────────────────────────────┤  0x08004000
│         Bank A - 固件 1 (108KB)     │
├─────────────────────────────────────┤  0x0801F000
│         Bank B - 固件 2 (108KB)     │
├─────────────────────────────────────┤  0x0803A000
│         配置区 (24KB)               │
└─────────────────────────────────────┘  0x08040000
```

---

## 3. UART Bootloader 实现

### 3.1 通信协议

```mermaid
sequenceDiagram
    participant PC as 上位机
    participant BL as Bootloader
    participant APP as 应用程序

    PC->>BL: 握手命令 (0x7F)
    BL->>PC: ACK (0x79)
    PC->>BL: 获取版本
    BL->>PC: 版本信息 + ACK
    PC->>BL: 擦除 Flash
    BL->>PC: ACK
    PC->>BL: 写入数据 (地址 + 数据)
    BL->>PC: ACK
    PC->>BL: 写入完成
    BL->>PC: ACK
    PC->>BL: 跳转到应用
    BL->>APP: 跳转执行
```

### 3.2 协议定义

```c
// bootloader_protocol.h

// 命令定义
#define CMD_GET         0x00    // 获取版本
#define CMD_GET_VER     0x01    // 获取版本号
#define CMD_GET_ID      0x02    // 获取芯片 ID
#define CMD_READ_MEM    0x11    // 读取内存
#define CMD_WRITE_MEM   0x31    // 写入内存
#define CMD_ERASE       0x43    // 擦除页面
#define CMD_GO          0x21    // 跳转执行

// 响应
#define ACK             0x79    // 确认
#define NACK            0x1F    // 否定

// 帧格式
typedef struct {
    uint8_t cmd;        // 命令字
    uint8_t cmd_inv;    // 命令取反
} cmd_frame_t;

typedef struct {
    uint8_t ack;        // ACK/NACK
    uint8_t data[256];  // 数据
    uint8_t checksum;   // 校验和
} resp_frame_t;
```

### 3.3 Bootloader 核心代码

```c
// bootloader.c
#include "stm32f1xx_hal.h"
#include "bootloader_protocol.h"

#define APP_START_ADDR  0x08004000  // 应用程序起始地址
#define FLASH_PAGE_SIZE 1024        // STM32F103 页大小 1KB

UART_HandleTypeDef huart1;

// 初始化 UART
void uart_init(void) {
    huart1.Instance = USART1;
    huart1.Init.BaudRate = 115200;
    huart1.Init.WordLength = UART_WORDLENGTH_8B;
    huart1.Init.StopBits = UART_STOPBITS_1;
    huart1.Init.Parity = UART_PARITY_NONE;
    HAL_UART_Init(&huart1);
}

// 发送字节
void send_byte(uint8_t data) {
    HAL_UART_Transmit(&huart1, &data, 1, 100);
}

// 接收字节
uint8_t recv_byte(void) {
    uint8_t data;
    HAL_UART_Receive(&huart1, &data, 1, 5000);
    return data;
}

// 发送 ACK
void send_ack(void) {
    send_byte(ACK);
}

// 发送 NACK
void send_nack(void) {
    send_byte(NACK);
}

// Flash 擦除
HAL_StatusTypeDef flash_erase(uint32_t addr, uint32_t pages) {
    HAL_FLASH_Unlock();
    FLASH_EraseInitTypeDef erase;
    erase.TypeErase = FLASH_TYPEERASE_PAGES;
    erase.PageAddress = addr;
    erase.NbPages = pages;
    uint32_t error;
    HAL_StatusTypeDef status = HAL_FLASHEx_Erase(&erase, &error);
    HAL_FLASH_Lock();
    return status;
}

// Flash 写入
HAL_StatusTypeDef flash_write(uint32_t addr, uint8_t *data, uint32_t len) {
    HAL_FLASH_Unlock();
    for (uint32_t i = 0; i < len; i += 2) {
        uint16_t halfword = data[i] | (data[i + 1] << 8);
        HAL_FLASH_Program(FLASH_TYPEPROGRAM_HALFWORD, addr + i, halfword);
    }
    HAL_FLASH_Lock();
    return HAL_OK;
}

// 跳转到应用程序
void jump_to_app(void) {
    // 检查应用程序栈顶地址是否合法
    uint32_t app_stack = *(volatile uint32_t *)APP_START_ADDR;
    if (app_stack < 0x20000000 || app_stack > 0x20010000) {
        return;  // 应用程序无效
    }

    // 设置栈指针
    __set_MSP(app_stack);

    // 获取复位向量
    uint32_t app_entry = *(volatile uint32_t *)(APP_START_ADDR + 4);

    // 跳转
    void (*app_reset_handler)(void) = (void (*)(void))app_entry;
    app_reset_handler();
}

// 处理写入命令
void cmd_write_mem(void) {
    uint32_t addr = 0;
    uint8_t len = 0;
    uint8_t data[256];

    // 接收地址 (4 字节)
    for (int i = 0; i < 4; i++) {
        addr = (addr << 8) | recv_byte();
    }

    // 接收长度
    len = recv_byte();

    // 接收数据
    for (int i = 0; i <= len; i++) {
        data[i] = recv_byte();
    }

    // 写入 Flash
    if (flash_write(addr, data, len + 1) == HAL_OK) {
        send_ack();
    } else {
        send_nack();
    }
}

// 主循环
void bootloader_main(void) {
    uint8_t cmd;

    while (1) {
        cmd = recv_byte();

        switch (cmd) {
            case CMD_WRITE_MEM:
                cmd_write_mem();
                break;
            case CMD_ERASE:
                // 擦除处理
                break;
            case CMD_GO:
                send_ack();
                jump_to_app();
                break;
            default:
                send_nack();
                break;
        }
    }
}

int main(void) {
    HAL_Init();
    SystemClock_Config();
    uart_init();

    // 检查是否需要进入 Bootloader
    // 方式 1: 检查 GPIO 引脚
    // 方式 2: 检查升级标志位
    // 方式 3: 检查应用程序有效性

    if (should_enter_bootloader()) {
        bootloader_main();
    } else {
        jump_to_app();
    }

    while (1);  // 不应到达这里
}
```

---

## 4. OTA 更新机制

### 4.1 OTA 流程

```mermaid
graph TD
    subgraph OTA 更新流程
        CLOUD[云端服务器] --> |推送更新通知| DEVICE[设备]
        DEVICE --> |下载固件| CLOUD
        DEVICE --> |写入 Bank B| FLASH[Flash]
        DEVICE --> |校验固件| VERIFY[校验]
        VERIFY --> |设置升级标志| FLAG[标志位]
        FLAG --> REBOOT[重启]
        REBOOT --> BOOT[Bootloader]
        BOOT --> |切换到 Bank B| NEW_FW[新固件]
        NEW_FW --> |运行正常| DONE[升级成功]
        NEW_FW --> |运行异常| ROLLBACK[回滚到 Bank A]
    end
```

### 4.2 安全 OTA 设计

| 安全措施 | 说明 |
|----------|------|
| 固件签名 | 使用 RSA/ECDSA 验证固件来源 |
| 加密传输 | HTTPS/TLS 保护下载过程 |
| 版本检查 | 防止降级攻击 |
| A/B 双分区 | 升级失败可回滚 |
| 看门狗 | 应用崩溃时自动重启 |

---

## 5. 无人机应用：飞控 Bootloader

无人机飞控的 Bootloader 需要特别注意：

| 需求 | 说明 |
|------|------|
| 安全性 | 防止恶意固件刷入 |
| 可靠性 | 升级中断不能变砖 |
| 多接口 | 支持 USB/UART/WiFi 升级 |
| 快速启动 | 飞控启动延迟要短 |

```mermaid
graph TD
    subgraph 飞控 Bootloader
        POWER[上电] --> BL[Bootloader]
        BL --> CHECK{检查}
        CHECK -->|USB 连接| USB_BOOT[USB DFU 模式]
        CHECK -->|升级标志| UART_BOOT[UART 升级模式]
        CHECK -->|正常启动| VALID{固件校验}
        VALID -->|通过| APP[运行飞控程序]
        VALID -->|失败| SAFE[安全模式<br>等待升级]
    end
```

---

## 关键资源

- [STM32 AN2606](https://www.st.com/resource/en/application_note/an2606-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf) — STM32 Bootloader 应用笔记
- [STM32 AN3155](https://www.st.com/resource/en/application_note/an3155-usart-protocol-used-in-the-stm32-bootloader-stmicroelectronics.pdf) — UART Bootloader 协议
- [STM32 DFU](https://www.st.com/resource/en/application_note/an3156-usb-dfu-protocol-used-in-the-stm32-bootloader-stmicroelectronics.pdf) — USB DFU 协议
- [MCUboot](https://www.mcuboot.com/) — 开源安全 Bootloader

## 延伸阅读

- [02-嵌入式 GUI-LVGL](./02-嵌入式GUI-LVGL.md) — LVGL 图形界面
- [03-低功耗设计](./03-低功耗设计.md) — 低功耗技术
- [06-综合项目-无人机飞控](./06-综合项目-无人机飞控.md) — 飞控完整项目

## 思考题

1. 在 Flash 擦除过程中突然断电，会导致什么问题？如何设计 Bootloader 来应对这种情况？

2. A/B 双分区方案相比单分区方案有什么优缺点？在资源受限的 MCU 上如何取舍？

3. 无人机飞控的 Bootloader 启动延迟应该控制在多少以内？为什么？

<details>
<summary>参考答案</summary>

1. Flash 擦除中断电会导致该区域数据丢失，如果正在擦除应用程序区，则设备变砖。解决方案：(1) A/B 双分区，擦除 B 时 A 仍可运行；(2) 先写入新固件到空闲区，验证通过后再切换；(3) 设置升级标志位，断电后重新升级；(4) 使用 Flash 的写保护功能。

2. A/B 双分区优点：升级失败可回滚，可靠性高。缺点：需要双倍 Flash 空间。在资源受限 MCU 上的取舍：(1) 如果 Flash 足够 (>=128KB)，使用 A/B；(2) 如果 Flash 紧张 (64KB)，使用单分区 + 标志位方案；(3) 可以压缩备用固件节省空间。

3. 飞控 Bootloader 启动延迟应控制在 500ms 以内。原因：(1) 用户期望快速响应；(2) 紧急情况下需要快速恢复控制；(3) Betaflight/PX4 等主流飞控的启动延迟约 200-300ms。实现方式：只做最简检查，不初始化完整外设，使用看门狗防止卡死。

</details>
