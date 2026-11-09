> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · Michensen T911 (In-Depth)

---

## 0. 30-Second Verdict

- **One-line positioning**: an extremely good-value USB capture card that **unlocks YUY2 4K60 capture**.
- **Who it's for**: 4K displays, wanting 4K60 for PS5/Xbox/NS2 gameplay; wanting better color than NV12 without going PCIe; using stereo/headphones and **not needing 5.1**; budget under 1000.
- **Who it's not for**: anyone who needs 5.1/7.1 bitstream output (go AVerMedia); anyone who insists on 4K60 HDR (no USB card can do it).
- **Same chip**: on 10-30 the author relayed the manufacturer — "They say capture cards are all the same damn thing, completely transparent, **it's the same chip**".

---

## 1. Specs

| Item | Spec |
|---|---|
| Model | Michensen T911 (USB capture card) |
| Chip | **Same chip / same design** as the AVerMedia GC553G2 |
| Interface | USB 3.2 Gen2 (**10G port**, Type-C or a red/orange 10G port) |
| Capture formats | **NV12 4K60** / **YUY2 4K60 (55–57fps in practice)** / **P010 4K30 HDR** |
| Measured latency | **30–35ms** (the author, 10-10, 120fps slow motion, frame by frame) |
| Audio channels | **No 5.1** (stereo) |
| Passthrough | HDMI passthrough supported |
| Final price | **About 850 at the 2026 sale** |

---

## 2. The Group Owner's Tests (Retained from the Original Page)

**Latency**
- 4K60: **30–35ms** (measured by the author on 10-10; the video is available)
- A group member's retest: "Around 35, that's the latency at 60fps" (牛腩盖饭 10-10)
- On 10-13 the author posted the T911 latency test again, and a group member reacted "That low" (无敌Siuuu.... 10-13)

**How it feels in use**
- "**It works great**, **barely any difference** from plugging straight into my monitor" (富樫勇太 10-21, bought at the JD floor price of 820)
- "With a no-name 2130 I could still feel a bit of latency; **after switching to Michensen I can't feel it at all**" (翼 10-22)
- "**I can't feel the latency**" (玛卡巴卡 10-26, 4K144 input)
- "**I really can't feel the latency now** — let me try it in a competitive game" (a group member 11-02)
- "PS5 Pro + T911 playing Ghost of Yotei **works great, the latency is basically imperceptible**" (Yining M. 11-03)

---

## 3. Why People Say "Same Chip, More Aggressive Specs"

The author's own words on 10-20 are the most direct:
> "**The T911 even has YUY2 60**"
> "**The 553G2 only opens up to YUY2 50**"
> "The limit for a capture card is 10G"

| Card | 4K YUY2 | 4K60 NV12 | 4K30 HDR | 5.1 audio | Final price |
|---|---|---|---|---|---|
| **Michensen T911** | **60** (55–57 in practice) | ✅ | ✅ | ❌ | **850** |
| AVerMedia GC553G2 | 50 | ✅ | ✅ | ✅ | 1100–1385 |
| Kuhaomi G50 | 50 | ✅ | ✅ | ❌ | 750–1299 |
| ASUS 4KPRO | Cut down to 4K30 | ✅ | ✅ (8-bit banding) | ❌ | Discontinued |

> A group member named Hi (10-10): "The G2's YUY2 only does 50, which is actually an awkward frame rate"; 小然: "True, if it did 60 it would be perfect" — the T911 fills exactly that gap.

---

## 4. Choosing a Format (Read This First When the Card Arrives)

| What you need | Recommended setting | Notes |
|---|---|---|
| 4K60 for AAA games / watching | **4K60 NV12** | Most stable, lowest latency; a 10G port is more than enough |
| Better color (text/edges) | **4K YUY2 60** | 55–57fps in practice; use it if you can live with that |
| HDR games | **4K30 HDR (P010)** | Around 60ms latency; fine for RPGs and video, not for action games |
| 2K display / high refresh | **2K60 P010 or NV12** | "2K60 P010 latency is much lower than 4K30 P010" (kabuto 10-22) |
| 4K30 RGB24 | Usable | "The T911 can do 4K30 RGB24" (kabuto 10-20); best color, but heavy bandwidth pressure |

---

## 5. What Group Members Say (Quotes + Dates)

- **富樫勇太 (10-21)**: "Bought one at the floor price a few days ago" "**It works great**" "**Barely any difference from plugging straight into my monitor**"
- **翼 (10-22)**: "**After switching to Michensen I can't feel it**"
- **玛卡巴卡 (10-26)**: "On a 4K144" "**Can't feel the latency**"
- **kabuto (10-20)**: "**The T911 can do 4K30 RGB24**, pretty sick"
- **kabuto (10-22)**: "**2K60 P010 latency is much lower than 4K30 P010**; worst case, upscale it"
- **o x O ！！ (10-22)**: "Pinduoduo suddenly handed me a coupon, so I bought a T911 **for under 900** — the lowest price I've seen recently"
- **清 (10-19)**: "Snagged a T911 on Xianyu for **800**, no regrets"

