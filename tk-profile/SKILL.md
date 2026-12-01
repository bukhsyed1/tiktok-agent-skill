---
name: tk-profile
description: >-
  Score a TikTok profile out of 100 against a 12-part rubric and rewrite
  the parts that lose points - name field, bio, link-in-bio, pinned three,
  Highlights, grid. Use when the user says "optimize my TikTok profile",
  "fix my TikTok bio", "score my TikTok", "why don't people follow me", or
  pastes their profile and asks how it reads.
---

# tk-profile

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license),
re-grounded for TikTok from the TikTok research brief
(`../tk-research/TIKTOK-RESEARCH-BRIEF.md`, researched 30 Nov–1 Dec 2026).
Where the brief lists a conflict or an unverified claim, this skill says so
rather than picking a side silently.*

Almost everybody optimises the wrong thing here. The profile is not a
storefront people browse. It is a **decision screen**, arrived at from one
For You Page video, and it gets about three seconds to answer one question:
is there more of that here, and is it for me.

TikTok facts that shape everything below (all grounded in the brief):

- The bio is **80 characters** (TikTok Help Center, "Changing account bio").
  One secondary source reports a rollout to 160 characters from ~Aug 2025,
  unevenly applied — **unverified** against any official page. Plan to 80
  and verify in the app.
- The display name is **up to 30 characters, changeable once every 7 days**;
  the @username is **2–24 characters, changeable once every 30 days**
  (TikTok Help Center, via Replug, 24 Oct 2026).
- **Highlights DO exist on TikTok.** TikTok Support ("TikTok Stories",
  undated, live Nov 2026) states: "To keep Stories visible for longer than
  24 hours, you can save them to your profile using Highlights." Highlights
  organise Stories into named groups, each with a cover image and name;
  Highlight visibility matches the original Story's visibility, and they
  are built from a Story archive. Any claim that TikTok has no highlights
  is outdated — the feature arrived in the 2026 rollout.
- **Pinned videos max out at three**, and the most recently pinned video
  takes the first slot. Only your own videos can be pinned (TikTok Help
  Center states no number; the figure is unanimous across 2026 guides —
  TTS Vibes, Oct 2026; Visu, Nov 2026; BBP Mag, 23 Nov 2026).
- The profile gets **one clickable website slot**. Eligibility: a personal
  account with **≥1,000 followers**, or a Verified Business account
  (Neal Schaffer, Sep 2026; Shopify, 2026). No links are clickable inside
  bio text. Multiple destinations need a link-in-bio landing page.
- **Video covers are chosen before posting** (Post screen → Select cover;
  TikTok Help Center). Whether a cover can be changed after posting is
  **unresolved — guides conflict** (Simplified, 17 Jun 2026, says yes
  within 7 days; ThumbnailPeak, 5 Nov 2026, says TikTok's pages describe
  no such route). Do not teach post-publication cover editing as reliable.
  Profile/search grids crop covers to **~3:4** — a third-party measurement
  (GridStats, Nov 2026), not an official spec — so keep key text in the
  middle of the frame.
- **Playlists need >10,000 followers** (TikTok Creator Academy, updated
  18 Aug 2026), so they are not scored here — most accounts cannot use
  them yet. **Series is a separate paid product** (up to 80 videos,
  $0.99–$189.99), not a free grouping tool.
- Account types are now **Personal** (default — "Creator" is no longer a
  separate type), **Verified Business**, and **Organisation** (TikTok Help
  Centre, Oct 2026, via Gleam/Hootsuite). Business accounts see **only the
  Commercial Music Library** — no trending chart songs.
- Display-name keyword searchability is **guide advice, not an official
  TikTok fact**: TikTok publishes no statement that display-name keywords
  affect search ranking (brief §13). Treat it as a reasonable bet, not a
  documented rule.

## Input

Ask the user to paste or screenshot: the display name, the @username, the
bio, what the link-in-bio points to, what is pinned, the Highlight names and
covers, and the first nine video covers. A screenshot of the top of the
profile plus the first two grid rows is enough for a first pass.

