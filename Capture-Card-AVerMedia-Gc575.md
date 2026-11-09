> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · AVerMedia GC575

---

## Capture Card Volume · Other AVerMedia Models (GC575 / GC535 / GC551G2 / GC550) [In-Depth Edition]

## One-Line Positioning: the "spectator section" of AVerMedia's lineup — the 575 gets slammed for a "flagship that cut 4K60 HDR"; the 535 is controversial;
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 1. GC575 (PCIe, the focus of this tier) ════════════════

[Spec controversy (the group's biggest gripe)]

- "The 575 is a rather awkward card", "It is supposed to be the flagship and they cut 4K60 HDR" (Hi)

- "Even the previous-gen 573 can capture 4K60 HDR, and the new 575 goes backwards" (Hi)

- "The 575 I bought only does 4K30 in P010 — I am speechless. Meanwhile the 573 does 60" (SugaryM)

- "With HDR on, the 575's 4K can only do P010 30Hz; seems there is no other HDR option" (Allen Lee)

- In RGB the 575 is only 4K30; it adds HDMI 2.1 ("the 575 has it too — 2.1 is useless"); HDR is "full-spec"

- "The 575 uses the same solution as the G2" (a comment); "the 575 costs 2200"; "the 575 has more latency than the 573 — you are better off with last gen's flagship 573"

- "The 575 is a trap among capture cards at this price", "The 575 rips you off — it will not even give you 4K60 HDR and it costs more" (Hi)

[Positive experience (the same user's other side, Allen Lee Xbox)]

- "4K HDR plus frame interpolation on the 575 — almost no latency, feels great"

- "I capture 4K HDR at 30 on the 575 and it still feels smooth to me, the latency is low"

- "The 575 capturing 2K60 HDR from the Switch 2 is basically perfect"

- Note how he uses it: 4K HDR only at 30Hz + P010 + interpolation to 60 — if you accept 30fps HDR, this is the experience

[Q&A]
Q: Is the 575 worth buying?
A: Think it through first: if you need 4K60 HDR → 573 / MK2 (stronger at the same price); if you need 4K HDR and accept 30Hz → the 575 works
("almost no latency, feels great", thanks to interpolation); if you need 2K60 HDR (Switch 2) → "basically perfect".
Buy it purely because "the model number is higher, newer, stronger" and you will get burned — "higher model number but worse?", "I got fooled by the 575" (Allen Lee).
Q: How do I choose between the 575 and the 573?
A: On capture capability alone: "the 573 beats the 575" (Hi); the 573 can do 4K60 HDR (but has many problems, see the 573 volume);
the 575 wins on HDMI 2.1 / being new (but its capture specs are worse). "I originally wanted the 575, then one look showed it cannot even match the 573" (小胡)
Q: Price reference: 1900 (what I paid at the end of last month) / 2200 (list price)

at the same price it is worse than the 575" "the 535 cannot record 5.1, and its HDR is the same as the 553G2 — only 4K30"
[Conclusion] It is a streaming-oriented card; gamers / capture-focused users should choose carefully; when the two camps conflict, go by the "capture spec table"

- Audio problem (ハスタンの月色): "the embedded audio either freezes or is still silent" → troubleshooting: select the capture card in both Windows and the software;
"the software has claimed the capture card, so OBS cannot capture from it either" (a capture card can only be used by one program at a time)

how does the capture card's picture look?" → the author replied "other AMD GPU users say it is normal" (treat it as an isolated AMD GPU case: send the logs and investigate)
("it is not a capture card problem") → when the 2K frame rate will not come up, lower the in-Veyra rendering load first

════════════════ 4. Overall Buying Advice ════════════════

- Need 4K60 HDR: GC573 (if it is in budget) or Elgato 4K60 Pro MK2 / 4K Pro (if the budget allows) — the 575 does not deliver

- Need 2K60: the GC553G2 is enough; or the Kuhaomi 27P / Michensen T800 (half the price, 10-15ms)

- Need multichannel audio for streaming: the AVerMedia line (Dolby 5.1) is a unique selling point, but watch the 5.1/HDR limits of the 575/535

- General rule: before buying any AVerMedia model, go through the "capture format table" item by item (resolution × format × frame rate × HDR)
— "Check before you buy" (Aitor); "Passthrough specs are useless to us" (the author)
================================================================

---

## This Update (2026-11-05)

- "A flagship that cut 4K60 HDR": 4K HDR only does P010 30Hz, which the group calls "toothpaste in reverse"; at the same price the 573 / 4K Pro are better.

## This Update and Expansion (2026-10-06 to 11-05)

> Filtered from the records of 7 chat groups, 2026-10-06 to 11-05: **61** relevant messages, with speakers and dates preserved.

- "A flagship that cut 4K60 HDR": 4K HDR only does P010 30Hz.
- At the same price the 573 / 4K Pro are better.

### Workarounds and Reminders

- The 575 only supports 4K 30 HDR and does not support RGB [facepalm] (小池塘, 10-08)
- My AVerMedia GC575 arrived yesterday. I first wanted to capture 3440*1440 at 120Hz, but it only captures 3440*1440 at 59.97Hz. With a 3440*1440 120Hz input the capture becomes 3840*2160-based, and then the Veyra picture turns into an ultrawide inside an ultrawide... (NORTHSTAR, 10-16)
- This 575 really is a joke [facepalm] — nearly double the price of the 573, and all it adds is 4K144 passthrough, VRR and HDMI 2.1, but every recording format is 4K30; only NV12 supports 4K60, while the 573 supports 4K60 in every format [facepalm] (🍃, 10-16)
- The GC575 really is a mess: for 3440x1440 at 100Hz high refresh you first have to switch to the HDMI 2.0 (120Hz) version, and the input resolution/refresh rate can only be set to 99.98Hz, otherwise it becomes 21:9 wrapped inside 16:9. Recording is also only 3440x1440 60Hz YUV2 (NORTHSTAR, 10-16)
- On the AVerMedia GC575 with an ultrawide you need to enable 3440x1440 120Hz priority first; then passthrough can do ultrawide at 120, while recording is YUV2 60Hz (NORTHSTAR, 10-17)
- I have a 575 that covers the ultrawide, and I want to try 4K60 HDR, plus 4K120 HDR passthrough, because my TV supports 4K120 HDR [facepalm] — purely for the fun of tinkering (NORTHSTAR, 10-21)

### Group Members in Their Own Words

> "Do not run it above 575W for long; use the stock ATX 3.1 cable and seat the connector firmly without plugging and unplugging it often, and the chance of burning is very low"
>
> — **Focus** (10-08)

> "@4080+GC575 +XSX, do you get unstable lows?"
>
> — **Morgan** (10-08)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cables
