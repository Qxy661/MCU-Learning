# DMA 直接存储器访问

> 预计阅读：18 分钟 | 前置知识：STM32 中断、外设寄存器基础

---

## 1 DMA 概述

### 1.1 什么是 DMA

DMA（Direct Memory Access）允许外设与内存之间直接传输数据，无需 CPU 介入。CPU 只需配置 DMA 控制器，传输过程由 DMA 硬件自动完成。

```mermaid
graph LR
    subgraph 无 DMA
        CPU1["CPU"] -->|读外设| PERI1["外设"]
        PERI1 -->|写内存| CPU1
        CPU1 --> MEM1["内存"]
        Note1["CPU 全程参与\n效率低"]
    end

    subgraph 使用 DMA
        DMA2["DMA 控制器"] <-->|直接传输| PERI2["外设"]
        DMA2 <-->|直接传输| MEM2["内存"]
        CPU2["CPU"] -.->|仅配置| DMA2
        Note2["CPU 释放\n可做其他任务"]
    end
```

### 1.2 DMA 传输方向

| 方向 | 源 → 目标 | 典型应用 |
|------|----------|---------|
| 外设→内存 | ADC DR → RAM | ADC 数据采集 |
| 内存→外设 | RAM → UART DR | UART 批量发送 |
| 内存→内存 | Flash → RAM | 数据搬移 |
| 外设→外设 | UART DR → SPI DR | 数据转发 |

## 2 STM32 DMA 架构

### 2.1 DMA 控制器特性

| 特性 | STM32F103 (DMA1) | STM32F407 (DMA1/DMA2) |
|------|-------------------|----------------------|
| 通道/流数 | 7 通道 | 每个 DMA 8 流 |
| 请求映射 | 固定通道绑定 | 灵活 MUX 映射 |
| 优先级 | 4 级 (低/中/高/非常高) | 4 级 |
| 数据宽度 | 8/16/32 bit | 8/16/32 bit |
| 循环模式 | 支持 | 支持 |
| 双缓冲 | 不支持 | 支持 (F4+) |
| FIFO | 不支持 | 支持 (F4+) |

### 2.2 DMA 传输流程

```mermaid
flowchart TD
    A["CPU 配置 DMA"] --> B["设置源地址/目标地址"]
    B --> C["设置传输长度"]
    C --> D["设置传输方向/模式"]
    D --> E["使能 DMA 通道"]
    E --> F{"外设产生 DMA 请求?"}
    F -->|是| G["DMA 仲裁器分配总线"]
    G --> H["执行一次数据传输"]
    H --> I["传输计数器减1"]
    I --> J{"计数器=0?"}
    J -->|否| F
    J -->|是| K["传输完成中断"]
    K --> L{循环模式?}
    L -->|是| M["重装计数器, 继续"]
    M --> F
    L -->|否| N["DMA 停止"]
```

## 3 DMA 配置实例

### 3.1 ADC + DMA 连续采集

```c
#define ADC_CHANNELS  3
#define ADC_BUF_DEPTH 32
volatile uint16_t adc_dma_buf[ADC_BUF_DEPTH][ADC_CHANNELS];

/**
 * @brief ADC1 扫描模式 + DMA 循环采集
 * 3 通道 × 32 次深度, 自动循环覆盖
 */
void ADC_DMA_Init(void)
{
    /* DMA1 Channel1 配置 (ADC1 固定在 Channel1) */
    hdma_adc1.Instance                 = DMA1_Channel1;
    hdma_adc1.Init.Direction           = DMA_PERIPH_TO_MEMORY;
    hdma_adc1.Init.PeriphInc           = DMA_PINC_DISABLE;
    hdma_adc1.Init.MemInc              = DMA_MINC_ENABLE;
    hdma_adc1.Init.PeriphDataAlignment = DMA_PDATAALIGN_HALFWORD;
    hdma_adc1.Init.MemDataAlignment    = DMA_MDATAALIGN_HALFWORD;
    hdma_adc1.Init.Mode                = DMA_CIRCULAR;      // 循环模式
    hdma_adc1.Init.Priority            = DMA_PRIORITY_HIGH;
    HAL_DMA_Init(&hdma_adc1);

    /* 将 DMA 关联到 ADC */
    __HAL_LINKDMA(&hadc1, DMA_Handle, hdma_adc1);

    /* 启动 ADC + DMA */
    HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_dma_buf,
                      ADC_BUF_DEPTH * ADC_CHANNELS);
}

/**
 * @brief DMA 半传输完成回调 (前半缓冲区就绪)
 */
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* 处理 adc_dma_buf[0..15] */
    ProcessADCData(&adc_dma_buf[0][0], ADC_BUF_DEPTH / 2);
}

/**
 * @brief DMA 全部传输完成回调 (后半缓冲区就绪)
 */
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* 处理 adc_dma_buf[16..31] */
    ProcessADCData(&adc_dma_buf[ADC_BUF_DEPTH / 2][0], ADC_BUF_DEPTH / 2);
}
```

