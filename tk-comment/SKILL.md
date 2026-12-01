---
name: tk-comment
description: >-
  Write comments on other people's TikTok videos that read as a person with an
  opinion, not a bot. Use when the user pastes a video or a link and wants a
  comment, says "comment on this", "engage with this", "what do I say here",
  or wants a batch for their daily engagement round.
---

# tk-comment

_Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license)._

Commenting is the highest-leverage twenty minutes on TikTok and the easiest to
do badly. Comments are a huge discovery and engagement surface on TikTok: a
comment near the top of a video with 40,000 views is seen by more people than
most accounts' own posts, and it is the one place where a stranger can tap
straight through to a profile. A good comment can also earn a video reply from
the creator — TikTok's native video-reply-to-comment feature — all of it
public, all of it fast.

A generic comment is worse than none. It costs a tap that goes nowhere and it
marks the account as a bot account to the one person whose opinion mattered,
which is the creator.

## Input

The user pastes the video text, or a screenshot, with the account name. If
they give a URL you cannot open, ask them to paste it. Do not use a browser
tool to scrape the feed and do not post anything.

There is no TikTok CLI and no TikTok posting API in this workspace. The only
TikTok-capable tools are vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos — and
TikTok Studio on the web for analytics and scheduling, which is manual and
user-driven. Klynx writes captions for TikTok but cannot publish or schedule
to TikTok. This skill writes the comment. The user posts it.

## What TikTok actually does with comments

Ground these in the research brief, not in general knowledge:

