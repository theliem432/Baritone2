# Build Baritone with GitHub Actions

This source tree already includes `.github/workflows/gradle_build.yml`.

## Build on GitHub (phone or computer)

1. Open https://github.com/new and create a repository. For a personal/private build, choose **Private**.
2. Extract this ZIP on your device. Upload the *contents* of the `baritone-src` folder to the repository root (do not upload only the ZIP file).
3. Commit the uploaded files to the `main` branch.
4. Open the repository's **Actions** tab. The workflow named **Java CI with Gradle** starts automatically after the push.
5. Wait for the workflow to finish. Open the successful run and scroll to **Artifacts**. Download `Artifacts`.
6. Extract the downloaded artifact ZIP. The `.jar` files are in the `dist/` output, if the Gradle build succeeds.

## Notes

- The workflow uses JDK 21 and the repository's Gradle wrapper.
- It runs `./gradlew build` and uploads `dist/` as an Actions artifact.
- If the run fails, open the failed job and copy the first meaningful error from the build log. A failed build does not produce a usable JAR.
- This is a source build workflow; it does not upload anything to your GitHub account automatically. You must create the repository and upload the source yourself.
