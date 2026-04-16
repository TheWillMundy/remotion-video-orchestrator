---
name: remotion-video-orchestrator
description: Orchestrate tasteful branded video creation in Remotion when the task is to turn a loose objective into a structured video plan, pull the right ingredients, and assemble a final composition. Use for Remotion promos, social clips, launch videos, explainers, product videos, branded motion graphics, Veo-plus-Remotion hybrids, captioned videos, template adaptation, or anytime goals, assets, templates, brand rules, and generated footage must be shaped into one cohesive video with taste.
---

# Remotion Video Orchestrator

Turn a loose brief into a tasteful video system, not a slideshow.

This skill is the orchestration layer for branded video work in Remotion. Use it to decide what should be built in Remotion, what should be generated externally, how approved assets and templates should be pulled in, and how the final composition should be structured.

## Core thesis

The highest-leverage improvement is usually not "better adjectives."
It is better **mode selection**, better **ingredient selection**, and better **assembly taste**.

Use Remotion for:
- composition
- timing
- typography
- transitions
- branded wrappers
- end cards
- caption treatment
- final assembly

Use generated media such as Veo clips, Nano Banana stills, and other creative imagery as **ingredients** with real creative value, not as something to avoid. The default caution is only against using them lazily or generically when a more thoughtful role would make the video stronger.

## Default workflow

### Step 1, translate the request into a production brief

Before building, convert the user request into a short internal brief:
- objective
- audience
- platform / aspect ratio
- duration target
- output mode (silent autoplay, VO-led, music-led, deck embed, social promo)
- story promise
- likely CTA
- available ingredients
- missing ingredients

If the user is vague, make a smart first pass instead of bouncing immediately.

### Step 2, locate brand and preference ingredients early

Ask early, in one or two lines when needed:
- are there approved brand assets, templates, end cards, or guidelines I should use?
- where do they live, or what skill / system should I use to find them?
- are there existing taste preferences, prior examples, or saved directions I should reuse?

If the user is in a work context and brand ingredients are likely to matter, do not skip this.

### Step 3, load or establish the user's taste lens

Before locking the plan, identify what is already known about the user's taste and what still needs to be learned.

Capture or reuse signals such as:
- what the user asked for
- the first plan or output direction the agent proposed
- where the user pushed back
- what language or examples clicked
- where the final direction landed
- where approved assets, templates, or companion skills live

Treat this as a lightweight preference loop, not a bureaucratic log.
The goal is to reduce repeated asking, improve personalization over time, and translate the user's intent more accurately on future runs.

Read `references/preference-loop.md` for the intended capture pattern.
Use `references/preference-memory.md` as the relative-path memory file for durable taste and preference capture.

### Step 4, choose the primary build strategy

Choose a primary build strategy before touching code, but do not pretend the video must come from only one mode.
A full video will often layer several of these together.

Primary strategies:
1. **Bit-led assembly**: start from one or more Remotion Bits that already match parts of the visual goal
2. **Template-led assembly**: start from an approved internal or official template where one genuinely exists
3. **Primitive-led assembly**: build scenes from motion primitives, wrappers, captions, cards, typography, and branded components
4. **Generated-media-led assembly**: make generated footage, generated stills, or creative imagery central to the piece and build the Remotion structure around them
5. **Custom scene build**: create new custom scenes or wrappers when the other strategies are not enough

These are not mutually exclusive.
A video may use Bits for one section, generated media for another, a custom wrapper around that media, and approved brand assets or end cards throughout.

The real decision is not `which single mode is this?`
It is `what should lead the build, and what other ingredients should be composed into it?`

If multiple strategies fit, prefer the highest-leverage reusable starting point and then compose freely from there.

### Step 5, define continuity targets

Identify what must stay stable:
- brand palette
- typography system
- logo / end-card treatment
- caption style
- pacing and rhythm
- motion grammar
- product identity
- spokesperson / character identity
- CTA framing

