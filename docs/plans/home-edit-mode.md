# Home edit mode
Goal: The home screen only shows and runs actions; an edit button unlocks reordering, editing and adding.
Done when:
- Default: action cards with run button only; no drag handles, FAB or bottom tabs; tapping a card does not open the editor.
- Edit button in the top bar enters edit mode: drag handles, tap to edit, FAB, Hosts/Keys tabs; no run buttons.
- "Done" or system back leaves edit mode and returns to the actions list.
- Edit mode survives opening an editor and coming back.
- Unit tests and debug build pass.
## Steps
- [x] Edit mode in HomeScreen
- [x] README
## Decisions
- Hosts/Keys tabs only in edit mode: "only my entries" by default.
- Tapping a card in default mode does nothing, only the play button runs: avoids accidental shutdowns.
- Log and Settings stay in the default top bar: neither changes entries.
- Empty-state buttons work in both modes: first setup needs no detour.
## Follow-ups
- README screenshots (docs/screenshots) show the old home screen; retake them.
- README has two overlapping Setup sections; merge them.
