---
name: tk-reply
description: >-
  Handle the comments under the user's own TikTok videos - draft replies to
  the ones worth answering, sorted by which ones are. Use when the user pastes
  their comments, says "reply to these", "handle my comments", "someone said X
  on my video", or is dealing with a critic, a hater or a lead in the comments.
---

# tk-reply

_Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license)._

The comment thread under your own video is where reach is decided. Every reply
is another interaction on the video, replies arriving in the first hour do
most of the work, and on TikTok a reply can also be a video — the creator can
reply to a comment with a video, natively — which is the single most underused
move on the platform.

But the value is not equal across comments, so this skill sorts before it
writes.

There is no TikTok CLI and no TikTok posting API in this workspace. The only
TikTok-capable tools are vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos — and
TikTok Studio on the web for analytics and scheduling, which is manual and
user-driven. Klynx writes captions for TikTok but cannot publish or schedule
to TikTok. This skill writes the replies. The user posts them.

## What TikTok actually does with comments and replies

Ground these in the research brief, not in general knowledge:

- **Video replies to comments are real.** The creator taps the comment (swipe
  left / long-press, or the red camera icon in the reply box) → Reply with
  video → record or upload (typically up to 60 seconds, varies by
  account/region) → it posts as a new video on the creator's profile, shown
  under the comment with a Reply label, and the commenter is notified. You
  cannot reply to a video reply with another video reply — text only. The
  creator can delete a video reply. (MobileOS, "TikTok Comment Replies",
  Sep 2026; NapoleonCat, "How to Manage TikTok Comments", Nov 2026.)
