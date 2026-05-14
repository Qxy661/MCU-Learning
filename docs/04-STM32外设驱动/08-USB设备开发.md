# USB 设备开发

> 预计阅读：22 分钟 | 前置知识：STM32 时钟配置、中断基础

---

## 1 USB 基础

### 1.1 USB 概述

USB（Universal Serial Bus）是目前最通用的串行总线标准，支持即插即用、热插拔，广泛用于数据传输和供电。

### 1.2 USB 版本对比

| 版本 | 速率 | 典型应用 |
|------|------|---------|
| USB 1.1 | 12 Mbps (Full Speed) | 键盘、鼠标 |
| USB 2.0 | 480 Mbps (High Speed) | U 盘、摄像头 |
| USB 3.0 | 5 Gbps (Super Speed) | 外置硬盘 |

### 1.3 USB 设备类型

| 类型 | 全称 | 示例 |
|------|------|------|
| CDC | Communications Device Class | 虚拟串口 |
| HID | Human Interface Device | 键盘、鼠标、游戏手柄 |
| MSC | Mass Storage Class | U 盘、SD 卡读卡器 |
| DFU | Device Firmware Upgrade | 固件升级 |
| MIDI | Musical Instrument Digital Interface | 音乐设备 |

## 2 USB 描述符体系

### 2.1 描述符层次结构

```mermaid
graph TD
    DEV["设备描述符\nDevice Descriptor\n1个"]
    DEV --> CFG1["配置描述符\nConfiguration Descriptor\n1~N个"]
    CFG1 --> INTF1["接口描述符\nInterface Descriptor\n1~N个"]
    INTF1 --> EP1["端点描述符\nEndpoint Descriptor\n0~N个"]
    INTF1 --> HID_DESC["HID 描述符\n(仅HID类)"]
    HID_DESC --> RPT["报告描述符\nReport Descriptor"]

    subgraph 描述符关系
        DEV -->|厂商ID/产品ID| HOST["USB 主机"]
        CFG1 -->|配置属性| HOST
        INTF1 -->|类/子类/协议| HOST
        EP1 -->|端点地址/类型/大小| HOST
    end
```

### 2.2 描述符结构

```c
/* 设备描述符 (18 字节) */
typedef struct {
    uint8_t  bLength;            // 18
    uint8_t  bDescriptorType;    // 0x01 (DEVICE)
    uint16_t bcdUSB;             // 0x0200 (USB 2.0)
    uint8_t  bDeviceClass;       // 0x00 (接口指定类)
    uint8_t  bDeviceSubClass;
    uint8_t  bDeviceProtocol;
    uint8_t  bMaxPacketSize0;    // EP0 最大包大小 (8/16/64)
    uint16_t idVendor;           // 厂商 ID
    uint16_t idProduct;          // 产品 ID
    uint16_t bcdDevice;          // 设备版本号
    uint8_t  iManufacturer;      // 厂商字符串索引
    uint8_t  iProduct;           // 产品字符串索引
    uint8_t  iSerialNumber;      // 序列号字符串索引
    uint8_t  bNumConfigurations; // 配置数量
} USB_DeviceDescriptor_t;
```

## 3 STM32 USB 外设

### 3.1 USB 外设类型

| 类型 | 引脚 | 速率 | 支持 OTG | 型号 |
|------|------|------|---------|------|
| USB FS | PA11(D-), PA12(D+) | 12 Mbps | 否 | F103 |
| USB OTG FS | PA11(D-), PA12(D+) | 12 Mbps | 是 | F407 |
| USB OTG HS | PB14(D-), PB15(D+) | 480 Mbps | 是 | F407 (需外部PHY) |

### 3.2 USB 时钟要求

```
USB 需要精确的 48 MHz 时钟

STM32F103 时钟树:
  HSE (8MHz) → PLL (×9) → SYSCLK (72MHz)
                         → USB 预分频 → 48MHz
                         (72 / 1.5 = 48MHz)

STM32F407 时钟树:
  HSE (8MHz) → PLL → SYSCLK (168MHz)
               → PLL48CLK → 48MHz (USB)
```

