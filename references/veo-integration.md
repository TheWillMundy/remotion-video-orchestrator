# Veo Integration Patterns

This file is intentionally thin.

If generated footage, generated stills, or creative generated imagery are actually in play, open `ai-cinematographer`.
Do not rely on this file as if it were enough.
Its job is only to help the Remotion orchestrator decide how generated media should sit inside the final edit.

## Use generated media as an ingredient

Generated footage, generated stills, and creative imagery can add major value and may be central to the final piece.
The goal is not to avoid them. The goal is to use them deliberately.

Generated media is often strongest as an ingredient rather than as an unframed default full-scene treatment, but some videos may rely on it heavily.
In many cases, generated stills or keyframes may be the cleaner move than full motion footage.

The orchestrator decides where the media belongs in the edit.
`ai-cinematographer` decides how to plan and prompt that media well.

## The five main generated-media roles

### 1. Hero insert
Use when the generated footage is the visual centerpiece for a beat.
Remotion should frame the entry, hold, and exit.

### 2. Contained window
Use when the media should live inside a box, card, browser frame, device frame, or masked area.
This is a strong default when full-screen footage feels cheap or unbranded, and it also works well for generated stills.

### 3. Background motion plate
Use when the media provides atmosphere while text, UI, or branding carries the message.
Keep foreground readability sacred.

### 4. Transition bridge
Use when the footage creates a move between two motion-graphic beats.
This works especially well for emotional or visual escalation.

### 5. Payoff shot
Use when the media appears only for the emotional, product, or visual peak of the sequence.
This often creates more impact than using it everywhere.

## Decision rules

- If the media contains the key emotional or persuasive value, use hero insert or payoff shot.
- If the media is visually strong but compositionally loose, contain it.
- If the media competes with copy, use it as a background plate or shorten the copy.
- If the edit feels slideshow-like, ask whether the media should be framed, masked, cropped, or used in a more intentional rhythm.
- If motion is not actually needed, consider whether a generated still or keyframe is the stronger move.

## Do not use this file for

- Veo prompt writing
- Nano Banana mode selection
- continuity strategy for generated media
- revision logic for failed generations

Those belong in `ai-cinematographer`.
