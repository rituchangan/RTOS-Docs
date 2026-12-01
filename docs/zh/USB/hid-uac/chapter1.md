# 第1章 总览：HID 与 UAC 在 USB 中的位置

本章建立整体地图：Class 如何标识、Host 如何绑驱动、两类设备各解决什么问题、传输选型差异，以及 FS/HS 对设计意味着什么。细节描述符与请求在后续章展开。

---

## 1.1 Class / SubClass / Protocol 如何标识

USB 用接口描述符中的三个字段声明“我是哪一类功能”（设备级 `bDeviceClass` 也可声明，但 HID/UAC 几乎总在**接口级**声明）。

### HID

| 字段 | 典型值 | 含义 |
|------|--------|------|
| `bInterfaceClass` | `0x03` | HID |
| `bInterfaceSubClass` | `0x00` / `0x01` | 无子类 / **Boot Interface** |
| `bInterfaceProtocol` | `0x00` / `0x01` / `0x02` | None / **Keyboard** / **Mouse** |

> **规范**：HID 1.11 §4.1–4.3。Boot Protocol 主要用于 BIOS/UEFI 等最小化主机；完整功能走 Report Protocol + Report Descriptor。

### Audio（UAC）

| 字段 | 典型值 | 含义 |
|------|--------|------|
| `bInterfaceClass` | `0x01` | Audio |
| `bInterfaceSubClass` | `0x01` | **AudioControl（AC）** |
| | `0x02` | **AudioStreaming（AS）** |
| | `0x03` | MIDIStreaming（本文不展开） |
| `bInterfaceProtocol` | UAC1 常为 `0x00` | UAC2 使用协议码区分（见第5章对照） |

一个扬声器设备通常至少包含：

1. **一个 AC 接口**（无数据端点或仅可选中断状态端点）：描述拓扑  
2. **一个或多个 AS 接口**：真正承载 Isochronous 音频数据  

复合设备还常用 **IAD（Interface Association Descriptor）** 把 AC+AS 绑成一个 Audio Function（见第5章）。

### 和枚举的衔接点

Host 在 `SET_CONFIGURATION` 成功后，根据接口 Class/SubClass/Protocol（以及 HID 的 Report Descriptor、UAC 的 AC 拓扑）决定加载哪个**类驱动**。VID/PID 可用于厂商驱动覆盖，但标准 HID/UAC 设备通常走类驱动。

---

## 1.2 枚举完成后 Host 如何绑定驱动

```
SET_CONFIGURATION(n) 成功
        │
        ▼
遍历每个 Interface
        │
        ├─ Class=0x03 ──▶ HID 驱动
        │       │
        │       ├─ GET_DESCRIPTOR(HID Report)  @ Interface
        │       ├─ 解析 Report Descriptor → 创建 Input/Output/Feature
        │       └─ 提交 Interrupt IN URB（按 bInterval 轮询）
        │
        └─ Class=0x01 ──▶ Audio 驱动
                │
                ├─ 解析 AC 类描述符 → 建立 Terminal/Unit 图
                ├─ 解析 AS Alt Settings → 得知格式/端点/带宽
                ├─ 默认停在 AS Alt Setting 0（零带宽）
                └─ 应用开流时：SET_INTERFACE(alt≠0) + 采样率等请求 + ISO URB
```

### Host 策略差异（非规范唯一要求）

| 项目 | 常见行为 |
|------|----------|
| HID Report 读取 | 配置后立刻 `GET_DESCRIPTOR(Report)`；失败则设备“枚举成功但不能用” |
| HID Idle | 部分栈会 `SET_IDLE`；设备应实现或合理 STALL |
| UAC 开流 | 应用打开设备节点后才 `SET_INTERFACE`；插入时往往保持静默 |
| 采样率 | UAC1 常对 Endpoint 发 `SET_CUR(Sampling Frequency)`；以 Host 栈为准 |

---

## 1.3 各自解决什么问题？

| | **HID** | **UAC** |
|--|---------|---------|
| **核心问题** | 人机交互事件、控制参数的结构化上报/下发 | 连续采样流的实时搬运（播放/录音） |
| **数据形态** | 短包、结构化 Report，可偶发 | 周期性 PCM（或压缩）采样块，必须连续 |
| **典型设备** | 键鼠、触摸、游戏手柄、自定义 Vendor HID、UPS HID | USB 声卡、耳机、音箱、会议麦、USB DAC |
| **延迟敏感** | 关注轮询间隔（如 1~8 ms） | 关注帧/微帧连续投递与缓冲欠载 |
| **描述符重点** | Report Descriptor（语义） | AC 拓扑 + AS 格式 + ISO 端点 |