## 4 USB CDC (虚拟串口)

### 4.1 CDC 类概述

USB CDC 类将 USB 设备模拟为串口，在主机端显示为 COM 端口，无需安装专用驱动。

### 4.2 STM32CubeMX 配置步骤

```
1. Pinout & Configuration:
   - USB_OTG_FS → Device Only
   - Middleware → USB_DEVICE → Communication Device Class (CDC)

2. Clock Configuration:
   - 确保 PLL48CLK = 48MHz

3. 生成代码
```

### 4.3 CDC 发送数据

```c
#include "usbd_cdc_if.h"

/**
 * @brief 通过 USB CDC 发送数据
 * @param buf: 数据缓冲区
 * @param len: 数据长度
 * @return USBD_OK 或 USBD_FAIL
 */
uint8_t USB_CDC_Transmit(uint8_t *buf, uint16_t len)
{
    return CDC_Transmit_FS(buf, len);
}

/**
 * @brief 发送完成回调
 */
void CDC_TransmitCplt_Callback(void)
{
    /* 发送完成, 可以准备下一帧数据 */
    tx_complete = 1;
}

/* 使用示例: 发送 printf 输出 */
void USB_Printf(const char *fmt, ...)
{
    char buf[256];
    va_list args;
    va_start(args, fmt);
    int len = vsnprintf(buf, sizeof(buf), fmt, args);
    va_end(args);
    CDC_Transmit_FS((uint8_t *)buf, len);
}
```

### 4.4 CDC 接收数据

```c
/**
 * @brief USB CDC 接收回调
 * 主机发送数据时自动调用
 */
static int8_t CDC_Receive_FS(uint8_t *buf, uint32_t *len)
{
    uint32_t rx_len = *len;

    /* 处理接收到的数据 */
    ProcessUSBData(buf, rx_len);

    /* 准备接收下一包 */
    USBD_CDC_ReceivePacket(&hUsbDeviceFS);

    return USBD_OK;
}

/**
 * @brief 处理 USB 接收数据 (命令解析)
 */
void ProcessUSBData(uint8_t *data, uint32_t len)
{
    /* 简单命令协议: "CMD:PARAM\r\n" */
    char cmd[32] = {0};
    strncpy(cmd, (char *)data, len > 31 ? 31 : len);

    if (strncmp(cmd, "LED:ON", 6) == 0) {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
        USB_Printf("OK: LED ON\r\n");
    }
    else if (strncmp(cmd, "LED:OFF", 7) == 0) {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
        USB_Printf("OK: LED OFF\r\n");
    }
    else if (strncmp(cmd, "STATUS", 6) == 0) {
        USB_Printf("OK: VBAT=%.2fV TEMP=%.1fC\r\n", vbat, temp);
    }
}
```

## 5 USB HID (人机接口)

### 5.1 HID 类概述

HID 类用于键盘、鼠标、游戏手柄等人机交互设备，操作系统内置驱动，无需额外安装。

### 5.2 HID 报告描述符

```c
/**
 * @brief HID 键盘报告描述符
 * 8字节报告: 修饰键 + 保留 + 6个按键
 */
__ALIGN_BEGIN static uint8_t HID_KeyboardReportDesc[] __ALIGN_END = {
    0x05, 0x01,     // Usage Page (Generic Desktop)
    0x09, 0x06,     // Usage (Keyboard)
    0xA1, 0x01,     // Collection (Application)

    /* 修饰键 (8-bit): Ctrl, Shift, Alt, GUI × 2 */
    0x05, 0x07,     //   Usage Page (Key Codes)
    0x19, 0xE0,     //   Usage Minimum (Left Control)
    0x29, 0xE7,     //   Usage Maximum (Right GUI)
    0x15, 0x00,     //   Logical Minimum (0)
    0x25, 0x01,     //   Logical Maximum (1)
    0x75, 0x08,     //   Report Size (8)
    0x95, 0x01,     //   Report Count (1)
    0x81, 0x02,     //   Input (Data, Variable)

    /* 保留字节 */
    0x75, 0x08,     //   Report Size (8)
    0x95, 0x01,     //   Report Count (1)
    0x81, 0x01,     //   Input (Constant)

    /* 6个按键槽 */
    0x05, 0x07,     //   Usage Page (Key Codes)
    0x19, 0x00,     //   Usage Minimum (0)
    0x29, 0x65,     //   Usage Maximum (101)
    0x15, 0x00,     //   Logical Minimum (0)
    0x25, 0x65,     //   Logical Maximum (101)
    0x75, 0x08,     //   Report Size (8)
    0x95, 0x06,     //   Report Count (6)
    0x81, 0x00,     //   Input (Data, Array)

    0xC0            // End Collection
};
```

