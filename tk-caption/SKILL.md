---
name: tk-caption
description: >-
  Write the TikTok caption - the line that survives the "... more" cut
  (about 80-100 characters, observed), the body, the single ask, the search
  terms and the three to five hashtags (hard cap: 5) - and lint it before it
  goes out. Use when the user says "write the caption", "caption this",
  "what do I put in the description", has a video or a photo post ready and
  needs the text, or asks about hashtags.
---

# tk-caption

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

One tool lives in this folder and it runs:

```bash
python3 caption.py caption.txt
python3 caption.py caption.txt --keywords "client proposals,agency pricing"
```

It prints the caption the way the For You feed prints it: roughly the first
90 characters in a box (the observed ~80-100 fold, or the first line break,
whichever comes first), everything else behind the tap. Read that box before
you read anything else you wrote.

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. The only
real TikTok-capable tools are: vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos; TikTok
Studio on the web for analytics and scheduling (manual, user-driven); Klynx
writes captions for TikTok but cannot publish or schedule to TikTok.
Everything else is manual by the user. **This skill drafts for approval only
and never posts anything.** Nothing is posted. The user pastes it.

## The limits, grounded

Two numbers, for two routes — do not quote one as "the" caption limit:

- **In-app: ~4,000 characters.** Multiple 2026 guides agree the in-app
  composer allows ~4,000. TikTok's Help Center publishes no in-app caption
  number. *(Replug, "TikTok Character Limits", updated 24 Oct 2026;
  SocialKit, verified June 2026; OmniSocials, updated 27 Nov 2026.)*
- **Via API / schedulers: 2,200 characters.** TikTok's Content Posting API
  caps video captions at 2,200 characters (UTF-16). This is the only caption
  number TikTok itself documents, so **2,200 is the safe cross-route number**
  and the one the linter enforces. *(TikTok for Developers, Content Posting
  API, via Replug, 24 Oct 2026.)*

**The visible fold is ~80-100 characters, or the first line break, whichever
comes first.** That is an observed, device-dependent figure from third-party
guides (UtilHQ, PostTruncate, AnyTool, 2025-26) — TikTok publishes no
official fold number, so say so whenever it comes up. A caption engineered to
end exactly at the cut will fold early on someone else's phone.

**Hashtags count toward the caption character limit.** *(PostTruncate, 2026.)*

## First, decide which job this caption has

This is the decision that ruins captions when it is skipped.

**Job A: the video already hooked them.** A video carries its own hook in the
first two seconds, spoken and on screen. The caption is not a second hook and
competing with the video is how you lose both. Its job is the ask, the context
that makes the ask make sense, and the words people search.

**Job B: the caption is the content.** A photo, a single image, a photo-mode
cover that opens a loop. Here line one is the hook and it works exactly like a
video hook: concrete, short, and cut off at a cliff rather than mid-clause.

Ask which one you are writing. If the user has a video with a strong hook,
write A and say why.

## The shape

```
Line 1      ~80-100 characters of visible space (observed, not official).
            Job A: the ask, plainly.
            Job B: the hook.
            Never a greeting, never a hashtag, never an emoji as the first
            character.
Body        short paragraphs, one line of white space between each. Two to six
            of them. This is where the search terms live.
The ask     one. Comment a keyword, save it, or DM. One.
Hashtags    three to five, on their own line at the bottom, or none.
```

Almost nothing needs 2,200 characters. A caption that earns the tap and then
delivers 600 characters beats one that delivers 1,800.

On the For You feed the caption sits over the video, competing with the
right-hand action rail and the sound attribution. The first line has to earn
its space.

## Hashtags, honestly

**TikTok enforces a hard cap of 5 hashtags per post.** Typing a sixth in the
composer triggers "Maximum 5 hashtags. Use accurate hashtags to get more
views." and blocks posting. The cap has been enforced since August 2025;
TikTok has published no official announcement or reason for it, and older
guides still citing 30 hashtags are out of date. *(Cloutfluence, Sep 2026;
RapidTags, "TikTok Hashtag Strategy 2026", verified 8 Oct 2026.)*

Hashtags are one input inside "video information", alongside captions and
sounds — TikTok's own grouping — and TikTok's creator tips say relevant
hashtags help the right viewers find a video, but more hashtags "won't
guarantee a broader reach." *(TikTok Newsroom, "How TikTok recommends videos
#ForYou", 18 June 2020; TikTok Help Center / Creator tips, via PostNext,
Nov 2026.)* They matter most for **search**: search weighs how well a video
matches the term typed, and hashtags are part of that match. *(PostNext,
Nov 2026.)*

So: three to five, specific, as topic labels. That count is a practical
default from third-party guides, not a TikTok rule — TikTok sets no
recommended number. (One 2026 dataset of 1.29M US TikToks found 1-2 tags
scoring 1.37x vs 1.00x for 3-5; third-party data, not official — mention it
only if the user asks why not five every time. *Virlo, updated 19 Nov 2026.*)

`#fyp`, `#foryou`, `#foryoupage`, `#viral`, `#trending` describe nothing.
TikTok's own words: they "work like all other hashtags and won't necessarily
improve your chances of reaching the For You feed." Cut them. *(PostNext,
Nov 2026; Cloutfluence, Sep 2026.)*

## Search terms matter more than hashtags now

TikTok search reads the caption text, and TikTok is increasingly a search
engine for its own audience. So the phrase the user wants to be found for goes
in the caption as a phrase a human would type, in a sentence that reads
normally. "Client proposals" as words in line three, not "#clientproposals" in
a block at the bottom.

Ask for two or three of those terms, then pass them to the linter:

```bash
python3 caption.py draft.txt --keywords "client proposals,agency pricing"
```

## Rules

- **No link in the caption.** Captions are not clickable. A URL in the body is
  dead text that says "I do not use this platform". The profile link — one
  clickable website slot, personal accounts at 1,000+ followers or a
  verified Business account, mobile app only — or a DM.
- **One ask.** Two asks is the same as none. `caption.py` counts them.
- **The keyword ask needs a keyword people can type.** One word, no spaces, no
  emoji, and say it out loud in the video too. `Comment CONTRACT` works.
  `Comment "the contract guide"` does not.
- **If there is a link, it goes on the profile or in a DM reply** — never in
  the caption, and never as a promise the profile link cannot keep. Say so in
  the receipt.
- **Emoji as punctuation, not decoration.** The linter flags anything over
  4 per 100 characters.
- **Alt text is worth 20 seconds.** For photo posts, write it. It is read by
  screen readers.
- **The sound is part of the caption's job, but it is not a reach lever.**
  Sounds sit inside "video information" with captions and hashtags, and
  TikTok has not published that using a trending sound gets a video more
  reach. If the video uses one, the caption does not need to repeat what the
  sound already signals. Business accounts only ever see the Commercial Music
  Library — no trending chart songs — so never write a caption that assumes a
  chart sound a business account cannot use.

## The loop

1. Decide Job A or Job B and say which.
2. Draft it.
3. Run `/tk-humanizer` on it. Captions are short, so slop is louder here than
   anywhere else in the pack.
4. Run `caption.py` with the user's search terms. Fix every FAIL. Decide on
   every WARN out loud rather than silently.
5. Print the copy-ready block, then the receipt:

```
CAPTION READY
job:        A - the video carries the hook
visible:    84 of ~90 characters used before the cut (observed fold, not official)
ask:        one, comment CONTRACT
hashtags:   3
search:     "client proposals" in line 3, "agency pricing" in line 5
linter:     READY
```

Nothing is posted. The user pastes it.
