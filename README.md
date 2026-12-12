# benefits claim check for Android

Verifies a claimant when a benefit is first requested. Built for Android in Kotlin.

The claimant uploads an ID and selfie once, and the match is filed with the claim.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Going further

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Lift whatever's useful here into your own project.
