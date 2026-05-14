# MCU芯片家族全景图

```mermaid
mindmap
  root((MCU芯片家族))
    ARM Cortex-M系列
      Cortex-M0/M0+
        最小最省电
        适合简单控制
        代表: STM32F0/L0/G0
        主频 24-64MHz
        无硬件除法
      Cortex-M3
        主流性能
        硬件除法
        代表: STM32F1
        主频 72-100MHz
        位带操作
      Cortex-M4
        DSP指令
        FPU浮点单元
        代表: STM32F4/G4/L4
        主频 80-200MHz
        SIMD并行运算
      Cortex-M7
        超级流水线
        高性能计算
        代表: STM32F7/H7
        主频 200-480MHz
        L1 Cache
        TCM紧耦合存储
      Cortex-M23/M33
        TrustZone安全
        ARMv8-M架构
        代表: STM32U5/H5/WB
        主频 64-160MHz
        安全/非安全隔离
    RISC-V系列
      RV32I基础
        开源指令集
        无授权费
        32个通用寄存器
        简洁高效
      国产RISC-V
        CH32V沁恒
          CH32V003 48MHz 0.15美元
          CH32V103 72MHz
          CH32V203 144MHz
          CH32V307 144MHz 以太网
        GD32兆易创新
          GD32VF103 108MHz
          兼容STM32引脚
          国产替代首选
        BL602/BL616博流
          WiFi+BLE集成
          RISC-V+无线
        ESP32-C3乐鑫
          RISC-V内核
          WiFi+BLE
          低成本IoT
      RISC-V优势
        开源免授权费
        模块化可扩展
        低功耗设计
        国产自主可控
    8051系列
      传统8051
        12T单周期
        128B RAM
        4KB ROM
        4组IO口
        学习入门首选
      增强型8051
        STC系列国产
          STC89C52 经典入门
          STC15W 高速1T
          STC8H 8051旗舰
        Silicon Labs
          C8051F系列
          混合信号MCU
        NXP P89系列
      8051特点
        架构简单易学
        资源极少
        超低成本
        学习价值高
        逐渐被替代
    Xtensa架构 ESP32
      ESP32经典
        双核Xtensa LX6
        240MHz
        WiFi+BLE
        520KB RAM
        丰富外设
      ESP32-S2
        单核Xtensa LX7
        240MHz
        WiFi only
        USB OTG
        低功耗优化
      ESP32-S3
        双核Xtensa LX7
        240MHz
        WiFi+BLE5
        AI加速指令
        摄像头接口
      ESP32-C3
        RISC-V单核
        160MHz
        WiFi+BLE5
        低成本
        替代ESP8266
      ESP32-H2
        RISC-V单核
        96MHz
        BLE5+Thread/Zigbee
        低功耗
        Matter协议
    特殊架构MCU
      MSP430 TI
        16位RISC
        超低功耗
        适合电池供电
        0.1uA待机
      PIC Microchip
        8/16/32位
        哈佛架构
        精简指令集
        工业级可靠
      AVR Atmel/Microchip
        8位RISC
        Arduino生态
        ATmega328P
        开发者友好
      RL78 Renesas
        16位超低功耗
        日系汽车电子
        丰富模拟外设
      RH850 Renesas
        32位汽车MCU
        功能安全ASIL-D
        高可靠性
    国产MCU生态
      兆易创新GD32
        ARM+RISC-V双线
        STM32兼容引脚
        国产替代第一梯队
      华大半导体HC32
        ARM Cortex-M0+/M4
        低功耗
        安全MCU
      极海半导体APM32
        ARM Cortex-M0+/M3/M4
        STM32 Pin-to-Pin
        工业级温度范围
      航顺芯片HK32
        ARM Cortex-M0/M3
        超低成本
        消费电子
      中微半导体CMS32
        ARM Cortex-M0
        电机控制专用
        FOC算法支持
      国产发展趋势
        市场份额持续增长
        从低端向高端突破
        RISC-V是弯道机会
        车规级认证加速
```

## 选型建议

| 应用场景 | 推荐芯片 | 理由 |
|----------|----------|------|
| 学习入门 | STC89C52 / STM32F103 | 资料最多，生态最全 |
| IoT产品 | ESP32-S3 / ESP32-C3 | WiFi+BLE集成，成本低 |
| 低功耗电池 | STM32L4 / MSP430 | uA级待机功耗 |
| 高性能计算 | STM32H7 | 480MHz，DSP+FPU |
| 国产替代 | GD32F103 / GD32F450 | Pin-to-Pin兼容STM32 |
| 超低成本 | CH32V003 | 0.15美元RISC-V |
| 汽车电子 | RH850 / S32K | 功能安全认证 |
| 安全应用 | STM32L5 / STM32U5 | TrustZone安全扩展 |
