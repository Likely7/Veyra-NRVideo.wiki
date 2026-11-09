> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · Other Brands and Budget Cards

---

## Capture Card Volume · Other Brands and Budget Cards Quick Reference [In-depth Edition]

## Includes: Hagibis, Createstar 9201, BLACKMAGIC, reference-design ms2130s/2131s, 氧讯, Philips,
and the group's consensus on "tens-of-yuan ~ 300-yuan budget cards"

## Note: on budget cards like the MS2131s, 4k/2k is mostly fake 4K/2K, and group members have already been caught out
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 1. Hagibis — not recommended ════════════════

- A 599-yuan model owner (疾风), full record: after buying, "Hagibis is garbage" (said twice);
after switching to the ASUS 4KPRO it was "much smoother"; contradictory seller claims: "the seller said it doesn't support (HDR), but the seller's video on Bilibili says it does"

- Another user (variable): "Hagibis is garbage" "the color display is a pile of crap"

- A group member's explanation (月光疾风): "all those 海贝思锦 things are ms rebadges — take the reference design, print a shell, and charge you tens or a hundred more"

- Conclusion: paying 599 for a rebadged ms2130 isn't recommended; at that price pick a Lvjuneng / reference-design ms2130s

════════════════ 2. Createstar 9201 (Thunderbolt 3) — a latency failure case ════════════════

- The purchase: the user "I'm looking at the Createstar 9201" → Likely7 warned "with those specs usb bandwidth won't be enough" →
the user insisted "this is Thunderbolt 3" "Thunderbolt 3's 20G should be enough" → bought it to compare

- The outcome (important): "I returned it after one day. Measured the latency at 67ms; playing feels disconnected, couldn't stand it"

- Conclusion: Thunderbolt 3's 20G bandwidth is enough but the latency doesn't make the grade (67ms) — 20G ≠ low latency,
so when buying a premium external card, always check the measured latency

════════════════ 3. BLACKMAGIC — pro cards don't fit the gaming scenario ════════════════

- The user (LJY)'s complete bug report: "PS5PRO set to 2160P 60 frames, with the uploader's software it only captures 4K36 frames
(with OBS or POTPLAY I can capture 4K60 frames)" "there's also a message in the bottom right saying the input timeline is abnormal"

- The diagnosis: cxh suggested "try turning off all the processing first" → the user "but I'm doing pure capture"; the author asked "is the capture card one of those single-cable types"

- Conclusion: professional film/TV cards have unusual formats/pipelines and Veyra's gaming scenario isn't adapted to them, so they're not recommended for gamers;
the case wasn't resolved (the user later switched to an HDMI splitter setup and played happily)

════════════════ 4. Reference-design ms2130s / ms2131s (80-150 yuan) — the entry-level first choice ════════════════

- The group's entry-level consensus:

- "buy the ms2130s, the cheapest one, basically a bit over 100 and you're done" "works great, a hundred yuan" (DontBin)

- Measured latency: 1080P60 YUY2 about 40-50ms (the Acasis yuy2 at 40ms was the lowest of the four — James)

- "with the MS2130, yuy2 1080P60" "the latency really is good" (Perfect Illusion)

- "89" "even if it blows up I'd still say it's good" (J, on the price)

- Spec limits: 1080P only (no 2K30); the 2131S only supports MJPG at 4K60; "if you need passthrough, the ms2130s or 2131s"

- Suitable scenarios (tested working):

- "upscaling + enhancement + 2x frame interpolation, the software shows around 10ms, occasionally feels a bit sticky" (喂我花生)

- "I use the 2130 capture card; capturing NS Monster Hunter Rise at 30 interpolated to 60, it plays normally" (3号)

- Buying advice: "if money's tight buy the ms2130 or 2131"; "reference-design 2130s/2131s capture cards, around a hundred yuan";
don't buy rebadged brands ("take the reference design, print a shell, and charge you tens or a hundred more")

- Verdict: "a few-dozen-yuan ms2130 capturing 1080p60 isn't bad either — buy one for the entry-level experience" (Aitor)

════════════════ 5. 氧讯 / Philips ════════════════

