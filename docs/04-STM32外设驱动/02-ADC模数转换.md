# ADC 模数转换

> 预计阅读：18 分钟 | 前置知识：STM32 时钟树、GPIO 模拟输入

---

## 1 ADC 基础

### 1.1 什么是 ADC

ADC（Analog-to-Digital Converter）将连续的模拟信号转换为离散的数字量。

```
模拟信号                          数字输出
   ┌    ╱╲    ╱                  0b11001010
   │   ╱  ╲  ╱                   0b10110100
───┼──╱────╲╱───►  ADC  ──────►  0b10100011
   │                           时间
```

### 1.2 关键参数

| 参数 | 说明 | STM32F103 | STM32F407 |
|------|------|-----------|-----------|
| 分辨率 | 量化位数 | 12-bit | 12-bit (可配置 6/8/10/12) |
| 最大采样率 | 每秒采样次数 | 1 MSPS | 2.4 MSPS |
| 输入通道 | 模拟输入数量 | 最多 16 个 | 最多 24 个 |
| 参考电压 | 满量程电压 | VDDA (通常 3.3V) | VDDA |
| 转换时间 | 单次采样耗时 | 最少 1 us | 最少 0.41 us |

### 1.3 分辨率与精度

```
分辨率 (LSB) = VREF / 2^n

12-bit ADC, VREF = 3.3V:
  LSB = 3.3V / 4096 ≈ 0.806 mV

输入电压 = ADC值 × LSB
例: ADC读数 = 2048 → 电压 = 2048 × 0.806mV ≈ 1.65V
```

## 2 STM32 ADC 架构

### 2.1 ADC 转换流程

```mermaid
flowchart LR
    A["模拟输入\nPA0~PA7"] --> B["多路复用器\n(MUX)"]
    B --> C["采样保持\n(S/H)"]
    C --> D["逐次逼近\n(SAR ADC)"]
    D --> E["数据寄存器\n(ADC_DR)"]
    E --> F{DMA?}
    F -->|是| G["DMA 传输\n到内存"]
    F -->|否| H["CPU 读取\nADC_DR"]
    G --> I["数据处理"]
    H --> I

    style B fill:#FFD700
    style D fill:#87CEEB
```

### 2.2 采样时间与转换时间

```
采样时间 (Sampling Time) 由 SMP[2:0] 位配置:
  000: 1.5 个周期    001: 7.5 个周期
  010: 13.5 个周期   011: 28.5 个周期
  100: 41.5 个周期   101: 55.5 个周期
  110: 71.5 个周期   111: 239.5 个周期

总转换时间 = 采样时间 + 12.5 个周期 (12-bit SAR)

例: ADCCLK = 12MHz, 采样时间 = 239.5 周期
    转换时间 = (239.5 + 12.5) / 12MHz ≈ 21 us
```

## 3 ADC 工作模式

### 3.1 模式对比

| 模式 | 触发方式 | 通道数 | DMA 需求 | 典型应用 |
|------|---------|--------|---------|---------|
| 单次转换 | 软件/外部触发 | 1 | 可选 | 偶尔读取传感器 |
| 连续转换 | 自动重触发 | 1 | 推荐 | 持续监测单通道 |
| 扫描模式 | 单次触发扫描多通道 | 多个 | 必须 | 多传感器同时采集 |
| 注入模式 | 高优先级中断插入 | 最多 4 | 可选 | 紧急采样 (如过压保护) |

### 3.2 扫描模式时序

```
触发信号: ──┐           ┌───────────────
            └───────────┘
ADC通道:   CH0  CH1  CH2  CH3  CH0  CH1 ...
           ├──────────┤
           扫描序列    扫描序列
           DR0 DR1 DR2 DR3  DR0 DR1 ...

DMA:       ──► buf[0] buf[1] buf[2] buf[3]
```

## 4 HAL 库 ADC 配置

### 4.1 单通道单次转换

