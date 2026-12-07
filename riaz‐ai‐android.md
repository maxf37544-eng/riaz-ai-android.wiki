
name: Build RIAZ AI APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'RIAZ_AI_Android_Project.zip'
      - '.github/workflows/build.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Extract project
        run: unzip -q RIAZ_AI_Android_Project.zip -d source

      - name: Build APK
        run: gradle --no-daemon -p source/RIAZ_AI_Android_Project assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: RIAZ-AI-APK
          path: source/RIAZ_AI_Android_Project/app/build/outputs/apk/debug/app-debug.apk
