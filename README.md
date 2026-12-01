# TikTok Agent Skill

Thirteen skills that run a TikTok account the way a good operator would — writing, planning, scoring, replying, and auditing — built on deep research into how TikTok actually works, not on Instagram habits carried over.

This is a TikTok adaptation of [Jake Schincariol's Instagram Agent Skill pack](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT). The 13 skills keep the original pack's structure and quality bar, but every rubric, limit, and recommendation was re-grounded in TikTok sources. The skills cross-reference each other (for example `tk-viral` imports from `tk-reel`), so they ship as one repo, exactly like the original pack.

## The 13 skills

| Skill | What it does |
|---|---|
| `tk-reel` | Write a TikTok from a raw idea: hook options from 26 formulas, spoken script, on-screen text, and a timed beat sheet — scored before you shoot. |
| `tk-viral` | Find the TikToks actually working in your niche, rank them by how far each beat its own account, name the hook formula each used, and build a swipe file. |
| `tk-profile` | Score a TikTok profile out of 100 on a 12-part rubric and rewrite the parts that lose points. |
| `tk-plan` | Build the week on TikTok: what to post, which format, when, and who to engage with. |
| `tk-caption` | Write the caption — the line that survives the "...more" cut, the body, the single ask, search terms, and 3–5 hashtags (hard cap: 5) — linted before it goes out. |
| `tk-carousel` | Build a TikTok photo-mode post: the cover that earns the swipe, slide-by-slide copy, and 1080×1920 files. |
| `tk-story` | Write the day's TikTok Stories: the frame-by-frame sequence, which stickers to use where, and the one that moves people into the DMs. |
| `tk-comment` | Write comments on other people's TikToks that read as a person with an opinion, not a bot. |
| `tk-reply` | Handle the comments under your own videos: draft replies sorted by which ones are worth answering. |
| `tk-dm` | Write TikTok DMs that get replies: keyword delivery, the first message to someone who engaged, the collab pitch, and the two follow-ups. |
| `tk-repurpose` | Turn one long asset — a YouTube video, podcast, livestream, newsletter, or blog post — into a week of TikToks. |
| `tk-audit` | Post-mortem on what you've already posted: which TikToks worked, why, and what to stop making. |
| `tk-humanizer` | Strip the machine fingerprint out of any draft — em dashes, AI slop words, invisible watermark characters — and score it against a five-check detection panel. |

## The one rule

**These skills write and draft for approval only. They never post, publish, schedule, comment, or DM anything by themselves.** Everything they produce is shown to the user first.

## Research grounding

The conversion started from research, not from find-replacing "Instagram" with "TikTok". The full brief — 13 topics, ~43 sources including 13 official TikTok sources, and a 20-item conflicts section where sources disagree — is in [`tk-research/TIKTOK-RESEARCH-BRIEF.md`](tk-research/TIKTOK-RESEARCH-BRIEF.md).

Two findings that changed the build:

- **TikTok does have Story Highlights.** The original conversion premise ("no highlights on TikTok") was wrong; TikTok's own Support pages confirm Highlights exist, and `tk-profile` scores them.
- **Hashtags are capped at 5 per post** (enforced since August 2025). `tk-caption` enforces the cap.

Where sources still conflict (for example the 10- vs 30-day scheduling window, web upload limits, Story clip length), the skills state the conflict rather than silently picking a side.

## Use

Copy any `tk-*` folder into your agent's skills directory. Each skill is self-contained except for the cross-references noted inside it (notably `tk-viral` → `tk-reel`). The scripts (`hookscore.py`, `beats.py`, `swipe.py`, `caption.py`, `detect.py`, `humanize.py`) are text-only and local — no uploads, no network calls, no posting.

## Credit and licence

- Original Instagram Agent Skill pack by [Jake Schincariol](https://github.com/Jakeschincariol/instagram-agent-skill), MIT licence.
- TikTok adaptation by Syed Bukhari ([bukhsyed1](https://github.com/bukhsyed1)), December 2026. Same MIT terms — see [LICENSE](LICENSE).
