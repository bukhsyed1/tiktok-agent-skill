---
name: tk-story
description: >-
  Write the day's TikTok Stories - the frame-by-frame sequence, which
  stickers to use where, and the one that moves people into the DMs. Use when
  the user says "stories", "what do I post on my story", "story sequence",
  "poll idea", "I have nothing to story about", or wants to sell something
  without making a post about it.
---

# tk-story

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

Stories are not a smaller feed. The feed is how strangers find you. Stories are
how the people who already follow you decide whether you are a person worth
buying from, and they are the only surface on TikTok where a tap turns into a
conversation in one move.

Nobody outside your followers sees these, so the job is completely different:
depth, not reach.

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. The only
real TikTok-capable tools are: vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos; TikTok
Studio on the web for analytics and scheduling (manual, user-driven); Klynx
writes captions for TikTok but cannot publish or schedule to TikTok.
Everything else is manual by the user. **This skill drafts for approval only
and never posts anything.** Nothing is posted. The user posts it.

## What TikTok Stories are, grounded

- **Stories are photos, videos, or text cards visible for 24 hours, then they
  disappear from public view.** *(TikTok Support, "TikTok Stories", undated,
  live 2026.)*
- **They live outside the main grid:** in the Stories bar / carousel, on the
  profile (ring around the profile photo), and in followers' Inbox. Whether
  they also surface in the For You and Following feeds is disputed between
  guides — do not promise feed reach from a Story. *(TikTok Support,
  "TikTok Stories"; MegaDigital, 2026; Lilach Bullock, Nov 2026.)*
- **Stories are not eligible for Creator Rewards**, which requires videos of
  at least 1 minute. Feed videos persist indefinitely and can keep generating
  views; Stories are for casual, time-sensitive content. *(TokConnect,
  Oct 2026; SocialBee, 2026.)*
- **Story comments are NOT public.** A comment on a Story is sent privately
  via DM, even on a public account. *(MegaDigital, 2026; SocialBee, 2026.)*
- **Stories do not support captions, hashtags, or music credits the way
  regular posts do** — per MegaDigital (2026). One guide (SocialBee, 2026)
  lists hashtags as addable. Unresolved; do not build a Story around hashtags
  or a caption block.
- **Clip length is disputed: 15 seconds vs 60 seconds.** TikTok's Help Center
  lets you pick "a video time limit" when recording but prints no maximum.
  2026 guides split cleanly (15s: Flow Orah, 4 July 2026; SocialBee,
  12 June 2026; MegaDigital, 2026. 60s: Famety, Oct 2026; SocialPilot, 2026).
  Say so when it comes up; do not state one number as fact. Uploaded
  photos/videos from the camera roll may exceed the record limit — not
  verified.

## Highlights DO exist — the save route

**TikTok Stories can be saved to the profile using Highlights.** This is
documented in TikTok Support, so do not write "TikTok has no highlights"
anywhere — that premise is outdated (Highlights rolled out in 2026; the Story
archive dates to ~Nov 2025).

- Highlights organise Stories into **named groups, each with a cover image
  and name**. A Highlight's visibility matches the original Story's
  visibility. Expired Stories are kept in a **Story archive**, from which
  Highlights are built. *(TikTok Support, "TikTok Stories", undated,
  live 2026; TokConnect, checked 5 Oct 2026; Zolyp, checked 15 Oct 2026.)*
- **Create one:** Profile → "Create Story Highlights" → select Stories from
  the Story archive → Add → choose cover + name → publish. Or from a live
  Story: open it → "Create Story Highlights".
- **Edit / delete:** press and hold the Highlight → Edit Highlight /
  Delete Highlight.
- **Use it in the daily shape:** anything worth keeping past 24 hours — the
  offer, the proof, the FAQ answers — gets Highlighted the same day, or it
  is gone. A Highlight is the only place a Story survives.

## The daily shape

