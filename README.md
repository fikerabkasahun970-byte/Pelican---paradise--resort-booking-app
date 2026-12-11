.github/workflows/build-apk.yml
name: Build APK
on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - uses: android-actions/setup-android@v3
      - run: sdkmanager "platforms;android-35" "build-tools;35.0.0"
      - name: Extract project
        run: |
          mkdir extracted
          unzip -q *.zip -d extracted
          find extracted -name settings.gradle
      - name: Build APK
        run: |
          PROJECT_DIR=$(dirname "$(find extracted -name settings.gradle -print -quit)")
          cd "$PROJECT_DIR"
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: PelicanParadise-APK
          path: extracted/**/app/build/outputs/apk/debug/app-debug.apk
          
