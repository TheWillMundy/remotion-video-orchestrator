# Prompt Showcase Notes

Use this file as style evidence and prompting reference material, not as a substitute for a real skill system.

These examples are raw prompts from the Remotion Prompt Showcase. They are useful because they reveal how people describe visual goals, level of specificity, and composition desires.

Important:
- these are not user-facing examples to show back to the user as if they were recommended final prompts
- these are not proof that the resulting output was good, because the actual output is not available here
- use them only to understand prompt shape, prompt density, latent objectives, and how users describe visual intent to an agent
- extract principles, not cargo-cult wording

## 1. Product Demo for Presscut

Source:
- https://www.remotion.dev/prompts/product-demo-for-presscut

Raw prompt:

```text
Create a demo video of the Presscut app/product using remotion. Use react componenents to replicate VI elements and replicate the UI of the app as closely as possible. The app has a LOT of features/ functionality, so take guidance from the marketing home page/index for what to highlight, while keeping language simple and to-thepoint. Really grill me with questions to nail down exactly how the final video should look/feel and what content should be there. The ultimate goal of this is to replicate what me, the founder, would be showing/doing with a product demo with a customer.
```

What it teaches:
- product demo requests often want fidelity to brand and UI, not pure novelty
- a strong prompt can ask the agent to ask better questions before building
- the real target is often not `make a video`, but `replicate how the founder would demo it live`

Useful extraction:
- classify as demo plus persuasion
- prefer screen-demo structure, product wrappers, and simple language
- ask what a human would actually emphasize in the live walkthrough

## 2. Cinematic Tech Intro

Source:
- https://www.remotion.dev/prompts/cinematic-tech-intro

Raw prompt:

```text
Create a high-energy Remotion video component (1920x1080, 30fps) for a cinematic "CEO Introduction" featuring Jensen Huang, styled with a Cyberpunk/Tech-Corporate aesthetic. The scene should use a clean white background with a subtle radial noise texture and feature masssive, centered "JENSEN HUANG" text in the "Knewave" font (NVIDIA Green #76B900) that animates with a dramatic "pop-in" effect (scaling down from 3x to 1x). At frame 40, introduce a cutout image of Jensen on the right side with an explosive spring entrance, continuous floating motion, and occasional digital glitch distortion (skew/hue-rotate), layered above rotating dashed tech rings and falling Matrix-style data streams. Simultaneously, slide in a Glassmorphism HUD panel from the left (dark semi-transparent green with a cut-corner clip-path) that displays "CEO & Co-Founder" and bio details using a Monospace font; ensure the text slides in from the far left (-600px) for a dynamic reveal. Enhance the visual depth with a vertical green scanner line, animated corner brackets, and floating geometric particles (triangles/hexagons), using spring and interpolate for all smooth physics-based transitions.
```

What it teaches:
- these prompts often specify visual treatment very tightly, almost like a mini art direction brief
- this kind of prompt is better for a one-off hero scene than for a whole branded system
- it demonstrates the difference between `cinematic` as a vague word and actual ontology terms like pop-in, glitch distortion, HUD panel, scanner line, and particle layer

Useful extraction:
- good evidence for turning vague taste words into concrete motion / layout language
- also a warning against overstuffing one scene with every cool trick at once

## 3. News Article Headline Highlight

Source:
- https://www.remotion.dev/prompts/news-article-headline-highlight

Raw prompt:

```text
use remotion best practices. import the following image into the project: '~/Desktop/Screenshot 2026-01-31 at 17.15.12.png' use tesseract CLI to do OCR and find the positions of the text. in remotion, make a new composition where you load the image and pad the article generously on a white full HD background. while the composition is running for 5 seconds, slowly, very subtly, zoom into it and slightly rotate the article in 3d from left to right. the overall rotation should be around 15deg for each axis. at the beginning, blur the whole composition and unblur it over 1 second. after the blur is done, evolve a highlighter from left to right using rough.js over the words "government shutdown" and "funding lapses". the image has a white background. make sure the the marker appears behind the text. when installing new dependencies, check for existing lockfiles and use the right package manager.
```

What it teaches:
- a highly specific utility composition can still be tasteful if the motion is subtle and purposeful
- OCR, framing, and highlight choreography can be first-class scene mechanics
- this is a good example of a contained composition, not a giant video system

Useful extraction:
- use this as evidence for purposeful micro-motion, not hype
- frame and isolate information instead of animating everything

## What to do with these prompts

Use them to:
- calibrate how specific a user may need to be before an agent produces strong work
- spot latent objectives hidden inside broad asks
- translate vague language into better ontology terms
- understand the difference between a prompt that asks for a whole system and a prompt that asks for one hero scene

Do not use them to:
- imply that this exact wording should be shown to the user
- assume the output quality was strong just because the prompt was detailed
- overfit the skill around one showcase prompt pattern

## Synthesis

Across all three prompts, the most useful lessons are:
- users often mean something more precise than the words they initially use
- good prompts often sneak in a latent objective, such as founder demo fidelity, premium intro feel, or headline emphasis
- taste improves when the agent translates vague desire into more precise ontology terms
- prompt showcase entries are style evidence and prompting examples, not a replacement for composable skills
