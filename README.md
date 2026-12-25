# TrailLab Releases

Official public distribution channel for TrailLab Android releases.

- Android application ID: `com.aistudio.traillab.xrkmpq`
- Source repository: https://github.com/nabilo154-droid/TrailLab (private)
- Update manifest: [latest.json](./latest.json)

## Release policy

1. Only signed production/release APKs belong here. Debug APKs are for temporary testing and must never be published as stable updates.
2. Every release must use the same protected Android release keystore and alias as the installed production app.
3. Increment Android `versionCode` for every published update; use a human-readable `versionName`.
4. Publish a GitHub Release with the APK asset and update `latest.json` to point to that exact asset.
5. The app verifies the downloaded APK SHA-256 and lets Android's package installer handle installation and user consent.
6. Never commit keystores, passwords, tokens, or other signing secrets.

The manifest remains empty until the first verified, correctly signed release is published.