### 3.2 UART + DMA 发送

```c
/**
 * @brief UART1 DMA 发送
 * 不阻塞 CPU, 发送完成通知
 */
void UART_DMA_Send(uint8_t *data, uint16_t len)
{
    HAL_UART_Transmit_DMA(&huart1, data, len);
}

/**
 * @brief 发送完成回调
 */
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        /* 发送完成, 可以释放缓冲区 */
        tx_busy = 0;
    }
}

/* 使用示例: 发送传感器数据 */
void SendSensorData(void)
{
    static uint8_t tx_buf[128];
    int len = snprintf((char *)tx_buf, sizeof(tx_buf),
                       "T=%.1f,P=%.2f,H=%.1f\r\n",
                       temperature, pressure, humidity);
    UART_DMA_Send(tx_buf, len);
    // CPU 继续执行其他任务, DMA 在后台发送
}
```

### 3.3 UART + DMA + IDLE 接收

```c
#define UART_DMA_RX_SIZE 512
uint8_t uart_dma_rx_buf[UART_DMA_RX_SIZE];
volatile uint16_t uart_rx_len = 0;
volatile uint8_t  uart_rx_flag = 0;

/**
 * @brief 启动 UART DMA 接收 + IDLE 穿透
 */
void UART_DMA_RX_Start(void)
{
    __HAL_UART_ENABLE_IT(&huart1, UART_IT_IDLE);
    HAL_UART_Receive_DMA(&huart1, uart_dma_rx_buf, UART_DMA_RX_SIZE);
}

/**
 * @brief USART1 中断处理 (在 stm32f1xx_it.c 中调用)
 */
void USART1_IRQHandler_Process(void)
{
    if (__HAL_UART_GET_FLAG(&huart1, UART_FLAG_IDLE))
    {
        __HAL_UART_CLEAR_IDLEFLAG(&huart1);

        /* 计算已接收字节数 */
        uint16_t remain = __HAL_DMA_GET_COUNTER(huart1.hdmarx);
        uart_rx_len = UART_DMA_RX_SIZE - remain;
        uart_rx_flag = 1;

        /* 重启 DMA 接收 */
        HAL_UART_AbortReceive(&huart1);
        HAL_UART_Receive_DMA(&huart1, uart_dma_rx_buf, UART_DMA_RX_SIZE);
    }
}
```

## 4 DMA 传输模式

### 4.1 正常模式 vs 循环模式

```
正常模式 (Normal):
  触发 ─► 传输N字节 ─► 停止 ─► 需手动重启
  适用: 一次性数据块传输

循环模式 (Circular):
  触发 ─► 传输N字节 ─► 自动重装 ─► 继续传输 ─► ...
  适用: 持续数据流 (ADC采集、音频流)

  缓冲区: [  A  |  B  |  C  |  D  ]
           ◄──前半──►◄──后半──►
           半完成↑     全完成↑
           (双缓冲思想)
```

### 4.2 优先级配置

| 优先级 | 编码 | 说明 |
|--------|------|------|
| 低 | 0x00 | 最低优先级 |
| 中 | 0x01 | 默认优先级 |
| 高 | 0x02 | ADC、音频等实时数据 |
| 非常高 | 0x03 | 关键数据传输 |

## 5 DMA 性能对比

### 5.1 DMA vs 中断 vs 轮询

| 方式 | CPU 占用 | 延迟 | 适用数据量 | 复杂度 |
|------|---------|------|-----------|--------|
| 轮询 | 100% | 最低 | 极少数据 | 最简单 |
| 中断 | 中等 | 低 | 少量数据 | 中等 |
| DMA | 极低 | 极低 | 大量数据 | 较复杂 |

### 5.2 性能测试数据

```
测试条件: STM32F103 @ 72MHz, 传输 10KB 数据

轮询方式:
  CPU 占用: 100%
  传输时间: ~4.4ms (UART 115200)

中断方式:
  CPU 占用: ~30% (每字节中断一次)
  传输时间: ~4.4ms
  中断次数: 10240 次

DMA 方式:
  CPU 占用: <1% (仅配置和完成通知)
  传输时间: ~4.4ms
  中断次数: 1 次 (传输完成)
```

## 6 DMA 直接内存搬移

```c
/**
 * @brief 内存到内存 DMA 传输
 * 用于大量数据搬移, 比 memcpy 更高效
 */
void DMA_MemCopy(void *dst, const void *src, uint32_t len)
{
    /* 配置 DMA1 Channel6 为内存到内存模式 */
    DMA1_Channel6->CCR  = 0;                    // 先关闭
    DMA1_Channel6->CPAR  = (uint32_t)src;       // 源地址
    DMA1_Channel6->CMAR  = (uint32_t)dst;       // 目标地址
    DMA1_Channel6->CNDTR = len / 4;             // 传输次数 (32-bit)
    DMA1_Channel6->CCR   = DMA_CCR_MEM2MEM      // 内存到内存
                         | DMA_CCR_PSIZE_1       // 源: 32-bit
                         | DMA_CCR_MSIZE_1       // 目标: 32-bit
                         | DMA_CCR_PINC          // 源地址递增
                         | DMA_CCR_MINC          // 目标地址递增
                         | DMA_CCR_EN;           // 使能

    while (DMA1_Channel6->CCR & DMA_CCR_EN);    // 等待完成
}
```