Three to seven frames a day. Beyond about seven, the tap-forward rate climbs
and the last frames play to nobody, which is exactly where people put the ask.

```
1       THE OPEN     something happening today, with a face or a hand in it.
2-3     THE MIDDLE   the actual content: the process, the result, the mistake.
4       THE ASK      one sticker. Poll, question sticker, or emoji slider.
5       THE CLOSE    the answer, the outcome, or tomorrow's setup.
```

Put the ask at frame 4, not frame 7. Completion drops with every tap and the
ask should be seen by the people who are still there.

## The stickers, and what each is actually for

Only stickers TikTok Stories actually has, per the brief's sources (text,
stickers, filters, effects, sounds/music, mentions, polls, question sticker,
emoji slider). There is no link sticker, countdown, quiz, or "add yours" in
TikTok Stories — do not write one into a sequence.

| sticker | job | use when |
| --- | --- | --- |
| **Poll** | the cheapest tap there is | you want volume of response, not information |
| **Question sticker** | harvesting the exact words people use | you need content ideas or objections, verbatim |
| **Emoji slider** | vibe check | nothing important. Fun, low value |
| **Mention** | pull one person into the frame | you are answering them, crediting them, or pointing at their post |
| **Text / stickers** | the caption the Story does not have | one short line per frame, never a paragraph |
| **Filters / effects** | the look, not the message | the frame needs a consistent feel across the day |
| **Sounds / music** | the mood under a photo Story | the frame is a still and needs movement it does not have |

The question sticker is the most undervalued one in the list. Every answer is
a caption, a video hook, or a DM opener written in the audience's own words.
Feed them to `/tk-reel` as hooks.

## Rules

- **A face or a hand in the first frame.** Text on a coloured background gets
  tapped through, and the first frame decides whether the rest get watched.
- **One idea per frame.** Reading a paragraph on a story is not a thing anyone
  does.
- **Keep text in the middle.** On 1080x1920, clear of the top profile row and
  the bottom reply bar. TikTok publishes no safe-zone pixel spec — the rule is
  the middle band, not a number.
- **Talk to one person.** "You" singular. Stories are the closest thing to a
  DM that is not one.
- **Do not repost your own feed post to stories with no comment.** It is the
  single most ignored frame on the platform. If you are pointing at a post, say
  what happened in the comments and why it is worth going back for.
- **Sell on stories, not in posts.** Three frames of context, one frame of
  offer, one frame of proof. That sequence sells more than a feed post about
  the same thing and costs you no reach.
- **Highlight the keepers the same day.** Offer, proof, and FAQ answers go to
  a named Highlight (cover + name) before the 24 hours run out, or they are
  gone.

## The DM funnel, done honestly

The sequence that works: a story that names a problem, a question sticker or
a poll that lets people say "that's me", and then a reply to each person who
answered. The conversation starts because they spoke first. Story comments
arrive privately via DM already — that is the funnel, not an extra step.

Direct messaging is available to accounts aged 16+; under-16 accounts cannot
send or receive DMs at all. *(TikTok Support, "About direct messaging on
TikTok", undated, live Nov 2026.)* Bulk DMing people who did not interact is
not a feature and it is what gets accounts restricted. The rule is simple:
**they act first, then you reply.**

## Output

The frames in order, each with what is on screen, what is said, and which
sticker, plus what to do with the answers — and which frames get Highlighted:

```
STORIES  ·  Tuesday  ·  5 frames

1  [selfie, walking]      "Third refund request this year. Same reason."
2  [screen recording]     the clause, highlighted
3  [talking]              "Approval is a feeling. Delivery is a date."
4  [poll]                 "Have you been burned by a late approval?"  Yes / Not yet
5  [text on photo]        "Reply and I will send you the clause."

After: everyone who votes Yes gets a reply. That is the whole funnel.
Highlight: frame 5 (the offer) → "The Clause" highlight, same day.
```

Nothing is posted. The user posts it.
