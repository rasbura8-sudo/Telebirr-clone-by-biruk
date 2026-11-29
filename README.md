workflows:
  android-workflow:
    name: Android Build
    max_build_duration: 60
    scripts:
      - name: Refresh Android files
        script: |
          rm -rf android
          flutter create . --platforms=android
      - name: Get Flutter packages
        script: flutter pub get
      - name: Build APK
        script: flutter build apk --release --no-tree-shake-icons
    artifacts:
      - build/**/outputs/**/*.apk
