# SPI 协议与驱动

> 预计阅读：18 分钟 | 前置知识：STM32 GPIO、时钟配置

---

## 1 SPI 协议基础

### 1.1 SPI 概述

SPI（Serial Peripheral Interface）是 Motorola 提出的同步串行通信协议，采用主从架构，支持全双工通信。

### 1.2 SPI 信号线

| 信号 | 全称 | 方向 | 说明 |
|------|------|------|------|
| SCK | Serial Clock | 主→从 | 时钟信号，由主设备产生 |
| MOSI | Master Out Slave In | 主→从 | 主设备发送数据线 |
| MISO | Master In Slave Out | 从→主 | 主设备接收数据线 |
| CS/SS | Chip Select | 主→从 | 片选信号，低有效 |

```
  主设备 (STM32)              从设备 (传感器)
  ┌──────────┐               ┌──────────┐
  │     SCK ─┼───────────────┼─ SCK     │
  │    MOSI ─┼───────────────┼─ MOSI    │
  │    MISO ─┼───────────────┼─ MISO    │
  │  CS/NSS ─┼───────────────┼─ CS      │
  └──────────┘               └──────────┘
```

### 1.3 SPI 四种模式 (CPOL/CPHA)

| 模式 | CPOL | CPHA | 空闲时钟 | 数据采样 | 常见设备 |
|------|------|------|---------|---------|---------|
| Mode 0 | 0 | 0 | 低电平 | 上升沿采样 | 大多数传感器、Flash |
| Mode 1 | 0 | 1 | 低电平 | 下降沿采样 | 部分 SD 卡 |
| Mode 2 | 1 | 0 | 高电平 | 下降沿采样 | 少见 |
| Mode 3 | 1 | 1 | 高电平 | 上升沿采样 | 部分 LCD、以太网 |

### 1.4 SPI 时序图 (Mode 0)

```
        ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
SCK     │   │   │   │   │   │   │   │   │   │   │   │   │   │   │   │
    ────┘   └───┘   └───┘   └───┘   └───┘   └───┘   └───┘   └───┘

CS      ─┐                                               ┌───────────
         └───────────────────────────────────────────────┘

MOSI   ──┤ D7  ├─ D6  ├─ D5  ├─ D4  ├─ D3  ├─ D2  ├─ D1  ├─ D0  ├──
         (MSB first, 在上升沿采样)

MISO   ──┤ D7  ├─ D6  ├─ D5  ├─ D4  ├─ D3  ├─ D2  ├─ D1  ├─ D0  ├──
         (从设备同时返回数据)
```

## 2 STM32 SPI HAL 配置

### 2.1 SPI 初始化

```c
SPI_HandleTypeDef hspi1;

/**
 * @brief SPI1 初始化: 全双工主模式, Mode 0, 8-bit
 * SCK=PA5, MISO=PA6, MOSI=PA7, CS=PA4 (软件控制)
 */
void SPI1_Init(void)
{
    hspi1.Instance               = SPI1;
    hspi1.Init.Mode              = SPI_MODE_MASTER;
    hspi1.Init.Direction         = SPI_DIRECTION_2LINES;
    hspi1.Init.DataSize          = SPI_DATASIZE_8BIT;
    hspi1.Init.CLKPolarity       = SPI_POLARITY_LOW;       // CPOL=0
    hspi1.Init.CLKPhase          = SPI_PHASE_1EDGE;        // CPHA=0
    hspi1.Init.NSS               = SPI_NSS_SOFT;           // 软件片选
    hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_4; // 72/4=18MHz
    hspi1.Init.FirstBit          = SPI_FIRSTBIT_MSB;
    hspi1.Init.TIMode            = SPI_TIMODE_DISABLE;
    hspi1.Init.CRCCalculation    = SPI_CRCCALCULATION_DISABLE;
    HAL_SPI_Init(&hspi1);
}
```

### 2.2 基本收发操作

