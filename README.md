# NSMODS Finder — public entry point

This repository hosts the permanent public front end for the NSMODS ShareChat
profile and room intelligence tool.

- Stable site: https://sakilkhan98.github.io/nsmods-finder/
- The encrypted backend runs on the owner's device and is reached through a
  rotating Cloudflare quick tunnel.
- `index.html` discovers the current tunnel URL from a small endpoint
  document. If the device or tunnel is offline, the page reports that state
  and retries automatically.

Do not add tokens, keys or private data to this repository. The ShareChat
transport uses an ephemeral ECDH exchange with the backend; the public key in
`index.html` is intentionally public.
