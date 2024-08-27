# shared-device-guard

Asks a picker for a face check only when a risk rule fires, so most sessions are never interrupted.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.

MIT.