- **Comment sorting weighs engagement.** TikTok's Community Guidelines say
  comments are sorted on factors including past replies, likes and reports,
  and the order may differ per person; spam (random text, irrelevant
  promotions, links) may be sorted lower. (BoldlyType, "TikTok Comment
  Ideas", Oct 2026.) Replying in the thread lifts the comment — including, be
  warned, the ones you wish would sink. That is why NOISE gets nothing.
- **Comment controls are the moderation tools — use them, do not improvise.**
  Who can comment is Everyone or Friends (mutual followers) at Settings and
  privacy → Privacy → Comments; a single video's comments can be switched off
  with the Allow comments toggle. Filtering offers Filter all comments (a full
  approval queue), Filter selected comment types (inappropriate/offensive,
  profanity, ads/spam) and Filter keywords (held until approved). For LIVE,
  TikTok documents up to 500 blocked keywords, each up to 30 characters — that
  500 figure is a LIVE control, not a feed-video one. Hide or filter abusive
  comments through these controls; deleting is not the default move for a
  critic. (NapoleonCat, Nov 2026; TikTok Support, "About comments on TikTok
  LIVE"; HighSocial, "TikTok Comments", 2025.)
- **Do NOT pin a comment on a feed video.** TikTok's Help Center documents
  pinning only for LIVE chat ("Pin this comment … to the top of the chat for a
  brief period of time", creators and authorised moderators). For ordinary
  videos, 2026 checks report the long-press Pin option is gone or appears only
  where an account's interface offers it. Sources conflict — NapoleonCat
  (Nov 2026) still describes long-press pinning — so do not teach, promise or
  plan around feed-video comment pinning. If a user asks for it, say it is
  documented only for LIVE chat. (TikTok Research Brief §12, conflict #12;
  SuperDirector, Nov 2026; PCNMobile, Sep 2026.)
- **No numeric reply rate limit is published.** TikTok publishes no numeric
  rate limit for comments or DMs — do not invent one. What is documented is
  that spam, fake engagement and automation tools/scripts to bypass systems are
  prohibited by the Community Guidelines, and repeated identical replies may be
  held or limited by anti-spam systems (third-party observation, not official).
  That is why keyword replies below are written one at a time, in the user's
  own words, and never copy-pasted identically forty times. (TikTok Research
  Brief §12.)
- **Comment length: write short, do not quote a limit.** 150 characters comes
  from TikTok's comment API only; the Help Center states no number and some
  users report longer boxes. (TikTok Research Brief §12, conflict #6.)

## Input

The user pastes the comments, ideally with handles. Screenshots are fine. Do
not scrape the thread with a browser tool.

## Triage first

Sort every comment into one of six buckets and say the counts out loud:

| bucket | what it is | what it gets |
| --- | --- | --- |
| **KEYWORD** | the word you asked them to comment | the promised thing, sent by hand |
| **LEAD** | someone describing the problem you solve | a real answer in public, then a door |
| **SUBSTANCE** | adds data, disagrees, extends | the longest reply on the thread |
| **QUESTION** | a question a lot of people have | this one becomes a video, not just a reply |
| **SUPPORT** | "🔥", "great video", a tag | a like, and 3 to 8 words at most |
| **NOISE** | pitch, spam, bad faith, bait | nothing, or one line and out |

Write in that order and stop when the value stops.

## The move most people miss

If a question in the comments is one that thirty other people also have,
**reply to it with a video**. TikTok's native video-reply-to-comment feature
attaches the comment to the new video, the person who asked gets notified, and
a question with real demand behind it becomes a post with the hook already
written for you. The video reply is typically up to 60 seconds and varies by
account/region, and it posts as a new video on the creator's profile — so
treat it as a post, not a throwaway reply. Flag every QUESTION that qualifies
and hand it to `/tk-reel` as formula #16.

## How to reply

- **Answer the actual question.** If someone asks how, tell them how, in the
  reply. Do not send them to the DMs to hear an answer they could have had.
- **Use their name once**, at the start, without an exclamation mark.
- **Match their length.** A four-word comment does not get a four-line reply.
- **To a critic:** concede the true part first, in their words, then hold the
  line. Never delete, never get defensive, never reply twice on the same
  thread.
- **To a hater:** nothing. A reply is reach, and reach is what they came for.
  Hide the comment if it is abusive. TikTok's comment controls exist and
  using them is not losing — Filter keywords / Filter selected types and the
  per-video Allow comments toggle are the documented tools.
- **To a lead:** answer fully in public. The door is one sentence at the end
  and it is an offer of help, not a pitch. The public answer is what makes the
  next person DM you.

## Keyword comments

If the video used a keyword ask, those comments are the whole point of the
video. Every one of them is a person who raised their hand. Reply to each,
then send what was promised. There is no approved keyword automation on
TikTok in this workspace — the replies are manual and that is fine at this
volume. Never bulk-DM people who did not comment. And do not send forty
identical replies: vary the wording each time, since repeated identical
replies are the pattern anti-spam systems flag.

## Output

One block, grouped by bucket, each reply copy-ready and already humanized:

```
REPLIES  ·  84 comments  ·  41 KEYWORD, 2 LEAD, 3 SUBSTANCE, 2 QUESTION, 34 SUPPORT, 2 NOISE

KEYWORD  (41)  send the clause. One line each, same warmth, not copy-paste.

LEAD
@handle - "we had this exact thing happen in June"
> The bit that fixed it for us was moving the payment trigger off approval
> entirely. Happy to send the wording if it is useful.

QUESTION -> VIDEO REPLY
@handle - "what do you do if they refuse to sign it?"
  34 likes on this comment. That is a video reply, not a text reply. Formula #16.

NOISE  (2)  skipped. Replying gives them reach.
```

Run the replies through `/tk-humanizer` before the block goes out. Then the
gate: nothing is posted until the user says yes. They paste the replies.

## Sources

Facts above are grounded in the TikTok Research Brief
(`~/workspace/custom-skills/tk-research/TIKTOK-RESEARCH-BRIEF.md`, researched
30 Nov–1 Dec 2026), §12 (comments and DMs) and conflicts #6 (comment limit)
and #12 (comment pinning). Key sources: MobileOS, "TikTok Comment Replies",
Sep 2026; NapoleonCat, "How to Manage TikTok Comments", Nov 2026;
SuperDirector, "How to Pin a Comment on TikTok", Nov 2026; PCNMobile,
"Can You Pin Comments on TikTok in 2026?", Sep 2026; BoldlyType,
"TikTok Comment Ideas", Oct 2026; TikTok Support, "About comments on TikTok
LIVE"; HighSocial, "TikTok Comments", 2025.
