---
name: tk-audit
description: >-
  Post-mortem on what the user has already posted - which TikToks actually
  worked, why, and what to stop making. Use when the user pastes their TikTok
  Studio analytics or past posts and asks "what's working", "why did this
  flop", "read my analytics", "audit my content", or wants to know what to do
  more of.
---

# tk-audit

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

The only honest source of what works for an account is that account. Every
rule in every TikTok guide, including the ones in this pack, is a prior.
The user's own last 30 posts are the evidence.

## Input

Ask for whichever the user has:

- TikTok Studio analytics per post: views, likes, comments, shares,
  favorites, watch time, retention, follows, and the traffic-source split.
  Screenshots are fine; exports from TikTok Studio on the web are better.
- Or the retention graph for their best and worst recent videos. This one
  screenshot is worth more than the rest combined.
- Or just the posts and their view counts, which is enough for a first pass.

Also read `~/.claude/tiktok/log.md` if it exists, since it records which
hook formula each post used.

TikTok Studio is TikTok's official analytics workspace (mobile app, in-app
section, and web at tiktok.com/tiktokstudio). Date ranges are the last 7, 28,
60 or 365 days, or custom (web). Note that TikTok's Help Center says
analytics is "not available to everyone at this time", and business accounts
see analytics in Business Suite instead (Hootsuite, Oct 2026; Sprout Social,
2026).

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. These
skills draft and analyse for approval only and never post themselves.
Analytics come from TikTok Studio screenshots or exports the user provides,
or from vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) for public standout-video
research. Everything else is manual.

## What to actually measure

Raw views is the least useful number on the page. Follower count and past
performance are not direct ranking factors in TikTok's own account of the For
You feed (TikTok Newsroom, 18 Jun 2020) — though a larger follower base still
tends to produce more views — so a view count mostly tells you how big the
account already is. Use TikTok Studio's own metric names, exactly as TikTok
labels them, and compute these instead, showing the working:

| metric | how | what it tells you |
| --- | --- | --- |
| **Outlier multiple** | Post views / the account's own median Post views | whether this was a real hit or a normal day |
| **For You share of traffic** | For You feed share of Traffic sources (Content tab per video; Overview tab at account level) | whether it travelled beyond people who already follow. TikTok Studio breaks traffic down as For You feed / Following feed / profile / Search / sounds / DMs |
| **Hold at 3s** | viewers still there at 3s / viewers who started, read off the retention graph; or Watched full video % from the Content tab | whether the hook worked. This is the hook's grade. |
| **Average watch time** | Video average watch time, straight from the Content tab | whether the middle worked |
| **Video retention rate** | straight from the Content tab (average percentage of the video viewers watched, with drop-off points) | where exactly people leave |
| **Shares per view** | Post shares / Post views | the strongest single signal you can earn. A share is a person putting their name on it. |
| **Follows per view** | New followers / Post views (New followers is a per-video Content-tab metric) | whether the video converted attention into followers |
| **Profile views per view** | Profile views / Post views (Overview tab) | whether people wanted to know who made it |

Rank by outlier multiple and shares per view, not views. A video with 4,000
views and 90 shares beat the one with 60,000 views and 11.

Two things TikTok Studio does **not** give you, so do not ask the user for
them as native numbers: **engagement rate is not a TikTok-native metric** —
it is calculated by the user (likes + comments + shares ÷ views × 100)
(Sociality, Oct 2026). And **Watched full video %** is the completion-rate
metric TikTok names; do not relabel it as something else. Per-video views
are measured hourly for the first 48 hours, up to 7 days after posting
(Sprout Social, 2026), so compare videos of similar age.

If the account has at least 100 followers, the Followers tab also gives
Follower activity — when followers are most active. Use that, not a global
"best time to post" chart: third-party best-time studies contradict each
other (one says Sunday is best, another says Sunday is weakest), and none is
official (brief §11, Conflicts item 14).

## Then find the pattern

With the top five and bottom five side by side, look for what separates them,
and be willing to conclude something the user will not like:

- **Hold at 3 seconds.** If the top and bottom differ here, it is the hook and
  nothing else, and everything downstream is a distraction.
- **Hook formula.** Which ids from `tk-reel/hooks.json` are in the top five?
- **Format.** Video, photo mode, story, LIVE.
- **Length.** Group into under 15s, 15 to 30s, 30 to 60s, over 60s. Note the
  Creator Rewards context: only original videos of 1 minute or longer earn,
  and duets/stitches and Series-linked videos do not earn — so a length
  pattern may also be a monetisation pattern.
- **Theme.**
- **Whether the user replied to comments in the first hour.**
- **Day and time.** Check this **last** and only if the others show nothing.
  It is almost never the cause and it is where people want it to be.

State the finding as a claim with the evidence attached, and say how confident
it is. With 30 posts you can see a pattern. With 6 you cannot, and saying so is
better than inventing one.

## The distinction that saves people months

**A video that gets views and no follows is not a failed video, it is a
profile problem.** A video that gets no views is a hook problem. Separate the
two before recommending anything. If For You share of traffic is high and
follows per view is low, stop rewriting hooks and go to `/tk-profile`.

## What not to build the audit on

- **Feed-video comment pinning is not a reliable feature in 2026.** TikTok
  documents pinning only for LIVE chat; for ordinary videos the control is
  gone or account-dependent. Do not recommend "pin a comment" as a fix, and
  do not treat a missing pin option as a user error (brief §12, Conflicts
  item 12).
- **Do not treat a muted sound as a content failure.** If a sound was removed,
  TikTok mutes all videos using it (TikTok Support, "Why was my sound
  removed", undated, live Nov 2026). Check whether the video's sound is still
  live before concluding the video itself flopped.
- **Do not use a single "best time" as an explanation.** See the Follower
  activity note above.

## Output

```
AUDIT  ·  31 posts  ·  Jun 12 - Sep 5  ·  median Post views 4,100

TOP 5 BY OUTLIER MULTIPLE
  18.2x  #3  Nobody Tells You   74,600 views  62% For You  hold@3s 71%  128 shares
   6.4x  #1  Cost Confession    26,300 views  48% For You  hold@3s 64%   71 shares
  ...

BOTTOM 5
   0.3x  #11 Numbered            1,200 views   9% For You  hold@3s 31%    2 shares
  ...

WHAT THE DATA SAYS
1. Hold at 3 seconds is the whole story. Top five average 66%, bottom five 33%.
   Everything else you are worried about is downstream of the first two seconds.
2. The posts where you were the one who looked bad: mean 8.1x vs 0.9x for
   everything else. n=5. Strongest signal here and it is not close.
3. Tool listicles get views and nothing else. High reach, no shares, no follows.
   Three of your bottom five.
4. Day of week shows nothing. Your Tuesday and Friday means are inside the
   noise. Stop optimising it.

STOP: listicles.
DO MORE: the ones with a cost you paid and a number attached.
```

Then hand the conclusions to `/tk-plan` so next week is built on the user's own
evidence rather than on defaults, and to `/tk-viral` so the swipe file gets
filtered to the formulas that work for this account specifically.
