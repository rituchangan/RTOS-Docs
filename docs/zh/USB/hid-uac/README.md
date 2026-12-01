# USB HID 与 USB Audio Class（UAC）框架深入讲解

> 面向已具备 USB 枚举与 Control Transfer 基础的嵌入式工程师。以 **USB 2.0** 为主，系统讲解 **HID 1.11** 与 **Audio Class** 在 Full-Speed / High-Speed 下的描述符、类请求、端点传输、固件实现与抓包排障。
>
> 默认读者已学过：[USB 2.0 枚举深入讲解](/zh/USB/enumeration/)。本教程从 **`SET_CONFIGURATION` 之后的 Class 行为** 讲起。

## 版本约定（请先读）

| 主题 | 本文约定 | 理由 |
|------|----------|------|
| **UAC 主版本** | **UAC1（Audio Device Class 1.0）讲透** | MCU 上仍最常见；描述符与采样率请求相对直观；Windows/Linux 原生支持成熟 |
| **UAC2** | 专节对照（Clock Entity、请求模型差异） | 避免一上来被拓扑与时钟实体淹没；需要 UAC2 时按对照表迁移 |
| **HID** | **HID 1.11** | 与 USB 2.0 设备搭配的主流规范 |
| **速度** | **FS + HS 全程对照** | 间隔编码、包长、微帧、带宽算法不同，必须分开记 |
| **USB 3.x** | 仅边界提醒，不展开 | SuperSpeed 传输与枚举机制不同，勿混用概念 |

文中三类信息会明确标注：

- **规范规定**：USB 2.0 / HID 1.11 / UAC1 / UAC2
- **Host 栈策略**：Windows / Linux 等常见行为（非唯一合法做法）
- **实现细节**：具体 MCU UDC、FIFO、DMA、协议栈 API

不确定处标注“以规范为准”，并给出规范名称与章节方向，不做猜测。

## 本教程能帮你做什么

- 独立解析 HID / UAC 的 Interface、类特定描述符与 Report / 音频拓扑
- 看懂枚举后的类请求 Setup 包，并对照抓包
- 正确配置 FS/HS 下 Interrupt / Isochronous 的 `bInterval`、`wMaxPacketSize` 与带宽
- 写出 Device 侧类请求与端点投递的状态机，理解 Host 如何绑定驱动与开流
- 排查 HID 无报告、UAC 无声/爆音/采样率不匹配、反馈异常等典型问题

## 章节目录

| 章节 | 内容 | 重点 |
|------|------|------|
| [第1章 总览](./chapter1.md) | Class 标识、驱动绑定、适用场景、传输选型、FS/HS 含义 | 建立地图 |
| [第2章 HID 架构与描述符](./chapter2.md) | HID 模型、Boot/Report、Report 类型、描述符十六进制拆解 | 读懂 HID 身份证 |
| [第3章 HID 请求与传输](./chapter3.md) | 类请求、Interrupt、Idle、FS/HS 间隔与带宽 | 总线行为 |
| [第4章 HID 实现与排障](./chapter4.md) | Device/Host 伪代码、FS/HS 抓包、常见失败 | 落到工程 |
| [第5章 UAC 架构与描述符](./chapter5.md) | AC/AS、Terminal/Unit、最小 Speaker 拓扑、采样参数推导 | 读懂音频拓扑 |
| [第6章 UAC 流控与 Isochronous](./chapter6.md) | Alt Setting、采样率/音量请求、同步类型、反馈、FS/HS 带宽 | 开流核心 |
| [第7章 UAC 实现与排障](./chapter7.md) | 状态机伪代码、I2S/DMA 衔接、FS/HS 抓包、无声/爆音排查 | 工程落地 |
| [第8章 对照、总结与自测](./chapter8.md) | HID vs UAC 对照表、流程图、速查表、12 易混点、6 道题 | 巩固 |

## 阅读建议

1. 先读第1章，明确“HID 用 Interrupt 报人机事件、UAC 用 Isochronous 送连续采样”这条主线。
2. HID：第2章描述符 → 第3章请求/间隔 → 第4章代码与抓包。
3. UAC：第5章拓扑 → 第6章开流与 ISO → 第7章缓冲/反馈/排障。
4. 第8章对照表建议打印；自测题合上前文独立作答。

## 前置知识

- 已理解 USB 枚举、设备状态、`GET_DESCRIPTOR` / `SET_CONFIGURATION`
- 熟悉 Control Transfer 三阶段与 Setup 八字节
- 了解 Endpoint / Pipe、DATA0/DATA1、ACK/NAK/STALL
- C 语言与中断、DMA 基础（UAC 章会用到）

开始学习：[第1章 总览：HID 与 UAC 在 USB 中的位置](./chapter1.md)
