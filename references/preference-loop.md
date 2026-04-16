# Preference Loop

Use this file when the orchestrator should personalize over time instead of treating every run as a fresh first encounter.

This loop is meant to be lightweight and durable.
It should help the agent learn the user's taste, vocabulary, and asset locations without turning creative work into paperwork.

Use `references/preference-memory.md` as the canonical relative-path memory file for this skill.
Read from it at the start of meaningful work when relevant, and append or refine it after meaningful preference signals appear.

## Goal

Capture enough structure that future runs get better at:
- translating the user's intent
- reusing the right brand assets, templates, and end cards
- understanding what the user means when they use fuzzy language
- recognizing which ideas the user consistently pushes toward or away from

## What to capture

Capture these fields when they are clear:
- **user ask**: what the user actually said, using their real words when possible
- **agent proposal**: the first meaningful direction, plan, or output shape the agent proposed
- **pushback / correction**: what the user disliked, corrected, or refined, preserving key quoted phrases when they matter
- **landed direction**: what the user ultimately preferred
- **vocabulary mapping**: when the user says X, they often mean Y
- **asset / source location**: where brand assets, templates, examples, or companion skills live
- **durable preference**: a stable creative preference that is likely to matter again

## How to use it

### During intake

If the request is underspecified, check whether prior preference signals can fill in the likely direction.
Do not ask the user to restate things that a durable preference log should already tell you.

### During planning

Use preference signals to shape:
- build strategy
- motion density
- amount of text
- role of generated media
- caption style
- pacing
- whether to favor approved assets or new generated imagery

### After feedback

When the user pushes back, ask:
- was this a one-off correction, or a durable preference?
- does this teach us a vocabulary mapping?
- should this update where the agent looks for assets or references next time?

## Minimal logging pattern

The agent should be able to write a short record like:

```text
User ask (quoted): "I want to make a video for this project called Team Orbit... Just a 15- to 30-second video."
Agent proposal: Bit-led assembly with a concise problem -> payoff -> proof -> CTA structure.
Pushback (quoted): "The videos don't have to just be... the slideshow" and "Maybe the generated video played within a box... or with Remotion, you had an animation that was going on"
Landed direction: Generated media can be central, but should be framed deliberately; stills may be better than motion in some beats.
Vocabulary mapping: When the user says "slideshow," they often mean lazy full-screen media use or weak compositional framing.
Durable preference: Prefer generated media as a strong ingredient, not as filler.
```

## Design rules

- Keep the record short and high-signal.
- Preserve the user's actual wording where it matters, using quotes or short excerpts rather than rewriting everything into agent language.
- If the original prompt is long, quote the most informative phrases and summarize the rest lightly.
- Capture patterns, not every conversational twitch.
- Prefer reusable lessons over raw transcripts.
- Update durable memory when the same signal appears more than once, or when the user clearly marks it as important.
- Treat this as a self-healing loop: the goal is not only to remember preferences, but to reduce future misreads.

## Overlap with existing workflow

This loop should consolidate with existing intake and brand-ingredient discovery rather than duplicating them.

Examples:
- if the user already told the agent where approved assets live, store that as a durable source location
- if the user repeatedly means `kinetic typography` when they say `text animation`, store that as a vocabulary mapping
- if the user consistently prefers generated stills over generated footage in some contexts, store that as a creative preference

## What not to do

- do not log every tiny reaction
- do not turn a creative session into a CRM
- do not save noisy or temporary preferences as durable truths
- do not ask the user for a preference form when the signal is already visible in the work