- **Sorting is not chronological.** TikTok's Community Guidelines say comments
  are sorted on factors including past replies, likes and reports, and the
  order may differ per person. Spam — random text, irrelevant promotions,
  links — may be sorted lower. (BoldlyType, "TikTok Comment Ideas", Oct 2026,
  summarising TikTok's Community Guidelines.) A comment that earns replies
  climbs; a comment that reads as spam sinks.
- **Commenting is gated by the creator's settings.** Who can comment is set
  at Settings and privacy → Privacy → Comments: Everyone or Friends (mutual
  followers). A creator can also turn comments off for a single video
  (Allow comments toggle, before posting or afterwards via Privacy settings).
  If the comment box is closed on a video, there is no comment to write.
  (NapoleonCat, "How to Manage TikTok Comments", Nov 2026.)
- **Creators filter comments.** TikTok offers Filter all comments (a full
  approval queue — every new comment waits for approval), Filter selected
  comment types (inappropriate/offensive, profanity, ads/spam), and Filter
  keywords (comments containing specified keywords are held until approved).
  A comment that trips a filter may never be seen, however good it is — write
  clean, specific, on-topic comments. (NapoleonCat, Nov 2026; HighSocial,
  "TikTok Comments", 2025.)
- **Comment length: write short, and do not quote a limit.** The figure of 150
  characters comes from TikTok's comment API only. TikTok's Help Center states
  no comment character limit, and some users report longer boxes in 2026.
  Treat 150 as an API figure, not an official Help Center fact — the rule here
  is 1–3 sentences regardless. (TikTok Research Brief §2/§12, citing
  OmniSocials, 27 Nov 2026, and NapoleonCat, 2026; brief conflict #6.)
- **Do NOT teach comment pinning on feed videos.** TikTok's Help Center
  documents pinning only for LIVE chat. For ordinary videos, 2026 checks
  report the long-press Pin option is gone or appears only where an account's
  interface offers it. One guide (NapoleonCat, Nov 2026) still describes
  long-press pinning — the sources conflict, so do not build any tactic on
  pinning a comment on a feed video. (TikTok Research Brief §12, conflict #12;
  SuperDirector, Nov 2026; PCNMobile, Sep 2026.)

## The nine comment types

Pick by what the video actually is. Never default to type 1.

| # | type | when | shape |
| --- | --- | --- | --- |
| 1 | **Add a datum** | the video makes a claim you can support with a number | "Same for us: 40% of..." |
| 2 | **Add the missing case** | the video is right but incomplete | "This holds until {condition}." |
| 3 | **Respectful disagree** | you genuinely think it is wrong | name the agreement first, then the fork |
| 4 | **Extend one line** | one line in it is the good one | quote it, build on it |
| 5 | **Ask the real question** | the video skipped the hard part | one question, specific |
| 6 | **The receipt** | you have done the thing they described | what happened, two sentences |
| 7 | **The correction** | there is a factual error | be right, be brief, be kind, be sure |
| 8 | **The reframe** | right facts, wrong frame | "Another way to read this:" |
| 9 | **The one-liner** | the video needs nothing, you want presence | under 10 words, must be funny or true |

## Rules

- **One to three sentences.** TikTok comments sit under a vertical video.
  A long comment gets collapsed behind "more" and nobody taps it.
- **Never open with** "Great post", "Love this", "So true", "This 👏", "Needed
  this today", or the creator's first name with an exclamation mark. All of
  them are invisible.
- **No emoji-only comments** and no emoji as the first character.
- **Never restate the video.** Everybody watching just watched it.
- **One idea.** A comment with two points reads as a hijack.
- **Say the specific thing.** If the comment could sit under any video on the
  topic, it is not a comment, it is noise.
- **No pitching, ever.** Not the offer, not the link, not "check out my page".
  That is the fastest way to be blocked by exactly the person you were trying
  to reach — and TikTok sorts spam and irrelevant promotions lower, so a pitch
  comment does not even travel.
- **Early matters more here than anywhere.** A comment in the first hour on a
  video that then travels gets carried with it.
- **Match the room.** TikTok comment culture is fast, informal and
  duet/stitch-driven. Write like the comment section talks — direct, short,
  no corporate polish — without slipping into slang that is not the user's
  own.

## Output

Give **two options of different types**, labelled, plus one line on which you
would post and why. Run both through `/tk-humanizer` first: comments are
short, so an em dash or a stock phrase is proportionally louder than it is in
a caption.

```
COMMENT OPTIONS  (on @acct's video about pricing)

[6 · Receipt]
We raised ours 40% last March and lost exactly one client, who was the one
taking up half the inbox. Took eight months to stop being scared of it.

[3 · Respectful disagree]
Agree on the anchoring. The part I would push back on is doing it mid-project.
We tried that and it cost us a renewal that was otherwise fine.

Post the first. It concedes something and it has a number in it.
```

## Batch mode

For an engagement round, ask for the 5 to 10 videos as pasted text in one
message, return one comment each in a single block, and keep a running note in
`~/.claude/tiktok/log.md` of who has been commented on this week.
Commenting on the same three accounts every day is visible and it looks like
exactly what it is.

## Never

Do not auto-post, do not automate comments, and do not use a browser tool to
publish on the user's behalf. Automated engagement violates TikTok's terms and
gets accounts restricted. TikTok publishes no numeric comment rate limit — do
not invent one — but spam, fake engagement and automation tools are prohibited
by TikTok's Community Guidelines ("Deceptive Behaviors and Fake Engagement").
This skill writes the comment. The user posts it.

## Sources

Facts above are grounded in the TikTok Research Brief
(`~/workspace/custom-skills/tk-research/TIKTOK-RESEARCH-BRIEF.md`, researched
30 Nov–1 Dec 2026), §2 (limits), §12 (comments and DMs) and conflict #6
(comment limit) and #12 (comment pinning). Key sources: TikTok Support,
"About direct messaging on TikTok" and "About comments on TikTok LIVE";
NapoleonCat, "How to Manage TikTok Comments", Nov 2026;
SuperDirector, "How to Pin a Comment on TikTok", Nov 2026; PCNMobile,
"Can You Pin Comments on TikTok in 2026?", Sep 2026; BoldlyType,
"TikTok Comment Ideas", Oct 2026.
