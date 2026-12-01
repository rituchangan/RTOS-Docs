# 第4章 HID 软件实现、抓包与排障

本章从 Device / Host 两端给出可落地的处理逻辑，并构造 FS 与 HS 枚举后到首次 Input Report 的关键抓包片段，最后列出常见失败排查点。

---

## 4.1 Device 固件：类请求与 Report 投递

### 4.1.1 状态与缓冲

```c
static u8 protocol = 1;          /* 1=Report, 0=Boot */
static u8 idle_duration = 0;     /* 0=only on change */
static u8 input_report[9];       /* 含可选 Report ID */
static u8 input_len;
static volatile u8 input_ready;

void hid_on_configured(void)
{
    input_ready = 0;
    udc_ep_enable_int_in(EP1, /*mps*/64);
    /* OUT EP 若有则使能 */
}
```

### 4.1.2 Setup 分发（标准取描述符 + HID 类请求）

```c
void hid_setup(const u8 s[8])
{
    u8  bm = s[0], req = s[1];
    u16 wValue = s[2] | (s[3]<<8);
    u16 wIndex = s[4] | (s[5]<<8);
    u16 wLen   = s[6] | (s[7]<<8);
    u8  type = wValue >> 8;
    u8  id   = wValue & 0xFF;

    /* 标准 GET_DESCRIPTOR on Interface */
    if (bm == 0x81 && req == 0x06) {
        if (type == 0x22) { /* Report */
            u16 n = min(wLen, REPORT_DESC_LEN);
            udc_ep0_write(report_desc, n);
            return;
        }
        if (type == 0x21) { /* HID */
            udc_ep0_write(hid_desc, min(wLen, 9));
            return;
        }
        udc_ep0_stall();
        return;
    }

    if ((bm & 0x7F) != 0x21) { /* 非本接口 HID 类请求 */
        udc_ep0_stall();
        return;
    }

    switch (req) {
    case 0x01: /* GET_REPORT */
        handle_get_report(type, id, wLen);
        break;
    case 0x09: /* SET_REPORT */
        handle_set_report(type, id, wLen); /* 再收 OUT 数据 */
        break;
    case 0x02: /* GET_IDLE */
        udc_ep0_write(&idle_duration, 1);
        break;
    case 0x0A: /* SET_IDLE */
        idle_duration = (u8)(wValue >> 8);
        /* 低字节为 Report ID；0=全部 —— 按产品保存 */
        udc_ep0_status_in();
        break;
    case 0x03: /* GET_PROTOCOL */
        udc_ep0_write(&protocol, 1);
        break;
    case 0x0B: /* SET_PROTOCOL */
        protocol = (u8)(wValue & 0xFF);
        udc_ep0_status_in();
        break;
    default:
        udc_ep0_stall();
        break;
    }
}
```

### 4.1.3 组装并投递 Input Report

```c
void hid_publish_mouse(i8 dx, i8 dy, u8 buttons)
{
    /* 示例 A：无 Report ID，4 字节 */
    input_report[0] = buttons & 0x07;
    input_report[1] = (u8)dx;
    input_report[2] = (u8)dy;
    input_report[3] = 0;
    input_len = 4;
    input_ready = 1;
}

void udc_ep1_in_token_ready(void)  /* 或 IN 完成/缓冲空中断 */
{
    if (!input_ready) {
        udc_ep_nak(EP1_IN);        /* 或硬件自动 NAK 空缓冲 */
        return;
    }
    udc_ep_write(EP1_IN, input_report, input_len);
    input_ready = 0;               /* 若需 Idle 重复发送则另计时 */
}
```

### 常见坑（固件）

| 坑 | 后果 |
|----|------|
| HID Desc `wDescriptorLength` ≠ 真实 Report 长度 | Host 解析失败 |
| 描述符有 Report ID，发送时忘记加 | 字段错位，鼠标乱跳/无动作 |
| HS 使用 FS 的 `bInterval=1` | 125 μs 轮询或配置被拒 |
| Boot 设备未实现 `SET_PROTOCOL` | BIOS 或某些栈异常 |
| 报表长度 > MPS | 截断或 STALL |
| 在非 Configured 态投递非零 EP | 无效 |

---

## 4.2 Host 侧行为（概念）

1. 匹配 `bInterfaceClass=0x03`  
2. 读 Report Descriptor，构建字段表（Usage → 偏移/位数）  
3. 打开 Interrupt IN 管道，按 Interval 提交传输  
4. 收到数据后按 Descriptor 解码；Output/Feature 走 OUT EP 或 Class 请求  
5. 用户态：Linux `hidraw`/`/dev/input`；Windows HID API / Raw Input  

**解析 Report Descriptor** 是主机栈工作；设备固件只要保证描述符合法且与真实载荷一致。

---

## 4.3 抓包案例：FS 鼠标（Configured → 首次 Input）

