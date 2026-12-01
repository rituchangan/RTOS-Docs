# 第5章 UAC 架构与描述符（UAC1 为主）

**版本约定回顾**：本章以 **UAC1（USB Audio Class 1.0）** 讲透最小可运行播放拓扑；文末专节对照 **UAC2**。MIDI 不展开。

---

## 5.1 UAC1 解决什么问题？

把 USB 设备描述成一条**音频信号通路**：

- 哪里进（Input Terminal：USB 流 / 麦克风）  
- 哪里出（Output Terminal：扬声器 / USB 上传）  
- 中间经过哪些处理（Feature Unit：Mute/Volume 等）  
- 用什么格式、在哪个 Isochronous 端点上搬样

Host 的 Audio 驱动根据 AC 描述符建图，根据 AS 的 Alternate Setting 选择格式并开流。

---

## 5.2 Audio Control vs Audio Streaming

| 接口 | SubClass | 作用 | 端点 |
|------|----------|------|------|
| **AC** | `0x01` | 拓扑与控制（Terminal/Unit） | 通常无数据 EP；可选 Interrupt IN 状态 |
| **AS** | `0x02` | 承载采样数据 | **Isochronous** OUT（播放）或 IN（录音）；可选同步反馈 EP |

```
        ┌─────────────────────────────────────────┐
        │ Audio Function（常用 IAD 绑定）            │
        │  ┌──────────────┐  ┌──────────────────┐ │
        │  │ AC Interface │  │ AS Interface(s)  │ │
        │  │ Terminals/   │  │ Alt0: 零带宽      │ │
        │  │ Feature Unit │  │ Alt1: 48k/16bit… │ │
        │  └──────────────┘  └──────────────────┘ │
        └─────────────────────────────────────────┘
```

---

## 5.3 UAC1 拓扑核心对象

| 对象 | 含义 |
|------|------|
| **Input Terminal (IT)** | 信号进入音频功能的点（如 USB OUT 流、麦克风） |
| **Output Terminal (OT)** | 信号离开的点（如扬声器、USB IN 流） |
| **Feature Unit (FU)** | Mute、Volume、Bass 等可控特性 |
| **Mixer / Selector / Processing…** | 更复杂拓扑（本文最小例不使用） |

播放扬声器最小链：

```
IT(USB Streaming) → FU(Mute/Volume) → OT(Speaker)
         ↑
   AS OUT Isochronous 把 Host 样本送入 IT
```

> **规范**：UAC1 《USB Device Class Definition for Audio Devices》1.0，Terminal/Unit 描述符见该文档 Class-Specific 章节。

---

## 5.4 为何必须用 Isochronous？

- 音频需要**固定平均速率**的连续样本，允许偶发丢包，不能接受无限重传带来的抖动。  
- Isochronous 在每帧/微帧有带宽预约，**不重试**，适合媒体流。  
- Interrupt/Bulk 的重试与调度模型不适合作为主 PCM 通道（厂商私有方案除外）。

---

## 5.5 IAD（复合/关联）

当一个配置里 AC+AS 需要作为同一功能呈现时，使用 **Interface Association Descriptor**（USB ECN / USB 2.0 工程常见做法）：

```text
08 0B 00 02 01 01 00 00
```

| 字段 | 例值 | 含义 |
|------|------|------|
| bLength | `08` | |
| bDescriptorType | `0B` | IAD |
| bFirstInterface | `00` | 从接口 0 起 |
| bInterfaceCount | `02` | AC+AS 共 2 个 |
| bFunctionClass | `01` | Audio |
| bFunctionSubClass | `01` | Audio Control（功能级常见写法） |
| bFunctionProtocol | `00` | UAC1 |
| iFunction | `00` | |

> IAD 布局以 USB IAD ECN 为准；Windows 对 USB Audio 复合设备通常期望 IAD。

---

## 5.6 最小播放示例：拓扑与描述符字节

### 5.6.1 设计目标

