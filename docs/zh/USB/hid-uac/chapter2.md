# 第2章 HID 架构与描述符

本章建立 HID 设备模型，并给出可对照抓包的真实十六进制描述符（含 Report Descriptor 关键 Item 拆解）。类请求与 Interrupt 时序见第3章。

---

## 2.1 HID 设备模型

```
Configuration
 └── Interface (Class=0x03 HID)
      ├── HID Descriptor          ← 类特定，声明 Report 长度等
      ├── Endpoint Interrupt IN   ← Input Report（必须至少有一个 IN，Boot 设备亦然）
      ├── Endpoint Interrupt OUT  ← 可选，Output Report
      └── （Report Descriptor 不在配置集合内，需另用 GET_DESCRIPTOR 读取）
```

| 组件 | 作用 |
|------|------|
| **Interface** | 声明 HID Class/SubClass/Protocol |
| **HID Descriptor** | 告诉 Host：HID 版本、国家码、下级描述符类型与**长度** |
| **Report Descriptor** | 二进制“语法”，定义每个字段的 Usage、大小、单位、Report ID |
| **Endpoint** | 实际搬运 Report 的 Interrupt 管道；Feature 常走 Control |

> **规范**：HID 1.11 §5–§7；Report Descriptor 编码见 HID 1.11 §6.2.2 与 *HID Usage Tables*。

---

## 2.2 Boot Protocol vs Report Protocol

| | Boot Protocol | Report Protocol |
|--|---------------|-----------------|
| 目的 | BIOS/UEFI 等最小主机也能用键鼠 | 完整功能、自定义字段 |
| 接口声明 | SubClass=`0x01`，Protocol=键盘`0x01`/鼠标`0x02` | 可为 `0x00`；Boot 设备也可切到 Report |
| 报告格式 | 规范固定布局（如 8 字节键盘 boot report） | 完全由 Report Descriptor 决定 |
| 切换 | `SET_PROTOCOL` | 默认多为 Report（Host 策略） |

Device 若声明 Boot Interface，应实现 `GET/SET_PROTOCOL`。完整 OS 下 Host 通常使用 **Report Protocol**。

---

## 2.3 Report 类型与 Report ID

### 三种 Report

| 类型 | 方向（相对设备） | 典型通道 | 用途 |
|------|------------------|----------|------|
| **Input** | Device→Host | Interrupt IN（或 `GET_REPORT`） | 按键、鼠标位移、传感器 |
| **Output** | Host→Device | Interrupt OUT 或 `SET_REPORT` | LED、力反馈 |
| **Feature** | 双向 | 几乎总是 Control：`GET/SET_REPORT` | 配置、校准、序列号 |

### Report ID

- Report Descriptor 中若出现 **Report ID** Item，则总线上每个报表前多 1 字节 ID。  
- 多报表设备用不同 ID 区分“鼠标移动”与“厂商配置”等。  
- **若描述符声明了 Report ID，固件发送 Interrupt 数据时必须带上该字节**——遗漏是高频 bug。  
- 若整个接口只有一种报表且无 Report ID Item，则载荷不含 ID 字节。

---

## 2.4 Interface Descriptor（HID）

### 字段要点

与通用接口描述符相同布局；关键三元组见第1章。`bNumEndpoints` **不含 EP0**。

### 示例：Boot Mouse，1 个 Interrupt IN

```text
09 04 00 00 01 03 01 02 00
```

| 字节 | 值 | 字段 | 含义 |
|------|-----|------|------|
| 0 | `09` | bLength | 9 |
| 1 | `04` | bDescriptorType | INTERFACE |
| 2 | `00` | bInterfaceNumber | 0 |
| 3 | `00` | bAlternateSetting | 0 |
| 4 | `01` | bNumEndpoints | 1 |
| 5 | `03` | bInterfaceClass | HID |
| 6 | `01` | bInterfaceSubClass | Boot |
| 7 | `02` | bInterfaceProtocol | Mouse |
| 8 | `00` | iInterface | 无字符串 |

---

## 2.5 HID Descriptor

类型 `0x21`，通常紧跟在 Interface 之后、Endpoint 之前（顺序以规范示例与 Host 兼容性为准：常见为 Interface → HID → Endpoint）。

| 偏移 | 域 | 说明 |
|------|----|------|
| 0 | bLength | 常 `0x09`（可更长若多个下级描述符） |
| 1 | bDescriptorType | `0x21` HID |
| 2 | bcdHID | BCD，如 `0x0111` = HID 1.11 |
| 4 | bCountryCode | 0=不限定 |
| 5 | bNumDescriptors | 下级描述符个数 |
| 6 | bDescriptorType | 常 `0x22` Report |
| 7 | wDescriptorLength | **Report Descriptor 字节数**（小端） |

