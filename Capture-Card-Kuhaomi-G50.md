> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · Kuhaomi G50

---

## Capture Card Volume · Kuhaomi G50 (4K60 Tier) [Deep Dive]

## One-line positioning: the 4K60 model the author's official channel pushes most; "same design/chip as the AVerMedia 553G2" "that's what the manufacturer said";
supports HDR (4K30) + VRR, 4K60 NV12 measures 35-40ms — one of the standard answers for 4K60 over USB.
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 0. 30-Second Verdict ════════════════
[Who it's for]users who need 4K60 (gaming/streaming) + budget 700-1000 + need HDR 4K30 + need VRR (NS2)
[Who it's not for]anyone who needs Dolby 5.1 multichannel (pick the AVerMedia G2); anyone who needs 4K60 HDR (USB can't do it, only PCIe/Magewell);
anyone who needs extremely low 4K60 latency (35ms is the USB limit; anything lower means PCIe)
[In one line]"The G50 is the same design and chip as the G2" (the author) — it takes the AVerMedia G2's features, drops the 5.1 audio, and adds a lower price.

════════════════ 1. Specs and Capabilities ════════════════

════════════════ 2. Recommended Settings (Follow Step by Step) ════════════════
1.[Before buying]Check whether the motherboard/case has a 10G USB port — "the most obvious way is to look at the back of the case for an orange USB port"
"the 3.2 orange port"; if there isn't one, "don't be the guy who buys it and then finds out the motherboard has no port" (牛腩盖饭)
2.[Wiring]Console → capture card IN; OUT → monitor (optional passthrough); USB → 10G port
3.[Capture format]SDR: NV12 4K60; HDR: P010 (+ select PQ HDR10 manually in Veyra)
4.[NS2]VRR requires both the console and the capture card to support it (the G50 is the only one of the three that does)
5.[Audio]In Veyra select the capture card device; in Windows select the capture card + Listen (see Chapter D of manual 01)
6.[Latency expectations]4K60 NV12 is about 35-40ms; "if you need lower latency than that, USB can't help you, you'll have to go PCIe" (the author)

════════════════ 3. ★Complete FAQ Troubleshooting Manual (Copy and Use) ════════════════

── Q2 What's the relationship between the G50 and the AVerMedia G2? Why recommend it?

- Same design: "The G50 is the same design and chip as the G2" "that's what the manufacturer said" (the author); an early user: "Performance is the same as the 553G2,
but it has no 5.1 audio track" "it uses the same chip"

- vs the ASUS 4KPRO (same-design competitor): "The G50 is better than the ASUS" (牛腩盖饭); the ASUS is discontinued with no firmware maintenance,
while the G50 has cooling and after-sales support; "(There was a G50 on Xianyu for 500) gone in seconds"

── Q3 What is the G50's latency really?

- 4K60 NV12: about 35-40ms (the author's official channel figure); "very impressive" (the author, responding to "How is the G50's latency?")

- Comparison: 2K60 cards (27P/T800) about 10-15ms; PCIe (573/MK.2) 12-33ms; Magewell (the USB flagship) 5-55ms, disputed

- "If you need lower latency than that, USB can't help you, you'll have to go PCIe" (the author's own words)

── Q4 Does it support HDR? Can it do 4K60 HDR?

- HDR is supported, but only at 4K30 ("HDR needs the G50's spec" "the 553G2 can also only go up to 4K30")

- 4K60 HDR: among USB devices only the Magewell 4K Pro (20G port) can do it; otherwise you need a direct PCIe card (573/MK.2/4K Pro)

── Q5 Does it work with Switch 2 / VRR?

- "Only the G50 does it" (the author; the 27P/T800 don't support VRR)

- "A group member tested it on NS2 with no problems" (DRAKE)

- NS2 game test: 熊猫 playing The Witcher 3 on the 27P was "super smooth" (the G50 is the higher tier of the same family)

── Q6 How do I choose between this and the 27P/T800? (2K vs 4K)

- 2K display: the 27P or T800 is enough — "if your screen is 2K, just get the 27P"

- 4K display: the G50 (4K60 NV12); "if you want 4K60, look at the G50, the G50 gives

- The switching logic: "For 2K, the T800 and 27P are actually plenty" "there's no need to go to a 4K capture card" "with 4K, if your monitor doesn't support it, there's no point" (牛腩盖饭)

── Q7 Why can't I get RGB format to open?

- The G50 uses the same design as the 553G2: RGB tops out at 4K30 (bandwidth bottleneck); "even if you go to a 553G2, RGB is still only 4K30 RGB" (the author)

- An error/unsupported result is normal; switch to NV12 (SDR) or P010 (HDR)

════════════════ 4. Known Issues and a Little History ════════════════

- Early "blind box" period: right after launch, "nobody has tested the G50" "the G50 is a blind box" (DRAKE) — because there was no hands-on group data yet;

- "The biggest drawback of the ASUS compared to the Kuhaomi G50 is that it's discontinued" — DRAKE's quote was actually about the ASUS (the G50 is the competitor at that price)

- Known weaknesses: no 5.1, HDR only at 4K30, RGB only at 4K30 — all inherent limits of the "same design", not faults

- If you hit "no sound / wrong color" and the like: work through the general flow in manual 01 (audio → select the capture card; HDR → P010 + PQ)

════════════════ 5. Pricing and Buying Advice ════════════════

- Purchase checklist:
□ The motherboard has a 10G USB port (orange/Type-C)
□ Confirm you're ordering from the author's official channel or the official store (warranty)
□ Need a 5.1 audio track → switch to the AVerMedia G2; need 4K60 HDR → switch to a PCIe card

- Group member quote: "If you want 4K60, look at the G50" "(The G50) is very impressive"

════════════════ 6. Selected Group Member Quotes ════════════════

- "The G50 is the same design and chip as the G2" "that's what the manufacturer said" (the author)

- "I bought mine used on Xianyu for 600; the Kuhaomi G50 performs the same as the 553G2 but has no 5.1 audio track" (开飞机的舒克)

- "The G50 is better than the ASUS" "honestly the G50's configuration is more luxurious" (牛腩盖饭)

- "The G50 is aimed at the G2, while the other two (T800/27P) are aimed at the Pro" (牛腩盖饭)
================================================================

---

## This Update (2026-11-05)

- Same design as the 553G2, 4K60 NV12 / 4K30 HDR, latency 35–40ms (group-tested).
- **4K YUY2 is only 50**, while the T911 does 60; the price gap between them is 100–400, and on 10-30 the author said they're "about the same".

## This Update and Expansion (2026-10-06 – 11-05)

> Filtered from the 2026-10-06 – 11-05 records of 7 discussion groups: **56** relevant messages, with speakers and dates kept.

- Same design as the 553G2, 4K60 NV12 / 4K30 HDR, 35–40ms; **4K YUY2 is only 50**.
- The author, 10-30: the G50 and the T911 are "about the same"; pick by price.

### Fixes and Reminders

- The 553G2, G50 and these other 3.2 Gen2 cards all have about the same latency (the author 10-13)
- Either the T911 or the G50 works, same specs (the author 10-15)
- The G50 can do 4K30 HDR, the Michensen can't, everything else is the same (kabuto 10-20)
- The few G50s in the group right now don't have the problem you're describing (the author 10-28)
- The G50, 553G2, 911 and the rest all use the same chip (the author 10-30)
- You'll need to adjust the audio gain on the Windows side for the G50; the default is a bit blown out (the author 10-30)
- Kuhaomi is the G50, Michensen is the T911 (the author 10-09)
- A group member bought a G50 through me before and said it was great (the author 10-09)

### Group Member Quotes

> "It seems the Kuhaomi G50 has lower latency than this one"
>
> — **Jason** (10-12)

> "The 553G2, G50 and these other 3.2 Gen2 cards all have about the same latency"
>
> — **Likely7** (10-13)

> "So I'm considering the G50 the group owner recommends"
>
> — **Remote_Sky** (10-10)

> "The G50 can do 4K30 HDR, the Michensen can't, everything else is the same"
>
> — **kabuto** (10-20)

> "The boss says the G50 is 30-40 latency, mine measures 50"
>
> — **😀** (10-30)

> "Capture card G50, stopwatch-measured latency 50"
>
> — **😀** (10-30)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cable
