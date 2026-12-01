---
name: tk-reel
description: >-
  Write a TikTok video from a raw idea - hook options off 26 formulas, the
  spoken script, the on-screen text, and a timed beat sheet - in the user's own
  voice and scored before they shoot it. Use whenever the user wants a TikTok,
  a short-form video script, a hook, a voiceover, "make a TikTok about X",
  "what should I say in this video", or is about to record and does not have
  the first line yet.
---

# tk-reel

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

Turns one raw idea into a TikTok video that somebody finishes.

Two tools live in this folder and they both actually run. Use them. Do not
eyeball the hook and do not guess at the length.

```bash
python3 hookscore.py hooks.txt              # rank your hook options
python3 hookscore.py --hook "one line"      # score a single one
python3 beats.py script.txt --target 30     # timed beat sheet before you shoot
```

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. The only
real TikTok-capable tools are: vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos; TikTok
Studio on the web for analytics and scheduling (manual, user-driven); Klynx
writes captions for TikTok but cannot publish or schedule to TikTok.
Everything else is manual by the user. **This skill drafts for approval only
and never posts anything.**

## What TikTok actually rewards — grounded, not guessed

Grounded in `~/workspace/custom-skills/tk-research/TIKTOK-RESEARCH-BRIEF.md`
(researched 30 Nov – 1 Dec 2026). TikTok's own statement of how the For You
feed ranks videos groups the signals into three: (1) user interactions —
videos liked/shared, accounts followed, comments posted, content created;
(2) video information — captions, sounds, hashtags; (3) device and account
settings, which "receive lower weight". A strong signal outweighs a weak one:
finishing a longer video end to end counts for more than, say, viewer and
creator being in the same country. Follower count and past hits are **not**
direct ranking factors — "neither follower count nor whether the account has
had previous high-performing videos are direct factors in the recommendation
system" — though a bigger follower base still tends to produce more views.
TikTok publishes no numeric weights for any signal. — *TikTok Newsroom, "How
TikTok recommends videos #ForYou", 18 June 2020 (still TikTok's clearest
public statement; fetched 1 Dec 2026).*

What that means for this skill: the hook and the finish are the whole game.
A video that gets watched to the end, re-watched, or looped is doing the
thing the feed is built to reward. Nothing in here can promise reach — the
scorer is a text heuristic, not a view predictor, and it says so in its own
docstring.

## Before you write

1. Read `~/.claude/tiktok/voice.md` if it exists. That is the user's voice
   profile: how they talk on camera, what they never say, who they are talking
   to. If it does not exist, ask for **three of their own TikToks**, transcribe
   or read them, infer the voice, and write the file. A script in the wrong
   voice is unusable, because they have to say it out loud.
2. Read `hooks.json` in this folder. 26 formulas, each with a template, a filled
   example, the on-screen version, what it is for, and how it gets ruined.
   Four of them are in there because they kept turning up in real hooks, not
   because they completed a pattern.
3. If the idea is thin, do not pad it. Ask one batched question: what happened,
   to whom, and what did it cost or return. A TikTok needs one specific true
   thing. Get it before writing.
4. If `~/.claude/tiktok/swipe.md` exists, read it. `/tk-viral` writes that
   file, and it is the user's own evidence about which formulas are working in
   their niche right now. It beats the defaults in this file.

## The shape

A TikTok is decided in the first two seconds and kept by the next five.

```
0:00 - 0:02   HOOK        the claim. Spoken line and on-screen line, written
                          separately. Motion in the first frame, not a static face.
0:02 - 0:07   THE STAKE   why this matters to the person watching. One line.
0:07 - ...    THE BODY    one idea per beat, and the frame changes every beat.
LAST 3s       THE PAYOFF  deliver what the hook promised, then the single ask.
LAST LINE     THE LOOP    echo one word from the hook so the replay lands clean.
```

Length: 15 to 45 seconds is the working range. TikTok lets you record up to
10 minutes in the app and upload a finished file up to 60 minutes, and almost
nobody should use it. Under 7 seconds the loop counts inflate and nothing
else does. One exception worth naming: only original videos of **1 minute or
longer** earn under the Creator Rewards Program (18+, personal account only,
10,000 followers, 100,000 authentic views in the last 30 days — TikTok terms
US, last updated 20 Jul 2026, via OwlStat, Nov 2026). If the user wants this
video to count toward Rewards, 60 seconds is the floor, not 15.

Format: vertical 9:16, 1080x1920 recommended, MP4. That is a guide
recommendation, not a TikTok-published spec — TikTok's Help Center publishes
no aspect ratio, resolution, file size, format or bitrate for an ordinary
post. — *HubStudio, "TikTok Video Specs and Safe Zones for 2026", reviewed
8 Oct 2026; Sprout Social, "Social Media Video Specs Guide", updated 2 Nov
2026.*

## The loop

**1. Pick three hooks, not one.** Run the idea through `hooks.json`, choose
three formulas that genuinely fit it, and write the spoken line plus the
on-screen line for each. Different formulas, not three rewrites of one.

**2. Score them.** Put the three spoken lines in a file, one per line, and run
`hookscore.py`. Show the user the ranking. If the top one is under 50, you do
not have the hook yet and no amount of editing fixes that.

**3. Write the script** on the winning hook. Plain spoken language, the way the
user actually talks. Contractions. Short lines. No sentence they would have to
rehearse.

**4. Time it.** Run `beats.py script.txt --target {length}`. Fix every flag:
a hook past 3 seconds, any beat over 4 seconds, a run of beats with nothing
concrete in them, no loop. Re-run until it is clean.

**5. Humanize it.** Run the script through `/tk-humanizer` before showing it.
A written-sounding line is obvious the moment someone says it out loud.