| 项目 | 值 |
|------|-----|
| 方向 | Host→Device 播放（Speaker） |
| 格式 | PCM，16-bit，2 ch，48 kHz |
| 速度示例 | 先给 **FS** 完整集合；HS 对照改 Interval/包长 |
| 接口 | IF0=AC，IF1=AS |
| 端点 | EP1 Iso OUT；本例暂不加反馈 EP（Adaptive/同步策略见第6章） |

每毫秒字节数：

```
48 kHz × 2 ch × 2 bytes = 192 bytes / ms
```

FS：每帧 192 字节 ISO OUT。  
HS：平均每微帧 24 字节（192/8）。

### 5.6.2 配置头 + IAD + AC 接口

```text
09 02 ...                 ; Configuration（wTotalLength 填总和）
08 0B 00 02 01 01 00 00   ; IAD

; ---- AC Interface (Alt 0, 0 endpoint) ----
09 04 00 00 00 01 01 00 00
```

| 接口字段 | 值 | 含义 |
|----------|-----|------|
| bInterfaceNumber | 0 | |
| bNumEndpoints | 0 | 无状态 EP |
| Class/Sub/Prot | 01/01/00 | Audio / AC / UAC1 |

### 5.6.3 AC 类特定描述符（Header + IT + FU + OT）

> 下列字节按 **UAC1** 固定布局填写，并满足：`wTotalLength` = Header + IT + FU + OT 实际总和。量产前仍建议用 USBCV / 操作系统枚举复核控件位图。

**长度核对（本例）：** Header(9) + IT(12) + FU(10) + OT(9) = **40 = `0x0028`**

UAC1 AC Header（`bLength = 8 + bInCollection`；1 个 AS 接口时为 9）：

```text
09 24 01 00 01 28 00 01 01
```

| 字节 | 字段 | 含义 |
|------|------|------|
| `09` | bLength | 8+1=9 |
| `24` | bDescriptorType | CS_INTERFACE |
| `01` | bDescriptorSubtype | HEADER |
| `00 01` | bcdADC | 1.00 |
| `28 00` | wTotalLength | **0x0028**（整段 AC 类描述符） |
| `01` | bInCollection | 1 个 AS 接口 |
| `01` | baInterfaceNr[0] | AS 接口号 = 1 |

Input Terminal（USB Streaming → 进入功能，12 字节）：

```text
0C 24 02 01 01 01 00 02 03 00 00 00
```

| 偏移 | 字段 | 值 | 含义 |
|------|------|-----|------|
| 0 | bLength | `0C` | 12 |
| 1 | bDescriptorType | `24` | CS_INTERFACE |
| 2 | bDescriptorSubtype | `02` | INPUT_TERMINAL |
| 3 | bTerminalID | `01` | |
| 4-5 | wTerminalType | `01 01` | `0x0101` USB Streaming |
| 6 | bAssocTerminal | `00` | 无关联 |
| 7 | bNrChannels | `02` | 2 声道 |
| 8-9 | wChannelConfig | `03 00` | 左+右（bit0/1） |
| 10 | iChannelNames | `00` | |
| 11 | iTerminal | `00` | |

Feature Unit（ID=2，Source=IT1；立体声时 `bLength=7+(2+1)×bControlSize`）：

```text
0A 24 06 02 01 01 03 03 03 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bLength | `0A` | 10 |
| Subtype | `06` | FEATURE_UNIT |
| bUnitID | `02` | |
| bSourceID | `01` | 来自 IT1 |
| bControlSize | `01` | 每通道 1 字节控件位图 |
| bmaControls(0) | `03` | Master：Mute(bit0)+Volume(bit1) |
| bmaControls(1..2) | `03 03` | 左/右同样 Mute+Volume |
| iFeature | `00` | |

> 控件位定义以 **UAC1 Feature Unit** 表为准；上例取 Mute+Volume 以便后面演示 `SET_CUR`。

Output Terminal（Speaker，Source=FU2，9 字节）：

```text
09 24 03 03 01 03 00 02 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| Subtype | `03` | OUTPUT_TERMINAL |
| bTerminalID | `03` | |
| wTerminalType | `01 03` | `0x0301` Speaker |
| bAssocTerminal | `00` | |
| bSourceID | `02` | 来自 Feature Unit |
| iTerminal | `00` | |