```c
ADC_HandleTypeDef hadc1;

/**
 * @brief ADC1 单通道初始化 (PA0 -> ADC1_IN0)
 */
void ADC_Single_Init(void)
{
    ADC_ChannelConfTypeDef sConfig = {0};

    hadc1.Instance                   = ADC1;
    hadc1.Init.ScanConvMode          = DISABLE;
    hadc1.Init.ContinuousConvMode    = DISABLE;
    hadc1.Init.DiscontinuousConvMode = DISABLE;
    hadc1.Init.ExternalTrigConv      = ADC_SOFTWARE_START;
    hadc1.Init.DataAlign             = ADC_DATAALIGN_RIGHT;
    hadc1.Init.NbrOfConversion       = 1;
    HAL_ADC_Init(&hadc1);

    sConfig.Channel      = ADC_CHANNEL_0;
    sConfig.Rank         = ADC_REGULAR_RANK_1;
    sConfig.SamplingTime = ADC_SAMPLETIME_239CYCLES_5;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);
}

/**
 * @brief 读取 ADC 单次转换值
 * @return 12-bit ADC 值 (0~4095)
 */
uint16_t ADC_Read(void)
{
    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, 10);
    uint16_t value = (uint16_t)HAL_ADC_GetValue(&hadc1);
    HAL_ADC_Stop(&hadc1);
    return value;
}

/**
 * @brief 多次采样取平均，减少噪声
 * @param samples: 采样次数
 * @return 平均 ADC 值
 */
uint16_t ADC_ReadAvg(uint8_t samples)
{
    uint32_t sum = 0;
    for (uint8_t i = 0; i < samples; i++) {
        sum += ADC_Read();
    }
    return (uint16_t)(sum / samples);
}

/* 将 ADC 值转换为电压 */
float ADC_ToVoltage(uint16_t adc_value)
{
    return (float)adc_value * 3.3f / 4096.0f;
}
```

### 4.2 多通道扫描 + DMA

```c
#define ADC_CHANNELS 3
volatile uint16_t adc_buffer[ADC_CHANNELS];

/**
 * @brief 多通道 ADC + DMA 初始化
 * CH0(PA0)=电位器, CH1(PA1)=温度, CH2(PA2)=电池电压
 */
void ADC_MultiChannel_DMA_Init(void)
{
    ADC_ChannelConfTypeDef sConfig = {0};

    hadc1.Instance                   = ADC1;
    hadc1.Init.ScanConvMode          = ENABLE;
    hadc1.Init.ContinuousConvMode    = ENABLE;
    hadc1.Init.DiscontinuousConvMode = DISABLE;
    hadc1.Init.ExternalTrigConv      = ADC_SOFTWARE_START;
    hadc1.Init.DataAlign             = ADC_DATAALIGN_RIGHT;
    hadc1.Init.NbrOfConversion       = ADC_CHANNELS;
    hadc1.Init.DMAContinuousRequests = ENABLE;
    HAL_ADC_Init(&hadc1);

    /* 通道 0: 电位器 */
    sConfig.Channel      = ADC_CHANNEL_0;
    sConfig.Rank         = ADC_REGULAR_RANK_1;
    sConfig.SamplingTime = ADC_SAMPLETIME_239CYCLES_5;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);

    /* 通道 1: 温度传感器 */
    sConfig.Channel      = ADC_CHANNEL_1;
    sConfig.Rank         = ADC_REGULAR_RANK_2;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);

    /* 通道 2: 电池电压 (分压后) */
    sConfig.Channel      = ADC_CHANNEL_2;
    sConfig.Rank         = ADC_REGULAR_RANK_3;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);

    /* 启动 ADC + DMA */
    HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_buffer, ADC_CHANNELS);
}

/* DMA 半传输完成回调 */
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* 前半部分数据就绪，可以处理 */
}

/* DMA 全部传输完成回调 */
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* 全部数据就绪 */
    float pot_voltage = ADC_ToVoltage(adc_buffer[0]);
    float temperature = ADC_ToTemperature(adc_buffer[1]);
    float battery     = ADC_ToVoltage(adc_buffer[2]) * 11.0f;  // 10:1 分压
}
```

### 4.3 寄存器级 ADC 配置

