# 第7章 UAC 软件实现、抓包与排障

本章给出 Device 开流状态机与 Host 行为要点、与 I2S/DMA 的衔接注意，并构造 FS/HS 播放启动抓包关键片段与常见故障清单。

---

## 7.1 Device：开流状态机（C 伪代码）

```c
typedef enum {
    AUD_IDLE,          /* AS Alt 0 */
    AUD_STREAMING      /* AS Alt ≠ 0 */
} aud_state_t;

static aud_state_t st = AUD_IDLE;
static u32 sample_rate = 48000;
static u8  mute;
static s16 volume;

void audio_set_interface(u8 ifnum, u8 alt)
{
    if (ifnum != AS_IF) { udc_ep0_stall(); return; }

    if (alt == 0) {
        udc_iso_ep_disable(EP_ISO_OUT);
        codec_i2s_stop();
        ringbuf_reset();
        st = AUD_IDLE;
        udc_ep0_status_in();
        return;
    }

    if (alt == 1) {
        /* 按 Alt1 描述符配置 MPS、同步类型 */
        udc_iso_ep_enable(EP_ISO_OUT, /*mps*/192, /*adaptive*/1);
        codec_i2s_start(sample_rate);
        st = AUD_STREAMING;
        udc_ep0_status_in();
        return;
    }
    udc_ep0_stall();
}
```

### 采样率 / 音量请求

```c
void audio_class_request(const u8 s[8])
{
    u8  bm = s[0], req = s[1];
    u16 wValue = s[2] | (s[3]<<8);
    u16 wIndex = s[4] | (s[5]<<8);
    u16 wLen   = s[6] | (s[7]<<8);

    if (bm == 0x22 && req == 0x01) {          /* SET_CUR EP */
        if (is_sampling_freq_control(wValue) && (wIndex & 0xFF) == EP_ISO_OUT) {
            u8 f[3];
            udc_ep0_read_out(f, 3);
            sample_rate = f[0] | (f[1]<<8) | (f[2]<<16);
            if (st == AUD_STREAMING)
                codec_set_rate(sample_rate);
            return;
        }
    }
    if (bm == 0x21 && req == 0x01) {          /* SET_CUR Interface/FU */
        handle_feature_unit_set(wValue, wIndex, wLen);
        return;
    }
    /* GET_CUR 等对称实现…… */
    udc_ep0_stall();
}
```

### ISO OUT 收包 → 环形缓冲 → I2S DMA

```c
void udc_iso_out_complete(u8 *pkt, u16 len)
{
    if (st != AUD_STREAMING) return;
    if (mute) { /* 仍消费时序，可填零 */ }
    if (ringbuf_free() < len) {
        /* 过载：丢包或丢旧数据 —— 策略产品化 */
        overrun++;
    }
    ringbuf_write(pkt, len);
}

void i2s_dma_half_isr(void)
{
    u16 need = I2S_HALF_BYTES;
    if (ringbuf_avail() < need) {
        underrun++;
        memset(i2s_half_ptr(), 0, need);   /* 欠载插零，防破音刺耳可淡出 */
    } else {
        ringbuf_read(i2s_half_ptr(), need);
    }
}
```

### Async + Feedback（示意）

```c
void sof_or_uframe_tick(void)
{
    if (st != AUD_STREAMING || !feedback_enabled) return;
    u32 fb = measure_consumption_rate_fixed_point(); /* 格式见 USB2.0 */
    udc_iso_ep_write(EP_FEEDBACK_IN, &fb, feedback_bytes);
}
```

---

## 7.2 Host 侧行为（概念）

1. 解析 AC 拓扑与 AS Alt 列表，暴露为声卡 PCM 设备  
2. 应用设定格式后：可能先 `SET_CUR` 采样率/音量  
3. `SET_INTERFACE(alt)` 成功后分配 ISO 带宽  
4. 周期提交 ISO URB/传输；Async 时读取反馈并调整每包帧数  
5. 关闭时 `SET_INTERFACE(0)`  

Linux：`snd-usb-audio`；Windows：USBAudio.sys / USBAudio2.sys（UAC2）。**具体请求顺序属 Host 策略**，固件应容忍“先设采样率再切 Alt”或相反。

---

## 7.3 与编解码器 / I2S / DMA 衔接

| 层次 | 归属 | 注意 |
|------|------|------|
| USB ISO 包长与 Alt | **规范 + 描述符** | MPS、采样率表必须一致 |
| 环形缓冲水位 | **固件架构** | 欠载/过载策略 |
| I2S 时钟源 | **芯片实现** | 与 Sync/Adaptive/Async 选型匹配 |
| DMA 半传输中断 | **芯片实现** | 优先级高于普通业务，避免欠载 |
| D-Cache 一致性 | **SoC 实现** | DMA 缓冲 clean/invalidate |
| Codec I2C 配置 | **板级** | 开流前位深/PLL 配好 |

**标准不规定**你必须用 I2S；规定的是 USB 侧行为与描述符语义。

---

## 7.4 抓包：FS 播放启动

设定：ADDR=4，AC=IF0，AS=IF1，EP1 OUT Iso，48k/16bit/2ch，Adaptive。