**AC 类描述符连续十六进制（40 字节）：**

```text
09 24 01 00 01 28 00 01 01
0C 24 02 01 01 01 00 02 03 00 00 00
0A 24 06 02 01 01 03 03 03 00
09 24 03 03 01 03 00 02 00
```

### 5.6.4 AS 接口：Alt 0（零带宽）与 Alt 1（开流）

```text
; AS Alt 0 — 零带宽，无端点
09 04 01 00 00 01 02 00 00

; AS Alt 1 — 1 个 Iso OUT
09 04 01 01 01 01 02 00 00
```

AS General（类特定，跟在 Alt1 的 Interface 后）：

```text
07 24 01 01 01 01 00
```

| 字段 | 含义 |
|------|------|
| Subtype | AS_GENERAL |
| bTerminalLink | `01` 链到 IT1 |
| bDelay | 1（帧延迟，语义见规范） |
| wFormatTag | `0x0001` PCM |

Type I Format Type：

```text
0B 24 02 01 02 02 10 01 80 BB 00
```

| 字段 | 例值 | 含义 |
|------|------|------|
| bFormatType | `0x01` | Type I |
| bNrChannels | 2 | |
| bSubframeSize | 2 | |
| bBitResolution | 16 | |
| bSamFreqType | 1 | 1 种采样率 |
| tSamFreq | `80 BB 00` | **48000** = 0x00BB80（3 字节小端） |

### 5.6.5 Endpoint + CS Endpoint（FS）

标准 Iso Endpoint（Audio 数据端点常用 **9** 字节形式，含 `bRefresh` / `bSynchAddress`）：

```text
09 05 01 09 C0 00 01 00 00
```

| 偏移 | 字段 | 值 | 含义 |
|------|------|-----|------|
| 0 | bLength | `09` | |
| 1 | bDescriptorType | `05` | ENDPOINT |
| 2 | bEndpointAddress | `01` | EP1 OUT |
| 3 | bmAttributes | `09` | Iso + **Adaptive**（bit1..0=01，bit3..2=10） |
| 4-5 | wMaxPacketSize | `C0 00` | **192** |
| 6 | bInterval | `01` | FS：每帧 1 次 |
| 7 | bRefresh | `00` | 无反馈时常用 0 |
| 8 | bSynchAddress | `00` | 无显式反馈 EP；Async 时应填反馈 EP 地址 |

> 字段细节以 USB 2.0 §9.6.6 与 UAC1 为准。HS 下同一 48 kHz 立体声 16-bit 应将 MPS 改为微帧峰值（如 `0x0018`=24），`bInterval` 按 USB 2.0 HS Iso 编码（常为 `01`=每微帧），**不可**继续写 192。

类特定 AS Endpoint：

```text
07 25 01 01 01 00 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bLength | `07` | |
| bDescriptorType | `25` | CS_ENDPOINT |
| bDescriptorSubtype | `01` | EP_GENERAL |
| bmAttributes | `01` | bit0=1 → 支持 **Sampling Frequency** 控制（以便 `SET_CUR`） |
| bLockDelayUnits / wLockDelay | `01 00 00` | 锁延时语义见 UAC1；可为 0 |

### 5.6.5b 本例 AS Alt1 相关描述符连续片段（便于对照抓包）

```text
09 04 01 01 01 01 02 00 00          ; AS IF1 Alt1, 1 EP
07 24 01 01 01 01 00                ; AS_GENERAL → IT1, PCM
0B 24 02 01 02 02 10 01 80 BB 00    ; Type I: 2ch 16bit 48k
09 05 01 09 C0 00 01 00 00          ; EP1 OUT Iso Adaptive MPS=192
07 25 01 01 01 00 00                ; CS_EP: Sampling Freq capable
```

### 5.6.6 从描述符推导帧大小

```
bytes_per_sample_frame = bNrChannels × bSubframeSize
                       = 2 × 2 = 4

