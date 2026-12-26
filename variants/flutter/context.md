
## Flutter / Android (this image variant)
- Flutter SDK: /opt/flutter. Android SDK: /opt/android-sdk. 
- There is no emulator inside the sandbox. It runs on the host: `adb connect host.docker.internal:5555`
  If that fails, stop and ask. Don't try to start an emulator here.
- Check first, without the emulator: `flutter analyze`, `flutter test`
- Run the app in tmux so hot reload (`r`) works:
  `flutter run -d host.docker.internal:5555`
- Screenshot: `adb exec-out screencap -p > /tmp/screen.png`, then read the file.
- Input: `adb shell input tap X Y`, `adb shell input text ...`
- The emulator is shared with the user, who may be watching or tapping.