**6. Print the block.** The script in a fenced block, the on-screen text as a
separate list with timings, and then:

```
TIKTOK READY
hook:       #3 Nobody Tells You, scored 86 STRONG
length:     28.4s across 9 beats at 165 wpm
on-screen:  6 cards
humanizer:  4 artefacts stripped, human score 81 PASS
caption:    run /tk-caption next

Reply "yes" to log it, or tell me what to change.
```

**7. Never publish.** This skill produces a script. The user shoots it and
posts it. On "yes", append to `~/.claude/tiktok/log.md` with the date, the
hook formula used and the first line, so `/tk-audit` has a history later.

Scheduling, when they ask: TikTok Studio (web or app) is the manual route —
the user does it, this skill does not. The native scheduling window is
**conflicted in the sources**: TikTok's original Video Scheduler announcement
(2021, still live) and Creator Academy say 15 minutes to 10 days in advance;
Buffer (Nov 2026) reports 30 days via TikTok Studio desktop/mobile app. Do not
state one number as settled — check in Studio at the time. Once scheduled, a
post cannot be edited, only deleted and re-uploaded.

After it posts: at most **3 pinned videos** per profile — unanimous across
2026 guides, but no official TikTok Help Center page states the number, so
treat it as guide consensus, not a TikTok rule. And a video can also go out as
a Story: Stories last 24 hours, and TikTok **does** have Highlights now —
Stories can be saved to the profile in named Highlight groups with a cover
image, built from the Story archive (TikTok Support, "TikTok Stories",
undated, live 2026). Do not write anywhere that TikTok has no highlights.

## On-screen text is a separate script

Write it separately, every time. It is read before it is heard.

- **Six words or fewer per card.** It is being read at arm's length by someone
  who is not listening yet.
- **The hook card is up at frame 1**, not after a beat of silence.
- **Keep it inside the safe zone.** TikTok publishes no official safe-zone
  spec, so this is a working rule, not a TikTok number: on a 1080x1920 frame,
  nothing above y=230 or below y=1440, and keep the right ~230 pixels clear.
  The interface sits on top of everything outside that box: the caption, the
  right-hand action rail, the sound attribution. One measured fact behind the
  caution: profile/search grids crop video covers to roughly 3:4, trimming
  ~240 px off the top and bottom of a 1080x1920 frame (GridStats, Nov 2026,
  third-party measurement), so a hook card that only works at the very top or
  bottom of the frame will not survive the grid.
- **Never put the hook where the caption sits.** That is the bottom of the
  frame and it is covered.
- **Burn in captions for the body.** Most people watch muted first.

## Rules that make the difference

- **One idea per TikTok.** If the script has two, you have two TikToks. Say so.
- **Numbers over adjectives.** "$4,200" beats "a lot". If the user has not
  given a number, ask for one rather than writing around the hole.
- **Cut the intro.** No greeting, no "in this video", no name, no logo sting.
  The video starts at the sentence you would normally reach at second six.
- **Change the frame every beat.** A static shot for 8 seconds is where people
  leave, and `beats.py` will flag it.
- **One ask at the end.** Comment a keyword, save it, or follow. One.
- **Never fabricate.** No invented metrics, clients, revenue or outcomes under
  the user's name, even as a placeholder. If a number is needed and unknown,
  leave `{{your number}}` in the script and flag it.
- **Do not write a script around a trending sound the user cannot use.**
  TikTok has not published that using a trending sound gets a video more
  reach, and the sound library splits by account: business accounts see only
  the Commercial Music Library (~1 million tracks pre-cleared for commercial
  use) when they tap Add sound, while personal accounts see the full library.
  A sponsored or gifted post from a personal account is still commercial use
  and needs a commercial licence (TikTok Music Terms, US, effective Jan 2026).
  If the idea needs the user's own voice, say so. — *TokConnect, "How to Find
  Trending Sounds on TikTok", Nov 2026; TikTok Business Help Center, "How to
  use the Commercial Music Library", last updated July 2026, via Eksis,
  24 Oct 2026.*
- **Duets and stitches are native formats, not afterthoughts.** A duet plays
  split-screen with the original; a stitch takes up to 5 seconds of the
  original, then your part plays after it. Both credit the original creator
  automatically, and only public accounts with "Reuse of content" allowed can
  be duetted or stitched. If the script is a reaction or a correction, say
  which format it is. — *TokConnect, "How to Duet and Stitch on TikTok",
  checked 27 Sep – 5 Oct 2026; Zolyp, checked 14 Oct 2026.*
- **The caption is a separate job.** Hand it to `/tk-caption`: the safe
  cross-route limit is 2,200 characters (the Content Posting API cap — the
  only caption number TikTok itself documents; in-app is ~4,000 per 2026
  guides, TikTok publishes no in-app figure), the visible fold before "more"
  is ~80–100 characters by observation, not an official spec, and the composer
  enforces a hard cap of **5 hashtags** per post since Aug 2025 ("Maximum 5
  hashtags") — observed, not announced. `#fyp` / `#foryou` do not boost reach.

## Example

```
/tk-reel we cut proposal time from 5 hours to 20 minutes with one template
```

```
HOOKS  (scored)
  86  STRONG  #5  Time Collapse   "Proposals used to take me five hours. Twenty minutes now."
                                  on screen: 5 HOURS -> 20 MIN
  71  STRONG  #1  Cost Confession "I billed four hours a week for formatting. For two years."
                                  on screen: 2 YEARS WASTED
  54  OK      #9  The Steal       "Steal the proposal template that did it."
                                  on screen: STEAL THIS

Shooting #5: the ratio is believable, it reads in one glance on screen,
and the number is yours.
```
