# Building the APK

The source code lives in the three zip parts in this repo
(`4ItMusic-part1.zip` = code, part2/part3 = assets/screenshots).
GitHub Actions extracts them, applies the fixes below, and builds a
debug APK automatically.

## Run it
1. Open the **Actions** tab of this repo.
2. Choose **Build Debug APK** -> **Run workflow** (it also runs on
   every push to `main`).
3. When the run finishes green, open it and download the
   **4ItMusic-debug-apk** artifact at the bottom. Unzip it and
   install the `.apk` on your phone (allow "install unknown apps").

## Fixes applied by the workflow
- `rootProject.name` changed from `4ItMusic` to `FourItMusic`
  (Gradle requires the name to start with a letter).
- Gradle heap lowered from `-Xmx5120m` to `-Xmx3g` (5 GB OOMs on
  small machines like Codespaces).
- `isFullBuild=false` so the build does not need Sentry/Crashlytics
  secrets from `local.properties`.
- JDK 21 (project compileOptions), Android SDK platform 37.

## Notes
- This is a **debug** APK (`.dev` applicationId suffix), signed with
  the debug key. Fine for testing on your own phone; a release build
  needs your own signing keystore.
- If the build fails, open the failed step log in Actions and share
  the last error lines.

## One-time activation (important)
The workflow file is in the repo root as `build-apk.yml` because the
Muse GitHub App does not have permission to write workflow files.
Move it once, then it works forever:

In Codespaces terminal (repo root):
```bash
mkdir -p .github/workflows
git mv build-apk.yml .github/workflows/build-apk.yml
git commit -m "Activate APK build workflow"
git push
```
Or on github.com: open `build-apk.yml` -> pencil (edit) -> change the
filename to `.github/workflows/build-apk.yml` -> Commit.
