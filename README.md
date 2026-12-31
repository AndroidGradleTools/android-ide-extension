# Android Gradle Tools for VS Code

Build, run, and debug Android apps in Visual Studio Code and compatible editors, without Android Studio. Run them on a phone, on an emulator, or in simulator windows for phone, foldable, and tablet sizes, with Logcat next to your code. Preview Compose screens without a device, find shared Kotlin code that breaks iOS, and let Claude Code, Codex, or Cursor run the app and read its log.

![Changing a color in Kotlin code and running the app on a phone](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/run.webp)

## Features

### Build and run

Choose a module, build variant, and device, then click **Run**. The extension builds with your project's Gradle Wrapper, installs the app, and launches it. If the emulator is off, it starts during the build.

The recordings on this page use small sample apps with Gradle already running. Your first build takes longer.

### Run on a simulator (experimental)

Open the app in a window on your computer, without an emulator. The arrow next to **Run** offers a phone, or a phone, a foldable, and a tablet at once. The windows open on top of each other, so move them apart to compare layouts. When the app crashes, you get the reason and the log.

![The same app in phone, foldable, and tablet windows](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/simulator.webp)

It uses APK Sim from Google's free [Android CLI](https://developer.android.com/tools/agents/android-cli), needs a Mac with Apple silicon or x86_64 Linux, and asks before it downloads about 280 MB. Google Play services, the camera, and permission dialogs don't work in it.

### Logcat

See the log of your app only, and filter it by level, tag, text, or regular expression. Click a stack trace line to open the code. Type `-OkHttp` to hide a noisy tag, and save the filters you use often. Logcat also works without a Gradle project.

![Opening the Kotlin line of a crash from Logcat](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/logcat.webp)

### Kotlin Multiplatform: know when shared code breaks iOS

After each successful build, the shared code is also compiled for iOS in the background. The result appears below **Run**, and **Show** opens the first error. No Simulator is needed.

![Finding and fixing an iOS compile error after running on Android](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/kotlin-multiplatform.webp)

### AI agents

