---
name: tk-repurpose
description: >-
  Turn one long asset - a YouTube video, podcast, livestream, newsletter, blog
  post or client call - into a week of TikToks. Use when the user says
  "repurpose this", "turn this into TikToks", "I have a video/podcast/
  transcript", "cut this up", or pastes something long and wants it on
  TikTok.
---

# tk-repurpose

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

One good long asset contains four to six posts. Most people extract one and
throw the rest away.

## Input

A transcript, an article, a newsletter, a script, a call summary, a livestream.
If the user gives a URL and this session has a transcript tool, use it;
otherwise ask them to paste. Read the whole thing before extracting anything.

If the source is a video the user owns, ask for the file too. A TikTok built on
their own footage beats one built on their own words read again.

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. These
skills draft and analyse for approval only and never post themselves. Posting
and scheduling happen in TikTok Studio on the web, by the user. vidIQ MCP
(`/opt/hatch/bin/vidiq-mcp`) — `vidiq_instagram_tiktok_outlier_search` — can
find standout TikTok videos for research. Klynx writes captions for TikTok but
cannot publish or schedule to it. Everything else is manual.

## Extract, do not summarise

A summary of a video is not a TikTok. Nobody wants the summary. Go through the
asset and pull out the things that stand alone:

| pull | what it is |
| --- | --- |
| **Claims** | every sentence that would start an argument |
| **Numbers** | every figure, cost, duration, percentage |
| **Stories** | every moment with a person, a scene and a cost |
| **Mechanisms** | every "the way this actually works is..." |
| **Mistakes** | every admission of something that went wrong |
| **Lines** | every sentence already quotable as-is |

List what you found, with counts, before writing anything. If the asset yields
fewer than four items, it is thin, and four posts squeezed out of it will be
thin too. Say that.

## Then pick the format per extract

Not everything is a video.

- **Claim, mistake, story** to a video. They need a voice and a face, and a
  cold open that survives the For You feed.
- **Mechanism, numbered list** to photo mode. A swipeable set of stills people
  can re-read at their own pace, with the voiceover or caption carrying the
  steps. Photo mode takes 2–35 photos per post (TikTok Support / Content
  Posting API, via SlideBase, Nov 2026).
- **A quotable line** to a story frame, not a post. It is a throwaway by
  design. Stories disappear after 24 hours unless saved to a profile
  Highlight (TikTok Support, "TikTok Stories", undated, live Nov 2026).
- **A live Q&A, a debate, a real-time reaction** to LIVE. Some extracts only
  work when the audience can talk back. Hosting a LIVE needs age 18+ and
  1,000 followers (threshold "may vary across regions"); gifts are 18+
  (19 in South Korea) (TikTok Newsroom, Oct 2022; TikTok Help Center via
  SocialPilot, 2026).

Every video is 9:16 vertical. The hook is the first two seconds: on the For
You page the viewer did not choose you, so the claim itself has to be the
opening line, not an introduction to it.

**Lengths and specs, grounded.** Record in the TikTok app up to 10 minutes;
upload a finished file in the app up to 60 minutes. TikTok Studio on the web
is conflicted — TikTok's Help Center says up to 30 minutes / 10 GB, while
Creator Academy (last updated 13 Jan 2026) says up to 60 minutes / 30 GB.
Do not state one web number as fact; keep web uploads under 30 min / 10 GB
unless the user confirms otherwise. Via the API / schedulers the longest file
is 10 minutes, up to 4 GB. Recommended export is 1080×1920, 9:16, MP4
(H.264 + AAC) — that is a recommendation, not a TikTok rule: TikTok publishes
no official aspect ratio, resolution or file size for an ordinary post
(Dev.to, 8 Nov 2026; Sprout Social, 2 Nov 2026; HubStudio, 8 Oct 2026).

## Then build the week

Each extract becomes one post and each post stands completely on its own. The
viewer has not seen the source and never will. Never write "as I said in my
latest video". The post is the thing.

Assign a hook formula from `tk-reel/hooks.json` to each and vary them. Five
posts from one source with the same hook shape reads as a content mill, because
it is one.

If the source is the user's own video, **use the actual footage**. The clip
where they said the thing, with the real reaction in it, beats a re-record
every time. Cut on the sentence, not on the breath.

Order across the week so the strongest claim goes first, the story lands
midweek, and the mechanism goes last, when the people who liked the earlier
ones are watching for it.

## Duet and stitch as a repurposing route

A strong extract does not have to be a standalone post. It can answer
someone else's video:

- **Duet:** your video plays at the same time as the original, split-screen.
  Made in the app from the original video's Share button → Duet.