设定：ADDR=3，Interface0，EP1 IN，FS，`bInterval=1`，Report 4 字节无 ID。

```text
; --- 取 Report Descriptor ---
H→D  SETUP ADDR=3 EP0
H→D  DATA0  [81 06 00 22 00 00 34 00]
D→H  ACK
H→D  IN
D→H  DATA1  [05 01 09 02 ... 共 52 字节，可多事务]
H→D  ACK
H→D  OUT + 0-length DATA1     ; Status
D→H  ACK

; --- 可选 SET_IDLE / SET_PROTOCOL ---
H→D  SETUP [21 0A 00 00 00 00 00 00]  ; SET_IDLE 例
...

; --- 轮询 Interrupt IN ---
H→D  IN ADDR=3 EP=1
D→H  NAK                      ; 尚无移动

H→D  IN ADDR=3 EP=1
D→H  DATA0/DATA1  [01 05 00 00]   ; 左键 + dx=5
H→D  ACK
```

关注点：Setup 是否为 `81 06 00 22`；随后 INT IN 的 ADDR/EP；NAK→DATA 是否符合“有事件才送”。

---

## 4.4 抓包案例：HS 自定义 HID（约 1 ms 轮询）

设定：HS，`bInterval=4`（1 ms），Report ID=1 的 8 字节 Input（线上 9 字节）。

```text
; Endpoint 描述符中 bInterval=04（分析仪显示轮询 1ms）
; GET_DESCRIPTOR Report 同 FS，仅速度为 HS 信令

H→D  IN ADDR=5 EP=1          ; 每 8 微帧一次
D→H  NAK

H→D  IN ADDR=5 EP=1
D→H  DATA  [01 AA BB CC DD EE FF 00 11]  ; ID=01 + 8B
H→D  ACK
```

对照检查：

| 检查项 | FS 期望 | HS 期望 |
|--------|---------|---------|
| 描述符 bInterval | 1（1ms） | 4（1ms） |
| 分析仪显示轮询 | ~1 ms | ~1 ms（不是 125 μs） |
| 首字节 | 无 ID 则直接字段 | 有 ID 则 `01` |

---

## 4.5 常见失败问题（6~8）

### 1. 配置成功但设备管理器报 HID 错误 / Linux 无 event

- **可能原因**：Report Descriptor STALL、长度不符、非法 Item  
- **抓包**：查 `81 06 00 22` 是否成功及返回长度  
- **软件**：核对 `wDescriptorLength` 与数组；用在线 Report 校验工具  
- **硬件**：少见，优先固件

### 2. 能认出 HID 但无输入

- **原因**：从未装载 IN 缓冲；一直 NAK；报表全 0 且 Host 忽略  
- **抓包**：INT IN 是否全 NAK  
- **软件**：事件路径是否调用 `hid_publish_*`；Configured 后才 enable EP

### 3. 鼠标乱跳 / 键盘乱码

- **原因**：Report ID 遗漏或多余；Boot/Report 协议与载荷格式不一致  
- **抓包**：对比 DATA 长度与描述符  
- **软件**：`SET_PROTOCOL(0)` 后改发 Boot 布局

### 4. Output LED 不亮

- **原因**：无 OUT EP 且未处理 `SET_REPORT`；或只实现其一  
- **抓包**：是否有 `21 09` 或 OUT EP 传输  
- **软件**：两条路径都接到同一 LED 处理函数

### 5. HS 下 CPU 占用高或枚举后不稳定

- **原因**：`bInterval` 误为 1（125 μs）  
- **抓包**：IN 周期是否 ~125 μs  
- **软件**：按第3章换算表修改描述符

### 6. GET_REPORT / Feature 失败

- **原因**：Type/ID 解析错；长度不对；STALL  
- **抓包**：解析 `A1 01`/`21 09` 的 wValue  
- **软件**：Feature 与 Input 缓冲分开

### 7. 仅 BIOS 能用、进系统不行（或相反）

- **原因**：Boot 描述符与 Report Descriptor 不一致；`SET_PROTOCOL` 未切换格式  
- **软件**：按 protocol 变量选择不同打包函数

### 8. 偶发丢键

- **原因**：IN 缓冲覆盖太快；关中断过久导致 NAK 过久（一般不丢，但体感延迟）；多接口地址错  
- **软件**：双缓冲；USB 中断优先级；勿在发送前长时间关中断

---

## 4.6 小结

- Device：标准取 Report + 类请求分发 + Interrupt 有数据才交付。  
- Host：解析 Descriptor 后轮询 IN；Output/Feature 走 OUT 或 Control。  
- 抓包先看 Report 是否取成功，再看 INT IN 的周期（FS/HS）与载荷是否含 Report ID。  

下一章进入 UAC：拓扑与描述符：[第5章 UAC 架构与描述符](./chapter5.md)
