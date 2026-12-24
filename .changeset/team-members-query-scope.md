---
'@rocket.chat/meteor': patch
'@rocket.chat/model-typings': patch
'@rocket.chat/models': patch
---

Fixes the list of team members, channels created with teams and team auto-join loading every active user of the workspace, which made them slow and memory-hungry on large workspaces
