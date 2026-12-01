# 第3章 HID 类请求与传输（含 FS/HS）

枚举进入 Configured 之后，HID 的总线行为由 **类请求（Control）** 与 **Interrupt 管道** 组成。本章给出 Setup 字段、交互时序，以及 FS/HS 下 `bInterval` / 带宽差异。

---

## 3.1 HID 类请求总表

HID 类请求的 `bmRequestType` 通常为：

- IN：`0xA1` = Device-to-host，**Class**，**Interface**
- OUT：`0x21` = Host-to-device，**Class**，**Interface**

`wIndex` = **Interface Number**。

| bRequest | 码 | 方向 | 说明 |
|----------|----|------|------|
| GET_REPORT | `0x01` | IN | 经 Control 读 Input/Output/Feature |
| GET_IDLE | `0x02` | IN | 读 Idle rate |
| GET_PROTOCOL | `0x03` | IN | 0=Boot，1=Report |
| SET_REPORT | `0x09` | OUT | 经 Control 写报表 |
| SET_IDLE | `0x0A` | OUT | 设 Idle rate |
| SET_PROTOCOL | `0x0B` | OUT | 切换 Boot/Report |

另有**标准**请求（非 Class Type）读取描述符：

| 用途 | bmRequestType | bRequest | wValue |
|------|---------------|----------|--------|
| 取 Report Descriptor | `0x81`（IN, Standard, Interface） | `0x06` GET_DESCRIPTOR | `0x2200` |
| 取 HID Descriptor | `0x81` | `0x06` | `0x2100` |
| 取 Physical（少用） | `0x81` | `0x06` | `0x2300` |

> **规范**：HID 1.11 §7.1–7.2。Physical Descriptor 细节见该节；多数设备不实现。

---

## 3.2 GET_DESCRIPTOR（Report）完整交互

### Setup（接口 0，长度 52）

```text
81 06 00 22 00 00 34 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bmRequestType | `81` | IN, Standard, Interface |
| bRequest | `06` | GET_DESCRIPTOR |
| wValue | `00 22` | Type=Report(0x22), Index=0 |
| wIndex | `00 00` | Interface 0 |
| wLength | `34 00` | 52 字节 |

### 总线阶段

```
Setup Stage:  SETUP + DATA0(8) → ACK
Data Stage:   若干 IN，返回 Report Descriptor 字节
Status Stage: OUT + 0-length DATA1 → ACK
```

这是 Host 绑定 HID 驱动的**关键路径**。STALL 或长度与 HID Descriptor 中 `wDescriptorLength` 不符 → 设备无法作为 HID 使用。

### 取 HID Descriptor 示例

```text
81 06 00 21 00 00 09 00
```

通常 Host 已从配置集合解析过 HID Desc；有的栈仍会再读一次。

---

## 3.3 GET_REPORT / SET_REPORT

### wValue 编码

```
高字节 = Report Type：1=Input，2=Output，3=Feature
低字节 = Report ID（无 ID 则为 0）
```

### GET_REPORT（Feature，ID=2，16 字节）

```text
A1 01 02 02 00 00 10 00
│  │  │  │  │     └─ wLength=16
│  │  │  │  └─ wIndex=Interface 0
│  │  │  └─ Report ID=2
│  │  └─ Type=Feature(3)  → 合起来 wValue=0x0302，线上为 02 03？ 
```

**小端注意**：`wValue = (Type<<8) | ID` = `0x0302`，线上字节为 `02 03`。

正确 Setup：

```text
A1 01 02 03 00 00 10 00
```

| 字段 | 值 |
|------|-----|
| bmRequestType | `A1` |
| bRequest | `01` GET_REPORT |
| wValue | `0x0302` → `02 03` |
| wIndex | 0 |
| wLength | 16 |

交互：Setup → Data IN（报表数据）→ Status OUT 零长度。

### SET_REPORT（Output，ID=0，1 字节 LED）

```text
21 09 00 02 00 00 01 00
```

| 字段 | 值 |
|------|-----|
| bmRequestType | `21` |
| bRequest | `09` SET_REPORT |
| wValue | `0x0200`（Output, ID0）→ `00 02` |
| wLength | 1 |

交互：Setup → Data OUT（1 字节）→ Status IN 零长度。

**何时用 SET_REPORT 而非 Interrupt OUT？**

- 无 OUT 端点时，Output/Feature 只能走 Control  
- Feature 几乎总是 Control  
- 有 OUT 端点时，OS 可能仍对部分报表走 Control——**属 Host 策略**

---

## 3.4 GET_IDLE / SET_IDLE

Idle rate 控制 **Input Report 在数值未变时是否仍周期性上报**：

- `0`：仅变化时报告（idle forever）——仍应回答 Host 的轮询（无新数据则 NAK 或按实现回上次，行为与栈有关）  
- 非 0：高字节为 duration，单位 **4 ms**（HID 1.11）

### SET_IDLE

`wValue` 编码（**HID 1.11 §7.2.4**）：

| 部分 | 含义 |
|------|------|
| 高字节 | Duration：`0`=仅变化时报告；非 0 时单位为 **4 ms** |
| 低字节 | Report ID；`0` 表示应用于**所有** Input Report |

示例：对所有 Input，Duration=125 → 125×4 ms = **500 ms** 重复上报：

```text
21 0A 00 7D 00 00 00 00
      └─ wValue=0x7D00 → Duration=0x7D，Report ID=0
