name: Build Android APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Locate project and build APK
        run: |
          if [ -f "HKTransitHub-Android.zip" ]; then
            unzip -o HKTransitHub-Android.zip
          fi
          PROJECT_DIR=$(dirname "$(find . -maxdepth 3 -name 'settings.gradle.kts' | head -n 1)")
          if [ -z "$PROJECT_DIR" ]; then
            echo "找不到 settings.gradle.kts，目前檔案清單："
            ls -la
            exit 1
          fi
          echo "Found project at: $PROJECT_DIR"
          cd "$PROJECT_DIR"
          gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: HKTransitHub-debug-apk
          path: "**/app/build/outputs/apk/debug/app-debug.apk"
