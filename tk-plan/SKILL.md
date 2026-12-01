---
name: tk-plan
description: >-
  Build the week on TikTok - what to post, which format, when, and who to
  engage with. Use when the user says "plan my week", "what should I post",
  "content calendar", "I have nothing to post about", or wants a posting
  schedule and an engagement list.
---

# tk-plan

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license),
re-grounded for TikTok from the TikTok research brief
(`../tk-research/TIKTOK-RESEARCH-BRIEF.md`, researched 30 Nov–1 Dec 2026).
Where the brief lists a conflict or an unverified claim, this skill says so
rather than picking a side silently.*

The control room. Everything else in this pack executes; this decides what gets
executed. Run it once a week, on the same day.

## Input

If `~/.claude/tiktok/voice.md`, `swipe.md` and `log.md` exist, read them.
The swipe file is the user's own evidence from `/tk-viral` about which formulas
are landing in their niche right now, and it outranks anything in this file.
The log stops the plan repeating a theme from the last fortnight.

If they do not exist, ask for four things and write them down:

1. What the user sells, and to whom.
2. The three or four themes they want to be known for.
3. What actually happened this week: a client call, a number, a mistake, a
   thing they built, an argument they had. This is where posts come from.
4. Ten accounts worth being visible to.

## What to post

**Cadence — stated honestly, because the honest answer is "we don't know
exactly."** The only official TikTok figure is an old one: TikTok for
Business, "Creative Solutions: The ultimate how-to guide" (8 Oct 2021),
says "Aim to post 1–4 times per day to test how different types of content
are received" — an **ads-creative testing recommendation, not a current
organic rule** (brief §11, conflict 15). TikTok's newer small-business
guide (22 Aug 2024) gives no number at all. Third-party data points the
other way: a Buffer study of **11.4M posts** found the biggest gain in
views per post moving from 1 to **2–5 posts per week**, with diminishing
returns after that (published 8 Oct 2025); a Virlo dataset of 1.29M US
TikToks (Sep–Nov 2026) found 7–10 posts/week brought 13.7× weekly views
vs one video, with per-post views holding at 0.97×, dropping only at
21+/week — and the median account posts 2.9×/week.

Plan **2–5 posts a week** as the default, at least three of them videos.
Video is the only format that reliably reaches people who do not follow the
account. If the user wants to test higher volume, say so explicitly as a
test — and judge it on their own TikTok Studio numbers after two weeks,
not on a global benchmark. Do not present 1–4×/day as a target.

**Formats available on TikTok** (brief §10): record in-app up to 10
minutes; upload a finished file in-app up to 60 minutes. Photo mode /
carousel: 2–35 photos per post. LIVE: host only if 18+ and ≥1,000
followers (TikTok raised the hosting age from 16 to 18 on 23 Nov 2022 —
any guide still saying 16 is stale). Stories: 24 hours, then gone unless
saved to Highlights (see below).

**Hashtags:** the composer enforces a **maximum of 5 hashtags per post**
since Aug 2025 (observed, not officially announced — TikTok's guidance
sets no recommended count). Practical default in third-party guides is
3–5 specific, relevant tags. `#fyp` / `#foryou` do **not** boost reach —
TikTok says they "work like all other hashtags". Hashtags count toward the
caption limit: **4,000 characters in-app; 2,200 via API/schedulers**
(the 2,200 figure is the only caption number TikTok itself documents).

**Music warning:** Business accounts see **only the Commercial Music
Library** — no trending chart songs. Personal accounts see the full
library. A sponsored/gifted post from a personal account is commercial use
and needs a commercial licence. If a sound is removed, videos using it are
muted (TikTok Support, "Why was my sound removed on TikTok?").

Mix across the week, never two of the same type back to back:

| type | share | job | TikTok-native format |
| --- | --- | --- | --- |
| **Proof** | 1 per week | something that happened, with a number. | Video. |
| **Teach** | 1 to 2 per week | one thing the viewer can do today. | Video or photo mode. |
| **Opinion** | 1 per week | a position that could lose you followers. | Video (or a video reply to a comment). |
| **Story** | 1 per fortnight | a scene with a cost. | Video; a LIVE can carry it if the user hosts. |
| **Offer** | 1 per fortnight | what you sell, said plainly, no apology. | Video or photo mode — never only a Story, which expires. |

For each slot give: the theme, the specific angle from what actually happened
this week, the format, and the hook formula number from `tk-reel/hooks.json`.
Not a topic, an angle. "AI" is not a plan. "The proposal we lost because the
draft had an em dash in it" is a video.

## When to post

