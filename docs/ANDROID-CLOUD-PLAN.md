
# Sonic Mania Android Cloud Build Plan

## Goal
Prepare a browser-managed Android build pipeline for the
Sonic Mania decompilation using GitHub Actions.

## Important requirements
- Preserve the upstream source code and its license.
- Clone all Git submodules recursively.
- Never upload or redistribute proprietary game assets.
- Do not publish game data or private credentials.
- Use Android-compatible native libraries and build settings.
- Keep Plus/DLC content disabled in any distributed build.

## Current status
- [x] GitHub fork created
- [ ] Android source structure inspected
- [ ] Android dependencies identified
- [ ] Cloud build environment configured
- [ ] Android APK successfully compiled
- [ ] APK tested on a real Android device

## Android project location
dependencies/RSDKv5/android/

## Planned cloud build
1. Check out the repository and all submodules.
2. Install the required Android SDK and NDK.
3. Prepare libogg and libtheora dependencies.
4. Configure the Android native build.
5. Compile the Android project.
6. Package the APK.
7. Save the APK as a GitHub Actions artifact.

## Asset status
No Sonic Mania game data is currently included.
A compatible legitimate game data source is required
before the full game can run.

## Build limitations
The upstream Android instructions are incomplete.
The cloud build must be tested and adapted before it
can be considered a working APK pipeline.
