---
name: tk-dm
description: >-
  Write TikTok DMs that get replies - the keyword delivery, the first message
  to someone who engaged, the collab pitch, and the two follow-ups. Use when
  the user says "DM this person", "what do I send them", "outreach message",
  "how do I follow up", "pitch this brand", or is reaching out to someone
  specific.
---

# tk-dm

_Adapted from Jake Schincariol's Instagram Agent Skill pack (MIT license)._

TikTok DMs are the only place on the platform where money actually changes
hands, and they are also where most accounts burn the goodwill their content
earned. The difference is entirely about who moved first.

They are also narrower than most people assume. The frictionless route is
mutual follow, and the recipient's privacy settings can close the door
entirely. Strangers generally cannot be messaged cold, and unsolicited bulk
DMing gets accounts restricted. Every message below is written for a door
TikTok actually leaves open.

There is no TikTok CLI and no TikTok posting API in this workspace. The only
TikTok-capable tools are vidIQ MCP (`/opt/hatch/bin/vidiq-mcp`) —
`vidiq_instagram_tiktok_outlier_search` finds standout TikTok videos — and
TikTok Studio on the web for analytics and scheduling, which is manual and
user-driven. Klynx writes captions for TikTok but cannot publish or schedule
to TikTok. This skill writes the message. The user sends it, by hand.

## How TikTok DMs actually work

Ground these in the research brief, not in general knowledge:

- **Age 16+ only.** Direct messaging is available to registered account
  holders aged 16+. Under-16 accounts cannot send or receive DMs at all, and
  parents/guardians can restrict further via Family Pairing. (TikTok Support,
  "About direct messaging on TikTok", undated, live Nov 2026,
  https://www.tiktok.com/support/faq_detail?id=7543897463967734277.)
- **Mutual follow ("Friends") is the default, frictionless route.** Messages
  from mutual friends and accounts you follow go straight to the inbox (18+).
  Messages from followers, people you may know, and others arrive as a
  message request. (TikTok Support, same page.)
- **The one-message-request rule.** You can send only one message request
  until the recipient accepts it. Treat a first message to a non-mutual as
  your one shot — there is no "follow up in a few days" if it sits unanswered.
  One secondary source (DMPro, Oct 2026) reads TikTok's page as also meaning
  you cannot message them again if the recipient deletes it or never replies;
  TikTok's page states the one-request limit but does not explicitly state that
  consequence, so do not present the no-retry-after-deletion version as
  TikTok's own wording. (TikTok Research Brief §12, conflict #16.)
- **Privacy settings — two framings of the same door.** Third-party guides
  list the setting (Profile → Menu → Settings and privacy → Privacy →
  Direct messages) as Everyone / Suggested friends / Friends / No one.
  TikTok's own page frames it as choosing, for two groups — Potential
  connections (followers) and Others on TikTok — whether each is set to
  Requests or "Don't receive". Business/Organisation accounts get a third
  choice, Inbox (straight to inbox). Under-18s default to "Don't receive".
  Check the recipient's actual setting before assuming a message can land.
  (TikTok Support, same page; SocialRails, "TikTok DMs", updated 21 Jul 2026;
  Lilach Bullock, "TikTok DM", Nov 2026.)
- **"Don't receive" does not kill existing chats.** Setting a group to
  "Don't receive" keeps message history, and existing chats keep working
  unless you block the person. So an existing conversation is not ended by a
  privacy change — only a block ends it. (TikTok Support, same page.)
- **An older rule is superseded — do not cite it.** An older TikTok Newsroom
  post ("Controlling Your DMs") said "only your friends can send you a direct
  message" — that predates the current Everyone/requests system and is
  superseded by the current Support page. (TikTok Research Brief §12.)
- **No numeric DM rate limit is published — do not invent one.** TikTok
  publishes no numeric rate limit for DMs or comments. What is documented is
  that spam, fake engagement and automation tools/scripts to bypass systems
  are prohibited by the Community Guidelines. Bulk or automated outreach is
  out for that reason, not because of a number. (TikTok Research Brief §12.)
- **DM character limit: unverified.** TikTok publishes no DM character limit;
  third-party counters list 1,000 characters, unverified. The character count
  in the Output below is for the user's own drafting discipline, not a
  TikTok-published limit — do not tell the user 1,000 is official.
  (TikTok Research Brief §12, citing Contador-de-Palabras, 2026.)

## The three kinds of DM, and only three are worth writing

**1. The reply to a hand raised.** They commented the keyword, answered a
question, duetted or stitched the video, or saved and asked. They moved first.
This is 90% of the DMs worth sending and it converts because it is not
outreach.

**2. The warm approach.** Someone whose videos the user has genuinely been
commenting on for weeks. There is a shared thread of conversation already.

**3. The collab or brand pitch.** A specific proposal to a specific account,
with a reason it is them.

Everything else is cold DMing strangers, which is what everybody else does, and
it is why reply rates sit where they do — and on TikTok it often is not even
possible, since strangers cannot be messaged unless their settings allow it
and a non-mutual gets only one message request until it is accepted. If the
user is asking for a cold sequence, say plainly that it is the lowest-yield
thing they could do with the same hour, and offer the alternative: comment on
those ten accounts for two weeks first. Then write it if they still want it,
and flag that they may not be able to send it at all if the recipient does not
follow them back.

## Before writing, get the specifics

Ask in one batched question:

1. **Who** - handle, what they do, and what they posted or did that started
   this.
2. **The trigger** - the actual reason to message today. A keyword they
   commented, a video they duetted or stitched, a video they published. Not
   "they fit the ICP".
3. **What the user wants** - a conversation, a sale, a collab, a referral. Be
   honest internally, even if the message does not lead with it.
4. **Can they even be messaged?** - do they follow the user back, or do their
   privacy settings allow messages from anyone? If not, there is no DM to
   write; the route is a public comment first. Remember the one-request rule:
   a first message to a non-mutual is the only one until it is accepted, so
   make it count and do not plan a follow-up sequence against an unaccepted
   request.

If there is no trigger, there is no message. Say so.

## The keyword delivery

The most common DM in this pack and the easiest to ruin. They commented one
word. They are expecting the thing. So:

```
{their name}, here it is: {the thing, or the link}.

{one line on how to use it}

{one question they can answer in four words}
```

Send the thing **first**, in message one, with no gate. A keyword post that
delivers a "before I send it, can I ask what you do?" is a bait and switch and
it is remembered. The question at the end is what starts the conversation, and
it is optional for them.

There is no approved keyword-reply automation on TikTok in this workspace.
Keyword deliveries are sent by hand, one at a time. Sending unsolicited bulk
DMs is not, and it is the fastest route to a restricted account.

## The first message to someone warm

- **Two to four sentences.** A screen of text is a delete.
- **Reference the specific thing.** The comment, the video, the duet or
  stitch. In their words.
- **Give before asking.** A number, a template, a name, an answer.
- **One ask, small.** "Worth a quick call?" beats "let me walk you through the
  platform".
- **No link and no calendar in message one.** It reads as a funnel because it
  is one.
- **No voice note to a stranger.** It is a great tool and it is for people who
  already know the user's voice.

## The collab pitch

Four lines, in this order: what you have watched them do, the specific idea,
what they get, what you need from them. On TikTok the collab mechanics are
duet, stitch, and branded content — not a shared post landing on both grids —
so pitch the concrete format: who duets or stitches whom, who posts first,
what the branded-content tag looks like. That is the strongest single growth
mechanic on TikTok that does not involve paying anybody. Pitch it as that and
be concrete about who does what.

Two grounding notes for the pitch: only public accounts can be duetted or
stitched, and the creator controls it with one account-level setting, "Reuse
of content" (Everyone or Friends), plus a per-video toggle — so check the
target actually allows duets/stitches before pitching one. Duets and stitches
credit the original creator automatically. (TikTok Research Brief §7; Zolyp,
"TikTok Duet and Stitch", checked 14 Oct 2026; TokConnect, "How to Duet and
Stitch on TikTok", checked 27 Sep–5 Oct 2026.)

## Follow-ups

Two. That is the number.

- **+4 days** - add something new. Never "just bumping this". If there is
  nothing new, there is no follow-up.
- **+10 days** - the close-the-loop message. Say you will stop, and mean it.
  This one gets a surprising share of the total replies, because it removes the
  pressure.

Then stop. A third converts nobody and costs the relationship.

Follow-ups only apply to an accepted conversation — a mutual-follow DM or an
accepted message request. Do not plan follow-ups against a message request
that has not been accepted: the one-request rule means there is no second
message to send.

## Never

- Never automate outreach DMs, and never use a tool that sends on a schedule to
  people who did not interact. It violates TikTok's terms and restricts the
  account.
- Never fabricate having watched something, a mutual, or a shared anything.
- Never open with "Hey! Quick question" and then not ask a question.
- Never send the pitch in the same message as the compliment.
- Never try to cold-DM someone TikTok does not let you message. A message that
  cannot be delivered is not outreach, it is wasted effort — and repeated
  attempts look like spam. Remember the recipient may be under 16 (no DMs at
  all), set to "Don't receive", or a non-mutual who has already used up your
  one request.

## Output

The message, the character count, and the two follow-ups with the day each
goes out, all run through `/tk-humanizer`. The user sends every one of them by
hand.

## Sources

Facts above are grounded in the TikTok Research Brief
(`~/workspace/custom-skills/tk-research/TIKTOK-RESEARCH-BRIEF.md`, researched
30 Nov–1 Dec 2026), §7 (duets and stitches) and §12 (comments and DMs), and
conflict #16 (DM one-request consequence). Key sources: TikTok Support,
"About direct messaging on TikTok", undated, live Nov 2026,
https://www.tiktok.com/support/faq_detail?id=7543897463967734277;
SocialRails, "TikTok DMs", updated 21 Jul 2026; Lilach Bullock, "TikTok DM",
Nov 2026; DMPro, "TikTok DM", Oct 2026 (secondary inference on the one-request
consequence — labelled as such above); Zolyp, "TikTok Duet and Stitch",
checked 14 Oct 2026.