```c
/**
 * @brief SPI 发送单字节
 */
HAL_StatusTypeDef SPI_WriteByte(uint8_t data)
{
    return HAL_SPI_Transmit(&hspi1, &data, 1, HAL_MAX_DELAY);
}

/**
 * @brief SPI 接收单字节
 */
uint8_t SPI_ReadByte(void)
{
    uint8_t tx = 0xFF, rx;
    HAL_SPI_TransmitReceive(&hspi1, &tx, &rx, 1, HAL_MAX_DELAY);
    return rx;
}

/**
 * @brief SPI 发送多个字节
 */
HAL_StatusTypeDef SPI_WriteBuffer(const uint8_t *buf, uint16_t len)
{
    return HAL_SPI_Transmit(&hspi1, (uint8_t *)buf, len, HAL_MAX_DELAY);
}

/**
 * @brief SPI 读写同时进行 (全双工)
 */
HAL_StatusTypeDef SPI_Transfer(uint8_t *tx, uint8_t *rx, uint16_t len)
{
    return HAL_SPI_TransmitReceive(&hspi1, tx, rx, len, HAL_MAX_DELAY);
}
```

### 2.3 软件片选管理

```c
/**
 * @brief SPI 片选控制宏
 */
#define CS_LOW()   HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET)
#define CS_HIGH()  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET)

/**
 * @brief SPI 写寄存器
 * @param reg: 寄存器地址
 * @param val: 写入值
 */
void SPI_WriteReg(uint8_t reg, uint8_t val)
{
    CS_LOW();
    SPI_WriteByte(reg & 0x7F);  // 最高位=0 表示写
    SPI_WriteByte(val);
    CS_HIGH();
}

/**
 * @brief SPI 读寄存器
 * @param reg: 寄存器地址
 * @return 寄存器值
 */
uint8_t SPI_ReadReg(uint8_t reg)
{
    uint8_t val;
    CS_LOW();
    SPI_WriteByte(reg | 0x80);  // 最高位=1 表示读
    val = SPI_ReadByte();
    CS_HIGH();
    return val;
}
```

## 3 多设备 SPI 总线管理

### 3.1 多从设备拓扑

```mermaid
graph TD
    MCU["STM32<br/>SPI1 主设备"]
    MCU -->|SCK 共享| DEV1["设备1: Flash<br/>CS=PA4"]
    MCU -->|SCK 共享| DEV2["设备2: LCD<br/>CS=PA3"]
    MCU -->|SCK 共享| DEV3["设备3: 传感器<br/>CS=PA2"]
    MCU -->|MOSI 共享| DEV1
    MCU -->|MOSI 共享| DEV2
    MCU -->|MOSI 共享| DEV3
    DEV1 -->|MISO| MCU
    DEV2 -->|MISO| MCU
    DEV3 -->|MISO| MCU
```

### 3.2 多设备驱动封装

```c
/**
 * @brief SPI 设备描述符
 */
typedef struct {
    GPIO_TypeDef *cs_port;
    uint16_t      cs_pin;
    uint8_t       spi_mode;        // 0~3
    uint8_t       prescaler;       // 波特率分频
} SPI_Device_t;

/* 定义三个 SPI 设备 */
SPI_Device_t dev_flash = { GPIOA, GPIO_PIN_4, 0, SPI_BAUDRATEPRESCALER_4 };
SPI_Device_t dev_lcd   = { GPIOA, GPIO_PIN_3, 0, SPI_BAUDRATEPRESCALER_2 };
SPI_Device_t dev_sensor= { GPIOA, GPIO_PIN_2, 0, SPI_BAUDRATEPRESCALER_8 };

/**
 * @brief 切换 SPI 配置到指定设备
 */
void SPI_SelectDevice(SPI_Device_t *dev)
{
    /* 重新配置 SPI 模式和速度 */
    hspi1.Init.CLKPolarity       = (dev->spi_mode & 0x02) ?
                                   SPI_POLARITY_HIGH : SPI_POLARITY_LOW;
    hspi1.Init.CLKPhase          = (dev->spi_mode & 0x01) ?
                                   SPI_PHASE_2EDGE : SPI_PHASE_1EDGE;
    hspi1.Init.BaudRatePrescaler = dev->prescaler;
    HAL_SPI_Init(&hspi1);

    /* 拉低 CS */
    HAL_GPIO_WritePin(dev->cs_port, dev->cs_pin, GPIO_PIN_RESET);
}

/**
 * @brief 释放 SPI 设备
 */
void SPI_DeselectDevice(SPI_Device_t *dev)
{
    HAL_GPIO_WritePin(dev->cs_port, dev->cs_pin, GPIO_PIN_SET);
}
```