## 7 双缓冲 DMA (F4+)

```c
/**
 * @brief 双缓冲 DMA (STM32F4+)
 * 一个缓冲区被 DMA 填充时, CPU 可处理另一个
 */
#define BUF_SIZE 1024
uint16_t buf0[BUF_SIZE];
uint16_t buf1[BUF_SIZE];

void ADC_DoubleBuffer_DMA_Init(void)
{
    /* 配置 DMA2 Stream0 双缓冲模式 */
    hadc1.DMA_Handle->Instance->CR  |= DMA_SxCR_DBM;  // 双缓冲使能
    hadc1.DMA_Handle->Instance->M0AR = (uint32_t)buf0;
    hadc1.DMA_Handle->Instance->M1AR = (uint32_t)buf1;

    HAL_ADC_Start_DMA(&hadc1, (uint32_t *)buf0, BUF_SIZE);
}

/**
 * @brief DMA 传输完成回调
 * 根据 CT 位判断当前使用哪个缓冲区
 */
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* CT=0: DMA 正在使用 Memory 0, Memory 1 可被 CPU 处理 */
    if ((hadc->DMA_Handle->Instance->CR & DMA_SxCR_CT) == 0)
    {
        ProcessData(buf1, BUF_SIZE);  // 处理 buf1
    }
    else
    {
        ProcessData(buf0, BUF_SIZE);  // 处理 buf0
    }
}
```

## 8 无人机中的 DMA 应用

```mermaid
graph TD
    subgraph DMA 在飞控中的应用
        ADC_DMA["ADC + DMA<br/>电池电压/电流<br/>循环采集, 双缓冲"]
        UART_DMA_TX["UART DMA TX<br/>MAVLink 遥测<br/>批量发送"]
        UART_DMA_RX["UART DMA RX + IDLE<br/>GPS/SBUS 接收<br/>不定长帧"]
        SPI_DMA["SPI + DMA<br/>SD 卡数据记录<br/>高速写入"]
    end

    ADC_DMA --> DATA["传感器数据"]
    UART_DMA_RX --> DATA
    DATA --> PROC["数据处理"]
    PROC --> UART_DMA_TX["遥测上报"]
    PROC --> SPI_DMA["黑匣子记录"]
```

---

## 关键资源

- [STM32 DMA 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [STM32 DMA 应用笔记 (AN3116)](https://www.st.com/resource/en/application_note/cd00225242.pdf)

## 延伸阅读

- [04-02 ADC 模数转换](02-ADC模数转换.md) — ADC + DMA 联合使用
- [04-03 UART 串口通信](03-UART串口通信.md) — UART DMA 收发
- [04-04 SPI 协议与驱动](04-SPI协议与驱动.md) — SPI DMA 传输

## 思考题

1. 为什么 DMA 循环模式通常配合"半传输完成"和"传输完成"两个回调使用？这种双缓冲思想有什么好处？
2. 在 STM32F103 中，DMA1 有 7 个通道，每个通道对应哪些外设？ADC1、USART1_TX、SPI1_RX 分别在哪个通道？
3. 如果一个系统同时有 ADC DMA 和 UART DMA 传输，如何设置它们的优先级？为什么？

<details>
<summary>参考答案</summary>

1. 循环 DMA 的双缓冲思想：DMA 持续写入缓冲区，当写到一半时触发"半传输完成"，CPU 处理前半部分；当写满时触发"传输完成"，CPU 处理后半部分，DMA 同时从头开始写前半部分。这样 DMA 和 CPU 各处理一半缓冲区，互不阻塞，实现"无间隙"连续采集，避免数据丢失。

2. STM32F103 DMA1 通道映射：Channel 1 = ADC1, TIM2_CH3; Channel 2 = SPI1_RX; Channel 3 = SPI1_TX; Channel 4 = USART2_TX, USART3_TX, I2C2_TX; Channel 5 = USART1_TX; Channel 6 = I2C1_TX, TIM1_CH1; Channel 7 = TIM1_CH4, TIM4_CH1, USART3_RX。ADC1 在 Channel 1，USART1_TX 在 Channel 5，SPI1_RX 在 Channel 2。

3. ADC 数据采集通常需要更高优先级，因为 ADC 采样有严格时序要求，错过采样窗口会丢失数据。UART 传输可以容忍少量延迟。因此 ADC DMA 设为"高"或"非常高"，UART DMA 设为"中"或"低"。但如果 UART 接收缓冲区较小（如 DMA 循环接收），也应设为较高优先级以避免溢出。

</details>