**Do not use a global best-times chart. The studies contradict each other.**
Buffer-based guides say Sunday 8 PM EST is the single best slot; Mostly's
536-post dataset (updated 26 Nov 2026) found Sunday the weakest day and
Tuesday the strongest; Virlo (Nov 2026) says 4–6 PM ET is strongest and
8–9 AM ET weakest. All of these are third-party datasets with small or
biased samples; **TikTok publishes no official best time to post**
(brief §11, conflict 14).

Use the account's own data instead: TikTok Studio → Followers tab →
**Follower Activity** shows when *this* account's followers are most
active (available once the account has at least 100 followers). That is
the only timing source this skill trusts. Anchor times to the audience's
timezone, not the user's, if those differ.

And say this plainly: **the hour matters far less than the first two
seconds.** TikTok increasingly distributes content over 48–72 hours (and
longer for high performers) rather than burying older content quickly
(BizToolkit, 2026). If the user is optimising posting times before their
hooks work, they are polishing the wrong thing, and you should say so.

## Stories, every day — and Highlights as the save route

Stories are daily and are planned separately from feed posts. A Story is a
photo, video or text card visible for **24 hours**, then it disappears from
public view — **unless saved to the profile as a Highlight**. TikTok
Support ("TikTok Stories", undated, live Nov 2026): "To keep Stories
visible for longer than 24 hours, you can save them to your profile using
Highlights." Highlights organise Stories into named groups, each with a
cover image and name; Highlight visibility matches the original Story's;
expired Stories are kept in a Story archive, from which Highlights are
built.

Plan 3–5 Story frames a day: behind the scenes, a poll or question sticker,
a repost of the day's video, a raw reaction. Then, once a week, sweep the
week's Stories into Highlights that match the profile's named groups
(Pricing, Results, How it works, About — see `/tk-profile`). A Story that
never reaches a Highlight is a nudge; a Story saved to a Highlight is a
permanent asset.

Two honest caveats from the brief: the **Story clip length is disputed —
15 seconds vs 60 seconds** — TikTok's Help Center prints no maximum
(conflict 2), so plan short clips and verify in the app. And whether
Stories support hashtags/captions is **unresolved** (MegaDigital says no;
SocialBee says hashtags are addable — conflict 19); do not plan a Story
around hashtags.

## Scheduling

TikTok Studio (web and app) can schedule posts — but the window is
**unresolved: 10 days vs 30 days**. TikTok's 2021 Video Scheduler
announcement and Creator Academy say 15 minutes to 10 days in advance;
Buffer (Nov 2026) reports 30 days via TikTok Studio desktop/mobile app
(conflict 10). Whether scheduling requires a Business account is likewise
unresolved. Practical rule for this plan: schedule no further out than
**10 days** (the figure TikTok itself still publishes), and note that a
scheduled post cannot be edited — only deleted and re-uploaded. The main
TikTok app has no documented scheduling option. Nothing in this skill
schedules or posts anything; the user (or their scheduler) does that, and
the plan is a plan.

## The engagement round, which is not optional

20 minutes a day, before posting, not after. Build a list of 10:

- **5 reach** - accounts with an audience the user wants, where a good comment
  gets seen. Comment early, before the thread is 200 deep.
- **3 peers** - same size, same field. This is the group that reciprocates.
- **2 buyers** - people who could actually buy. Comment for weeks before any
  DM, and never pitch in a comment.

Hand the list to `/tk-comment`. TikTok publishes no numeric rate limit for
comments or DMs; repeated identical replies may be held by anti-spam
systems (third-party observation, not official), so the list is ten
*different* comments, not one pasted ten times. **Do not teach comment
pinning on ordinary feed videos as a reliable feature** — TikTok documents
pinning only for LIVE chat; 2026 checks report the feed-video pin control
is gone or account-dependent (conflict 12). Video replies to comments are
real and usable: reply to a comment with a video (typically up to 60
seconds), which posts as a new video and shows under the comment with a
Reply label.

## Output

```
WEEK OF DEC 7

MON  engage only  (20 min, list below)
TUE  7:30pm  VIDEO     PROOF    #5  Time Collapse   - 5hr proposal to 20 min
WED  stories only + engage
THU  7:00pm  PHOTO     TEACH    Job B caption       - the 4-slide clause breakdown
FRI  7:30pm  VIDEO     OPINION  #2  Negative Command - stop doing discovery calls
SAT  -
SUN  6:00pm  VIDEO     STORY    #21 Mid-Sentence    - the refund email

STORIES  every day, 3 to 5 frames, question box on Thursday.
         Weekly sweep: save the week's best Stories to Highlights.

ENGAGE  (5 reach / 3 peers / 2 buyers)
  ...

Say "write Tuesday" and I will draft it.
```

Times above are placeholders — replace them with the account's own TikTok
Studio Follower Activity hours, and say so in the plan. Write the plan to
`~/.claude/tiktok/plan.md` so the other skills can read it. Nothing is
scheduled or posted anywhere. This is a plan and the user runs it.