- 氧讯: only one repost in the group (a video-account post: "氧讯 4k60Hz hdmi capture card camera switch/PS5 tablet video recording, cross-border exclusive, HD"),
with no test reports at all; be careful about after-sales on models made only for cross-border sale

- Philips: no discussion at the capture-card level in the group ("Philips rebadge" only comes up in the monitor context) — not enough information, be cautious

════════════════ 6. The group's consensus on "tens-of-yuan ~ 300-yuan budget cards" ════════════════
[Can you buy them]

- "dozens-of-yuan capture cards are all frame-rate limited" (迷离卡其)

- "you want a capture card that was at least 400 at full price; the 100-yuan ones are too toy-like, the latency is enormous, and they don't support vrr"

- "I don't recommend anyone use a cheap capture card" (大姚DAY); "too-cheap capture cards drop frames and stutter easily"

- "a dozens-of-yuan one and a one-or-two-thousand one are completely different things" (米兰小铁酱)
[Actual cases]

- The 125-yuan card: "the latency is something else, and the 4K image it outputs looks like 720p" → returned (飞煮牛)

- The 30-yuan card: "the streamer's same one for 30 yuan" → "depends on the card"; "even a random 30-yuan one is better than screen casting" (q178310972, advocating it as a stopgap)

- The 120-yuan card: running Veyra is "too much of a stretch" (M梦幻泡影)

- The core motto (Aitor): "if you can see a picture, that counts as success" (the standard for a 30-yuan card)
[Starting-tier advice]

- Absolute floor: reference-design ms2130s (~100 yuan, 1080P60)

- Comfortable-play floor: 300-500 yuan (Lvjuneng)

- The 4K60 tier: 700 yuan and up (G50 / the ASUS's historical clearance price / 553G2)

- 4K60HDR: from the 1500-yuan tier (573/mk2)

## ════════════════ 7. Quick reference table ════════════════
| Brand | Tier | Group verdict |
| Hagibis | 599 | Not recommended ("garbage" "ms rebadge") |
| Createstar 9201 | Thunderbolt 3 | Measured 67ms latency, returned |
| BLACKMAGIC | Pro | Not suited to gaming (4K36 frames) |
| Reference-design ms2130s/2131s | 80-150 | Usable for entry level (1080P60, 40-50ms) |
| 氧讯 | — | No data |
| Philips | — | No capture-card data |
| Hundred-yuan no-name | 30-300 | Toy grade; fine as a stopgap, not long term |

---

## This update (2026-11-05)

- On budget cards like the MS2131s, "4K/2K is mostly fake 4K/2K, and group members have already been caught out" (the reminder on line 20 of the original page, still valid).

## This update and expansion (2026-10-06 ~ 11-05)

> Filtered from the records of 7 chat groups, 2026-10-06 ~ 11-05; **24** relevant messages in total, with speakers and dates kept.

- On budget cards like the MS2131s, "4K/2K is mostly fake 4K/2K, and group members have already been caught out".

### Fixes and reminders

- Blackmagic/DeckLink capture cards still don't work as far as I can see; I downloaded the latest version and it's still a black screen (郭胖胖 10-07)
- After agonizing for ages I got an ms2131s to try the latency; without a 3.2 port, buying other configurations is pointless too [脸红] (マダオ 📶⁵ᴳ 10-08)
- Just yesterday a group member came to me saying her 200-yuan ms2131s is very blurry (the author, 10-10)
- 34.4 yuan 4K MS2131 passthrough HD HDMI-to-USB video capture card for game streaming recording, PS switch, Pinduoduo (the author, 10-10)
- I'll try another capture card; the ms2130S I bought today is way too blurry (Arutoria 10-12)

### Group members' own words

> "Blackmagic/DeckLink capture cards still don't work as far as I can see; I downloaded the latest version and it's still a black screen"
>
> —— **郭胖胖** (10-07)

> "After agonizing for ages I got an ms2131s to try the latency; without a 3.2 port, buying other configurations is pointless too [脸红]"
>
> —— **マダオ 📶⁵ᴳ** (10-08)

> "the ms2131 series doesn't work, you can't even use yuv2"
>
> —— **lanson** (10-10)

> "no way, the Hagibis I bought is only 16.7 [ms] latency apart from being blurry at 1080P"
>
> —— **不在熬椰🥥** (10-15)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cables
