# RTOS 入门概念

> 预计阅读：15 分钟 | 前置知识：STM32 基础、C 语言函数指针

---

## 1 为什么需要 RTOS

### 1.1 裸机开发的局限

在裸机（Bare-Metal）开发中，程序通常采用"超级循环"架构：

```c
/* 裸机主循环 */
int main(void)
{
    while (1)
    {
        ReadSensors();      // 10ms
        ProcessData();       // 5ms
        UpdateDisplay();     // 20ms
        SendTelemetry();     // 15ms
        CheckButton();       // 1ms
        // 总循环时间: ~51ms
        // 问题: 任何任务阻塞都会影响其他任务
    }
}
```

**裸机开发的问题：**

| 问题 | 说明 |
|------|------|
| 任务耦合 | 一个任务阻塞，所有任务都受影响 |
| 实时性差 | 无法保证关键任务的响应时间 |
| 代码膨胀 | 所有功能在一个循环中，难以维护 |
| 定时困难 | 多个任务需要不同周期时，实现复杂 |
| 阻塞函数 | 使用 HAL_Delay 会阻塞整个系统 |

### 1.2 RTOS vs 裸机

```mermaid
graph TD
    subgraph 裸机架构
        BL_MAIN["main() 超级循环"] --> BL_TASK1["任务1: 传感器读取"]
        BL_MAIN --> BL_TASK2["任务2: 数据处理"]
        BL_MAIN --> BL_TASK3["任务3: 显示更新"]
        BL_MAIN --> BL_TASK4["任务4: 通信发送"]
        Note1["串行执行<br/>一个阻塞全阻塞"]
    end

    subgraph RTOS 架构
        RT_SCHED["RTOS 调度器"]
        RT_TASK1["任务1: 传感器\n优先级高"]
        RT_TASK2["任务2: 数据处理\n优先级中"]
        RT_TASK3["任务3: 显示\n优先级低"]
        RT_TASK4["任务4: 通信\n优先级中"]
        RT_SCHED --> RT_TASK1
        RT_SCHED --> RT_TASK2
        RT_SCHED --> RT_TASK3
        RT_SCHED --> RT_TASK4
        Note2["抢占式调度<br/>独立栈空间<br/>并发执行"]
    end
```

## 2 RTOS 核心概念

### 2.1 任务 (Task)

任务是 RTOS 的基本执行单元，每个任务拥有独立的：

```
任务 = 代码 + 数据 + 栈 + 状态

┌─────────────────────────┐
│ 任务控制块 (TCB)          │
├─────────────────────────┤
│ 任务函数指针               │
│ 任务参数                   │
│ 栈顶指针 (SP)              │
│ 栈大小                     │
│ 优先级                     │
│ 当前状态                   │ ← Ready/Running/Blocked/Suspended
│ 链表指针                   │
└─────────────────────────┘
```

### 2.2 调度器 (Scheduler)

调度器决定哪个任务获得 CPU 执行权。

| 调度策略 | 说明 | 适用场景 |
|---------|------|---------|
| 抢占式 | 高优先级任务可打断低优先级任务 | 实时系统 (最常用) |
| 时间片轮转 | 同优先级任务轮流执行 | 通用计算 |
| 协作式 | 任务主动让出 CPU | 简单系统 |

### 2.3 任务状态机

```mermaid
stateDiagram-v2
    [*] --> Ready: xTaskCreate()
    Ready --> Running: 被调度器选中
    Running --> Ready: 被更高优先级抢占\n时间片用完
    Running --> Blocked: vTaskDelay()\n等待信号量\n等待队列
    Blocked --> Ready: 延时到期\n信号量释放\n队列有数据
    Running --> Suspended: vTaskSuspend()
    Suspended --> Ready: vTaskResume()
    Running --> [*]: vTaskDelete()
```

### 2.4 任务间通信 (IPC)

| IPC 机制 | 用途 | 特点 |
|---------|------|------|
| 队列 (Queue) | 任务间传递数据 | 可设置深度，支持超时 |
| 信号量 (Semaphore) | 同步与资源管理 | 二值/计数型 |
| 互斥锁 (Mutex) | 保护共享资源 | 支持优先级继承 |
| 事件标志组 (Event Group) | 多条件同步 | 支持 AND/OR 等待 |
| 任务通知 (Task Notify) | 轻量级同步 | 最快，但每个任务只有一个值 |

### 2.5 内存管理

```
RTOS 内存分配策略:
  ┌─────────────────────────────────────┐
  │          系统堆 (Heap)               │
  ├─────────────────────────────────────┤
  │ pvPortMalloc() / vPortFree()        │
  │                                     │
  │ heap_1: 只分配不释放 (最简单)         │
  │ heap_2: 分配+释放, 不合并碎片         │
  │ heap_4: 分配+释放, 合并相邻空闲块     │
  │ heap_5: 跨越多个不连续内存区域        │
  └─────────────────────────────────────┘

  任务栈: 每个任务独立栈空间
  ┌──────────┐
  │ 任务栈    │ ← 栈溢出会导致系统崩溃
  │ 128~1024 │
  │ words    │
  └──────────┘
```

## 3 何时使用 RTOS

### 3.1 适合使用 RTOS 的场景

