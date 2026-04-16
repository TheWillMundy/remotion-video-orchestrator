# Preference Memory

Use this file as the durable relative-path memory store for the Remotion Video Orchestrator skill.

Purpose:
- capture stable taste preferences
- capture vocabulary mappings in the user's own words
- capture where approved assets, templates, end cards, and companion skills live
- reduce repeated asking across future runs

Guidelines:
- preserve short quoted phrases from the user's real wording when they matter
- prefer compact, high-signal entries over long transcripts
- refine or replace outdated preferences when newer evidence is stronger
- do not treat every one-off comment as durable truth

Suggested entry shape:

```text
## YYYY-MM-DD
- User ask (quoted): "..."
- Pushback (quoted): "..."
- Landed direction: ...
- Vocabulary mapping: when the user says X, they often mean Y
- Durable preference: ...
- Asset/source location: ...
```
