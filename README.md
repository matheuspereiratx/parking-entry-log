# Resident parking (audit trail)

Logs every decision for the residents to an append-only file, with no images, and can purge by age.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Identify a few photos, then watch the history fill. *Purge* removes old entries.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.
Part of a bigger onboarding flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

MIT.
