# ulzame_mobprog

A new Flutter project.
# Lab Activity 0A: Discussion

**1. What challenges did you encounter while installing or configuring Flutter?**
The main challenge was the incomplete Android and Windows toolchain setup. I had Flutter and VS Code working, but the Android SDK command-line tools and the Visual Studio C++ workload were not yet installed.

**2. Did you encounter any errors when running flutter doctor?**
Yes. `flutter doctor` reported issues in two categories: (a) Android toolchain: the `cmdline-tools` component was missing and the Android license status was unknown; (b) Visual Studio: the "Desktop development with C++" workload was missing, which is needed for Windows desktop apps. Flutter, Chrome, connected devices, and network resources all passed.

**3. How did you resolve installation, dependency, SDK, or device-related issues?**
Since the Android and Windows desktop issues did not affect web development, I used Chrome as my target device. The project built and ran successfully on Chrome (Hello World! screen). I have not yet installed the Android command-line tools or accepted the licenses; to fix this later I will install them through Android Studio and run `flutter doctor --android-licenses`.

**4. What did you learn about configuring a Flutter development environment?**
I learned that `flutter doctor` is the main tool for checking the setup, that its warnings only matter for the platform I actually target, and that Android development requires Android Studio, the SDK command-line tools, and accepted licenses.

**5. What practices will you follow to make future Flutter development easier?**
I will run `flutter doctor` right after installing, set up Android Studio and the `ANDROID_HOME` variable early, keep Flutter updated, read the official setup guide before troubleshooting, and keep my project folders organized.

# Lab Activity 0B: Discussion

**1. Your experience creating and running your first Flutter application**
I used VS Code's Flutter: Create New Project command, chose the Empty Application template, and named the app ulzame_mobprog inside the folder ulzame_mobprogAY2627. I opened lib/main.dart, selected Chrome (web-javascript) as the device, and ran the app with Run/Debug. It launched in Chrome at localhost and displayed "Hello World!" with the DEBUG banner.

**2. Challenges with dependencies, SDK configuration, or device selection**
The main challenge was the incomplete Android and Windows toolchain setup. No Android emulator or physical device was ready, so I was limited to Chrome and the Windows desktop target.

**3. Errors encountered and troubleshooting steps performed**
flutter doctor reported two issues: the Android cmdline-tools component was missing with the Android license status unknown, and Visual Studio lacked the "Desktop development with C++" workload. Since neither affects web development, I used Chrome as my target device. I have not yet installed the Android command-line tools or accepted the licenses; I plan to install them through Android Studio and run flutter doctor --android-licenses.

**4. What I learned about executing Flutter applications**
A Flutter app starts from main() and runApp() in lib/main.dart and needs a target device. flutter doctor shows which platforms are ready, and its warnings only matter for the platform I target.

**5. Best practices for future mobile development**
Run flutter doctor before starting, set up Android Studio and ANDROID_HOME early, follow the project naming convention, keep Flutter updated, and commit and push work with an updated README.

**How I verified the app was working**
The app launched without errors in the VS Code debug session, Chrome opened at localhost showing the Hello World! screen, and the Problems panel showed 0 errors and 0 warnings.

## Lab Activity 1: Discussion

To make the news feed card dynamic, I added two parameters to `NewsFeedCard`: a boolean `hasImage` (default `false`) and an optional `String? imageUrl`. The screen only passes data, so the same reusable widget serves both text-only posts and posts with a picture.

Inside `build()`, a conditional expression checks `hasImage`. If it is `false`, the card renders only a 1-pixel `SizedBox`, so no extra blank space appears under the post text. If it is `true`, the card calls a helper method, `_postImage()`. When `imageUrl` is `null`, it returns a `Placeholder` widget as a stand-in for the picture area (Enhancement 1). Otherwise it returns `Image.network(imageUrl)` wrapped in a `ClipRRect`, with `width: double.infinity`, a height set through `ScreenUtil`, and `BoxFit.cover` so the picture fills the card on different screen sizes. The `errorBuilder` falls back to the `Placeholder` if the picture cannot load, so the layout never breaks.

For Enhancement 2, I replaced the plain `Icon(Icons.person)` with a `CircleAvatar` through a small `_avatar()` helper reused in the post header and the comment box. For Enhancement 3, I replaced the `TextButton.icon` buttons with a reusable `ActionButton` widget (`widgets/action_button.dart`) that takes an icon, a label and an optional `onTap`, and uses `InkWell` so it is tappable.

The app was run as a Flutter web app in Chrome, shown in mobile view.