```text
; 已 Configured，AS 默认 Alt0

; --- 采样率 SET_CUR 48k ---
H→D  SETUP [22 01 00 01 01 00 03 00]
H→D  DATA  [80 BB 00]
D→H  ACK
H→D  IN 0-length Status …
D→H  ACK

; --- 可选音量/Mute ---
H→D  SETUP [21 01 ...]
...

; --- 开流 ---
H→D  SETUP [01 0B 01 00 01 00 00 00]  ; SET_INTERFACE IF1 Alt1
D→H  ACK (Status)

; --- 首批 Isochronous OUT ---
SOF
H→D  OUT ADDR=4 EP=1
H→D  DATA0  [192 bytes PCM]
; Iso 无握手或按速度有不同握手行为——以 USB2.0 Iso 规则与分析仪解码为准

SOF
H→D  OUT … 下一帧 192 bytes
...
```

关注字段：`SET_INTERFACE` 的 wValue/wIndex；`22 01` 的 3 字节采样率；ISO 包长是否为 192。

---

## 7.5 抓包：HS 播放启动（对照）

```text
; 同一逻辑，信令为 HS；每 125μs 微帧

H→D  SETUP SET_CUR 48k（同上 Setup 字节）
H→D  SETUP SET_INTERFACE Alt1

; Iso OUT 平均 24 bytes / uFrame（可偶发不同长度）
uSOF
H→D  OUT EP1 + DATA [24 bytes]
uSOF
H→D  OUT EP1 + DATA [24 bytes]
...

; 若 Async+Feedback：
uSOF
D→H  IN EP Feedback + DATA [反馈定点值]
```

对照表：

| 观察点 | FS | HS |
|--------|----|----|
| PCM 包周期 | ~1 ms | ~125 μs |
| 典型包长（48k/2ch/16） | 192 | ~24 |
| 反馈更新节奏 | 按帧规则 | 按微帧规则 |

---

## 7.6 常见失败（6~8）

### 1. 设备能认出声卡但无声

- **原因**：未切到非 0 Alt；ISO EP 未使能；Mute 恒 1；DMA 未开  
- **抓包**：有无 `SET_INTERFACE(alt=1)`；之后有无 ISO DATA  
- **软件**：Alt 切换路径断点；检查 `mute`  
- **硬件**：Codec 供电、I2S 线、功放使能

### 2. 爆音 / 咔嗒

- **原因**：欠载插零粗暴；开流瞬间未淡入；缓冲未复位就切 Alt  
- **抓包**：ISO 包长抖动是否异常剧烈  
- **软件**：开流前 `ringbuf_reset`；软淡入；提高 I2S ISR 优先级

### 3. 采样率不匹配（变调、快慢不对）

- **原因**：忽略 `SET_CUR`；描述符只声明 48k 却用 44.1k 晶振；HS/FS 包长按错节拍  
- **抓包**：查 `80 BB 00` 是否到达；ISO 包长是否匹配 Host 期望  
- **软件**：`codec_set_rate` 与 USB 请求联动

### 4. 打开设备失败 / 切 Alt STALL

- **原因**：Alt 不存在；带宽超 Host 剩余预算；MPS 非法  
- **抓包**：`SET_INTERFACE` → STALL  
- **软件**：核对描述符 Alt 列表；降低声道/采样率再试  
- **Host**：换口、关掉其它高带宽设备

### 5. 反馈异常（Async）导致速度飘

- **原因**：反馈格式按错 FS/HS；更新过猛；反馈 EP 未关联  
- **抓包**：反馈值是否单调乱跳  
- **软件**：按 USB2.0 反馈格式；低通滤波；核对 `bSynchAddress`

### 6. HS 枚举成功但无法开流

- **原因**：描述符仍按 FS 填 192/微帧；`bInterval` 错误；Chirp 落在 FS 却按 HS 算  
- **抓包**：确认实际速度；看 ISO 预约是否失败  
- **软件**：按实际 `speed` 选择描述符或动态计算包长

### 7. 仅录音或仅播放坏

- **原因**：方向端点配反；IT/OT 链接错误；Alt 只实现一半  
- **软件**：拓扑 ID 链接图自检；IN/OUT DMA 分路径

### 8. 长时间播放逐渐变差

- **原因**：时钟漂移导致水位耗尽/堆满  
- **软件**：水位日志；Adaptive/Feedback 闭环；统计 underrun/overrun

---

## 7.7 排障顺序（建议）

```
有 SET_INTERFACE(alt≠0)? ─否─▶ Host 未开流 / 描述符 Alt 无效
        │是
有 ISO DATA? ─否─▶ 带宽/端点使能/STALL
        │是
包长≈期望? ─否─▶ 采样率/速度(FS·HS)算错
        │是
Codec/I2S 有时钟与数据? ─否─▶ 板级与 DMA
        │是
查 Mute/Volume/水位 underrun
```

---

## 7.8 小结

- Device 以 Alt Setting 驱动 ISO EP 与 Codec 启停；类请求更新采样率与 Feature。  
- 缓冲水位是音质与稳定性的核心；Sync/Adaptive/Feedback 都是为它服务。  
- 抓包顺序：`SET_CUR` → `SET_INTERFACE` → ISO DATA（→ Feedback）。  
- FS/HS 差异直接打在包周期与包长上，排障时先确认真实速度。

下一章汇总 HID vs UAC 对照与自测：[第8章 对照、总结与自测](./chapter8.md)