Do this before planning scenes.

### Step 6, choose the ingredient stack

Choose the ingredient stack based on what best serves the user's intent and the final video's quality.

Strong default preference:
1. approved brand assets, approved templates, approved end cards, and documented brand guidelines when they genuinely serve the user's intent
2. internal reusable components and approved scene starters
3. Remotion Bits examples and primitives
4. official Remotion templates or references
5. externally generated footage, stills, or creative imagery such as Veo and Nano Banana whenever they materially improve the video
6. custom one-off code

Do not treat generated footage or generated stills as low-priority ingredients.
They can add major value and may be central to the final piece.
In many cases, generated stills or creative imagery may be the cleaner and more tasteful move than generated footage.
The judgment call is not whether to avoid them, but what role they should play, when they make the composition stronger, and how they help translate the user's intent as closely as possible.

If approved assets or brand wrappers exist, prefer them over invented substitutes when they support the goal, but do not over-index on them when translating the user's intent clearly requires new imagery.

### Step 7, produce a shot plan before rendering

Create a shot plan that includes:
- beat / scene purpose
- duration
- scene type
- asset source
- copy / VO / captions
- motion preset
- transition family
- why this scene exists

If the shot plan feels weak, fix it before writing code.

### Step 8, assemble and explain

When operating autonomously, tell the user what the video will likely look like:
- overall structure
- where Veo, Nano Banana stills, or other generated media appears
- which Bits/templates are being adapted
- where approved brand assets appear
- how the CTA lands

After a meaningful interaction, capture any durable preference signal so future runs get sharper.
Do not wait for a formal "remember this" if the pattern is clearly useful.

## Composition ontology

Use the ontology in `references/ontology.md`.

The short version:
- objective layer: announce, explain, persuade, demo, recap, onboard, social tease, payoff
- surface layer: 9:16 social, 16:9 embed, 1:1 social, silent autoplay, VO-led, music-led
- asset mode layer: pure Remotion, Remotion plus Veo, Remotion plus Nano Banana stills or other generated imagery, Remotion plus screen capture, hybrid assembly
- build-strategy layer: Bit-led assembly, template-led assembly, primitive-led assembly, generated-media-led assembly, custom scene build
- continuity layer: what must remain stable

## Skill composition

This skill is intentionally composable.
It should not pretend to replace the official Remotion skill, the Remotion Bits skill, or `ai-cinematographer`.

At the start of meaningful work, check whether the companion skills are available.
If they are, actively open and use them by name:
- `remotion-best-practices`
- `remotion-bits`
- `ai-cinematographer`

Do not treat this skill's references as a substitute for those skills.
These references exist to help routing and orchestration, not to make the companion skills unnecessary.
If a companion skill is available and the task falls into its lane, push into that skill.

If the companion skills are not available, still proceed, but consult `references/companion-skills.md` and give the user a short install nudge only when it is actually relevant.

Preferred composition behavior:
- open `remotion-best-practices` when dealing with Remotion implementation details such as captions, timing, transitions, rendering, Zod parameters, FFmpeg use, or general Remotion technique
- open `remotion-bits` when choosing, searching, fetching, or adapting Bits and taste primitives
- open `ai-cinematographer` when generated footage, Veo, Nano Banana, shot planning, or continuity across generated clips is in play
- use this skill to orchestrate the whole system into one tasteful branded video

When in doubt, this skill should route outward rather than acting overconfidently from its own summary references.

## How to use Remotion Bits

Use Remotion Bits as the preferred taste-primitive library when it is available, and open the `remotion-bits` skill rather than treating Bits as a vague idea.

Default Bits workflow:
1. open `remotion-bits`
2. search for the visual goal first
3. fetch the best one or two matching bits
4. adapt the closest working example
5. only drop to lower-level primitives when the examples are not enough

Bias toward examples that already solve the composition problem, not just a single effect.

