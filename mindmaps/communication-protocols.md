# 通信协议全景对比图

```mermaid
mindmap
  root((通信协议))
    串行有线协议
      UART
        全双工异步
        2线 TX/RX
        波特率常用115200
        无需时钟线
        简单可靠
        适用: 调试/串口通信/GPS
      SPI
        全双工同步
        4线 SCK/MISO/MOSI/CS
        高速可达50MHz
        主从模式
        多从机需CS线
        适用: Flash/OLED/高速ADC
      I2C
        半双工同步
        2线 SDA/SCL
        速率100K/400K/3.4M
        7/10位地址
        多主机仲裁
        适用: 传感器/EEPROM/OLED
      单总线OneWire
        半双工异步
        1线数据
        ROM寻址
        CRC校验
        适用: DS18B20温度传感器
    工业总线协议
      CAN
        多主总线
        2线 CAN_H/CAN_L
        最高1Mbps
        非破坏性仲裁
        CRC校验
        错误检测强
        适用: 汽车/工业/无人机
      CAN FD
        CAN升级版
        更高带宽
        64字节数据帧
        8Mbps数据段
        向后兼容CAN
        适用: 汽车以太网替代
      RS485
        差分信号
        2线半双工
        最远1200米
        多点总线
        抗干扰强
        适用: 工业现场总线
      Modbus
        应用层协议
        RTU/ASCII/TCP模式
        主从架构
        功能码读写
        CRC校验
        适用: 工业设备通信
    USB协议
      USB 2.0
        4线
        低速1.5Mbps
        全速12Mbps
        高速480Mbps
        主从架构
        热插拔
      USB类
        HID 人机接口
        MSC 大容量存储
        CDC 虚拟串口
        Audio 音频
        Video 视频
      USB on-the-Go
        OTG双角色
        设备/主机切换
        Mini/Micro USB
        Type-C新标准
    无线协议
      WiFi
        2.4/5GHz频段
        高带宽
        高功耗
        需要AP接入点
        协议: 802.11 b/g/n/ac
        适用: IoT/智能家居/视频
      BLE蓝牙低功耗
        2.4GHz频段
        低功耗
        短距离10-100米
        广播/连接模式
        GATT服务
        适用: 可穿戴/手机交互
      经典蓝牙
        2.4GHz频段
        高带宽
        音频传输
        SPP串口
        功耗较高
        适用: 音频/数据传输
      LoRa
        Sub-GHz频段
        远距离1-15km
        超低功耗
        低速率
        扩频技术
        适用: 农业/环境监测/远距
      Zigbee
        2.4GHz频段
        Mesh自组网
        低功耗
        中等速率
        100+节点
        适用: 智能家居/楼宇
      Sub-GHz
        433/868/915MHz
        穿透性好
        低功耗
        速率较低
        适用: 远距离低速通信
      NB-IoT
        蜂窝频段
        广覆盖
        大连接
        低功耗
        适用: 智慧城市/抄表
      4G/5G
        蜂窝频段
        高带宽
        广覆盖
        高功耗
        适用: 远程监控/视频
    应用层协议
      MQTT
        发布/订阅模型
        3种QoS等级
        轻量级
        适合IoT
        Broker中转
        适用: 云平台/传感器上报
      CoAP
        请求/响应模型
        UDP传输
        资源受限设备
        观察模式
        DTLS安全
        适用: 6LoWPAN/受限网络
      HTTP/REST
        请求/响应模型
        TCP传输
        JSON数据格式
        通用Web API
        适用: 云平台交互
      LwM2M
        设备管理协议
        CoAP传输
        对象/资源模型
        OTA升级
        适用: 设备管理平台
      自定义协议
        帧头+数据+校验
        灵活高效
        需自行实现
        适用: 专用系统
    协议选型指南
      短距离高速
        SPI首选
        I2C低速外设
        UART调试串口
      远距离通信
        LoRa 1-15km
        NB-IoT 广覆盖
        4G/5G 高带宽
      低功耗场景
        BLE首选
        LoRa次选
        Zigbee mesh网络
      工业场景
        CAN总线
        RS485+Modbus
        工业以太网
      云平台对接
        MQTT首选
        HTTP RESTful
        CoAP受限设备
```

## MCU常用通信接口速率对比

| 接口 | 速率 | 距离 | 线数 | 双工 | 典型应用 |
|------|------|------|------|------|----------|
| UART | 115.2Kbps~10Mbps | <15m | 2 | 全双工 | 调试、GPS、蓝牙模块 |
| SPI | 10~50Mbps | <1m | 4 | 全双工 | Flash、OLED、高速ADC |
| I2C | 100K~3.4Mbps | <1m | 2 | 半双工 | 传感器、EEPROM |
| CAN | 1Mbps | <1km | 2 | 半双工 | 汽车、工业、飞控 |
| USB 2.0 FS | 12Mbps | <5m | 4 | 半双工 | 虚拟串口、存储 |
| USB 2.0 HS | 480Mbps | <5m | 4 | 半双工 | 高速数据传输 |
| BLE | 1~2Mbps | <100m | 无线 | 半双工 | 可穿戴、手机交互 |
| WiFi | 11~600Mbps | <100m | 无线 | 全双工 | IoT、视频、数据传输 |
| LoRa | 0.3~50Kbps | <15km | 无线 | 半双工 | 远距离低速监测 |
