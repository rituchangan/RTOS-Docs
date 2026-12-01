# 第6章 UAC 流控与 Isochronous（FS/HS）

本章说明音频如何“从静默到出声”：Alternate Setting、采样率/音量类请求、同步类型与反馈，以及 FS/HS 带宽计算。

---

## 6.1 开流主状态机（Host 视角）

```
Configured，AS 停在 Alt 0（零带宽）
        │
        ▼
应用打开声卡 / 选择格式
        │
        ▼
（可选）SET_CUR 采样率、音量、Mute
        │
        ▼
SET_INTERFACE(AS_if, alt=1)   ← 预约 ISO 带宽，使能数据 EP
        │
        ▼
提交 Isochronous OUT/IN 传输（每帧或每微帧）
        │
        ▼
播放/录音中…（可选反馈 EP）
        │
        ▼
SET_INTERFACE(AS_if, alt=0)   ← 停流，释放带宽
```

**规范要点**：零带宽 Alt Setting（通常 `bAlternateSetting=0` 且 `bNumEndpoints=0`）用于闲置；非零 Alt 声明 ISO 端点与格式。切换通过标准请求 **`SET_INTERFACE`**（不是 SET_CONFIGURATION）。

---

## 6.2 SET_INTERFACE / Alternate Setting

### Setup 示例：AS 接口 1 切到 Alt 1

```text
01 0B 01 00 01 00 00 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bmRequestType | `0x01` | OUT, Standard, **Interface** |
| bRequest | `0x0B` | SET_INTERFACE |
| wValue | `0x0001` | Alternate Setting = 1 |
| wIndex | `0x0001` | Interface = 1 |
| wLength | 0 | 无 Data |

停流：

```text
01 0B 00 00 01 00 00 00
```

### Device 行为

| 收到 | 动作 |
|------|------|
| Alt 1 | 配置并打开 ISO EP；启动 I2S/DAC DMA；开始接受/产生样本 |
| Alt 0 | 关闭 ISO EP；停 DMA；回到静默 |

失败时 STALL；Host 可能无法播放。

---

## 6.3 采样率设置（UAC1）

UAC1 常见做法：对 **Endpoint** 发 Class 请求设置 Sampling Frequency（若 CS Endpoint 的 bmAttributes 声明支持）。

### SET_CUR：48 kHz → EP1 OUT

```text
22 01 00 01 01 00 03 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bmRequestType | `0x22` | OUT, Class, **Endpoint** |
| bRequest | `0x01` | SET_CUR |
| wValue | `0x0100` | Sampling Freq Control（高字节选择子，**以 UAC1 为准**） |
| wIndex | `0x0001` | Endpoint `0x01` |
| wLength | 3 | |

Data Stage（3 字节小端）：

```text
80 BB 00          ; 0x00BB80 = 48000
```

### GET_CUR 对称

`bmRequestType=0xA2`，bRequest GET_CUR，返回 3 字节当前采样率。

> UAC1 还定义 SET_MIN/MAX/RES 等；Host 不一定全发。控件选择子与 wValue 编码以 **UAC1 规范 Audio Request** 章节为准。

### UAC2 提醒

采样率通常打到 **Clock Source Entity** 的 Controllers，而不是 UAC1 这种 Endpoint Frequency 模型。见第5章对照；实现时读 UAC2 规范，勿混用请求布局。

---

## 6.4 Mute / Volume（Feature Unit）

对 **Interface** 发 Class 请求，`wIndex` 高字节=Unit ID，低字节=Interface（UAC1 打包方式，**以规范表为准**）。

### SET_CUR Mute（Unit ID=2，静音）

示例性 Setup（字段布局务必对照 UAC1 Feature Unit 控制请求表）：

```text
21 01 00 01 02 00 01 00
```

Data：`01` = Mute on。

### SET_CUR Volume

`wLength=2`，Data 为 1/256 dB 单位的有符号值（UAC1 Volume 语义）。具体范围由 Feature Unit 的 GET_MIN/MAX 决定。

Host 栈策略：有的在开流前设音量，有的在开流后；设备应随时可响应。

---

## 6.5 FS 帧 vs HS 微帧

| | FS | HS |
|--|----|----|
| 节拍 | 1 ms SOF | 125 μs 微帧 SOF |
| 每秒节拍数 | 1000 | 8000 |
| 48 kHz 样本分布 | 每帧 48 样本 | 每微帧平均 6 样本 |
| 44.1 kHz | 44/45 交替每帧 | 更细的分数分布（5/6 等），实现更绕 |

设备 ISO 处理通常挂在 **SOF/微帧中断** 或 DMA 每包完成回调上。

---

## 6.6 同步类型：Async / Adaptive / Sync

Isochronous 端点 `bmAttributes` 的 Synchronization Type（bit3..2）：

| 类型 | 含义 | 播放（OUT 汇）常见选型 |
|------|------|------------------------|
| **Asynchronous** | 设备用自己的采样钟；Host 需按反馈调发送速率 | 高质量 DAC 常用：加 **Explicit Feedback** EP |
| **Adaptive** | 设备从数据流速率锁定本地钟（PLL/插值） | 可无反馈 EP，实现相对简单 |
| **Synchronous** | 与 USB SOF 锁定 | 用 SOF 作时间基准派生采样钟 |

