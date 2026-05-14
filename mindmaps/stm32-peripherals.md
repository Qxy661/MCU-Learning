# STM32外设生态全景图

```mermaid
mindmap
  root((STM32外设))
    通用IO
      GPIO
        输入模式 浮空/上拉/下拉
        输出模式 推挽/开漏
        复用功能 AF
        模拟输入
        最高翻转速度
      EXTI外部中断
        边沿触发 上升/下降/双边
        软件触发
        事件模式
        唤醒功能
      AFIO复用
        引脚重映射
        外部中断线选择
        调试引脚配置
    定时器系统
      基本定时器
        TIM6/TIM7
        仅计数和中断
        DAC触发源
        主模式触发
      通用定时器
        TIM2-TIM5
        输入捕获
        输出比较
        PWM输出
        编码器接口
        主从模式
      高级定时器
        TIM1/TIM8
        互补PWM输出
        死区插入
        刹车功能
        重复计数
        电机控制专用
      系统定时器
        SysTick
        24位递减计数
        RTOS时基
        延时函数基础
      看门狗定时器
        IWDG独立看门狗
          LSI时钟
          独立复位
          防程序跑飞
        WWDG窗口看门狗
          APB时钟
          窗口时间限制
          更严格监控
    数据转换
      ADC模数转换
        12位逐次逼近
        多通道扫描
        DMA传输
        注入/规则通道
        模拟看门狗
        温度传感器
        Vrefint内部参考
      DAC数模转换
        12位输出
        双通道
        DMA支持
        三角波生成
        噪声生成
        缓冲模式
    通信接口
      USART/UART
        异步串口
        波特率可配
        DMA收发
        硬件流控
        LIN总线
        IrDA红外
        多机通信
      SPI
        全双工同步
        主/从模式
        多NSS管理
        4-16位数据帧
        DMA支持
        I2S音频
        适用: Flash/OLED/传感器
      I2C
        两线半双工
        7/10位地址
        多主机仲裁
        SMBus兼容
        DMA支持
        100k/400k/3.4M速率
        适用: 传感器/EEPROM/OLED
      CAN
        CAN 2.0A/B
        最高1Mbps
        3个发送邮箱
        28个过滤器
        时间触发CAN
        适用: 汽车/工业/无人机
      USB
        USB 2.0全速
        设备/主机/OTG
        HID/MSC/CDC类
        端点配置灵活
        DMA支持
        适用: 虚拟串口/大容量存储
    存储与DMA
      DMA控制器
        DMA1 7通道
        DMA2 5通道
        外设到内存
        内存到外设
        内存到内存
        优先级仲裁
        双缓冲模式
        循环模式
      FSMC灵活存储
        NOR/SRAM控制器
        NAND Flash
        LCD并口驱动
        16位数据总线
        适用: 大屏LCD/外部SRAM
      FMC
        升级版FSMC
        SDRAM支持
        DDR接口
        更灵活配置
    系统模块
      RCC时钟控制
        HSE高速外部晶振
        HSI高速内部RC
        LSE低速外部32.768K
        LSI低速内部40K
        PLL锁相环
        时钟树配置
        使能/禁用外设时钟
      NVIC中断控制
        优先级分组
        抢占/子优先级
        向量表重定位
        软件触发中断
        低功耗唤醒
      PWR电源管理
        睡眠模式Sleep
        停止模式Stop
        待机模式Standby
        电压调节器
        低功耗运行
        唤醒引脚
        RTC闹钟唤醒
      FLASH存储
        程序存储
        读写保护
        选项字节
        双bank设计
        256位宽读取
        ART加速器
      CRC校验
        CRC-32
        可配置多项式
        硬件加速
        固件校验
    高级外设
      SDIO/SDMMC
        SD卡接口
        eMMC接口
        4位数据线
        DMA支持
        适用: 数据存储
      LTDC显示接口
        RGB并口LCD
        图层叠加
        Alpha混合
        DMA2D图形加速
        适用: 高端GUI
      SAI音频接口
        I2S/PCM/TDM
        多音频协议
        DMA支持
        适用: 音频播放
      DCMI摄像头
        并行8/10/12/14位
        JPEG压缩
        DMA传输
        适用: 机器视觉
      FDCAN
        CAN FD协议
        更高带宽
        64字节数据
        适用: 汽车CAN FD
      HRTIM高分辨率
        184ps分辨率
        多输出
        电源转换
        适用: 数字电源
```

## STM32F103 vs F407 外设对比

| 外设 | STM32F103 | STM32F407 |
|------|-----------|-----------|
| CPU | Cortex-M3 72MHz | Cortex-M4 168MHz |
| Flash | 64-512KB | 512KB-1MB |
| SRAM | 20-64KB | 128-192KB |
| GPIO | 37-112个 | 82-140个 |
| ADC | 2x 12bit 1Msps | 3x 12bit 2.4Msps |
| DAC | 无/2x 12bit | 2x 12bit |
| 定时器 | 4通用+1高级 | 6通用+2高级 |
| UART | 3-5个 | 4-6个 |
| SPI | 2-3个 | 3个 |
| I2C | 2个 | 3个 |
| CAN | 1个 | 2个 |
| USB | 1个 FS | 1个 FS+OTG |
| DMA | 7+5通道 | 8+8通道 |
| FSMC | 有 | 有(FMC) |
| DSP/FPU | 无 | 有 |
