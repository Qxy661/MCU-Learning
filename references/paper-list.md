# 单片机开发参考文献与资源清单

> 本文档整理了MCU开发领域的关键书籍、论文和技术参考，按主题分类。

---

## 一、C语言与编程基础

| 标题 | 作者 | 年份 | 主题 | 简介 |
|------|------|------|------|------|
| C Primer Plus (6th Edition) | Stephen Prata | 2013 | C语言入门 | C语言权威教程，适合零基础 |
| The C Programming Language (2nd Edition) | Kernighan & Ritchie | 1988 | C语言经典 | C语言之父的经典之作 |
| Expert C Programming: Deep C Secrets | Peter van der Linden | 1994 | C语言进阶 | C语言深层机制和陷阱 |
| C Traps and Pitfalls | Andrew Koenig | 1989 | C语言陷阱 | C语言常见错误和陷阱 |
| 《嵌入式C编程：技术与应用》 | Michael J. Pont | 2002 | 嵌入式C | 嵌入式C编程规范和最佳实践 |
| 《C和指针》 | Kenneth A. Reek | 2000 | 指针深入 | 深入理解C语言指针 |
| 《C专家编程》 | Peter van der Linden | 1994 | C进阶 | C语言高级主题和底层机制 |
| MISRA C:2012 Guidelines | MISRA | 2012 | 编码规范 | 嵌入式C安全编码规范 |

## 二、ARM架构与STM32

| 标题 | 作者 | 年份 | 主题 | 简介 |
|------|------|------|------|------|
| The Definitive Guide to ARM Cortex-M3/Cortex-M4 | Joseph Yiu | 2014 | ARM权威指南 | ARM Cortex-M系列最权威参考 |
| STM32 Reference Manual (RM0008) | ST Microelectronics | 2021 | STM32参考 | STM32F1系列官方参考手册 |
| STM32F4 Reference Manual (RM0090) | ST Microelectronics | 2021 | STM32F4参考 | STM32F4系列官方参考手册 |
| STM32 Programming Manual (PM0056) | ST Microelectronics | 2020 | 编程手册 | Cortex-M4编程指南 |
| STM32CubeMX User Manual | ST Microelectronics | 2024 | CubeMX | STM32CubeMX配置工具文档 |
| 《STM32库开发实战指南》 | 刘火良 | 2020 | STM32入门 | STM32 HAL库开发入门经典 |
| 《深入理解STM32》 | 张洋 | 2021 | STM32深入 | STM32寄存器级开发详解 |
| ARM Cortex-M4 Technical Reference Manual | ARM Holdings | 2010 | M4内核 | Cortex-M4处理器技术参考 |

## 三、实时操作系统（RTOS）

| 标题 | 作者 | 年份 | 主题 | 简介 |
|------|------|------|------|------|
| FreeRTOS Reference Manual | Richard Barry | 2020 | FreeRTOS | FreeRTOS官方参考手册 |
| 《FreeRTOS源码详解》 | 刘火良 | 2021 | FreeRTOS深入 | FreeRTOS内核源码分析 |
| RT-Thread Programming Guide | RT-Thread Community | 2024 | RT-Thread | RT-Thread编程指南 |
| 《RT-Thread内核实现与应用开发》 | RT-Thread社区 | 2022 | RT-Thread | RT-Thread内核原理与实战 |
| Real-Time Systems | Jane W. S. Liu | 2000 | 实时系统理论 | 实时系统调度理论经典教材 |
| Building Embedded Systems | Changyu Hu | 2016 | 嵌入式系统构建 | 嵌入式系统开发方法论 |
| An Embedded Software Primer | David E. Simon | 1999 | 嵌入式入门 | 嵌入式软件开发入门经典 |
| Making Embedded Systems (2nd Edition) | Elecia White | 2023 | 系统设计 | 嵌入式系统设计与实践 |

## 四、通信协议

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| CAN Specification Version 2.0 | Robert Bosch GmbH | 1991 | CAN总线 | CAN总线协议原始规范 |
| Modbus Application Protocol Specification | Modbus Organization | 2012 | Modbus | Modbus应用协议规范 |
| MQTT Version 5.0 Specification | OASIS | 2019 | MQTT协议 | MQTT 5.0协议规范 |
| Bluetooth Core Specification v5.3 | Bluetooth SIG | 2021 | BLE协议 | 蓝牙5.3核心规范 |
| LoRaWAN Specification | LoRa Alliance | 2021 | LoRa协议 | LoRaWAN网络协议规范 |
| USB 2.0 Specification | USB-IF | 2000 | USB协议 | USB 2.0协议规范 |
| ESP-IDF Programming Guide | Espressif | 2024 | ESP32开发 | ESP-IDF官方编程指南 |
| 《物联网通信技术》 | 多位作者 | 2022 | 通信技术 | 物联网通信协议综述 |

## 五、RISC-V架构

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| RISC-V Instruction Set Manual (Volume 1) | RISC-V Foundation | 2024 | 指令集基础 | RISC-V基础指令集规范 |
| RISC-V Instruction Set Manual (Volume 2) | RISC-V Foundation | 2024 | 扩展指令 | RISC-V扩展指令集规范 |
| 《RISC-V架构与编程》 | 多位作者 | 2023 | RISC-V入门 | RISC-V中文教程 |
| CH32V003 Reference Manual | 沁恒微电子 | 2023 | CH32V | CH32V003官方参考手册 |
| GD32VF103 User Manual | 兆易创新 | 2023 | GD32 | GD32 RISC-V MCU用户手册 |
| RISC-V Reader: An Open Architecture Atlas | Patterson & Waterman | 2017 | RISC-V架构 | RISC-V架构入门读物 |

