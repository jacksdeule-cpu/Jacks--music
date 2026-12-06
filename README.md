
name: Build Jacks Music APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: android-actions/setup-android@v3

      - name: Prepare Android project
        run: |
          mkdir -p app/src/main/assets
          mkdir -p app/src/main/java/com/jacksmusic/app
          cp AndroidManifest.xml app/src/main/AndroidManifest.xml
          cp MainActivity.java app/src/main/java/com/jacksmusic/app/MainActivity.java
          cp index.html app/src/main/assets/index.html
          echo "rootProject.name = 'JacksMusic'" > settings.gradle
          echo "include ':app'" >> settings.gradle
          echo "plugins { id 'com.android.application' version '8.7.3' apply false }" > build.gradle
          echo "org.gradle.jvmargs=-Xmx2048m" > gradle.properties
          mkdir -p app
          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
          }
          android {
              namespace 'com.jacksmusic.app'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.jacksmusic.app'
                  minSdk 23
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: JACKS-MUSIC-APK
          path: app/build/outputs/apk/debug/app-debug.apk