samples_per_1ms @ 48k = 48
bytes_per_FS_frame    = 48 × 4 = 192   → wMaxPacketSize ≥ 192

@ HS 125μs: samples ≈ 48/8 = 6
bytes_per_uframe      = 6 × 4 = 24
```

44.1 kHz 在 1 ms 边界上不是整数：会出现 44/45 样本交替，**MPS 需按最大包**预留（如 45×4=180）。

---

## 5.7 HS 下同一拓扑要改什么？

| 项目 | FS | HS |
|------|----|----|
| 设备速度/枚举 | FS 上拉 | Chirp 后 HS |
| ISO `bInterval` | 1（每帧） | 常为 1（每微帧）；编码规则见 USB 2.0（HS 同步端点间隔亦为 2^(bInterval-1) 微帧，**以 USB 2.0 §9.6.6 为准**） |
| `wMaxPacketSize` | ≥192（48k 立体声 16-bit） | 按微帧最大包；可更小平均包但 MPS 取上限 |
| 带宽申请 | 每 1 ms 192 B | 每 125 μs 预约；总吞吐更高余量 |
| 反馈 EP 数据 | 帧周期解释 | 按微帧反馈格式解释（第6章） |

**不要**只改 PHY 速度而照搬 FS 的 192 字节/微帧——那会放大 8 倍速率导致严重错误。应按采样率重新计算每微帧字节数。

---

## 5.8 可选：录音（Microphone）最小对照

```
IT(Microphone) → FU → OT(USB Streaming)
AS IN Isochronous ← Device 把样本发给 Host
```

描述符对称：AS 的 Endpoint 改为 IN（如 `0x81`），Terminal 类型改为麦克风 / USB Streaming OUT Terminal。开流同样用 Alt Setting。

---

## 5.9 UAC2 差异专节（对照，不展开实现）

| 维度 | UAC1 | UAC2 |
|------|------|------|
| 协议标识 | 接口 Protocol 常 0 | 使用 UAC2 协议码（见 UAC2 规范） |
| 时钟 | 采样率多挂在 Endpoint/FU 控制 | 引入 **Clock Source / Clock Selector** 等实体 |
| 描述符 | AC Header + IT/OT/FU… | 布局与子类型扩展，wTotalLength 规则更复杂 |
| 采样率请求 | 常 `SET_CUR` 到 Endpoint Frequency | 针对 Clock Entity 的 Controllers |
| 主机支持 | 极广泛 | Win10+ /现代 Linux 良好；嵌入式 Host 需确认 |
| MCU 固件 | 资料与例程多 | 更强能力，学习曲线陡 |

迁移建议：先用 UAC1 打通 ISO 与缓冲；再按 UAC2 规范重写 AC 拓扑与时钟请求。

> **规范名称**：*USB Device Class Definition for Audio Devices* Release 1.0；*USB Device Class Definition for Audio Devices* Release 2.0。细节以对应版本章节为准。

---

## 5.10 小结

- UAC1：AC 描述拓扑，AS 用 Alt Setting 承载 ISO 流。  
- 最小播放：USB Streaming IT → Feature → Speaker OT，外加 PCM Format + Iso OUT。  
- 由声道、位深、采样率推导每（微）帧字节数，并写入 `wMaxPacketSize`。  
- HS 必须重算包长与间隔，不能照搬 FS 数值。  
- UAC2 核心增量是时钟实体与请求模型——本文仅对照。

下一章讲开流请求、同步类型、反馈与 FS/HS 带宽：[第6章 UAC 流控与 Isochronous](./chapter6.md)