Claude Code, Codex, and Cursor can check the code, run the app, and read Logcat through a local MCP server. They use the project and device selected in the panel. See [AI agent setup](#ai-agent-setup).

![An AI agent fixing a crash and running the app](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/ai-agent.webp)

The chat window in this recording is a mock-up. The tool results are real.

### Compose Preview without a device

Open every `@Preview` in a file next to the code. Light and dark previews appear side by side, and clicking one goes to its code. They render again when you save. Requires Google's Android CLI, which the extension can set up.

![Previews rendering again after a change](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/compose-preview.webp)

### Debug Kotlin and Java apps

Set breakpoints, step through code, and inspect variables. Start the app with **Debug** to stop at breakpoints as early as `onCreate`, or attach to a running process. No other debugger extension is needed. Native C/C++ code is not supported.

![The app paused at a breakpoint](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/debug.webp)

### See and control the device

Use your phone or emulator in an editor tab, with mouse and keyboard. Nothing stays installed on the device. Powered by the bundled [scrcpy](https://github.com/Genymobile/scrcpy) server (Apache-2.0).

### Also included

* Product flavors and several Gradle projects in one window
* Wi-Fi pairing with a QR code, and remote ADB relay
* Virtual device creation
* Screenshots, screen recording, and deep links
* Force stop, clear data, and uninstall
* APK history with reinstall
* Release signing setup

## Guides

* [Run an Android app without an emulator](https://androidgradletools.org/run-android-app-without-emulator/)
* [Logcat in VS Code](https://androidgradletools.org/logcat-in-vs-code/)
* [Jetpack Compose Preview in VS Code](https://androidgradletools.org/compose-preview-in-vs-code/)
* [Android MCP server for Claude Code, Codex, and Cursor](https://androidgradletools.org/android-mcp-server/)

## Quick Start

1. Install the extension from the [Marketplace](https://marketplace.visualstudio.com/items?itemName=AndroidGradleTools.android-ide-extension).
2. Open an Android project that has a Gradle Wrapper.
3. Select the Android icon in the activity bar and wait for the first sync.
4. Choose a module, variant, and device, then click **Run**.

**Important:** The extension uses its own Gradle home, so the first build may download dependencies again. If your build needs proxy settings, credentials, or init scripts from `~/.gradle`, turn off `android-ide-extension.gradleIsolateUserHome` before the first sync.

If something doesn't work, run **Android: Run Diagnostics**. To cancel a build, run **Android: Stop Gradle Task**.

## Requirements

* Visual Studio Code 1.85 or later
* Android SDK, and a JDK supported by your project's Android Gradle Plugin
* An Android device or emulator, unless you use the simulator
* A Kotlin language extension for completion and highlighting, which this extension does not provide

## Configuration

Most setup happens from the Android panel gear: SDK path, Gradle JDK, build settings, and an optional Android Studio `keymap`. Some useful settings:

* `android-ide-extension.gradleUserHome` to use a specific Gradle home
* `android-ide-extension.checkIosAfterBuild` to turn the iOS check on or off
* `android-ide-extension.terminalGradleEnv` to choose which JDK and Gradle home new terminals use
* `android-ide-extension.captureFolder` to change where screenshots and recordings are saved

## AI agent setup

Run **Android: Connect AI Agent (MCP)…** and paste the configuration into your agent. The server is off by default, listens on `127.0.0.1` only, and requires a token.

* `android_state`: the selected project and device, and the last build result
* `android_check`: compile the changed modules and list the errors, for iOS too in Kotlin Multiplatform projects
* `android_run`: build, install, and launch the app
* `android_preview`: render a Compose preview on the device
* `android_logcat`: the app's log since its last launch, crashes first

`android_run` and `android_preview` also need `android-ide-extension.agentMcpAllowDeviceActions`.

## FAQ

### Does it replace Android Studio?

It covers building, running, debugging, and Logcat. Android Studio remains the better choice for profilers, visual design tools, and interactive previews.

### Why does my build behave differently from Android Studio or the terminal?

The extension keeps its Gradle daemons and caches in a separate Gradle home and does not read `~/.gradle/gradle.properties` or `~/.gradle/init.d`. Turn off `android-ide-extension.gradleIsolateUserHome` to use your usual one, then select **Retry**.

New terminals use the extension's JDK but your usual Gradle home. Set `android-ide-extension.terminalGradleEnv` to `off` to leave terminals unchanged.

### Can it run iOS apps?

No. It only checks that shared Kotlin code compiles for iOS, and it does not compile Swift. The first check downloads the Kotlin/Native compiler, about 1.6 GB on disk, and waits until you choose **Check**. On Windows and Linux, Gradle skips iOS targets that use C interop or CocoaPods.

### Can I preview a composable on a device?

Yes. Click **Preview on device** above a `@Preview` function. The app module needs `debugImplementation("androidx.compose.ui:ui-tooling")`. Library modules and `@Preview` arguments such as `uiMode` are not supported there.

### Does it work over Remote-SSH?

Yes. Gradle, the SDK, and ADB run on the remote host, so a phone connected to your laptop by USB is not visible. Connect it over Wi-Fi or through an ADB relay.

## Privacy

The extension uploads nothing on its own. If an error offers **Report**, choosing it opens `https://androidgradletools.org` with a sanitized error payload in the URL. The site receives that URL when it opens, and a crash report is submitted only after you press **Submit**. Turn this off with `android-ide-extension.crashReportEnabled`.

Agent Context Bundles stay on your computer. They can contain app text, screenshots, paths, and device serials, so review them before sharing. Tool results from the MCP server go only to the agent you connect.

## Feedback

Report problems in [GitHub issues](https://github.com/AndroidGradleTools/android-ide-extension/issues). If the extension helps you, consider leaving a [review](https://marketplace.visualstudio.com/items?itemName=AndroidGradleTools.android-ide-extension&ssr=false#review-details).

## Release notes

### 1.7.1 - 2026-12-31

- Only this page changed. It now shows Run on Simulator in a recording and describes the main features at the top.

### 1.7.0 - 2026-12-31

- **Run on Simulator** (experimental) opens your app in a window on your computer, on a phone or on a phone, a foldable, and a tablet at once. No emulator is needed.
- Projects without a module named `app`, such as Kotlin Multiplatform projects with `androidApp`, start with their own app module. Build and Run failed there before.
- Fixed a lost module list after a failed Sync, and a build variant that changed together with another setting.

[Full changelog](CHANGELOG.md)

## License

Free to use under the [MIT license](LICENSE).
