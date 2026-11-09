> **Community reference (2026-11-05 snapshot).** Check the latest drivers, firmware and individual model revision. [All capture cards](Capture-Card-Index) · [Troubleshooting](Guide-01-Troubleshooting)

# Capture Card · Acasis

---

## Capture Card Volume · Acasis [In-depth Edition]

## One-line positioning: the domestic 300-600 yuan tier; the low-latency representative among the hundred-yuan ms2130s-chip cards (40ms, the lowest measured);
"of the domestic brands I only recommend Lvjuneng and Acasis" (up树牢).
Models covered in the group: 007PRO / X7 PRO (VCX7PRO) / 009 / 009PRO / VC002PRO / VC009PRO /
VC-008 / the ms2130s series / the PCIe 4K60 model
Last updated: 2026-10-06 (in-depth rewrite)

════════════════ 0. The 30-second verdict ════════════════
[Who it's for] Entry-level/backup buyers with a 100-600 budget; long streaming sessions (pick the PRO version with a fan)
[Who it's not for] Anyone who needs HDR (the low-end models generally don't support it, or fake it); anyone who needs the full 4K60 spec
[In one sentence] For the hundred-yuan tier look at the ms2130s (1080P60, 40ms class, cheap and good); for the mid tier look at the X7 PRO (good cooling, doesn't get hot)

════════════════ 1. Model lineage and specs ════════════════

════════════════ 2. ★Complete troubleshooting manual for common problems (ready to copy and use) ════════════════

── Q1 What should I buy in the hundred-yuan tier? (most frequent)
[Standard answer] "buy the ms2130s, the cheapest one, basically a bit over 100 and you're done" "works great, a hundred yuan" (DontBin);
tested (James): "I tested four ms2130s in the hundred-yuan range, no passthrough; the Acasis's yuy2 1080p 60hz
had the lowest latency at only 40ms"
Buying rule of thumb (月光疾风): "if money's tight buy the ms2130 or 2131; if you need passthrough, the ms2130s or 2131s"
Note: the 2131S only supports MJPG at 4K60 (don't be fooled by the 4K marketing); the 2130 can't do 2k30, only 1080p

── Q2 The cheap card gets hot and drops frames — what now?

- The non-PRO version: "you really do want the pro; my friend has the non-pro, it gets really hot, and when it's hot it drops frames" (天空仍灿烂)

- Fix (up树牢): "the pro just comes with a fan, better cooling, for long streaming sessions"; on the non-PRO "clip a fan on it yourself"

- A tested case with no overheating: "my VCX7PRO, after a whole day of gaming, isn't even warm" (pick a model with a fan)

── Q3 Frame rate unstable / "capturing 60 frames isn't as smooth as native"?

- A common low-end card issue: "capturing a 60-frame image in 60-frame mode isn't as smooth as native, and capturing a 30-frame image in 60-frame mode is smoother than 30-frame mode"

- Advice: match the capture frame rate to the game's frame rate; go 60 if you can (capturing at 30 doubles the latency)

- If it's still unstable: drop the format (use yuy2/nv12), check the USB port (10G), check the cable

── Q4 Is the HDR/10bit real?

- An x7pro user's tested conclusion (世界): "I spent a whole afternoon on it, and the only conclusion I could reach is that the damn card's p010
is 8bit dressed up as 10bit" — i.e. it claims 10bit but is really 8bit; don't expect anything from HDR

- "p010 and nv12 both have a 4:2:0 sample structure, so both get those vertical streaks" (En tierra explaining)

── Q5 Support says "there's not much latency difference between the 009 and 002" — is that believable?

- A group member's rebuttal from testing (up树牢): "didn't you notice it doesn't even support hdr" "completely different" "they don't tell you the 2k format
or the 4k format, they just tell you 4k60" — support's spec sheets hide the format details, so always check the supported format list yourself before buying

── Q6 Is the PCIe model worth buying?

- Nobody in the group has verified it (the author: "I haven't seen one so far" "the usb ones probably, the pcie one no")

- Before buying PCIe, confirm: the motherboard slot and lane allocation ("if the lanes are wrong you get latency anyway, worse than USB")

════════════════ 3. Price reference ════════════════

- Reference-design ms2130s: 89-150 yuan ("89" "even if it blows up I'd still say it's good")

- 007PRO: 200-something used

- 009: around 200 on Xianyu; the 009PRO with a fan costs a bit more

- X7 PRO: 300 used / 380 new

════════════════ 4. Selected quotes from group members ════════════════

- "of the domestic brands I only recommend Lvjuneng and Acasis" (up树牢)

- "the Acasis's yuy2 1080p 60hz had the lowest latency at only 40ms" (James)

- "the 2131s, cheap and good" (ygyl2); "if money's tight buy the ms2130 or 2131" (月光疾风)

- "all those 海贝思锦 things are ms rebadges — take the reference design, print a shell, and charge you tens or a hundred more" (月光疾风)

- "my VCX7PRO, after a whole day of gaming, isn't even warm" (天空仍灿烂)

- "then I'll just keep using the capture card, but I always feel this thing's captured frame rate is unstable" (AbigQQ, a common low-end card issue)
================================================================

---

## This update (2026-11-05)

- The 007 X7 shares the **9337G** with the T800/T900/26P (Janus 10-15).
- The VC-007PRO does 2K60, has a small fan, and is about 250 used (苏详 10-12 / the author 10-12).

## This update and expansion (2026-10-06 ~ 11-05)

> Filtered from the records of 7 chat groups, 2026-10-06 ~ 11-05; **23** relevant messages in total, with speakers and dates kept.

- The 007 X7 shares the **9337G** with the T800/T900/26P (Janus 10-15).
- The VC-007PRO does 2K60, has a small fan, and is about 250 used.

### Fixes and reminders

- I use an Acasis; after trying rgb for a bit, I feel nv12 colors are just unwatchable, the gap is huge, so grey (Lancer 11-03)
- For example the Acasis vc007pro, or the Kuhaomi 26p, AVerMedia (the author, 11-03)

### Group members' own words

> "Acasis officially recommends the group owner's software"
>
> —— **up树牢** (10-10)

> "I use an Acasis; after trying rgb for a bit, I feel nv12 colors are just unwatchable, the gap is huge, so grey"
>
> —— **Lancer** (11-03)

---

**Related reading**: 03 Capture Card Buying Guide · 04 Capture Card Analysis · 07 M.2 to PCIe · 08 PCIe Riser Cables