## 4 应用实例：ST7789 TFT 显示屏

### 4.1 ST7789 驱动概述

ST7789 是一款 240×320 TFT LCD 驱动芯片，通过 SPI 接口通信。

```
引脚连接:
  STM32       ST7789
  PA5  ────►  SCK
  PA7  ────►  MOSI (SDA)
  PA4  ────►  CS
  PA3  ────►  DC  (数据/命令选择)
  PA2  ────►  RST (复位, 低有效)
  PA1  ────►  BL  (背光, PWM控制)
  3.3V ────►  VCC
  GND  ────►  GND
```

### 4.2 ST7789 驱动代码

```c
#define ST7789_DC_CMD()   HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3, GPIO_PIN_RESET)
#define ST7789_DC_DATA()  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3, GPIO_PIN_SET)
#define ST7789_RST_LOW()  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, GPIO_PIN_RESET)
#define ST7789_RST_HIGH() HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, GPIO_PIN_SET)

/**
 * @brief 发送命令到 ST7789
 */
void ST7789_WriteCmd(uint8_t cmd)
{
    CS_LOW();
    ST7789_DC_CMD();
    SPI_WriteByte(cmd);
    CS_HIGH();
}

/**
 * @brief 发送数据到 ST7789
 */
void ST7789_WriteData(uint8_t data)
{
    CS_LOW();
    ST7789_DC_DATA();
    SPI_WriteByte(data);
    CS_HIGH();
}

/**
 * @brief ST7789 硬件复位 + 初始化
 */
void ST7789_Init(void)
{
    ST7789_RST_LOW();
    HAL_Delay(20);
    ST7789_RST_HIGH();
    HAL_Delay(120);

    ST7789_WriteCmd(0x11);  // Sleep Out
    HAL_Delay(120);

    ST7789_WriteCmd(0x36);  // MADCTL: 行列顺序
    ST7789_WriteData(0x00);

    ST7789_WriteCmd(0x3A);  // 颜色格式: 16-bit RGB565
    ST7789_WriteData(0x05);

    ST7789_WriteCmd(0x29);  // Display ON
    HAL_Delay(20);
}

/**
 * @brief 设置绘图窗口
 */
void ST7789_SetWindow(uint16_t x0, uint16_t y0, uint16_t x1, uint16_t y1)
{
    ST7789_WriteCmd(0x2A);  // Column Address Set
    ST7789_WriteData(x0 >> 8);
    ST7789_WriteData(x0 & 0xFF);
    ST7789_WriteData(x1 >> 8);
    ST7789_WriteData(x1 & 0xFF);

    ST7789_WriteCmd(0x2B);  // Row Address Set
    ST7789_WriteData(y0 >> 8);
    ST7789_WriteData(y0 & 0xFF);
    ST7789_WriteData(y1 >> 8);
    ST7789_WriteData(y1 & 0xFF);

    ST7789_WriteCmd(0x2C);  // Memory Write
}

/**
 * @brief 填充矩形区域
 * @param color: RGB565 格式颜色值
 */
void ST7789_FillRect(uint16_t x, uint16_t y, uint16_t w, uint16_t h, uint16_t color)
{
    ST7789_SetWindow(x, y, x + w - 1, y + h - 1);
    CS_LOW();
    ST7789_DC_DATA();
    for (uint32_t i = 0; i < w * h; i++) {
        SPI_WriteByte(color >> 8);
        SPI_WriteByte(color & 0xFF);
    }
    CS_HIGH();
}
```

## 5 寄存器级 SPI 配置