```c
/**
 * @brief 寄存器方式配置 ADC1 CH0 单次转换
 */
void ADC1_Init_Register(void)
{
    /* 开启 ADC1 和 GPIOA 时钟 */
    RCC->APB2ENR |= RCC_APB2ENR_ADC1EN | RCC_APB2ENR_IOPAEN;

    /* PA0 模拟输入: CNF=00, MODE=00 */
    GPIOA->CRL &= ~(0xF << 0);

    /* ADC 时钟: PCLK2 / 6 = 12MHz */
    RCC->CFGR &= ~RCC_CFGR_ADCPRE;
    RCC->CFGR |=  RCC_CFGR_ADCPRE_DIV6;

    /* 单通道, 右对齐 */
    ADC1->CR1  = 0;
    ADC1->CR2  = ADC_CR2_ALIGN;             // 右对齐
    ADC1->SMPR2 = (0x7 << 0);               // CH0: 239.5 cycles
    ADC1->SQR1  = 0;                         // 1 次转换
    ADC1->SQR3  = 0;                         // 序列1 = CH0

    /* 上电并校准 */
    ADC1->CR2 |= ADC_CR2_ADON;              // 首次上电
    for (volatile int i = 0; i < 10000; i++); // 等待稳定

    ADC1->CR2 |= ADC_CR2_CAL;               // 开始校准
    while (ADC1->CR2 & ADC_CR2_CAL);        // 等待校准完成
}

/**
 * @brief 读取 ADC1 CH0
 */
uint16_t ADC1_Read_CH0(void)
{
    ADC1->CR2 |= ADC_CR2_ADON;              // 启动转换
    while (!(ADC1->SR & ADC_SR_EOC));       // 等待转换完成
    return (uint16_t)ADC1->DR;              // 读取结果
}
```

## 5 高级应用

### 5.1 温度传感器读取

```c
/**
 * @brief STM32 内部温度传感器读取
 * 温度计算公式: T = (VSENSE - V25) / Avg_Slope + 25
 * V25 = 2.5V (典型值), Avg_Slope = 4.3 mV/°C (典型值)
 */
float Read_InternalTemperature(void)
{
    /* 配置内部温度传感器通道 (CH16) */
    ADC_ChannelConfTypeDef sConfig = {0};
    sConfig.Channel      = ADC_CHANNEL_TEMPSENSOR;
    sConfig.Rank         = ADC_REGULAR_RANK_1;
    sConfig.SamplingTime = ADC_SAMPLETIME_239CYCLES_5;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);

    uint16_t adc_val = ADC_ReadAvg(16);  // 16 次平均
    float voltage = (float)adc_val * 3.3f / 4096.0f;
    float temperature = (voltage - 2.5f) / 0.0043f + 25.0f;

    return temperature;
}
```

### 5.2 DMA 循环模式

```c
/**
 * @brief DMA 循环模式持续采集
 * ADC 结果自动写入缓冲区，无需 CPU 干预
 */
#define ADC_BUF_SIZE 256
volatile uint16_t adc_ring_buf[ADC_BUF_SIZE];
volatile uint16_t adc_write_idx = 0;

void ADC_DMA_Circular_Start(void)
{
    HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_ring_buf, ADC_BUF_SIZE);
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    /* DMA 传输完成，缓冲区已满 */
    /* 可在此处处理数据或设置标志 */
    adc_write_idx = 0;
}
```

## 6 无人机中的 ADC 应用

```mermaid
graph TD
    subgraph 无人机 ADC 监测系统
        BAT["电池电压<br/>VBAT/11 分压<br/>→ ADC_CH0"]
        CUR["电流传感器<br/>ACS712<br/>→ ADC_CH1"]
        TEMP["温度传感器<br/>NTC 10k<br/>→ ADC_CH2"]
        ALT["气压计<br/>BMP280<br/>→ I2C (非ADC)"]
    end

    BAT --> ADC["ADC1 扫描模式 + DMA"]
    CUR --> ADC
    TEMP --> ADC
    ADC --> BUF["DMA 缓冲区"]
    BUF --> FILTER["数字滤波\n滑动平均 / 卡尔曼"]
    FILTER --> MONITOR["电池监控模块"]
    MONITOR --> ALERT["低电量报警\n自动降落"]
```

### 6.1 电池电压监测

