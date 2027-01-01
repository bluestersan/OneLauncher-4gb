---
"oneclient_app": patch
"oneclient_core": patch
"oneclient_mc": patch
---

Use lower-memory launcher defaults on modest PCs: fewer concurrent requests, a smaller in-memory game log, a smaller GPU resource cache, and a less aggressive garbage-collection pause target for small Minecraft heaps. Existing memory allocations and visual/launch preferences are preserved during settings migration.