```

无 Data Stage。设备应保存 idle 参数；不支持时可 STALL（部分 Host 仍能工作，但兼容性下降）。

### GET_IDLE

```text
A1 02 00 00 00 00 01 00
```

`wValue` 低字节可指定 Report ID；返回 1 字节 Duration（仍以 §7.2.3/§7.2.4 为准）。

---

## 3.5 GET_PROTOCOL / SET_PROTOCOL

| 值 | 含义 |
|----|------|
| 0 | Boot Protocol |
| 1 | Report Protocol |

### SET_PROTOCOL(Report)

```text
21 0B 01 00 00 00 00 00
```

### GET_PROTOCOL

```text
A1 03 00 00 00 00 01 00
```

返回 1 字节。

**Boot 接口设备应实现**；纯 Vendor HID（SubClass=0）可 STALL，但需确认目标 Host 不会强依赖。

---

## 3.6 Interrupt IN/OUT 工作方式

### 主机轮询模型

```
每个 bInterval 周期:
  Host 发 IN token 到 HID Interrupt IN EP
      │
      ├─ Device 有新 Input Report → DATA + ACK → Host 交给 HID 驱动解析
      ├─ Device 暂无数据 → NAK（Host 下周期再询）
      └─ 端点 Halt → STALL（需 CLEAR_FEATURE）
```

要点：

1. **只有 Host 发起**；设备不能主动“推中断”，只能在被轮询时交付。  
2. 报表长度 ≤ `wMaxPacketSize`；多报表用 Report ID 区分。  
3. Interrupt OUT：Host 在有 Output 时发 OUT；设备未就绪可 NAK。

### Idle 与“有没有数据”

- 键鼠：多数固件“有变化才装载 IN FIFO”，否则 NAK。  
- 设定了非 0 Idle 时：即使数值不变，也应按 rate 重复上报（规范语义）；实现时按产品需求与 HID 1.11 Idle 定义对齐。

---

## 3.7 `bInterval`：FS vs HS（必背）

| | Full-Speed | High-Speed |
|--|------------|------------|
| 编码 | `bInterval` = 帧数（1..255） | `bInterval` = 指数：周期 = `2^(bInterval-1)` 个**微帧** |
| 时间量子 | 1 ms | 125 μs |
| 合法范围 | 1~255 ms | `bInterval` 1~16 → 125 μs ~ 2048 ms |

### 换算表（常用）

| 目标轮询周期 | FS `bInterval` | HS `bInterval` |
|--------------|----------------|----------------|
| 125 μs | （FS 做不到） | 1 |
| 250 μs | — | 2 |
| 500 μs | — | 3 |
| **1 ms** | **1** | **4** |
| 2 ms | 2 | 5 |
| 4 ms | 4 | 6 |
| 8 ms | 8 | 7 |

> **高频错误**：把 FS 的 `bInterval=1` 原样拷到 HS，结果变成 **125 μs** 轮询，带宽与 CPU 负载暴涨，或主机拒绝配置。

---

## 3.8 FS/HS Interrupt 包长、带宽与延迟

| 项目 | FS | HS |
|------|----|----|
| 最大 `wMaxPacketSize` | 64 | 1024（高带宽端点还可 ×2/×3 事务/微帧，HID 少用） |
| 1 ms 内理论 Interrupt 容量 | 受帧内预算与其它传输限制 | 8 个微帧，容量大得多 |
| 典型键鼠 | MPS=8，Interval=1 ms | 同逻辑用 HS Interval=4 |
| 延迟下限 | ≈1 ms 量级 | 可至 125 μs 量级（再加 Host 调度抖动） |
| NAK 密集 | 正常（无事件） | 同样正常；勿误判为故障 |

带宽粗算（单一 Interrupt IN）：

```
平均占用 ≈ (报表字节 × 8 bit) / 轮询周期
```

HID 报表通常很小，**瓶颈很少是总线带宽，而是 Interval 配错与 Report 长度/ID 错误**。

---

## 3.9 与枚举教程的衔接检查表

Configured 之后 HID 最小成功路径：

1. `GET_DESCRIPTOR(Report)` 成功，长度匹配  
2. Interrupt IN 管道被 Host 提交轮询  
3. 设备在有事件时返回 DATA，无事件 NAK  
4. 若声明 Boot：`SET_PROTOCOL` / `GET_PROTOCOL` 可响应  
5. Output/Feature 路径（EP OUT 或 SET/GET_REPORT）按描述符可用

---

## 3.10 小结

- HID 类请求走 `0xA1`/`0x21` + Interface；Report Descriptor 走标准 `0x81 GET_DESCRIPTOR`。  
- `GET/SET_REPORT` 的 `wValue` 打包 Type 与 Report ID，注意小端。  
- Interrupt 是主数据通道；Idle/Protocol 影响上报与 Boot 兼容。  
- **FS/HS 的 `bInterval` 编码完全不同**——设计描述符时必须按速度换算。

下一章给出固件/主机伪代码与抓包排障：[第4章 HID 实现与排障](./chapter4.md)
