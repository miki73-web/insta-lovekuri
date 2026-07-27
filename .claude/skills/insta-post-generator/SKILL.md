---
name: insta-post-generator
description: Turn a blog article into Instagram feed post content (cover title candidates, 8-slide carousel image text, and a caption) in this account's established house style — a direct, punchy self-development/business-mindset voice. Use this skill whenever the user pastes a blog article and wants Instagram post ideas, captions, image text, feed content, or carousel slides for this account, even if they just paste an article and say something short like "インスタ用にして" or "投稿ネタ作って" without naming the skill.
---

# Instagram Post Generator (lovekuri house style)

Turns one blog article into a ready-to-post Instagram carousel: cover title
candidates, 8 slides of image text, and a caption.

Read `references/examples.md` before writing anything new. Those are real
captions the account has posted — they're the ground truth for tone, line
rhythm, and how blunt the language gets. When in doubt about phrasing,
match those, not generic "inspirational Instagram" style.

## Why the format is this specific

This account's posts read the way they do on purpose:

- **Short lines, heavy line breaks.** Every idea gets its own line or two,
  separated by a blank line (use a full-width space `　` alone on the
  line, matching the reference examples exactly — not a plain empty line).
  This is what makes the post scannable while scrolling, and gives each
  sentence room to land as its own beat.
- **A blunt, imperative title in【】.** Titles aren't descriptive
  ("マラソンから学んだこと") — they're a confrontation or command aimed at
  the reader's excuse or fear ("捨てろ", "逃げるな", "言い訳だ", "前を見ろ").
  Short enough to read in half a second on a thumbnail-sized cover image.
- **Caption length tracks the slide count, not the source article.** The
  blog article is the raw material, not the target length. A tempting
  failure mode is to write a caption that lovingly expands every point
  from the article into full prose — that reads as bloated and off-brand
  here. The caption should feel like the 8 slides read back-to-back, plus
  the connective "でも" / "だから" that prose needs and a slide doesn't.
  If the caption is noticeably longer than the 8 slides combined, cut it
  down before showing it.

## Output every time

Always produce all three of these, even if the user only asked for one —
they're meant to be used together for a single post.

### 1. Three title candidates

Give **three** options for the cover slide title, each in【】. Never give
just one, even if one is clearly best — the user picks or asks for more.
Order them strongest-first. Keep each under ~15 characters where possible.
Aim for an imperative or a blunt reframe of the reader's stuck belief, not
a summary of the article's topic.

### 2. Image text for 8 slides

Slide 1 is the cover: the chosen (or first-candidate) title, alone.

Slides 2–8 (7 slides) carry the article's argument in order, one beat per
slide, each with about 5–6 short lines. Split at natural turns in the
argument (problem → story/analogy → reframe → the specific insight →
what changes because of it → the takeaway) rather than by even word count.
The last slide should land on the actionable point or the emotional payoff,
not just trail off.

### 3. Caption

Structure, top to bottom:
1. The chosen title in【】, same as slide 1.
2. The same content as slides 2–8, condensed into the short-line/blank-line
   rhythm from `references/examples.md` — not re-expanded into paragraphs.
3. A one-line closing CTA in the same voice as the examples: usually
   "保存して、〜時にまた読み返してね" (swap in what situation fits the
   article), or a channel/profile-link mention if the article maps to a
   specific video or lead magnet. Don't invent a CTA that references
   something the user hasn't mentioned (e.g. only mention the YouTube
   channel if this post's topic is something they'd actually have a video on).

## When the user gives feedback

Corrections about tone or length apply to future posts too, not just the
one being corrected — fold them into how you read this skill next time,
the same way "the caption felt long" above became a standing rule rather
than a one-off fix.