Do not log into TikTok on their behalf. There is no TikTok CLI or posting
API in this workspace, and this skill never posts or edits anything — it
drafts rewrites for the user to apply themselves.

## Score it

Read `rubric.json` in this folder. Twelve items, 100 points, each with what
full marks looks like and how it usually fails. Score every item, show the
table, give the total. Be honest. Most profiles land in the 30s and 40s on
the first pass and a generous score is useless.

```
PROFILE SCORE  38/100

  name field       2/12   name only, no words anyone searches
  bio first line   3/12   three nouns and a coffee emoji
  pinned three     0/12   nothing pinned
  highlights       0/8    no Highlights, Stories expire unseen
  link-in-bio      2/8    link page with eleven options
  grid legibility  4/10   six of nine covers are a face mid-sentence
  ...
```

## Then rewrite, in this order

Fix in descending order of points lost. Do not rewrite everything at once,
the user has to actually go and change each of these.

**1. The name field (30 characters, changeable once every 7 days).** The
display name, the bold line under the photo, not the @username. Format that
works: `{Name} | {what you do, in searched words}`. Give three options.
Say plainly that keyword-in-name is guide advice, not a TikTok-documented
ranking factor — it is still the best use of the field, but do not present
it as official.

**2. Bio line one, inside 80 characters total.** Who this is for and what
changes. Not a job title, not adjectives, not a pipe-separated list of
identities. On TikTok the whole bio is 80 characters, so line one and the
proof underneath it are competing for the same tiny space — the proof earns
its characters or it gets cut. Give the rewrite at or under 80 characters,
counted, and show the count. (If the user's account shows a 160-character
bio in the app, that is the unverified rollout — plan to 80 anyway.)

**3. The pinned three.** Three slots, three different jobs: the best proof,
the clearest explanation of the offer, the best introduction to the person.
This is the highest-leverage fix on the whole profile and it takes a few
taps. Remember: the most recently pinned video takes the first slot, so pin
in reverse order of importance — pin the third job first, the first job
last. Only your own videos can be pinned.

**4. Highlights.** Two to four named groups built from the Story archive,
named for the questions a buyer asks: Pricing, Results, How it works,
About. Not "Random". Each needs a cover image and a name; visibility
matches the original Story's. Stories expire after 24 hours unless saved
here, so Highlights are the profile's permanent shelf — the pinned three
are the welcome mat, Highlights are the filing cabinet. If the user has no
Stories in the archive, the fix is to start posting Stories (see
`/tk-plan`), not to fake Highlights.

**5. The link-in-bio.** One destination that matches what the bio just
promised. TikTok allows a single profile link (personal accounts need
≥1,000 followers; Verified Business accounts get it from day one), and
captions have no clickable links, so this is the only door. Either link
straight to the offer page, or to a link-in-bio page with the offer first
and everything else clearly secondary. A menu converts worse than a door.
If the user is under 1,000 followers on a personal account, say so —
the slot may simply not be available yet — and plan the bio around that.

**6. Grid covers.** The first nine at thumbnail size. TikTok video covers
get chosen at upload (Select cover), not left as whatever frame one was —
and post-publication cover editing is unresolved, so a bad cover is
effectively permanent; get it right before posting. A cover with three or
four words of text makes a grid readable in one glance, and a stranger
should be able to name the niche without tapping anything. Keep the text
in the middle of the frame: grids crop covers to ~3:4 (third-party
measurement, GridStats, Nov 2026), trimming roughly the top and bottom of
a 9:16 cover.

## Output

Score table, then the rewrites as copy-ready blocks in fix-first order, each
run through `/tk-humanizer`. Re-score at the end and show the delta honestly.
If the rewrite reaches 84 and not 98, say 84, and say what the rest needs,
which is usually a grid, a posting habit and a pinned video that does not
exist yet. None of that is a rewrite.

Nothing is saved to TikTok by this skill. The user edits each field. If the
user wants to check what is actually performing, point them at TikTok Studio
analytics (manual, in the app / on the web) — this skill does not pull
analytics itself. If the user has over 10,000 followers, mention playlists
as an optional extra (named groups of public videos, one playlist per
video, name up to 25 characters) — they are not part of the score because
most accounts cannot use them.
