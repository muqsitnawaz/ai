---
'@ai-sdk/openai-compatible': patch
---

fix(openai-compatible): stop warning that `toolChoice` is unsupported on every completion model call. The completion model now warns only when a tool choice other than the default `auto` is set.