### 5.3 HID 键盘发送

```c
/**
 * @brief 发送 HID 键盘按键
 * @param modifier: 修饰键 (Ctrl=0x01, Shift=0x02, Alt=0x04, GUI=0x08)
 * @param keycode:  键码 (HID Usage Table)
 */
uint8_t HID_SendKey(uint8_t modifier, uint8_t keycode)
{
    uint8_t report[8] = {0};
    report[0] = modifier;
    report[2] = keycode;
    return USBD_HID_SendReport(&hUsbDeviceFS, report, 8);
}

/**
 * @brief 发送字符串 (逐字符发送)
 */
void HID_SendString(const char *str)
{
    while (*str) {
        uint8_t keycode = CharToKeycode(*str);
        uint8_t shift   = NeedShift(*str) ? 0x02 : 0x00;

        HID_SendKey(shift, keycode);
        HAL_Delay(10);
        HID_SendKey(0, 0);  // 释放按键
        HAL_Delay(10);
        str++;
    }
}
```

## 6 USB MSC (大容量存储)

### 6.1 MSC 类概述

MSC 类将 MCU 的存储介质（Flash、SD 卡）模拟为 U 盘，主机可直接读写文件。

```c
/**
 * @brief MSC 读回调 - 主机读取存储设备
 */
int8_t STORAGE_Read_FS(uint8_t lun, uint8_t *buf,
                        uint32_t blk_addr, uint16_t blk_len)
{
    /* 从 SD 卡或内部 Flash 读取数据 */
    SD_ReadBlocks(buf, blk_addr, blk_len);
    return USBD_OK;
}

/**
 * @brief MSC 写回调 - 主机写入存储设备
 */
int8_t STORAGE_Write_FS(uint8_t lun, uint8_t *buf,
                         uint32_t blk_addr, uint16_t blk_len)
{
    /* 写入 SD 卡或内部 Flash */
    SD_WriteBlocks(buf, blk_addr, blk_len);
    return USBD_OK;
}
```

## 7 TinyUSB 库

### 7.1 TinyUSB 概述

TinyUSB 是一个开源的 USB 协议栈，代码量小、无动态内存分配，适合嵌入式系统。

```
特点:
  - 纯 C 代码, 无外部依赖
  - 支持 CDC, HID, MSC, MIDI, WebUSB 等
  - 支持 STM32, ESP32, nRF, RP2040 等芯片
  - MIT 许可证
```

### 7.2 TinyUSB CDC 示例

```c
#include "tusb.h"

/**
 * @brief TinyUSB CDC 发送
 */
void tinyusb_cdc_send(const char *str)
{
    tud_cdc_write_str(str);
    tud_cdc_write_flush();
}

/**
 * @brief TinyUSB CDC 接收处理
 */
void tud_cdc_rx_cb(uint8_t itf)
{
    uint8_t buf[256];
    uint32_t count = tud_cdc_read(buf, sizeof(buf) - 1);
    buf[count] = '\0';

    /* 回显 */
    tud_cdc_write_str("Echo: ");
    tud_cdc_write(buf, count);
    tud_cdc_write_str("\r\n");
}

/**
 * @brief 主循环中调用
 */
void USB_Task(void)
{
    tud_task();  // TinyUSB 任务处理

    /* 定期发送数据 */
    static uint32_t last_tick = 0;
    if (HAL_GetTick() - last_tick > 1000) {
        last_tick = HAL_GetTick();
        tinyusb_cdc_send("Hello from STM32!\r\n");
    }
}
```