- **Stitch:** you take up to 5 seconds of the original, then your part plays
  after it. Share → Stitch → pick the clip → record. TikTok has published no
  limit for the length of your part.

Both credit the original creator automatically. Both need the original
creator's permission: only public accounts can be duetted or stitched, and one
account setting — "Reuse of content" (Settings and privacy → Privacy) —
covers both, set to Everyone or Friends; per-video control exists on the Post
screen and on a posted video's Privacy settings. Age blocks apply: accounts
aged 13–15 are private by default and cannot be duetted or stitched. Note
that duets and stitches do not earn Creator Rewards (TokConnect, Oct 2026;
TikTok Support, "Duet privacy settings" / "Stitch privacy settings" /
"Default privacy settings").

A duet or stitch is a good home for a claim or a correction extract: the
original video supplies the context, your clip supplies the argument.

## Cross-platform repurposing

### Instagram Reels to TikTok

- **Use the original file, never the version with the Instagram watermark.**
  TikTok says it does not recommend duplicated content in the For You feed
  (TikTok Newsroom, 18 Jun 2020), and a watermarked re-upload reads as a
  repost. Pull the clean export from the camera roll or the editing project.
- **Re-check the sound before posting — the licence differs by account and
  by purpose.** The general Sounds library is licensed for personal,
  non-commercial use only. Business accounts see ONLY the ~1M-track
  Commercial Music Library (CML) when they tap Add sound. The rule follows
  the post's purpose, not just the account type: a sponsored or gifted post
  from a personal account is commercial use and needs a commercial licence
  (TikTok Business Help Center, Jul 2025–Jul 2026, via Eksis, 24 Oct 2026;
  TikTok Music Terms US, effective Jan 2026, via TallyTerms, 28 Sep 2026).
  A track that was fine on Instagram can be muted on TikTok. Check it in the
  TikTok app before the post goes live, not after.
- **If a sound is removed, TikTok mutes ALL videos using it** (TikTok
  Support, "Why was my sound removed on TikTok?", undated, live Nov 2026).
  The remedy depends on why it was removed: copyright removal can be
  appealed, or the sound changed per video via Change sound; Community
  Guidelines removal can only be appealed, and the videos stay muted if the
  appeal fails. There is no bulk fix — Change sound is per video.
- **Re-cut the hook for the FYP cold open.** An Instagram audience that
  follows you gives you a beat. A For You viewer gives you none. Open on the
  claim, the number, or the reaction, in the first two seconds.

### TikTok to other platforms

- **Strip the TikTok watermark** before posting anywhere else. Download the
  clean export, or re-export from the editing project. The watermark is the
  same repost signal in the other direction.
- **Re-check the sound licence** the same way. A sound licensed for TikTok
  is not automatically licensed for Instagram or YouTube Shorts, and a
  trending TikTok sound may not exist on the other platform at all. The
  Commercial Music Library licence covers TikTok only (TikTok Business Help
  Center, via Eksis, Oct 2026; Rhinehart Studio, 16 Nov 2026).
- **Re-cut the caption.** TikTok captions run up to 4,000 characters in-app
  (secondary sources, Nov 2026 — TikTok publishes no in-app figure) and
  2,200 characters via the API / schedulers (TikTok for Developers, Content
  Posting API). The safe cross-route number is 2,200. Only ~80–100
  characters show before "more" (observed, device-dependent, not an official
  spec), and the composer enforces a maximum of 5 hashtags per post (since
  Aug 2025). A caption written for TikTok usually needs its link or call to
  action reworked for the platform it lands on — and note TikTok's bio holds
  only one clickable website slot, so "link in bio" means something
  different on each platform.

## Output

```
SOURCE: "Why we killed discovery calls" (42 min podcast, 8,900 words)

FOUND  5 claims, 9 numbers, 3 stories, 4 mechanisms, 2 mistakes, 7 quotable lines

WEEK
TUE  VIDEO      #2  Negative Command  Stop running discovery calls
                                     use the 14:20 clip, he laughs at the end
WED  PHOTO MODE Job B caption        The 4-question form that replaced the call
FRI  VIDEO      #21 Mid-Sentence     "...and he asked for a refund nine days later"
SUN  VIDEO      #5  Time Collapse    Six hours a week back, one deleted link

Say "write Tuesday" and I will draft it.
```

Then draft on request, one at a time, each through `/tk-reel` and
`/tk-humanizer`. Do not dump four finished scripts at once. They will all
sound the same and the user will shoot none of them.

Record each post's hook formula in `~/.claude/tiktok/log.md` so `/tk-audit`
can read it back later.
