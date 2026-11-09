# Capture Card Prices & Latency Comparison

> **Snapshot: November 5, 2026.** Figures were collected from community reports and China-market offers; prices and coupons may have expired. The source spreadsheet does not specify a currency, so verify any quoted amount locally. Blank cells mean no measured figure was supplied.

## Quick Picks

| Requirement | Recommendation | Why |
| --- | --- | --- |
| 4K60 on a ~850 budget | Michensen T911 | Same silicon as GC553G2, YUY2 4K60, 30-40ms, ~850 during Double 11 |
| Need 5.1 surround | AVerMedia GC553G2 / GC573 | T911, G50 and 27P have no 5.1 |
| 4K60 HDR, full quality | GC573 / Elgato MK2 / 4K Pro | No USB card can do 4K60 HDR |
| Under 500 | Lvjuneng 5046B / 27P / used T800 | Enough for 2K60, 10-15ms |
| 2K high-refresh screen | 27P / GC571 (660 used) / GC551G2 | No need to pay for 4K |
| No free PCIe slot | M.2 to PCIe adapter / PCIe riser | See guides 07 and 08 |
| Laptop | USB only: T911 / G50 / 27P | Make sure the USB-C port is 10G |

## Latency Baselines (ms)

| Type | Latency | Notes |
| --- | --- | --- |
| USB 4K60 NV12 | 35-45ms | Typical USB card |
| USB 2K60 NV12 | 10-16ms | Best choice for 2K screens |
| USB 4K30 HDR | 60-90ms | Avoid for action games |
| Capturing at 30 fps | 90-100ms | Doubles the latency vs 60 |
| PCIe direct | 5-20ms | GC573 can reach ~5ms in a side-by-side test |
| One NR layer | +20-30ms | Software-side processing cost |
| Frame generation only | +5-10ms | Software-side processing cost |
| Full chain reference | ~70ms | Capture ~50ms + software 15-20ms |

## Model Price & Latency

| Model | Price (source) | 2K60 | 4K30 | 4K60 | Interface |
| --- | --- | --- | --- | --- | --- |
| Kuhaomi 27P | Storefront 748, 15% cashback | 10-12ms | 40-50ms |  | USB 3.0 |
| Michensen T911 | Storefront 1248, 15% cashback (Double 11: ~850 net) | 10-12ms | 60ms | 30-35ms | USB 3.2 Gen2 |
| Kuhaomi G50 | Storefront 1299, 15% cashback |  | 50ms | 35ms | USB 3.2 Gen2 |
| Michensen T800 | Storefront 626, 15% cashback | 12-15ms | 50ms |  | USB 3.0 |
| AVerMedia GC573 | 1000-1450 |  |  |  | PCIe 3.0 x4 |
| Elgato 4K60 Pro MK2 | 828-1000 |  |  |  | PCIe 3.0 x4 |
| ASUS CU 4K PRO | 1000 |  |  | 35ms | USB 3.2 Gen2 |
| AVerMedia GC553G2 | 1100-1385 |  | 60-80ms | 33ms+/- | USB 3.2 Gen2 |
| Lvjuneng 5046B | 300-500 |  | 50ms+/- | Not supported | USB 3.2 Gen2 |
| Elgato 4K Pro | 1800-2200 |  |  | <30ms | PCIe 3.0 x4 |
| Magewell 11152 | New 6000, used 4500 |  |  | Very low | PCIe Gen2 x4 |
| Michensen T911 Pro / Ultra | 900-1000 | 10-12ms | 60ms | 30-35ms | USB 3.2 Gen2 |
| Michensen T900 | 500-700 | 14ms | 50ms |  | USB 3.2 Gen2 |
| Kuhaomi 26P | 400-500 | 10-15ms |  |  | USB 3.2 Gen2 |
| AVerMedia GC575 | 1000-1500 |  |  | Low (PCIe) | PCIe 3.0 x4 |
| AVerMedia GC571 | 660 (used) | Excellent |  |  | USB 3.2 Gen2 |
| AVerMedia GC551G2 | 400-600 |  |  |  | USB 3.2 Gen2 |
| AVerMedia GC551 | 150-300 |  |  |  | USB 3.0 |
| AVerMedia GC553 | 300-500 |  |  |  | USB 3.0 |
| AVerMedia GC553 Pro | 400-600 |  |  |  | USB 3.2 Gen2 |
| AVerMedia GC535 | 200-300 |  |  |  | USB 3.0 |
| Elgato 4K X | 1600-1750 |  |  | ~35ms | USB 3.2 Gen2 |
| Acasis VC007 Pro | 200-500 |  |  |  | USB 3.2 Gen2 |
| UGREEN UG701 | 400-700 |  |  |  | USB 3.2 Gen2 |
| UGREEN CM700 / CM701 | 200-300 |  |  |  | USB 3.0 |

## Capture Formats, HDR & Buying Notes

### Kuhaomi 27P

- **Capture formats:** NV12 4K30 / 2K60
- **HDR:** Not specified
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** Not specified

### Michensen T911

- **Capture formats:** NV12 4K60 / YUY2 4K60 / P010 4K30
- **HDR:** 4K30
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** Same silicon as the GC553G2 with more aggressive parameters: YUY2 4K60 (55-57 fps on a 10G port), no 5.1 audio

