# Tenant move-in check on Node liveness

Matches the tenant at move-in to their application. Written in JavaScript, targeting Node liveness.

The agent takes a selfie at handover and compares it with the photo from the application.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Setup

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

If the scores look strange, the SDK docs are the place to start.