### 示例

```text
09 21 11 01 00 01 22 34 00
```

| 字段 | 值 | 含义 |
|------|-----|------|
| bcdHID | `0x0111` | HID 1.11 |
| bNumDescriptors | 1 | |
| 下级类型 | `0x22` | Report |
| wDescriptorLength | `0x0034` | **52 字节** Report Descriptor |

> Host 会用此处的长度去 `GET_DESCRIPTOR(Report)`。**此处长度与真实 Report 数组长度必须一致**，否则枚举后类驱动失败。

---

## 2.6 Endpoint Descriptor（Interrupt）

### 示例：FS Interrupt IN，EP1，MPS=8，1 ms

```text
07 05 81 03 08 00 01
```

| 字节 | 含义 |
|------|------|
| `81` | EP1 IN |
| `03` | Interrupt（bmAttributes bit1..0 = 3） |
| `08 00` | wMaxPacketSize = 8 |
| `01` | bInterval = 1 → **FS 下 1 ms** |

### 同一逻辑“约 1 ms”，HS 写法

```text
07 05 81 03 08 00 04
```

| 字段 | FS | HS（约 1 ms） |
|------|----|----------------|
| bInterval | `01`（1 帧） | `04`（2^(4-1)=8 微帧=1 ms） |
| wMaxPacketSize | ≤64 | 可为更大；键鼠仍常 8 |

> **规范**：USB 2.0 §5.6.4 / §9.6.6 对 Interrupt 间隔编码；HID 设备必须保证报表长度 ≤ `wMaxPacketSize`。

可选 Interrupt OUT 示例（键盘 LED）：

```text
07 05 01 03 08 00 01
```

`01` = EP1 OUT。

---

## 2.7 Report Descriptor：关键 Item

Report Descriptor 由短 Item 组成。常用短 Item 格式：

```
[ bTag | bType | bSize ] [ data 0~4 字节 ]
```

| bType | 含义 |
|-------|------|
| 0 | Main（Input / Output / Feature / Collection / End Collection） |
| 1 | Global（Usage Page、Report Size/Count/ID、Logical Min/Max…） |
| 2 | Local（Usage、Usage Minimum/Maximum…） |

### 必记 Global / Local / Main

| Item | 典型编码前缀 | 作用 |
|------|--------------|------|
| Usage Page | `05 xx` | 页：Generic Desktop `0x01`、Keyboard `0x07`、Vendor `0xFF00`… |
| Usage | `09 xx` | 页内用法：Mouse `0x02`、X `0x30`… |
| Collection Application | `A1 01` | 应用集合开始 |
| End Collection | `C0` | 结束集合 |
| Report Size | `75 xx` | 每个字段位数 |
| Report Count | `95 xx` | 字段个数 |
| Logical Minimum/Maximum | `15`/`25` 或 `16`/`26` | 逻辑范围 |
| Input | `81 xx` | bit0=Data/Const，bit1=Var/Array，bit2=Abs/Rel… |
| Output | `91 xx` | 同上 |
| Feature | `B1 xx` | 同上 |
| Report ID | `85 xx` | 声明报表 ID |

Input 标志常见值：

- `81 02`：Data, Variable, Absolute  
- `81 06`：Data, Variable, **Relative**（鼠标位移）  
- `81 01`：Constant（填充位）

完整 Item 字典以 **HID 1.11 §6.2.2** 与 Usage Tables 为准。

---

## 2.8 完整示例 A：简单 Boot Mouse（无 Report ID）

### 配置集合（Interface + HID + EP）

```text
09 04 00 00 01 03 01 02 00   ; Interface HID Boot Mouse
09 21 11 01 00 01 22 34 00   ; HID, Report len=52 (0x0034)
07 05 81 03 08 00 01         ; EP1 IN Int FS 1ms MPS=8
```

### Report Descriptor（52 字节）十六进制

```text
05 01 09 02 A1 01 09 01 A1 00 05 09 19 01 29 03
15 00 25 01 95 03 75 01 81 02 95 01 75 05 81 01
05 01 09 30 09 31 09 38 15 81 25 7F 75 08 95 03
81 06 C0 C0
```

### 逐段拆解