录音（IN 源）对称讨论：Async 源可发数据并提供反馈/隐含反馈等机制——细节见 USB 2.0 与 UAC 同步章节。

**选型建议（MCU）**：

- 入门 / 资源紧：播放用 **Adaptive** 或 **Sync（SOF 时钟）**  
- 独立晶振精品 DAC：Async + Feedback  
- 无论哪种，都必须处理**缓冲欠载/过载**

---

## 6.7 Feedback Endpoint

### 何时需要？

当 OUT 汇声明 **Async**，且需要 **Explicit Feedback** 时：额外提供 Isochronous **IN** 反馈端点，告诉 Host“我消费样本的实际速率”。

### 数据如何解释？

按 **USB 2.0 §5.12.4.2 Explicit Feedback**：

| 速度 | 反馈包长度 | 定点格式 | 数值含义（概念） |
|------|------------|----------|------------------|
| **FS** | **3** 字节 | **10.14**（10 bit 整数 + 14 bit 小数） | 设备希望 Host 在每个 **FS 帧** 发送的平均样本帧数 |
| **HS** | **4** 字节 | **16.16** | 设备希望 Host 在每个 **微帧** 发送的平均样本帧数 |

数值示例（帮助建立直觉；实现仍以规范比特布局打包）：

| 场景 | 理想值（十进制） | 说明 |
|------|------------------|------|
| FS，48 kHz，每帧 48 个 sample-frame | `48.0` | 编码进 10.14 的 3 字节小端 |
| HS，48 kHz，每微帧平均 6 个 sample-frame | `6.0` | 编码进 16.16 的 4 字节小端 |
| 缓冲偏低（欠载风险） | 略 **增大** 反馈值 | 请 Host 稍快供数 |
| 缓冲偏高（过载风险） | 略 **减小** 反馈值 | 请 Host 稍慢供数 |

> 比特级打包（哪些 bit 是整数/小数、字节序）以 USB 2.0 §5.12.4.2 原文为准；不同分析仪显示可能已换算成浮点。

工程要点：

1. 数据 EP 的 `bSynchAddress` 指向反馈 EP 地址；反馈 EP 的刷新周期由 `bRefresh`/`bInterval` 约束（见 USB 2.0 端点描述符）  
2. 按规范周期更新；建议对水位做低通，避免 Host 包长剧烈抖动  
3. 抓包时同时看 ISO OUT 包长变化与 FEEDBACK IN 数值趋势是否同向合理

---

## 6.8 带宽计算

### 通用公式

```
bytes_per_second = SampleRate × Channels × BytesPerSample

FS: bytes_per_frame      = bytes_per_second / 1000
HS: bytes_per_uframe_avg = bytes_per_second / 8000
```

`wMaxPacketSize` ≥ **单次事务最大可能字节数**（含 44.1 k 的峰值包）。

### 对照表（16-bit）

| 配置 | B/s | FS 每帧 | HS 平均每微帧 |
|------|-----|---------|----------------|
| 48k / 2ch | 192000 | 192 | 24 |
| 48k / 1ch | 96000 | 96 | 12 |
| 96k / 2ch | 384000 | 384（FS 吃紧） | 48 |
| 44.1k / 2ch | 176400 | 176.4 → MPS≥180 | 22.05 → 按峰值取整 |

### HS 高带宽端点

USB 2.0 允许 HS Iso 在同一微帧多次事务（高带宽），`wMaxPacketSize` 高位编码事务数。音频多数设计尽量单事务/微帧；多声道高采样率才考虑。**编码以 USB 2.0 §9.6.6 为准**。

### FS vs HS 设计侧重点

| | FS | HS |
|--|----|----|
| 首要风险 | 帧内字节顶满、多接口争用 | 微帧调度、反馈节奏、CPU/DMA 频率×8 |
| 48k 立体声 | 常用、需精算 MPS | 轻松 |
| 96k 多声道 | 可能不可行或无余量 | 更现实 |

---

## 6.9 时钟漂移与缓冲

即使声明 Sync/Adaptive，Host 与 Codec 晶振仍有 ppm 级偏差：

```
长期: 缓冲水位缓慢上涨或下跌
欠载 → 破音/静音插入
过载 → 丢样本/爆音
```

工程手段：

1. 环形缓冲 + 水位监测  
2. Adaptive：微调插值/PLL  
3. Async：更新 Feedback，让 Host 改包长  
4. 轻微采样率微调（软）或通知上层  

纯“FIFO 填满就丢、空了就插 0”能出声，但音质与稳定性差。

---

## 6.10 小结

- 开流核心是 **`SET_INTERFACE` 离开零带宽 Alt**，停流切回 Alt 0。  
- UAC1 采样率常打到 Endpoint；Mute/Volume 打到 Feature Unit。  
- 同步类型决定是否需要 Feedback；FS/HS 反馈与包长解释不同。  
- 先按采样率算清每（微）帧字节，再写 MPS 与缓冲策略。

下一章给出 Device/Host 伪代码、抓包与排障：[第7章 UAC 实现与排障](./chapter7.md)