---

## 6. Pitfalls to Avoid

1. **You must use a 10G port** (Type-C, or a red/orange port labeled 3.2 Gen2 on the motherboard). In a 5G port you only get 4K30.
2. **Use the original cable or a certified 10G cable**; a cheap cable will drop frames and drop the card.
3. **Remember to turn off HDCP on the PS5**, or you get a black screen.
4. **HDR has to be paired correctly**: capture format P010 plus PQ HDR10 selected manually in the software — don't use auto.
5. **4K YUY2 60 not reaching full rate (55–57) is normal**, it's the physical ceiling of a 10G port, not a fault.
6. **There is no 5.1 audio**; for Dolby, use an audio extractor or switch to an AVerMedia model.
7. Once it's set up, do one capture in OBS first to confirm the format and frame-rate ceiling, then go into Veyra.

---

## 7. Pricing and Buying

| Date | Price | Notes |
|---|---|---|
| 10-18 | Coupons + rebate, "under 1000" | The group owner's official channel |
| 10-21 | **820** bundling on JD | Group member's find (deal now over) |
| 10-22 | **Under 900** after Pinduoduo coupon | Group member's find |
| 10-30 | **850** | the 2026 sale scheme announced |

**the 2026 sale Playbook (Follow These Steps)**
1. Search "**the official channel**" on Douyin, enter the official channel, and pick the T911;
2. Claim the store coupon and **bundle up to 5000** (bundled within the store, refundable);
3. Pay around **1000** (980 if you bundle well);
4. After confirming receipt, message the group owner for **
5. **The final cost lands at about 850**.

---

## 8. FAQ

**Q: Why does 4K YUY2 60 only reach 55–57 frames?**
A: The bandwidth ceiling of a 10G port — a physical limit. For a full 60fps use NV12, or go PCIe.

**Q: What exactly is the difference from the 553G2?**
A: Same chip; the T911 opens YUY2 up to 60 (the 553G2 is locked at 50); the T911 has no 5.1; the T911 is 200–500 cheaper.

**Q: Is the 911 Pro / Ultra worth buying?**
A: "The 911 Pro should make no difference, spec-wise" (the author 10-11) — **pick by price, buy whichever is cheaper**.

**Q: Can it do 4K60 HDR?**
A: No. For 4K60 HDR over USB, only Magewell (20G USB-C) can do it today; if you want 4K60 HDR, go PCIe.

**Q: Does it overheat?**
A: A USB card will run warm during long 4K60 sessions, which is normal; keep it ventilated and don't stuff it somewhere enclosed.

---

## This Update and Expansion (2026-10-06 – 11-05)

> Filtered from the 2026-10-06 – 11-05 records of 7 discussion groups: **86** relevant messages, with speakers and dates kept.

- **About 850 all-in at the 2026 sale**, the official channel "the official channel".
- **4K YUY2 60**: the 553G2 only reaches 50 (the author 10-20); on a 10G port it actually runs at **55–57fps**.
- **Same chip**: on 10-30 the author relayed the manufacturer — "capture cards are all about the same, it's the same chip".
- **No 5.1 audio**.

### New Questions & Answers

**Q1: Quick question — I have a 2K360 OLED monitor, I asked Doubao and it said the Michensen T900 upgrade model would satisfy my HDR + VRR needs with low latency; can anyone here say how it is, and do I need the T911 Pro?** (qwer 10-07)

### Fixes and Reminders

- I don't have a T900 on hand; I only have the T800 and the T911 (the author 10-12)
- The 911 is at the AVerMedia 553G2's spec level (the author 10-12)
- Anyone buying a capture card right now: the T911 in my the official channel can get down to about 850, just found out (the author 10-30)
- I played 2K60 HDR on the T911 today and it felt great (the author 10-11)
- I also returned the 553G2 and switched to the T911, found them all laggy, so forget it, might as well play on what I had (o x O ！！ 10-26)
- If you're buying the 553G2, you could also look at this Michensen T911 I recently got — about 1000 after the
- 1. T800 2K, 2. 27P 2K, 3. T911 4K (the author 10-15)

### Group Member Quotes

> "I also returned the 553G2 and switched to the T911, found them all laggy, so forget it, might as well play on what I had"
>
> — **o x O ！！** (10-26)

> "If you're buying the 553G2, you could also look at this Michensen T911 I recently got — about 1000 after the
>
> — **Likely7** (10-11)

> "Only the T911 can do 4K60 YUY2, the T900 can't even do that"
>
> — **kabuto** (10-18)

> "4K30 P010? I looked it up and it seems the T911 can't do it"
>
> — **kabuto** (10-20)

> "Still, drop the capture resolution a notch if you can — I tested it myself on the T911: 2K60 P010 latency is much lower than 4K30 P010, worst case you upscale"
>
> — **kabuto** (10-22)

> "But the T911 has a problem: with 4K at YUY2 60, the low frames aren't stable, only around 60–70. At YUY2 50 the low frames are higher, 80–90"
>
> — **a白鹿巷-引路日本留学答疑解惑～** (10-23)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cable