| 场景 | 原因 |
|------|------|
| 多个任务需要不同周期执行 | 调度器自动管理时间 |
| 有阻塞操作 (等待传感器、网络) | 阻塞时其他任务继续运行 |
| 任务间需要复杂的数据交互 | IPC 机制简化通信 |
| 需要严格的实时性要求 | 抢占式调度保证响应时间 |
| 代码复杂度高，需要模块化 | 任务分离降低耦合 |

### 3.2 不适合使用 RTOS 的场景

| 场景 | 原因 |
|------|------|
| 极简单系统 (LED 闪烁) | RTOS 开销大于收益 |
| 极低 RAM (< 4KB) | 任务栈空间不足 |
| 超低功耗应用 | RTOS tick 中断增加功耗 |
| 极高频率中断处理 | 中断延迟可能增加 |

## 4 主流 RTOS 对比

| RTOS | 内核大小 | 许可证 | 特点 | 适用场景 |
|------|---------|--------|------|---------|
| FreeRTOS | ~6KB | MIT | 最流行，生态最好 | 通用嵌入式 |
| RT-Thread | ~3KB (Nano) | Apache | 国产，组件丰富 | IoT、消费电子 |
| Zephyr | ~10KB | Apache | Linux 基金会支持 | IoT、蓝牙 |
| uC/OS-III | ~6KB | 商业 | 确定性好 | 工业、医疗 |
| LiteOS | ~2KB | BSD | 华为主导 | IoT |

## 5 无人机中的 RTOS

```mermaid
graph TD
    subgraph 飞控 RTOS 任务架构
        SCHED["RTOS 调度器"]
        T_IMU["IMU 任务\n1kHz\n最高优先级"]
        T_PID["PID 控制\n1kHz\n高优先级"]
        T_GPS["GPS 解析\n10Hz\n中优先级"]
        T_TELEM["遥测发送\n5Hz\n中低优先级"]
        T_LOG["数据记录\n10Hz\n低优先级"]
        T_LED["LED 指示\n1Hz\n最低优先级"]
    end

    SCHED --> T_IMU
    SCHED --> T_PID
    SCHED --> T_GPS
    SCHED --> T_TELEM
    SCHED --> T_LOG
    SCHED --> T_LED

    T_IMU -->|"队列: 姿态数据"| T_PID
    T_IMU -->|"队列: 原始数据"| T_LOG
    T_GPS -->|"信号量: 数据就绪"| T_PID
    T_PID -->|"队列: 电机输出"| T_LOG
```

### 5.1 飞控任务优先级设计

| 任务 | 周期 | 优先级 | 栈大小 | 说明 |
|------|------|--------|--------|------|
| IMU 读取 | 1ms | 最高 (6) | 256 words | 不能丢失任何采样 |
| PID 控制 | 1ms | 高 (5) | 256 words | 实时控制 |
| GPS 解析 | 100ms | 中 (3) | 512 words | NMEA 解析较复杂 |
| 遥测发送 | 200ms | 中低 (2) | 256 words | MAVLink 发送 |
| 数据记录 | 100ms | 低 (1) | 256 words | SD 卡写入 |
| LED 指示 | 1000ms | 最低 (0) | 128 words | 状态指示 |

---

## 关键资源

- [FreeRTOS 官方文档](https://www.freertos.org/Documentation/RTOS_book.html)
- [RT-Thread 官方文档](https://www.rt-thread.org/document/site/)
- [Mastering the FreeRTOS Real Time Kernel (电子书)](https://www.freertos.org/Documentation/RTOS_book.html)

## 延伸阅读

- [05-02 FreeRTOS 任务管理](02-FreeRTOS任务管理.md) — FreeRTOS 任务创建与调度
- [05-03 FreeRTOS 同步与通信](03-FreeRTOS同步与通信.md) — IPC 机制详解
- [05-04 RT-Thread 快速入门](04-RT-Thread快速入门.md) — 国产 RTOS 方案

## 思考题

1. 裸机超级循环和 RTOS 多任务架构的主要区别是什么？在什么情况下裸机方案更合适？
2. RTOS 抢占式调度和时间片轮转调度的区别是什么？为什么飞控系统通常使用抢占式调度？
3. 每个 RTOS 任务都需要独立的栈空间，这对于 STM32F103（20KB RAM）有什么限制？

<details>
<summary>参考答案</summary>

1. 裸机超级循环串行执行所有任务，简单直接，没有任务切换开销。RTOS 多任务并发执行，有独立栈空间和优先级调度。裸机更适合：（1）任务简单且无阻塞操作；（2）RAM 极小（<4KB）；（3）对确定性要求极高（中断延迟最小）。RTOS 更适合：任务复杂、有阻塞操作、需要模块化设计。

2. 抢占式调度：高优先级任务就绪时立即打断低优先级任务，保证实时性。时间片轮转：同优先级任务按固定时间片轮流执行。飞控使用抢占式是因为 IMU 采集和 PID 控制是硬实时任务，必须在严格的时间窗口内完成，不能等待低优先级任务（如数据记录）执行完。

3. STM32F103 有 20KB RAM。假设创建 6 个任务，每个任务栈 256 words (1024 bytes)，总计 6KB。加上 RTOS 内核数据结构、IPC 对象等，大约需要 8-10KB。剩余约 10KB 给全局变量和堆。这已经比较紧张，需要精打细算每个任务的栈大小，使用 uxTaskGetStackHighWaterMark() 监控栈使用情况。

</details>
