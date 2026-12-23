---
id: "643cb82b-f0de-4c2b-af9e-864cf9aba62e"
name: "Y button menu mapping"
micro_summary: "When menu says 'press Y', our gamepad use button should send Y keypress. Currently unmapped. Fix key mapping in input layer to translate USE→Y when menuactive."
status: "resolved"
see_also: []
scope: "When menu says 'press Y', our gamepad use button should send Y keypress. Currently unmapped. Fix key mapping in input layer to translate USE→Y when menuactive."
position: 3072
---
## Fix

Four Y/N menu response handlers (M_QuickSaveResponse, M_QuickLoadResponse, M_VerifyNightmare, M_EndGameResponse) only accepted 'y' as confirm. The gamepad USE button sends space ' '. Added space as an alternative confirm key in each handler.

Handlers modified in m_menu.c:
- M_QuickSaveResponse: `if (ch == 'y' || ch == ' ')`
- M_QuickLoadResponse: `if (ch == 'y' || ch == ' ')`
- M_VerifyNightmare: `if (ch != 'y' && ch != ' ')`
- M_EndGameResponse: `if (ch != 'y' && ch != ' ')`