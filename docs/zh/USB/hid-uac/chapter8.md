# 第8章 HID vs UAC 对照、总结与自测

---

## 8.1 HID vs UAC 对照表

| 维度 | HID | UAC（UAC1 为主） |
|------|-----|------------------|
| **要解决的问题** | 结构化人机/控制事件 | 连续实时音频采样流 |
| **主传输** | Interrupt IN/OUT | Isochronous OUT/IN |
| **Control 用途** | 类请求 + Feature + 取 Report Desc | 采样率/Mute/Volume + 标准 SET_INTERFACE |
| **Bulk** | 标准不用 | 标准 PCM 不用 |
| **实时性模型** | 轮询周期内尽可达；可 NAK 重试 | 预约带宽；超时不重试，保节奏 |
| **描述符复杂度** | Report Descriptor 语义密 | AC 拓扑 + 多 Alt + Format + CS EP |
| **类请求集合** | GET/SET_REPORT、IDLE、PROTOCOL | SET/GET_CUR 等；FU/EP 控件 |
| **FS 侧重点** | `bInterval` 直接 ms；MPS≤64 | 每帧字节精算；高采样率易顶满 |
| **HS 侧重点** | `bInterval` 指数微帧；防误用 1 | 微帧包长、反馈节奏、DMA×8 |
| **典型坑** | Report 长度/ID、Boot 协议、Interval 编码 | Alt 未切、包长算错、欠载、反馈格式 |
| **不该做的事** | **不该用 HID 传连续音频 PCM**（带宽/实时/语义都不合适） | **不该用 UAC ISO 传必须可靠的控制命令**（会丢且无重试） |
| **合适替代** | 音频→UAC；大吞吐可靠数据→Bulk/厂商类 | 控制→HID Feature / Vendor 请求 / 独立接口 |

---

## 8.2 HID 框架总流程图

```text
SET_CONFIGURATION
        │
        ▼
GET_DESCRIPTOR(Report)  @ Interface   ← 标准请求 0x81/0x06/0x2200
        │
        ▼
（可选）SET_IDLE / SET_PROTOCOL
        │
        ▼
Host 按 bInterval 轮询 Interrupt IN
        │
        ├─ 有 Input Report → DATA → 驱动解码 Usage 字段
        └─ 无数据 → NAK
        │
        ├─ Output：Interrupt OUT 或 SET_REPORT
        └─ Feature：GET/SET_REPORT
```

---

## 8.3 UAC 开流 / 停流状态机图

```text
              ┌────────────┐
              │ AS Alt = 0 │
              │ 零带宽静默  │
              └─────┬──────┘
                    │ SET_INTERFACE(alt≠0)
                    │ (+ 可选 SET_CUR 采样率/音量)
                    ▼
              ┌────────────┐
              │ AS Alt = n │
              │ ISO EP 使能 │
              │ Codec/DMA 开│
              └─────┬──────┘
                    │ 每帧/微帧 ISO DATA
                    │ （可选 Feedback）
                    ▼
              ┌────────────┐
              │  流传输中   │◀── 水位监控 / 欠载过载处理
              └─────┬──────┘
                    │ SET_INTERFACE(0)
                    ▼
              ┌────────────┐
              │ 回到静默   │
              └────────────┘
```

---

## 8.4 FS vs HS 关键参数速查

### HID Interrupt

| 参数 | FS | HS |
|------|----|----|
| `bInterval` 含义 | 帧数（ms） | `2^(bInterval-1)` 微帧 |
| 1 ms 轮询 | `bInterval=1` | `bInterval=4` |
| MPS 常用上限 | 64 | 1024（键鼠仍常 8） |
| 无数据 | NAK | NAK |

### UAC Isochronous（16-bit 立体声示意）

| 参数 | FS | HS |
|------|----|----|
| 时间量子 | 1 ms | 125 μs |
| 48 kHz 包长 | 192 B/帧 | ~24 B/微帧 |
| 开流 | SET_INTERFACE Alt≠0 | 同左 |
| 反馈解释 | FS 反馈格式 | HS 反馈格式（不同） |
| 首要风险 | 帧带宽 | 微帧节奏与 CPU/DMA |

---

## 8.5 标准 / 类请求速查

### HID

| 请求 | bmRequestType | bRequest | 备注 |
|------|---------------|----------|------|
| GET_DESCRIPTOR Report | `0x81` | `0x06` | wValue=`0x2200` |
| GET_REPORT | `0xA1` | `0x01` | wValue=Type\|ID |
| SET_REPORT | `0x21` | `0x09` | |
| GET_IDLE | `0xA1` | `0x02` | |
| SET_IDLE | `0x21` | `0x0A` | |
| GET_PROTOCOL | `0xA1` | `0x03` | |
| SET_PROTOCOL | `0x21` | `0x0B` | |

### UAC1（常用）

| 请求 | bmRequestType | bRequest | 备注 |
|------|---------------|----------|------|
| SET_INTERFACE | `0x01` | `0x0B` | 开/停流 |
| SET_CUR 采样率 | `0x22` | `0x01` | Endpoint，Data=3 字节频点 |
| GET_CUR 采样率 | `0xA2` | `0x81` | UAC1 **GET_CUR=0x81**；返回 3 字节频点 |
| SET_CUR Mute/Volume | `0x21` | `0x01` | Feature Unit；`wIndex` 含 Unit ID |
| GET_CUR Mute/Volume | `0xA1` | `0x81` | Interface + Unit/Control 选择子 |

