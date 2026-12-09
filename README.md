# NoonPing Android App

Flutter Android client for [NoonPing](https://noonping.com/) (`com.noonping.app`, ARM64).

## Automated Release & OTA Pipeline

- **Auto-publish OTA**: Bump `version: x.y.z+code` in `pubspec.yaml` (and update `RELEASE_NOTES.md`), then push to `main`. GitHub Actions runs `flutter analyze`, builds & signs the `arm64-v8a` release APK with the encrypted `CN=NoonPing` keystore, verifies signature & ABI, publishes to `https://noonping.com/download/android/`, and attaches the APK to a GitHub Release.
- **Test-only build**: Pushing code changes without bumping `versionCode` (or running `workflow_dispatch` with `publish_ota: false`) builds & verifies the signed APK and uploads it as a downloadable Actions Artifact without overwriting live OTA.
- **Forced update**: Trigger `workflow_dispatch` and set `min_version_code` to require older installs to upgrade.