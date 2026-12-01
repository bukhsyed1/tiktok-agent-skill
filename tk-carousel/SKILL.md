---
name: tk-carousel
description: >-
  Build a TikTok photo-mode post - the cover that earns the swipe,
  slide-by-slide copy, and the 1080x1920 files to upload. Use when the user
  says "carousel", "slides", "swipe post", "photo post", "turn this into a
  carousel", or has a list-shaped or step-shaped idea that would die as a
  single image.
---

# tk-carousel

*Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license).*

TikTok photo mode is a swipeable post of still images: **2 to 35 photos per
post**, viewers swipe at their own pace, and the images auto-advance with
music underneath. *(TikTok Support, "Making a post", and TikTok for
Developers, via SlideBase, Nov 2026; PostNext, "How to Make a TikTok
Slideshow", 19 Nov 2026.)* It is the format for an idea that needs to be
re-read, not watched.

## Tool reality

There is no TikTok CLI and no TikTok posting API in this workspace. The only
real TikTok-capable tools are: vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos; TikTok
Studio on the web for analytics and scheduling (manual, user-driven); Klynx
writes captions for TikTok but cannot publish or schedule to TikTok.
Everything else is manual by the user. **This skill drafts for approval only
and never posts or uploads anything.** Nothing is uploaded. The user posts it.

## Specs, grounded

- **2-35 photos per post**, in-app and via API. *(SlideBase, Nov 2026;
  PostNext, 19 Nov 2026.)*
- **Formats:** JPG or PNG in-app; the API accepts JPEG or WebP, max 1080p,
  max 20 MB per image. *(TikTok for Developers, via SlideBase, Nov 2026.)*
- **Recommended export: 1080x1920 px (9:16).** Square 1:1 and 4:5
  (1080x1350) also work but display with space above and below. TikTok
  publishes no required aspect ratio for photo posts. *(SlideBase, Nov 2026.)*
- **Photo-post title up to 90 characters; description up to 4,000
  characters** (API reference). The description is the caption — write it
  with `/tk-caption`. *(TikTok for Developers, Content Posting API photo-post
  reference, via Postora, 3 Nov 2026.)*
- **Music plays underneath and the images auto-advance with it.** Pick the
  sound with the post in mind: business accounts only ever see the Commercial
  Music Library, so a photo post planned around a trending chart sound cannot
  be posted from a business account. *(TikTok Business Help Center, "How to
  use the Commercial Music Library", last updated July 2026.)*
- **Cover:** TikTok calls a post's thumbnail its "cover", chosen before
  posting (Post screen → Select cover). Measured profile/search grids on
  tiktok.com crop covers to roughly 3:4 — the middle of the frame, about
  240 px trimmed top and bottom of a 1080x1920 cover — so keep cover text
  well inside the middle. That crop figure is a third-party measurement
  (Nov 2026), not a TikTok spec. *(GridStats, "TikTok Cover Photo", Nov 2026;
  ThumbnailPeak, "TikTok Cover Size", checked 5 Nov 2026.)* Whether a cover
  can be changed after posting is disputed between guides and TikTok's Help
  Center describes only choosing one before posting — get the cover right
  before it goes out.

## When to use it instead of a video

Use a photo post when the idea has **sequence and needs to be re-read**:
steps, a framework with parts, a before and after, a list worth
screenshotting. Use a video when the idea has motion, a face, or a payoff
that has to be seen happening.

If the idea is one claim, it is neither. Hand it to `/tk-reel` and say so.

## Structure

6 to 10 slides. The cap is 35 and 35 is almost always a book nobody
finishes. Under 5 and the swipe never starts.

```
1         COVER     the hook. 6 words or fewer, at a size that is legible in
                    the profile video grid at thumbnail. One line of promise
                    under it.
2         THE STAKE why this matters, in one sentence. This slide is also a
                    second cover, so it cannot be setup.
3 to N    ONE IDEA PER SLIDE. A headline of 3 to 7 words, at most 25 words
                    under it. If a slide needs a paragraph, it is two slides.
N+1       RECAP     the whole thing as a list. This is the screenshot slide.
LAST      CTA       one action. Save, comment a keyword, or follow. One.
```

## Slide copy rules

- **The cover is 80% of the result.** Six words. Big. Nothing on the deck saves
  a cover nobody swipes.
- **Design for the grid crop.** The profile video grid crops covers toward
  3:4 (third-party measurement, Nov 2026). Build at 1080x1920 and keep the
  cover text well inside the middle, clear of the outer edges, and the crop
  stops mattering.
- **Number the slides** (3/8). Completion goes up when people can see the end.
- **No slide is a paragraph.** If it cannot be said in 25 words, split it.
- **The recap slide is the one people screenshot and send.** Sends are the
  strongest signal you can earn. Make it standalone and readable with no
  context.
- **The handle on every slide**, small, bottom corner. Screenshots travel
  without you.
- **Alt text on the cover at minimum.** It is read by screen readers.

## Building the files

Build for TikTok photo mode at **1080x1920 (9:16)** — not Instagram's
1080x1350 (4:5). Build it as HTML and print each slide:

```bash
# one <section> per slide, 1080x1920, page-break-after: always
# then Chrome headless --print-to-pdf, or any HTML-to-image you already use
```

Write the HTML with `width:1080px; height:1920px`, a single accent colour, and
type no smaller than 32px, because this is read on a phone at a third of its
real size. If the project has a brand skill or a design system, use it and do
not invent a palette. Export JPG or PNG, in-app; keep each image under 20 MB.

## Output

The slide-by-slide copy first, as a numbered list the user can read in ten
seconds and edit before anything is rendered. Then the **caption**, which for
a photo post is Job B in `/tk-caption`: the caption is doing work here,
because the cover has already used its six words. Three to five hashtags,
hard cap five — run the caption through `caption.py` in `/tk-caption`.

Run both through `/tk-humanizer`. Build the files only after the user approves
the copy.

```
CAROUSEL  ·  8 slides  ·  TikTok photo mode, 1080x1920

1  COVER   THE $18,000 CLAUSE
           One line I now put in every contract.
2  STAKE   I approved the work. They asked for the money back nine days later.
3          WHAT IT SAYS
           Payment on delivery, not on approval.
...
7  RECAP   All four lines, in order.
8  CTA     Comment CONTRACT and I will send the full clause.

Caption: Job B, hook in line 1, one ask, 3 tags.
```

Nothing is uploaded. The user posts it.