| 字节 | 含义 |
|------|------|
| `05 01` | Usage Page = Generic Desktop |
| `09 02` | Usage = Mouse |
| `A1 01` | Collection Application |
| `09 01` | Usage = Pointer |
| `A1 00` | Collection Physical |
| `05 09` | Usage Page = Button |
| `19 01` / `29 03` | Usage Min/Max = Button1..3 |
| `15 00` / `25 01` | Logical 0..1 |
| `95 03` / `75 01` | 3×1 bit |
| `81 02` | Input Var Abs → 3 个按键位 |
| `95 01` / `75 05` / `81 01` | 5 bit padding Const |
| `05 01` | Usage Page = Generic Desktop |
| `09 30` `09 31` `09 38` | X, Y, Wheel |
| `15 81` / `25 7F` | Logical -127..127 |
| `75 08` / `95 03` | 3×8 bit |
| `81 06` | Input Var **Rel** |
| `C0` `C0` | End Collection ×2 |

### 对应 Input Report 布局（4 字节，无 Report ID）

```
Byte0: bit0..2 按键，bit3..7 填充
Byte1: X (int8, relative)
Byte2: Y
Byte3: Wheel
```

### 对照：Boot Keyboard 固定布局（进系统前常用）

若 Interface Protocol=`0x01`（Boot Keyboard），Boot Protocol 下 Input Report **固定 8 字节**（HID 1.11 Appendix B.1）：

```
Byte0: Modifier 位图（LCtrl/LShift/…）
Byte1: Reserved
Byte2..7: 最多 6 个 Keycode（NKRO 有限）
```

Output Report（LED）1 字节：NumLock/CapsLock/ScrollLock 等位。  
进 OS 后 Host 多切到 **Report Protocol**，改走完整 Report Descriptor；固件需按 `SET_PROTOCOL` 切换打包格式（见第3–4章）。

---

## 2.9 完整示例 B：自定义 Vendor HID（含 Feature + Report ID）

场景：厂商工具通过 Feature 读写配置，Interrupt IN 上报 8 字节状态。

### Interface（非 Boot）

```text
09 04 00 00 01 03 00 00 00   ; HID, No subclass/protocol, 1 EP
09 21 11 01 00 01 22 2A 00   ; Report len=42 (0x002A)
07 05 81 03 40 00 01         ; EP1 IN Int MPS=64
```

### Report Descriptor（42 字节）

```text
06 00 FF 09 01 A1 01
85 01 09 01 15 00 26 FF 00 75 08 95 08 81 02
85 02 09 02 15 00 26 FF 00 75 08 95 10 B1 02
C0
```

### 拆解

| 字节 | 含义 |
|------|------|
| `06 00 FF` | Usage Page = **Vendor Defined 0xFF00** |
| `09 01` | Usage = 0x01 |
| `A1 01` | Application Collection |
| `85 01` | **Report ID = 1** |
| `09 01` … `95 08` `81 02` | 8 字节 Input |
| `85 02` | **Report ID = 2** |
| `09 02` … `95 10` `B1 02` | 16 字节 **Feature** |
| `C0` | End Collection |

### 总线上的载荷

| 报表 | 通道 | 字节 |
|------|------|------|
| Input ID=1 | Interrupt IN | `01` + 8 字节数据 = 9 字节（≤ MPS） |
| Feature ID=2 | `GET/SET_REPORT` | Setup 指定 Type=Feature、ID=2；Data Stage 为 16 字节（Host 栈是否在数据中含 ID 字节因实现而异，**以你目标 OS API 与规范附录行为为准**；固件需与 Host 栈对齐） |

> **实现注意**：Windows 通过 HidD_GetFeature / SetFeature 时，缓冲区首字节通常为 Report ID。嵌入式固件在 `GET_REPORT`/`SET_REPORT` 路径上要按所对接主机栈的惯例处理 ID 字节。细节以 HID 1.11 与目标 Host 文档为准。

---

## 2.10 Host 如何从描述符识别能力

| 问题 | 看哪里 |
|------|--------|
| 是不是 HID？ | Interface Class `0x03` |
| BIOS 能否当键鼠？ | SubClass/Protocol 是否 Boot Keyboard/Mouse |
| 报表多长、有哪些字段？ | Report Descriptor |
| 多久轮询一次？ | Endpoint `bInterval`（注意 FS/HS 编码） |
| 单包上限？ | `wMaxPacketSize` vs 报表序列化长度 |
| 去哪读 Report 本体？ | HID Descriptor 的 `wDescriptorLength` + `GET_DESCRIPTOR(0x22)` |

---

## 2.11 小结

- HID 配置集合含 Interface + HID Desc + Interrupt EP；**Report Descriptor 需另取**。  
- Boot 与 Report Protocol、三种 Report、Report ID 是语义核心。  
- Report Descriptor 用 Usage/Collection/Size/Count/Input 描述字段；厂商页可做自定义协议。  
- FS/HS 在 Endpoint 的 `bInterval` 编码上必须分开设计。

下一章分析 HID 类请求与 Interrupt 在 FS/HS 下的时序：[第3章 HID 请求与传输](./chapter3.md)