## 六、无人机飞控

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| PX4 Developer Guide | PX4 Community | 2024 | PX4飞控 | PX4开源飞控开发文档 |
| Betaflight Wiki | Betaflight Community | 2024 | Betaflight | Betaflight飞控固件文档 |
| Small Unmanned Aircraft: Theory and Practice | Beard & McLain | 2012 | 无人机理论 | 无人机控制理论经典教材 |
| Quadrotor Dynamics and Control | Pounds et al. | 2010 | 四旋翼控制 | 四旋翼动力学与控制论文 |
| PID Controller Design for Quadrotor UAV | Various | 2015 | PID控制 | 无人机PID控制设计 |
| Complementary vs Kalman Filter for Attitude | Various | 2018 | 姿态解算 | 互补滤波与卡尔曼滤波对比 |
| NASA F Prime Flight Software Framework | NASA JPL | 2023 | F Prime | NASA开源飞控框架 |

## 七、嵌入式GUI与图形

| 标题 | 作者/来源 | 年份 | 主题 | 简介 |
|------|----------|------|------|------|
| LVGL Documentation | LVGL LLC | 2024 | LVGL | LVGL嵌入式GUI库官方文档 |
| LittlevGL: An Open-Source Graphics Library | Kiss et al. | 2019 | GUI框架 | LVGL设计论文 |
| emWin User Manual | SEGGER | 2023 | emWin | emWin嵌入式GUI用户手册 |
| TouchGFX Documentation | ST Microelectronics | 2024 | TouchGFX | ST官方GUI框架文档 |

## 八、PCB设计与硬件

| 标题 | 作者 | 年份 | 主题 | 简介 |
|------|------|------|------|------|
| The Art of Electronics (3rd Edition) | Horowitz & Hill | 2015 | 电子学 | 电子学权威教材 |
| 《模拟电子技术基础》 | 童诗白 | 2015 | 模拟电路 | 国内经典模拟电路教材 |
| 《数字电子技术基础》 | 阎石 | 2016 | 数字电路 | 国内经典数字电路教材 |
| Altium Designer Documentation | Altium | 2024 | PCB设计 | Altium Designer官方文档 |
| 《PCB设计实战》 | 多位作者 | 2022 | PCB实战 | PCB设计入门与进阶 |

## 九、测试与工程实践

| 标题 | 作者 | 年份 | 主题 | 简介 |
|------|------|------|------|------|
| Test-Driven Development for Embedded C | James Grenning | 2011 | TDD | 嵌入式C测试驱动开发 |
| Pro Git (2nd Edition) | Scott Chacon | 2014 | Git版本控制 | Git权威教程 |
| 《嵌入式系统测试》 | 多位作者 | 2021 | 系统测试 | 嵌入式系统测试方法论 |
| Continuous Integration for Embedded | Various | 2022 | CI/CD | 嵌入式CI/CD最佳实践 |

## 十、中文推荐书籍

| 书名 | 作者 | 出版社 | 主题 |
|------|------|--------|------|
| 《C Primer Plus》 | Stephen Prata | 人民邮电出版社 | C语言入门经典 |
| 《STM32库开发实战指南》 | 刘火良 | 机械工业出版社 | STM32入门 |
| 《FreeRTOS源码详解》 | 刘火良 | 机械工业出版社 | RTOS深入 |
| 《嵌入式系统设计与实践》 | Elecia White | 机械工业出版社 | 系统设计 |
| 《ARM Cortex-M3权威指南》 | 宋岩（译） | 北京航空航天大学出版社 | ARM架构 |
| 《RISC-V架构与编程》 | 多位作者 | 电子工业出版社 | RISC-V入门 |
| 《模拟电子技术基础》 | 童诗白 | 高等教育出版社 | 模拟电路 |
| 《数字电子技术基础》 | 阎石 | 高等教育出版社 | 数字电路 |

## 十一、在线资源

| 资源 | 链接 | 说明 |
|------|------|------|
| ST官方文档 | st.com | STM32参考手册、数据手册 |
| 正点原子 | openedv.com | STM32视频教程和文档 |
| 野火电子 | firebbs.cn | STM32系列教程 |
| 江协科技 | B站 | 51/STM32视频教程 |
| RT-Thread文档 | rt-thread.org | RT-Thread官方文档 |
| FreeRTOS文档 | freertos.org | FreeRTOS官方文档 |
| ESP-IDF文档 | docs.espressif.com | ESP32官方文档 |
| PX4文档 | docs.px4.io | PX4飞控文档 |
| Betaflight文档 | betaflight.com | Betaflight飞控文档 |
| RISC-V基金会 | riscv.org | RISC-V规范文档 |

---

## 使用建议

1. **入门阶段**：先读中文书籍建立基础，推荐《C Primer Plus》+《STM32库开发实战指南》
2. **中级阶段**：精读官方参考手册，理解寄存器级操作
3. **高级阶段**：阅读RTOS源码、飞控算法论文
4. **持续学习**：关注ST官网更新、RISC-V生态发展