### Kuhaomi G50

- **Capture formats:** NV12 4K60 / P010 4K30 / YUY2 4K50
- **HDR:** 4K30
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** Not specified

### Michensen T800

- **Capture formats:** NV12 4K30 / 2K60
- **HDR:** Not specified
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** Avoid old revisions - wrong colors

### AVerMedia GC573

- **Capture formats:** Not specified in source sheet
- **HDR:** 4K60 (white-dot bug reported)
- **Color depth:** 8-bit, HDR banding
- **Ease of setup:** Not specified
- **Buying notes:** HDR red tint needs the OBS warm-up trick

### Elgato 4K60 Pro MK2

- **Capture formats:** Not specified in source sheet
- **HDR:** 4K60
- **Color depth:** Not specified
- **Ease of setup:** Not specified
- **Buying notes:** Best value on the used market; Veyra community reports successful operation on AMD platforms

### ASUS CU 4K PRO

- **Capture formats:** NV12 4K60 / YUY2 4K30 / P010 4K30
- **HDR:** 4K30
- **Color depth:** 8-bit, color banding
- **Ease of setup:** Not specified
- **Buying notes:** Discontinued, no firmware updates

### AVerMedia GC553G2

- **Capture formats:** NV12 4K60 / YUY2 4K50 / P010 4K30
- **HDR:** 4K30
- **Color depth:** Not specified
- **Ease of setup:** Simple, plug and play
- **Buying notes:** Pros: low hassle, holds value, few small issues, good color; YUY2 4K at 50 fps, NV12 saturates at 60. Cons: USB-C is capped at 10G, so YUY2 4K cannot reach 60 and HDR is limited. Verdict: if your budget reaches 1000 and you have no PCIe slot, this is the answer - many owners, few complaints.

### Lvjuneng 5046B

- **Capture formats:** NV12 4K30 / YUY2 4K30
- **HDR:** Not supported
- **Color depth:** Not specified
- **Ease of setup:** Not specified
- **Buying notes:** No HDR, but latency is decent

### Elgato 4K Pro

- **Capture formats:** Not specified in source sheet
- **HDR:** 4K60
- **Color depth:** Not specified
- **Ease of setup:** Not specified
- **Buying notes:** HDMI 2.1 passthrough; AMD Ryzen 7 9800X3D + MSI X670E community test confirmed working (check PCIe slot/BIOS details)

### Magewell 11152

- **Capture formats:** Up to 4096x2160, up to 144 Hz
- **HDR:** HDR10
- **Color depth:** Not specified
- **Ease of setup:** Not specified
- **Buying notes:** The ceiling - only downside is price

### Michensen T911 Pro / Ultra

- **Capture formats:** Same as T911
- **HDR:** 4K30
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** No spec difference from T911 - buy whichever is cheaper

### Michensen T900

- **Capture formats:** NV12 4K30 / 2K60
- **HDR:** 2K60
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** 4K only at 30 fps; five revisions exist

### Kuhaomi 26P

- **Capture formats:** 2K60 only
- **HDR:** Not specified
- **Color depth:** Not specified
- **Ease of setup:** Plug and play
- **Buying notes:** Rejects 4K outright - do not buy for a 4K screen

### AVerMedia GC575

- **Capture formats:** NV12 4K60 / P010 4K30
- **HDR:** 4K30
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** Flagship that dropped 4K60 HDR - not recommended

### AVerMedia GC571

- **Capture formats:** 2K60 / 4K30
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Plug and play
- **Buying notes:** Best 2K60 card for the money

### AVerMedia GC551G2

- **Capture formats:** 2K60 / 1080P120
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Plug and play
- **Buying notes:** Good match for Switch 2

### AVerMedia GC551

- **Capture formats:** 1080P60 / 2K30
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** Old entry model, 2K only at 30 fps

### AVerMedia GC553

- **Capture formats:** 4K30 NV12 / 1080P60
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** 5G port - cannot do 4K60

### AVerMedia GC553 Pro

- **Capture formats:** 4K30 NV12 / 2K50
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** EDID quirks; not recommended new

### AVerMedia GC535

- **Capture formats:** 1080P60
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** 1080P60 only

### Elgato 4K X

- **Capture formats:** 4K60 HDR10 / 1080P240
- **HDR:** 4K60
- **Color depth:** 10-bit
- **Ease of setup:** Plug and play
- **Buying notes:** VRR support; community members report successful use on AMD systems

### Acasis VC007 Pro

- **Capture formats:** 1080P60 YUY2 / 2K60
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Plug and play
- **Buying notes:** Same 9337G silicon as T800/T900/26P

### UGREEN UG701

- **Capture formats:** 4K60 MJPEG / 4K30 NV12
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** 4K passthrough uses the worst codec; flickers with DLSS5

### UGREEN CM700 / CM701

- **Capture formats:** 4K30
- **HDR:** Not specified
- **Color depth:** 8-bit
- **Ease of setup:** Not specified
- **Buying notes:** Strongly not recommended: washed out, dies early

---

Back to [Capture Card Index](Capture-Card-Index) · [Home](Home)