## 8 USB DFU (固件升级)

### 8.1 DFU 概述

DFU（Device Firmware Upgrade）允许通过 USB 接口更新固件，无需专用编程器。

```c
/**
 * @brief 进入 DFU 模式 (在 Bootloader 中)
 */
void EnterDFUMode(void)
{
    /* 设置 DFU 标志 (写入备份寄存器或 Flash 特定位置) */
    HAL_PWR_EnableBkUpAccess();
    RTC->BKP0R = 0xDFU_MAGIC;
    HAL_PWR_DisableBkUpAccess();

    /* 系统复位 */
    NVIC_SystemReset();
}

/**
 * @brief 检查是否需要进入 DFU
 */
void CheckDFUEntry(void)
{
    HAL_PWR_EnableBkUpAccess();
    if (RTC->BKP0R == 0xDFU_MAGIC) {
        RTC->BKP0R = 0;  // 清除标志
        HAL_PWR_DisableBkUpAccess();
        JumpToDFUBootloader();
    }
    HAL_PWR_DisableBkUpAccess();
}
```

## 9 无人机中的 USB 应用

```mermaid
graph TD
    subgraph USB 在无人机中的角色
        USB_CDC["USB CDC\n虚拟串口\nMAVLink 调试"]
        USB_MSC["USB MSC\nSD 卡数据导出\n黑匣子日志"]
        USB_DFU["USB DFU\n固件升级\n免拆机更新"]
        USB_HID["USB HID\n游戏手柄控制\n手动模式"]
    end

    PC["电脑/QGroundControl"] <-->|USB| USB_CDC
    PC <-->|USB| USB_MSC
    PC <-->|USB| USB_DUF
    USB_HID -->|HID Report| FC["飞控"]
```

---

## 关键资源

- [STM32 USB 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [USB 官方规范](https://www.usb.org/document-library)
- [TinyUSB 库](https://github.com/hathach/tinyusb)
- [STM32 USB 应用笔记 (AN3156)](https://www.st.com/resource/en/application_note/cd00264379.pdf)

## 延伸阅读

- [04-03 UART 串口通信](03-UART串口通信.md) — UART vs USB CDC 对比
- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — USB 数据传输优化
- [06-03 WiFi 联网开发](../06-通信协议与物联网/03-WiFi联网开发.md) — 网络通信替代方案

## 思考题

1. USB CDC 和传统 UART 串口相比有什么优势？在什么场景下应该使用 USB CDC？
2. USB 描述符的层次结构是什么？为什么需要设备描述符、配置描述符、接口描述符和端点描述符？
3. 如果要将 STM32 设计为一个同时支持 CDC（调试串口）和 HID（游戏手柄）的复合设备，描述符应该如何组织？

<details>
<summary>参考答案</summary>

1. USB CDC 优势：（1）速度更快，USB Full Speed 12Mbps 远超 UART 115200；（2）无需外部 USB-UART 转换芯片；（3）支持热插拔；（4）可同时传输数据和供电。适合需要高速数据传输或免驱动连接的场景，如飞控调试、数据日志下载。UART 更适合简单的点对点通信和低速外设。

2. USB 描述符层次：设备描述符描述整个设备（厂商ID、产品ID）；配置描述符描述设备的一种工作模式（功耗、接口数量）；接口描述符描述一个功能（类、子类、协议）；端点描述符描述数据传输通道（地址、类型、大小）。这种层次结构允许一个设备支持多种功能（复合设备），每种功能对应一个接口。

3. 复合设备需要：1个设备描述符 + 1个配置描述符 + 2个接口描述符（CDC 接口 + HID 接口）+ 相应的端点描述符。CDC 接口通常需要2个接口（数据接口 + 控制接口），所以总共是3个接口描述符。在配置描述符中 bNumInterfaces=3。主机通过接口描述符中的 bInterfaceClass 识别每个接口的功能类型。

</details>