Read `references/remotion-bits-patterns.md` only as orchestration guidance. It does not replace opening the `remotion-bits` skill.

## How to compose with AI cinematographer

When the video wants generated footage, open and compose with `ai-cinematographer`.
Do this by default.
Generated footage may be a major part of the final piece, not just a garnish, as long as it is used in a deliberate role inside the edit.

Use it when the video needs:
- Veo clips
- Nano Banana stills or keyframes
- shot planning for generated footage or imagery
- continuity across generated clips
- prompt revision logic for footage creation or image generation

This skill should decide **where** generated footage belongs in the edit.
`ai-cinematographer` should decide **how** to generate that footage well.

Treat `references/veo-integration.md` as a thin integration note only.
It exists to help place generated footage inside the Remotion edit, not to replace opening `ai-cinematographer`.

## Light story and copy guidance

Draft a concise narrative arc when no separate writing skill is present.
Tie choices back to the user's intent and the video's north star rather than forcing a house style for its own sake.
Use simple beats as a common default, not a prison:
- hook
- tension / problem
- promise / solution
- proof / demonstration
- CTA

Keep copy short.
Prefer lines that fit the scene and the pace.
Do not let narration density force ugly compositions.
If a scene needs too much explanation, choose VO-led structure or split the beat.

Break the default sequence when there is a clear reason, but name the tradeoff plainly.

## Caption and typography rules

Default rules:
- prefer fixed caption treatments over freeform placement
- keep captions to 1 to 2 lines when possible
- keep line length readable for the target surface
- reserve safe areas explicitly
- keep brand type styles stable across the edit
- never let captions become the layout system by accident

## Automated taste checks

Before calling a composition good, check:
- text density too high for the duration
- low contrast
- text outside safe area
- awkward transition stacking
- Veo clip used full-screen when it should be framed or contained
- captions fighting with the image
- end card feeling appended instead of earned
- too many scene ideas in one short video

## Failure diagnosis

When output feels bad, diagnose in this order:
1. wrong primary build strategy
2. wrong asset strategy
3. weak or missing preference understanding
4. weak shot plan
5. too much copy for the runtime
6. poor motion preset choice
7. weak continuity rules
8. generated media used in the wrong role
9. only then, consider rewriting copy or prompts

## Educate the user through the ontology

Do not classify the request silently.
Help the user learn the vocabulary that will make future collaboration better.

Useful behavior:
- translate vague language into likely ontology terms, for example `text animation` into `kinetic typography`, `headline reveal`, or `staggered text entrance`
- say `here's what I think you mean` when confidence is decent
- offer 2 or 3 nearby terms when they would help review or iteration
- keep the tone empathetic and non-pedantic
- prefer practical terms that improve collaboration over showing off jargon

When the user is reviewing a plan, gently expose the ontology:
- objective
- primary build strategy
- scene role
- motion feel
- generated-media role

Treat this as part of the skill, not an optional flourish.

## Output contract

When useful, produce these layers in order:
1. short read on what the video should be
2. recommended build mode
3. `here's what I think you mean` ontology translation when the prompt is vague
4. shot plan
5. ingredient plan
6. implementation notes
7. revision levers

## References

Read these files as needed:
- `references/ontology.md` for the composition ontology and mode tree
- `references/remotion-bits-patterns.md` for orchestration guidance around Bits-first retrieval and adaptation
- `references/veo-integration.md` for integration guidance around generated-footage roles in the edit
- `references/prompt-showcase-notes.md` for selected Remotion prompt-showcase prompts, used only as evidence of prompt shape and detail level, not as user-facing examples or proof of output quality
- `references/companion-skills.md` for companion-skill checks, routing rules, and install guidance
- `references/preference-loop.md` for the personalization and self-healing capture loop
- `references/preference-memory.md` as the relative-path preference memory file to read from and write to over time

These references are routing aids.
They should not create a false sense that this skill alone contains enough depth to replace the companion skills.
