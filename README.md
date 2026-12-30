# iptv-skill

Documentation: [christopherwhull.github.io/iptv-skill/](https://christopherwhull.github.io/iptv-skill/)

An AI skill for network engineers who design or troubleshoot IPTV, cable TV, and live video. It works with Claude Code and other agents that read `SKILL.md`. The files are plain Markdown, so you can also just read them.

## What it covers

| File | Topic |
|---|---|
| [`references/triage.md`](./references/triage.md) | Start here: outage size and picture symptoms to likely cause, tracing a missing channel |
| [`references/multicast-video.md`](./references/multicast-video.md) | IGMP, SSM, slow channel change, bandwidth, QoS, measuring a stream |
| [`references/headend-and-splicing.md`](./references/headend-and-splicing.md) | Headend roles, SCTE 35/30 ad splicing, cBR-8 sessions |
| [`references/feeds-and-contribution.md`](./references/feeds-and-contribution.md) | Satellite, fiber, and off-air feeds, SRT, RIST, and ST 2022-7 |
| [`references/last-mile-and-home.md`](./references/last-mile-and-home.md) | QAM, PON, MoCA, CableCARD |
| [`references/operations.md`](./references/operations.md) | Maintenance windows and what an outage costs |

## Install for Claude Code

Clone it into your skills folder, using the folder name `iptv`:

```bash
git clone https://github.com/christopherwhull/iptv-skill ~/.claude/skills/iptv
```

Then ask something like:

- "One national channel is tiling in two markets. Where do I look first?"
- "Set-top boxes take four seconds to change channels. Why?"
- "Local ads stopped playing on ESPN."

## Before you rely on it

- The device commands have not been run on real equipment. Check them against your platform and release.
- Product dates, FCC rules, and carriage details are as of December 2026.
- Examples use documentation addresses only.

Diagrams and sources: [network-lexicon](https://christopherwhull.github.io/network-lexicon/cable-headend-drop-insert.html)
