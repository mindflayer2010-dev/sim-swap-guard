# sim-swap-guard

Asks a subscriber for a face check only when a risk rule fires, so most sessions are never interrupted.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android
Part of a bigger verification flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

MIT.
