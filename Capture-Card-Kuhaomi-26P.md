> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · Kuhaomi 26P

---

## Capture Card Volume · Kuhaomi 26P and 27P (2K60 Tier) [Deep Dive]

26P = the old model (cheap but full of pitfalls: 2K only, 4K formats unsupported, marketing tricks).
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 0. 30-Second Verdict ════════════════
[Who it's for]2K 60Hz/high-refresh display players; budget 600-800; console players (PS5/NS2) who want low latency
[Who it's not for]4K display users (these two don't do 4K60, and upscaling will be blurry — "capturing 1080P on a 4K screen and upscaling is definitely still blurry");
anyone who needs HDR (neither the 27P nor the 26P supports it; for HDR pick the G50); anyone who needs VRR (only the G50 supports it)

[Specs and Tests]

- Positioning: a 2K60 USB card; latency: measured 10-12ms (the group owner's latest official channel figure; early in-group tests were around 16ms)

- Power: USB powered, no external power needed ("no external power needed")

- VRR: not supported ("only the G50 does")

- The author's official channel "the official channel": a flat 15% of the purchase price back

[Use Cases]

you can still land at 40-50ms total latency" → the author confirmed "Yes"

════════════════ 2. Kuhaomi 26P (the old model, pitfalls ahead) ════════════════
[Marketing vs Reality]

- The JD product name: "Kuhaomi 26P 4K60 Ultra HD Capture Card" — actually USB 3.2 Gen1 (5Gbps):
"NV12 only does 4K30" "RGB, 2K30, drag this guy out of here" (Hi); "the classic MJPEG '4K60' marketing" (Yoloッ)

- User test (黯淡的忧伤): "I picked up a Kuhaomi 26P on Xianyu for 300, and with the boss's software it only goes up to 2K,
switch to 4K and it says unsupported format" "This 26P card can go straight to 2K60, didn't use frame interpolation" "the moment I use 4K30 it says the format is unsupported"
→ "I'm planning to sell the 26P, it can only do a 2K picture"

- 咖喱: "My Kuhaomi 26P can only do 1080P60 HDR now" "Selling a Kuhaomi 26P for 300, anyone want it" (no takers)
[What's good about it]

- 2K60 direct capture works; "The Kuhaomi 26P latency is really low" "stacked together it's only 10 latency" "50 total latency" "you don't feel it when playing" (L)
"2K RGB is only 13ms"; a group test showed 10-20ms

- Cheap: 300-350 on Xianyu; "the 26P is quite a bit cheaper than the 27P used"; has RGB lighting ("a bit of an esports look")

- 26P vs 27P difference (the author): "The specs are about the same, they optimized some other things" "that's what the manufacturer told me"

════════════════ 3. ★Complete FAQ Troubleshooting Manual (Copy and Use) ════════════════

── Q1 [Frequently Asked]No sound when an NS2/console is connected — how do I set it up?
[Standard path] (the author's own words to 熊猫; just follow it):

1. In Veyra, select "hdmi Kuhaomi" as the audio input

1. Audio input → "the capture card one" (select the capture card device)
Quote: Likely7: "Select hdmi Kuhaomi" "Audio input" "The capture card one" → the user: "!!" "It works" "Thank you"
[General note]Also select the capture card in Windows sound output; you need to enable "Listen" to hear it on the PC

── Q2 Selecting RGB format gives an error / it won't open?

- "Bandwidth bottleneck; even if you go to a 553G2, RGB is still only 4K30 RGB" (the author)

- Fix: use NV12 for SDR; if you want better color, use RGB at the 1080P tier; don't pick RGB24 at high resolution

── Q3 Does it support HDR? What if I want HDR?

- 27P/26P: HDR is not supported (the author confirms)

- Alternative 1: turn on RTX HDR in the software ("turning on RTX HDR works too" — Minions)

- Alternative 2: pay more for the G50 ("HDR needs the G50's spec")

── Q4 Does it support VRR? (a frequent question from NS2 users)

- Need VRR (NS2): choose the G50

── Q5 How do I choose between this and the T800/G50?

- 4K needs: the G50; "if you want 4K60, look at the G50, the G50 also gives

── Q6 Is the latency low enough? What can I play on it?

- Reference total latency: PS5 at 2K60 + DLSS 5 + frame generation ≈ 40-50ms total (terry li's estimate, confirmed by the author)

── Q7 Should I buy the 26P or the 27P?

- If the budget allows, buy the 27P; the 26P only suits "2K screen + rock-bottom budget",
and you have to see its "4K60" for what it is — marketing talk (in practice it only does 2K60/1080P60 HDR)

════════════════ 4. Pricing and Buying Advice ════════════════

- 27P: about the 600-700 range after the official channel's

- Purchase checklist:
□ The monitor is 2K or 1080P (don't buy for a 4K screen)
□ You accept no HDR (or substitute RTX HDR) / no VRR (for VRR choose the G50)

- Tested consensus: "for 2K 60 NV12, most USB capture cards sit at 10-15ms latency" (牛腩盖饭)

════════════════ 5. Selected Group Member Quotes ════════════════

- "The Kuhaomi 26P latency is really low" "stacked together it's only 10 latency" (L)

- "This 26P card can go straight to 2K60" "the moment I use 4K30 it says the format is unsupported" (黯淡的忧伤)
================================================================

---

## This Update (2026-11-05)

- Shares the **9337G** chip with the T800/T900 and the Acasis 007 X7 (Janus 10-15).
- The author, 10-20: "**For the 26P, just look at the 27P**" — the price gap isn't big, so go with the 27P.

## This Update and Expansion (2026-10-06 – 11-05)

> Filtered from the 2026-10-06 – 11-05 records of 7 discussion groups: **13** relevant messages, with speakers and dates kept.

- Shares the **9337G** chip with the T800/T900 and the Acasis 007 X7 (Janus 10-15).
- The author, 10-20: "**For the 26P, just look at the 27P**".

### Fixes and Reminders

- For example the Acasis VC007 Pro, or the Kuhaomi 26P, AVerMedia (the author 11-03)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cable
