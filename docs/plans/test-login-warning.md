# Test login warning
Goal: The app says that Test login triggers a key's forced command.
Done when:
- The Test section of the login editor warns about forced commands, e.g. poweroff.
- Unit tests and debug build pass.
## Steps
- [x] Extend the Test section hint
## Decisions
- Always-visible hint instead of a dialog: the app can't know whether a key is forced on the server.
- Social preview upload left to the user: GitHub only offers it in the web settings, and it is public.
- No emulator run: one string in an existing wrapping text.
## Follow-ups
- Upload docs/social-preview.png in the GitHub repo settings.
