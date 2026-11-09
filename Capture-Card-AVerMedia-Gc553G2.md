> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · AVerMedia GC553G2

---

## Capture Card Volume · AVerMedia GC553G2 (incl. GC553G2B / nicknamed "G2") [In-Depth Edition]

## One-Line Positioning: the benchmark USB capture card — 10-bit color with no banding, one of the only series with Dolby 5.1, VRR,
4K60 NV12 at about 33ms; "Within USB's limits there is no weak spot — and if there is one, that is USB's fault" (Hi).
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 0. 30-Second Verdict ════════════════
[Who it's for] USB users who need accurate color (10-bit), a Dolby 5.1 audio track and plug-and-play stability; budget 1000-1600
[Who it's not for] Anyone who needs 4K60 HDR (USB cannot do it — only 4K30 HDR); anyone who needs 15ms-class latency (USB tops out around 35ms)
[In one line] "The 553G2 is definitely fine — lots of people in the group use one, so it is probably your settings" (the author) —
when something goes wrong it is nine times out of ten settings or environment, so start with the Q&A in this document.

════════════════ 1. Specs and Capabilities ════════════════

════════════════ 2. Recommended Settings (Follow Step by Step) ════════════════
1. [USB port] It has to be 10G: Type-C or the orange USB 3.2 port — "white is 2.0, blue is 3.0, orange is 3.2";
the classic symptom of plugging into a 5G port is "no 4K60 option / only 30"; if you have no A port that does 10G, buy a 10G adapter or plug straight into a C port
2. [SDR] NV12 4K60 (lowest latency); for better color you can use YUY2 4K50 / RGB 4K30
3. [HDR] P010 4K30 + manually specify PQ HDR10 inside Veyra ("HDR can only use P010; set the input color to PQ HDR10" — Aitor)
4. [Dolby 5.1] Set the PS5 audio output to Dolby; OBS needs the AVerMedia plug-in installed to recognize it (see Q7)
5. [Frame interpolation pairing] XESS 2x (the author's recommended combo: AMD optical flow + XESS 2x + NVIDIA App AI frame interpolation)

════════════════ 3. ★Complete Troubleshooting Manual for Common Issues (Copy and Use) ════════════════

── Q1 [Common] The HDR picture is too dark / the gap versus native PS5 is large
[Case] A 553G2B user (Liyi): "How can I capture a PC picture whose HDR effect matches the PS5? The gap right now is pretty big";
Morgan: "P010, HDR mode is so dark — how do I adjust this brightness?"
[Fix] In this order:

1. The capture format must be P010 ("HDR can only use P010; set the input color to PQ HDR10" — Aitor)

2. Manually specify PQ HDR10 as the input color inside Veyra

3. Turn on HDR in Windows (all three ends on: PS5 / Windows / monitor)

4. Turn on HDR on the monitor and calibrate it (Morgan in the end: "After calibrating HDR the color is spot on")

5. Still looks dark: check whether you skipped step 3 — "You probably have a setting wrong somewhere; native HDR on the PS5 is very bright" (Liyi)

── Q2 [Common] There is no sound — how do I troubleshoot it?
[First principle] The author: "The 553G2 is definitely fine — lots of people in the group use one, so it is probably your settings" (Hiver's case)
[Troubleshooting chain]

1. In Windows select the device with the same name as the capture card for audio output; in the software select the capture card for audio and enable monitoring

2. When going through Dolby: the software side only accepts PCM — "Only PCM produces sound, whether you are on the PC's stereo speakers
or a 5.1.2 AV receiver, it is all the same" (Hi); set the PS5 audio output to "Dolby"

3. To hear Dolby multichannel in OBS, install the AVerMedia plug-in (AVerMediaMultichannelAudio.zip)

4. Last resort when you have picture but no sound: toggle HDCP in the PS5 settings ("Toggle HDCP in the PS5 settings and you will have sound" — James)

── Q3 [Common] It never holds 60fps — "input frame rate insufficient" (bouncing between 53 and 56)
[Full case] Kevin (PS5 Pro + GC553G2B): "Why does it never hold 60fps and say input frame rate insufficient?" "The capture card driver and
VRR on the PS5 Pro are both off — toggling makes little difference, it still bounces between 53 and 56"
[The author's complete troubleshooting chain (follow it exactly)]:

1. "What format are you capturing in? MJPEG?" — first confirm you have not accidentally used MJPEG

2. "Try turning VRR off" — on both the capture card side and the console side

3. "Try testing the actual capture frame rate in OBS"

4. Verdict: "If OBS also shows 53-56 it is a capture card issue; if OBS is normal, send me the logs folder in the root directory"
(In this case OBS "sat pinned at 60/60", so the logs went to the author to investigate — follow the same process if you run into this)

── Q4 Tearing in the picture after frame interpolation
[Case] 方宇轩 (GC553G2): "With XESS frame interpolation I basically cannot feel the added latency... what bothers me is that the picture
tears when it interpolates. I just have to get used to it — but being able to play 4K60 on a regular PS5 already feels great"
[Mitigation] Set the monitor to 120Hz; turn on V-Sync (the author: "Frame sync — just turn on V-Sync and you are fine");
interpolating a 60fps source to 120 tears less than 30 to 60

── Q5 USB port / cable issues

- "No 4K60 option / only 4K30" → check whether the USB port is 5G ("it has to be 10G")

- The adapter has to be 10G ("a 3.0 adapter does not fit"); prefer plugging straight into Type-C

- Use the stock Type-C data cable ("doesn't the 553G2 come with its own Type-C cable?")

- Plugging into the wrong port wastes the card: "Buying such an expensive card and putting it in a 3.0 port is a waste" (风雨兼程)

── Q6 Why can't RGB do 4K60?

- It is a bandwidth bottleneck and that is normal ("Even on a 553G2, RGB is still only 4K30 RGB" — the author)

- If you need RGB 4K60, you have to go PCIe (573 / Elgato MK2)

- Fun detail: one user reports "you have to turn off HDMI 2.1 before the RGB option appears" (discussion between 隐逆 and Hi) — worth trying if you need it

── Q7 How do I get Dolby 5.1 / Atmos?

- 5.1: set the PS5 audio to Dolby; "the 553G2 only outputs a 5.1 audio track with Dolby enabled"; it only supports the oldest Dolby Digital
5.1 (AC3) — "the patent expired, so they are skirting the edge" (Hi, after asking AVerMedia support)

- 7.1 / Atmos: AVerMedia does not support it — "Anything above Dolby multichannel 5.1 — 7.1 and Dolby Atmos — AVerMedia does not support either"

- If you want Atmos: an audio extractor / splitter setup (PS5 → splitter → one path to the AV receiver, one to the capture card; see document 05)

- OBS needs the plug-in installed to recognize Dolby (AVerMediaMultichannelAudio.zip)

── Q8 What is the latency?

- 4K60 NV12: 33ms (measured by several people); "I measured the G2 at around 33", "33 ms"

- 4K30 HDR: around 90ms ("but 4K30 HDR does not have that latency", "more than double")

- YouTube reviews cite 59ms (different test methods); "Don't trust OBS benchmark screenshots"

- "If you need lower latency than that, USB cannot satisfy you — you have to go PCIe" (the author)

── Q9 How do I choose between this and the Kuhaomi G50 / ASUS 4KPRO? (same-solution competitors)

- G50: cheaper but no 5.1; "the G50 uses the same chip as the 553G2" (the author)

- ASUS 4KPRO: price has gone up + discontinued with no more firmware; lacks 5.1 / YUY2 4K50; 8-bit HDR

- Why pick the G2: 10-bit color, Dolby 5.1, stable AVerMedia after-sales — "From every comparison, the G2 has no flaws besides being a bit pricier"

════════════════ 4. Prices and Buying Advice ════════════════

- JD 1400-1600; on sale 1200-1300; used on Xianyu 850-1100 (one sold at 1050)

- "AVerMedia carries a big premium... 200-300 more than a normal brand"

- A group member's read: "The AVerMedia G2 is already the ceiling for USB capture cards", "At the 1500 price point the G2 has topped out, 4K30 HDR"

════════════════ 5. Selected Quotes from Group Members ════════════════

- "The 553G2 is definitely fine — lots of people in the group use one" (the author)

- "Within USB's limits there is no weak spot; if there is one, it is USB's fault" (Hi)

- "After comparing within Group 1, the 553G2's picture quality has no issues, and 4K HDR color shows no banding", "The G2's main thing is 10-bit capture" (DRAKE)

- "The G2 is the one true god", "Join our G2 cult" (DRAKE)

- "So everyone in the group running an AVerMedia 553G2 is an idiot?... The few-hundred-yuan ones are what most people use" (the author, defending the card)
================================================================

---

## This Update (2026-11-05)

- **4K60 NV12 works, 4K HDR is only 30, YUY is only 50** (the author, 10-07).
- 4K30 HDR is itself 60–80ms (Shuuichi, 10-08); the author suggests "capture 4K60 and the latency halves".
- The only evergreen USB model with a 5.1 channel track; 3.2 Gen2 cards in this class all have similar latency (the author, 10-13).

## This Update and Expansion (2026-10-06 to 11-05)

> Filtered from the records of 7 chat groups, 2026-10-06 to 11-05: **240** relevant messages, with speakers and dates preserved.

- **4K60 NV12 works, 4K HDR is only 30, YUY is only 50** (the author, 10-07).
- 4K30 HDR is itself 60–80ms; the author suggests "capture 4K60 and the latency halves".
- The only evergreen USB model with 5.1.

### Workarounds and Reminders

- That is why I returned the G2 — though if you do not need HDR, 4K60 is still fine (Focus, 10-10)
- The 911 is the same spec class as the AVerMedia 553G2 (the author, 10-12)
- The 553G2, the G50 and these other 3.2 Gen2 cards actually all have similar latency (the author, 10-13)
- Hit a bug — not sure if it is the box or the software. With the 553G2 box, if the PS5 goes into standby overnight and then I turn it back on it freezes and the screen goes black, then recovers, then freezes and goes black again, on and on. Shutting the PS5 down and restarting fixes it. Thought it was my GPU, but other games run fine (手机维修📱18968424444, 10-09)
- My GC553G2 was fine once I updated the firmware. Out of the box it would not work when plugged in (- 像雾像雨又像风 -, 10-10)
- The problem is that with the 553G2 you can only have one of 4K60 and HDR (尚晓阳, 10-11)
- I already bought the 553G2 — my motherboard has no PCIe slot left, otherwise I would have gone PCIe (W, 10-11)

### Group Members in Their Own Words

> "I used the G2 before, and after switching to the 4K Pro I feel the 4K Pro has lower latency [facepalm]"
>
> — **蚂蚱儿** (10-06)

> "Is the 553G2's 2K60 HDR also in the ten-odd-ms latency range?"
>
> — **Milk** (10-06)

> "The 553G2B being plug-and-play is exactly what I am happy with"
>
> — **威猛先生** (10-08)

> "That is why I returned the G2 — though if you do not need HDR, 4K60 is still fine"
>
> — **Focus** (10-10)

> "The 553G2, the G50 and these other 3.2 Gen2 cards actually all have similar latency"
>
> — **Likely7** (10-13)

> "@5090+553 what config are you running on the 553G2, and what is the latency?"
>
> — **Morgan** (10-06)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cables
