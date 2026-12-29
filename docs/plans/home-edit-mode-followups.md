# Home edit mode follow-ups
Goal: README matches the app and the floating button is labelled for screen readers.
Done when:
- README has one Setup section and no setup fact is lost.
- "New action/host/key" shows up as a label in the accessibility tree.
- All five docs/screenshots and docs/social-preview.png show the current UI.
- Unit tests and debug build pass.
## Steps
- [x] Label the floating button
- [x] Merge the README Setup sections
- [x] Retake screenshots, update the social preview
## Decisions
- Label set on the button's icon: Material 3 hides the button text from accessibility and expects the icon to carry the label.
- Continue on `home-edit-mode`: it is unpushed and these are its follow-ups.
- social-preview.png included: it shows the same old home screen.
- Screenshots taken with demo data on a throwaway emulator: the `wolmobile` one is PIN-locked after a cold boot.
- Social preview updated by pasting the new screenshots over the old image: its source is not in the repo.
## Follow-ups
- GitHub serves its own copy of the social preview; upload docs/social-preview.png in the repo settings.
