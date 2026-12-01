# Dice House

A spatial dice roller for PICO Space Pro. Tap **Roll the dice** for a random result from 1 to 6. The die animates, the result is shown clearly, and the panel supports English and Chinese.

Version: 1.0.0. Android package: `com.dicehouse.spatialdice`.

This repository contains the exported Android Gradle project from Unity 6000.3.25f1. The `launcher` module is the application; `unityLibrary` contains runtime resources and precompiled ARM64 IL2CPP code. Native-library and metadata hashes are recorded in `.vibelab-prebuilt.json`.

Build from this repository root with the JDK and Gradle launcher shipped with Unity 6000.3.25f1, using `org.gradle.launcher.GradleMain :launcher:assembleRelease --no-daemon`. Android SDK 35 and the Unity matching Android tools are required. VibeLab applies platform signing.

Publishing images under `assets/`, local release state, APKs, and build directories are ignored. The release configuration is `vibelab.yaml`.

The Noto Sans SC font is distributed under the SIL Open Font License; see `licenses/NotoSansSC-OFL.txt`. The dice model, launcher artwork, UI artwork, and short audio cues were made for Dice House.
