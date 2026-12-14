name: Gerar APK do MURI RETURN

on:
  push:
  workflow_dispatch:

jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Descompactar o projeto
        run: |
          for f in *; do [ -f "$f" ] && unzip -o "$f" || true; done
          ls -la

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: gradle/actions/setup-gradle@v4

      - name: Compilar o APK
        working-directory: MuriReturn
        run: |
          chmod +x ./gradlew
          ./gradlew assembleDebug --stacktrace

      - uses: actions/upload-artifact@v4
        with:
          name: MuriReturn-apk
          path: MuriReturn/app/build/outputs/apk/debug/app-debug.apk