```c
/**
 * @brief 寄存器方式配置 SPI1
 */
void SPI1_Init_Register(void)
{
    /* 开启 SPI1 和 GPIOA 时钟 */
    RCC->APB2ENR |= RCC_APB2ENR_SPI1EN | RCC_APB2ENR_IOPAEN;

    /* PA5(SCK): 复用推挽 50MHz */
    GPIOA->CRL &= ~(0xF << 20);
    GPIOA->CRL |=  (0xB << 20);

    /* PA6(MISO): 浮空输入 */
    GPIOA->CRL &= ~(0xF << 24);
    GPIOA->CRL |=  (0x4 << 24);

    /* PA7(MOSI): 复用推挽 50MHz */
    GPIOA->CRL &= ~(0xF << 28);
    GPIOA->CRL |=  (0xB << 28);

    /* SPI1 配置: 主模式, Mode 0, 8-bit, 全双工 */
    SPI1->CR1 = SPI_CR1_MSTR       // 主模式
              | SPI_CR1_SSM         // 软件片选
              | SPI_CR1_SSI         // 内部 NSS 高
              | (0x01 << 3);        // BR[2:0]=001, fPCLK/4 = 18MHz

    /* 使能 SPI */
    SPI1->CR1 |= SPI_CR1_SPE;
}
```

## 6 SPI 性能优化

### 6.1 DMA 传输

```c
/**
 * @brief SPI + DMA 高速传输 (用于 LCD 刷屏)
 */
void SPI_WriteBuffer_DMA(const uint8_t *buf, uint32_t len)
{
    HAL_SPI_Transmit_DMA(&hspi1, (uint8_t *)buf, len);
}

/* 等待 DMA 传输完成 */
while (hspi1.State != HAL_SPI_STATE_READY);
```

### 6.2 SPI 速度对比

| 预分频 | 时钟频率 (72MHz) | 传输速率 | 适用设备 |
|--------|-----------------|---------|---------|
| /2 | 36 MHz | 4.5 MB/s | 高速 LCD |
| /4 | 18 MHz | 2.25 MB/s | Flash、SD 卡 |
| /8 | 9 MHz | 1.125 MB/s | 一般传感器 |
| /16 | 4.5 MHz | 562 KB/s | 低速外设 |
| /128 | 562 kHz | 70 KB/s | 调试/初始化 |

---

## 关键资源

- [STM32 SPI 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [ST7789 数据手册](https://www.buydisplay.com/download/ic/ST7789.pdf)
- [SPI 协议详解 (SparkFun)](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)

## 延伸阅读

- [04-05 I2C 协议与传感器](05-I2C协议与传感器.md) — I2C vs SPI 对比
- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — SPI DMA 传输优化
- [04-01 定时器与 PWM](01-定时器与PWM.md) — LCD 背光 PWM 控制

## 思考题

1. SPI Mode 0 和 Mode 3 的主要区别是什么？在什么情况下必须使用 Mode 3？
2. 当 SPI 总线上挂接多个从设备时，为什么每个设备必须使用独立的 CS 引脚？
3. 使用 SPI DMA 传输 240×320 的 RGB565 全屏数据，理论最快刷新率是多少？

<details>
<summary>参考答案</summary>

1. Mode 0 (CPOL=0, CPHA=0) 空闲时钟为低，数据在第一个边沿（上升沿）采样；Mode 3 (CPOL=1, CPHA=1) 空闲时钟为高，数据在第二个边沿（上升沿）采样。两者都在上升沿采样数据，但空闲电平不同。当从设备要求空闲时钟为高电平时必须使用 Mode 3，例如某些以太网控制器。

2. CS 信号有两个作用：（1）选中目标设备，使其 MISO 输出使能，未选中的设备 MISO 保持高阻态避免总线冲突；（2）同步帧开始，CS 下降沿复位设备的 SPI 状态机。如果多个设备共享 CS，会导致多个设备同时驱动 MISO 线，造成数据冲突和电平错误。

3. 240×320 = 76800 像素，RGB565 每像素 2 字节，总计 153600 字节。SPI 18MHz (PCLK/4) 理论速率 2.25 MB/s，理论刷新率 = 2.25M / 153600 ≈ 14.6 fps。使用 DMA + 36MHz SPI 可达约 29 fps。实际还需考虑命令开销和 CS 切换时间。

</details>