**自定义控制通道**：很多工控/调试设备用 **Vendor HID**（Usage Page 0xFF00..）代替私有 Bulk 协议，以便免驱访问（操作系统提供通用 HID API）。这不等于适合传音频。

---

## 1.4 传输类型选择的核心差异

| 传输类型 | HID 典型用法 | UAC 典型用法 |
|----------|--------------|--------------|
| **Control** | 类请求：`GET/SET_REPORT`、`GET/SET_IDLE`、`GET/SET_PROTOCOL`；取 Report Descriptor | 类请求：采样率、Mute/Volume；以及标准 `SET_INTERFACE` |
| **Interrupt** | **主数据通道**：Input Report（IN），可选 Output Report（OUT） | AC 可选 Interrupt IN 状态端点（较少作为音频主路径） |
| **Isochronous** | 不用于标准 HID 数据 | **主数据通道**：AS 流 Endpoint |
| **Bulk** | 标准 HID 不用 | 标准 UAC PCM 流不用（部分厂商私有方案除外，非本文范围） |

记忆口诀：

- **HID = 结构化短报文 + 保证投递（Interrupt，可 NAK 重试）**  
- **UAC = 连续实时流 + 准时投递（Isochronous，超时即丢，不重试）**

这也是“不要用 HID 传音频、不要用 UAC 传可靠控制命令”的根本原因（第8章对照表会再强调）。

---

## 1.5 FS 与 HS 对两类设备意味着什么

### 共同背景

| | Full-Speed | High-Speed |
|--|------------|------------|
| 信号速率 | 12 Mbps | 480 Mbps |
| 时间节拍 | **1 ms 帧** + SOF | **125 μs 微帧** + 微帧 SOF |
| 枚举 | 逻辑步骤相同 | Reset 期间 Chirp 升速（见枚举教程） |

### 对 HID

| 维度 | FS | HS |
|------|----|----|
| Interrupt `bInterval` 含义 | 直接 = 轮询间隔（ms） | `2^(bInterval-1)` 个微帧 |
| 例：想要约 1 ms 轮询 | `bInterval=1` | `bInterval=4` → 2^3=8 微帧=1 ms |
| `wMaxPacketSize` 上限 | 64 | 1024（另可有高带宽倍数，HID 少用） |
| 延迟 | 受 1 ms 帧量化 | 可低至 125 μs 量级（再受主机调度影响） |
| 实现复杂度 | 低，教学与多数键鼠足够 | 需搞清间隔编码，避免“写成 1 却变成 125 μs” |

### 对 UAC

| 维度 | FS | HS |
|------|----|----|
| 每周期时长 | 1 ms | 125 μs |
| 48 kHz / 16-bit / 立体声 | **192 字节/帧** | 平均 **24 字节/微帧** |
| 包长压力 | 高采样率/多声道易逼近 FS ISO 上限 | 带宽充裕，但仍受端点 MPS 与主机调度限制 |
| 同步/反馈 | 同样需要处理时钟漂移 | 微帧更密，缓冲与反馈系数要按 8 kHz 节拍设计 |
| 实现复杂度 | 中等 | 更高：微帧 ISR/DMA、高带宽、反馈端点时序 |

### 选型建议（工程）

- **键鼠、自定义 HID 控制**：FS 通常足够；要亚毫秒级再考虑 HS。  
- **耳机/立体声 48 kHz**：FS 可做；多声道高采样率或同时播放+录音，优先 HS。  
- **同一固件双速**：描述符中的 `bInterval`、ISO 包长表必须按**实际工作速度**提供正确值（或提供两套配置），不能把 FS 数值原样用于 HS。

---

## 1.6 本章易混点

| 概念 | 澄清 |
|------|------|
| 设备 Class vs 接口 Class | HID/UAC 看**接口**三元组；`bDeviceClass=0x00` 很常见 |
| 枚举成功 vs 类功能可用 | 枚举到 Configured 只是前提；HID 还要 Report Descriptor，UAC 还要成功开流 |
| Interrupt vs Isochronous | 前者可重试、适合事件；后者不重试、适合连续媒体 |
| UAC1 vs UAC2 | 都是 Audio Class；拓扑与时钟/请求模型不同（第5章） |

## 1.7 小结

- HID 用 Class `0x03` + Report 语义；UAC 用 Class `0x01` 的 AC/AS 分工。  
- Host 在配置后按接口绑定类驱动；HID 立即取 Report，UAC 往往延迟到开流。  
- 传输选型由数据形态决定：事件→Interrupt，连续采样→Isochronous。  
- FS/HS 差异集中在**时间量子、`bInterval` 编码、包长与带宽**——后续每章都会对照。

下一章进入 HID 的设备模型与描述符字节级拆解：[第2章 HID 架构与描述符](./chapter2.md)
