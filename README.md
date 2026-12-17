# approve.zendriq.com

Serves one file: `/.well-known/apple-app-site-association`, which tells
Apple which signed app may use passkeys for `approve.zendriq.com`.

Rules:
- Nothing else is ever hosted here: no pages, scripts, forms or redirects.
  Any page on this origin could ask a technician's browser for a passkey
  signature that the agent would accept.
- `apps` stays empty until the signed desktop app exists; then it becomes
  `["<TEAMID>.<bundle id>"]`.
- `.nojekyll` must stay: without it GitHub Pages drops `.well-known/`.