> UAC1 中 `SET_CUR=0x01`、`GET_CUR=0x81`（以及 MIN/MAX/RES 等）定义在 Audio Requests 章；控件选择子与 `wValue`/`wIndex` 打包方式请对照规范表，上表强调**方向与 Recipient** 的常见形态。

---

## 8.6 最容易混淆的 12 个知识点

1. **HID Report Descriptor 不在配置集合里**——要再 `GET_DESCRIPTOR(0x22)`。  
2. **有 Report ID 就必须在 Interrupt 载荷前加 ID 字节**。  
3. **HS HID `bInterval=1` 是 125 μs，不是 1 ms**。  
4. **Boot Protocol 与 Report Protocol 载荷布局可以不同**，靠 `SET_PROTOCOL` 切换。  
5. **读了 AC/AS 描述符 ≠ 正在播放**——必须 `SET_INTERFACE` 非 0 Alt。  
6. **`SET_CONFIGURATION` 与 `SET_INTERFACE` 不是一回事**。  
7. **UAC1 采样率请求 ≠ UAC2 时钟实体请求**。  
8. **FS 192 B/帧 不能原样当作 HS 每微帧 192 B**。  
9. **Isochronous 不重试**：丢包靠缓冲与同步机制消化，不是靠 ACK 重传。  
10. **Adaptive / Async / Sync 决定时钟与反馈责任方**，不是“音质等级”同义词。  
11. **Feature Report（HID）与 Feature Unit（UAC）完全不是同一概念**。  
12. **NAK 对 HID 是常态；对 ISO 音频则应关注是否根本没开流或缓冲策略错误**。

---

## 8.7 自测题（6 道）

### 题 1（基础）

为什么标准 HID 用 Interrupt，而 UAC 播放用 Isochronous？

<details>
<summary>参考答案</summary>

HID 传的是短小、可偶发的结构化事件，需要较可靠投递，允许 NAK 后重试。UAC 传的是必须按固定平均速率连续到达的采样块，需要带宽预约与稳定时序，不能依赖重传（重传会破坏实时节奏）。因此分别选 Interrupt 与 Isochronous。

</details>

### 题 2（HID / FS·HS）

要在 FS 与 HS 上都实现约 1 ms 的鼠标轮询，两边的 `bInterval` 应各填多少？若两边都填 `1` 会怎样？

<details>
<summary>参考答案</summary>

FS：`bInterval=1` → 1 ms。HS：`bInterval=4` → 2^(4-1)=8 微帧=1 ms。若 HS 也填 1，则变成 125 μs 轮询，负载升高，也可能带来调度/兼容问题。

</details>

### 题 3（HID 描述符）

HID Descriptor 中 `wDescriptorLength=0x0034`，但固件 Report 数组只有 50 字节。Host 侧可能出现什么现象？

<details>
<summary>参考答案</summary>

Host 按 52 字节去取/解析 Report Descriptor，可能读出多余垃圾或解析失步，导致 HID 驱动初始化失败、设备不可用。必须以真实长度同步更新 `wDescriptorLength` 与返回长度。

</details>

### 题 4（UAC 开流）

抓包只有配置与少量控制传输，没有任何 Isochronous DATA，用户却抱怨“没声音”。优先查什么？

<details>
<summary>参考答案</summary>

查是否出现 `SET_INTERFACE(AS, alt≠0)`。没有开流时设备停在零带宽 Alt，不应期待 ISO 音频数据。再查应用是否打开了声卡设备节点、Host 是否因带宽/STALL 开流失败。

</details>

### 题 5（UAC 带宽）

16-bit、2 声道、48 kHz 播放，FS 与 HS 下平均每（微）帧多少字节？`wMaxPacketSize` 至少如何考虑？

<details>
<summary>参考答案</summary>

每秒 48000×2×2=192000 字节。FS：192 字节/帧，MPS≥192。HS：平均 24 字节/微帧，MPS 按实现取≥24（若包长有抖动取峰值）。不能把 192 直接当 HS 每微帧大小。

</details>

### 题 6（综合选型）

产品要：① 按键事件；② 48 kHz 立体声播放；③ 一条可靠的固件升级数据通道。如何用 USB 类/传输划分？为什么不要全塞进 HID？

<details>
<summary>参考答案</summary>

① HID Interrupt（或 Vendor HID）报按键；② UAC Isochronous 播放；③ 固件升级用 Bulk（DFU/厂商接口）保证可靠大块传输。HID 带宽与语义不适合 PCM；ISO 不适合必须可靠的升级数据；混在一个 Report 里会扭曲延迟与丢包模型。

</details>

---

## 8.8 继续学习建议

1. 实机抓一条 HID：从 Report Descriptor 到首次 Input，标注 FS 或 HS 的 Interval。  
2. 实机抓一条 UAC：`SET_CUR` → `SET_INTERFACE` → ISO 包长是否匹配计算。  
3. 精读：HID 1.11 §6–7；UAC1 拓扑与 Audio Requests；USB 2.0 Isochronous & Feedback。  
4. 对照本仓库枚举教程，把“Configured 之后”与类驱动行为接成完整时间线。  

返回目录：[HID 与 UAC 教程首页](./README.md)  
相关：[USB 2.0 枚举深入讲解](/zh/USB/enumeration/)