```c
/**
 * @brief 无人机电池电压监测
 * 4S LiPo: 满电 16.8V, 截止 14.0V
 * 分压电阻: R1=100k, R2=10k, 分压比 1:11
 */
#define BATTERY_DIVIDER_RATIO  11.0f
#define BATTERY_FULL_VOLTAGE   16.8f
#define BATTERY_LOW_VOLTAGE    14.0f
#define BATTERY_CRITICAL_VOLT  13.2f

typedef enum {
    BATTERY_OK,
    BATTERY_LOW,
    BATTERY_CRITICAL
} BatteryStatus_t;

BatteryStatus_t CheckBattery(void)
{
    uint16_t adc_val = ADC_ReadAvg(32);
    float voltage = ADC_ToVoltage(adc_val) * BATTERY_DIVIDER_RATIO;

    if (voltage <= BATTERY_CRITICAL_VOLT) {
        return BATTERY_CRITICAL;  // 立即降落
    } else if (voltage <= BATTERY_LOW_VOLTAGE) {
        return BATTERY_LOW;       // 低电量警告
    }
    return BATTERY_OK;
}

/**
 * @brief 估算电池剩余百分比
 * 使用简化的线性映射 (实际应查放电曲线表)
 */
uint8_t Battery_GetPercentage(float voltage)
{
    if (voltage >= BATTERY_FULL_VOLTAGE) return 100;
    if (voltage <= BATTERY_CRITICAL_VOLT) return 0;

    return (uint8_t)((voltage - BATTERY_CRITICAL_VOLT)
           / (BATTERY_FULL_VOLTAGE - BATTERY_CRITICAL_VOLT) * 100.0f);
}
```

## 7 ADC 常见问题与优化

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 读数跳动大 | 电源噪声、布线干扰 | 增加采样次数做平均、加 RC 滤波 |
| 精度不足 | 参考电压不稳 | 使用独立 VREF、加去耦电容 |
| 转换速度慢 | 采样时间过长 | 减少 SMP、使用 DMA 批量传输 |
| 通道串扰 | 相邻通道寄生电容 | 增加采样间隔、降低源阻抗 |
| 采样值偏高/低 | 未校准 | 上电后执行 ADC 校准流程 |

---

## 关键资源

- [STM32F1 ADC 参考手册](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [STM32 HAL ADC 例程](https://github.com/STMicroelectronics/STM32CubeF1/tree/master/Projects)
- [ADC 噪声滤波技巧](https://www.st.com/resource/en/application_note/an2834-how-to-get-the-best-adc-accuracy-in-stm32-microcontrollers-stmicroelectronics.pdf)

## 延伸阅读

- [04-01 定时器与 PWM](01-定时器与PWM.md) — 定时器触发 ADC
- [04-06 DMA 直接存储器访问](06-DMA直接存储器访问.md) — ADC + DMA 联合使用
- [04-03 UART 串口通信](03-UART串口通信.md) — 将 ADC 结果通过串口发送

## 思考题

1. 12-bit ADC 在 3.3V 参考电压下，能分辨的最小电压变化是多少？若需要检测 10mV 级别的信号变化，12-bit 分辨率够用吗？
2. 为什么多通道 ADC 扫描模式必须配合 DMA 使用？如果不使用 DMA 会怎样？
3. 在无人机电池监测场景中，为什么要对 ADC 读数做多次采样平均？32 次平均大约能降低多少噪声？

<details>
<summary>参考答案</summary>

1. 最小分辨率 LSB = 3.3V / 4096 = 0.806 mV。理论可以检测 10mV 变化（约 12.4 个 LSB），但实际噪声通常有几十个 LSB，因此单次采样不可靠，需要多次平均来提高有效分辨率。

2. 扫描模式一次触发会自动转换多个通道，结果依次写入 ADC_DR 寄存器。如果不使用 DMA，每个通道转换完成后会覆盖前一个通道的结果，CPU 只能读到最后一个通道的数据。使用 DMA 可以自动将每个通道的结果保存到内存的不同位置。

3. 根据统计学原理，N 次独立采样的平均值噪声降低为单次噪声的 1/√N。32 次平均可降低噪声约 √32 ≈ 5.66 倍（约 15 dB）。但需注意，这仅适用于随机白噪声，对于周期性干扰（如 50Hz 工频）效果有限，需配合陷波滤波器。

</details>
