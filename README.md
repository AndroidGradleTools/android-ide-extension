# Android Gradle Tools for VS Code

**Build, run, and debug Android apps in VS Code. No Android Studio required.** Open your Gradle project, pick a device, and press **Run**.

[**Install from the Visual Studio Marketplace**](https://marketplace.visualstudio.com/items?itemName=AndroidGradleTools.android-ide-extension) · [Get started](#get-running-in-three-steps) · [GitHub](https://github.com/AndroidGradleTools/android-ide-extension) · [Changelog](CHANGELOG.md)

![A color is changed in Kotlin code, Run is pressed, and the notes app on the phone beside the code turns green](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/run.webp)

*Recorded with small sample apps and Gradle already warm. Your first build takes longer.*

## Build and run Android apps in VS Code

**One button from code to phone.** Choose a module, variant, and device in the Android panel, then press **Run**. The extension builds with your project's own Gradle Wrapper, installs through ADB, and launches the app. If the selected emulator is off, it starts while Gradle builds.

Works with `build.gradle` and `build.gradle.kts`, product flavors, and several Gradle projects in one window.

## Logcat and ADB in VS Code

**From crash to the line that caused it.** See only your app's logs, then click `NoteStore.kt:24` in the stack trace to open that line.

![The notes app crashes, Logcat shows the exception, and a click on the stack trace opens the Kotlin line](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/logcat.webp)

Filter by package, level, tag, text, or regular expression, hide noisy tags with `-OkHttp`, save filters, and export what you see. **Android: Logcat** also works without a Gradle project.

## Kotlin Multiplatform: know when shared code breaks iOS

**Run on Android, and find out about iOS too.** After a successful **Run** or **Build**, the shared Kotlin code is also compiled for iOS in the background. One line under the Run button shows both results, and **Show** opens the first error.

![Android passes and iOS fails with one error, Show opens the line, and after the fix both platforms pass](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/kotlin-multiplatform.webp)

It needs no Simulator, starts after your app has launched, and gives way when you run something else. It checks that the shared code compiles; it does not run iOS apps or compile Swift code.

The first iOS compile, and the first one after a Kotlin update, downloads the Kotlin/Native compiler, about 1.6 GB on disk, so it waits until you choose **Check**. Turn the check off in the panel's ⋮ menu or with `android-ide-extension.checkIosAfterBuild`. On Windows and Linux, Gradle skips iOS targets that use C interop or CocoaPods, and the line says so.

## Let your AI agent build, run, and read Logcat

**Your agent uses the same project and device as you.** Connect Claude Code, Codex, or Cursor. It can read the crash, fix the code, check that it compiles, and run the app on the device you selected.

![An AI agent reads the crash from Logcat, edits the Kotlin file, checks the build, and runs the fixed app](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/ai-agent.webp)

*The chat window is a simplified mock-up. The tool results, the VS Code window, and the app are real.*

Run **Android: Connect AI Agent (MCP)…** to start the local server and copy the configuration. It is off by default, and running apps from an agent needs your permission. [Tools and settings](#ai-agent-tools-and-settings)

## Compose Preview without a device

**Every `@Preview` in the file, beside your code.** Click **Show preview** above a `@Preview` function to see them all in a grid, light and dark together. Save the file and they render again.

![A corner radius and a color are changed in a composable, and four light and dark previews render again after saving](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/compose-preview.webp)

Library modules and multipreview annotations work, and a click on a preview goes to its code. This needs Google's free [Android CLI](https://developer.android.com/tools/agents/android-cli); the extension offers to set it up the first time. Rendering builds the module with Gradle, so the first preview takes longer than the next ones.

## Debug Kotlin and Java apps

**Breakpoints, stepping, and variables, with no extra debugger extension.** Open the arrow beside **Run** and choose **Debug**. The app starts waiting for the debugger, so breakpoints in `onCreate` are hit too.

![The app is paused on a breakpoint in a Kotlin file, with local variables on the left and the phone on the right](https://raw.githubusercontent.com/AndroidGradleTools/android-ide-extension/main/media/screenshots/debug.webp)

Choose **Attach Debugger to Process…** to debug an app that is already running. The debugger does not cover native C/C++ code.

## See and control the device

**Your phone or emulator in an editor tab.** Click, drag, scroll, type, and paste into it, or use the side buttons for power, volume, rotate, Back, Home, and Recent apps. Open it with **Android: Open Device Screen**. It uses the [scrcpy](https://github.com/Genymobile/scrcpy) server, included under the Apache-2.0 license, and leaves nothing installed on the device.

## More in the box

- **Wireless debugging.** Pair a phone over Wi-Fi with a QR code or a pairing code, or connect through a remote ADB relay.
- **Virtual devices.** Create one from the device picker when you have no phone at hand.
- **Device actions.** Take a screenshot, record the screen, open a deep link, force stop the app, clear its data, or uninstall it. Captures go to `screenshots` in the project; change that with `android-ide-extension.captureFolder`.
- **Clear build results.** See the duration, the APK path, and the reasons a build failed, with the full Gradle output one click away. **Android: Stop Gradle Task** cancels a running task.
- **APK history.** Reinstall an earlier build or reveal its file.
- **Release signing.** Pick or generate a keystore, and review the Gradle file change before it is applied. Terminal and CI builds need their own credentials.

## Get running in three steps

**Before the first sync:** The extension uses a separate Gradle home by default. The first build may download dependencies again, and Gradle will not read settings in your usual `~/.gradle`, including proxy settings, private repository credentials, and init scripts. If your build needs them, turn off `android-ide-extension.gradleIsolateUserHome` in VS Code Settings before opening the Android panel. [Details](#why-does-my-build-behave-differently-from-android-studio-or-the-terminal)

1. **Open your project.** Any existing Android Gradle project that includes `gradlew` or `gradlew.bat`. Have the Android SDK and a JDK supported by your project's Android Gradle Plugin installed.
2. **Open the Android panel.** Select the Android icon in the activity bar. The first sync finds your modules and build variants. Choose a module, a variant, and a connected device or Android Virtual Device (AVD).
3. **Press Run.** The app builds, installs, and launches. **Build output** has the Gradle results, and **Logcat** has the device logs.

If setup fails, run **Android: Run Diagnostics** from the Command Palette to check the Gradle project, JDK, SDK, ADB, device, and variant. Set the SDK path or Gradle JDK from the Android panel settings when automatic detection misses them.

## Requirements and scope

- **VS Code 1.85+** and an existing Android Gradle project with its Gradle Wrapper.
- **Android SDK with ADB** and a JDK compatible with the project's Android Gradle Plugin.
- **A deployment target:** a connected Android device or an AVD with the Android Emulator SDK package.
- **Kotlin editing comes from another extension.** This one does not provide highlighting or completion, so install a Kotlin language extension beside it.

The extension runs on the local or Remote-SSH workspace host, where Gradle, the SDK, and ADB need to be available. With Remote-SSH, ADB runs on the remote host, so a USB device attached only to your laptop is not visible there; use wireless ADB or a configured relay to connect the device remotely. Device selection, Logcat, wireless ADB, system logs, and settings also work when no Gradle project is open.

Open the Command Palette and type **Android:** for extension commands. Most setup happens from the Android panel gear: set the SDK path, Gradle JDK, build settings, and optional Android Studio `keymap`.

## AI agent tools and settings

The MCP server listens on `127.0.0.1` only. **Android: Connect AI Agent (MCP)…** gives you ready-to-paste configuration for Claude Code, Codex, or Cursor; VS Code discovers the server automatically when its MCP API is available. Agents work on the Gradle root, module, variant, and device you selected in the panel:

| Tool | What it does |
|---|---|
| `android_state` | Reports your selection and the last build result. |
| `android_check` | Compiles only the modules with changed files and returns errors as `file:line:column` instead of the full Gradle log. Kotlin Multiplatform modules are compiled for Android and iOS, with a result for each. |
| `android_run` | Builds, installs, and launches on the selected device. |
| `android_preview` | Renders a Compose preview on the selected device. |
| `android_logcat` | Returns the app's logs since its last launch, crashes first. |

`android_run` and `android_preview` need `android-ide-extension.agentMcpAllowDeviceActions`. Agent builds wait in the same queue as panel builds, so they never collide on Gradle locks, and they add to **Build output** without replacing your last build's errors. Requests need a bearer token kept in VS Code SecretStorage; rotate it with **Android: Rotate Agent MCP Token**. These settings can only be changed in user settings, not by a workspace.

The AI Toolchain page can also link bundled Android troubleshooting skills into detected folders for Codex, Claude, Copilot, Gemini, or Cursor, and collect build errors, diagnostics, and Logcat in a local Agent Context Bundle. None of this is required to build, run, or debug an app.

## Compose Preview on a device

Click **Preview on device** above a `@Preview` function, or run **Android: Run Compose Preview on Device**. The extension installs the debug variant of the app module on the selected device, opens the preview with `PreviewActivity`, and shows a screenshot beside the editor. The app module needs `debugImplementation("androidx.compose.ui:ui-tooling")`; **Android: Run Diagnostics** checks for it.

Previews in library modules and test source sets, and multipreview annotations declared in another file, are not supported here yet. `@Preview` arguments such as `device`, `uiMode`, and `locale` are not applied; the preview uses the device's settings.

## Common questions

### Can I build a Kotlin Android app in VS Code?

Yes. Open an existing Android Gradle project, including one using `build.gradle.kts`. The extension runs its Gradle Wrapper, installs the app through ADB, shows Logcat, and can start the app under the debugger. Install a separate Kotlin language extension for editing features.

### Do I need Android Studio?

No. For this build, install, run, Logcat, and debug workflow, you need a JDK supported by your project's Android Gradle Plugin and the Android SDK. You can install the SDK with [Android SDK command-line tools](https://developer.android.com/tools). Android Studio remains useful for interactive Compose Preview, visual design, and profilers; this extension renders previews as images in a tab, or one preview on a device.

### Does the Android emulator run inside VS Code?

Its screen can. The extension starts a standard Android Virtual Device through the Android SDK, and **Android: Open Device Screen** shows and controls it in an editor tab. If the selected emulator is stopped, it can boot while Gradle builds your app.

### Why does my build behave differently from Android Studio or the terminal?

By default, a separate `GRADLE_USER_HOME` keeps the extension's daemons and caches apart. The first build may download Gradle and dependencies again. Gradle also will not read your usual `~/.gradle/gradle.properties` or `~/.gradle/init.d` from that separate home. Turn off `android-ide-extension.gradleIsolateUserHome` to use your normal Gradle home, or set `android-ide-extension.gradleUserHome` to a specific directory. If the first sync failed, change the setting and select **Retry**.

New integrated terminals in an Android workspace get the extension's JDK (`JAVA_HOME` and its `PATH` entry), so `./gradlew` there uses the same JDK as the panel but still reads your usual `~/.gradle`. Set `android-ide-extension.terminalGradleEnv` to `off` to leave terminals alone. If you set it to `javaHomeAndUserHome`, terminal builds use the extension's Gradle home instead and share its daemons; idle auto-stop skips daemons that are still building.

## Privacy and support

Android Gradle Tools is an independent, free extension under the [MIT license](LICENSE).

Agent Context Bundles stay in the extension's local global storage; the extension does not upload them. The agent MCP server listens only on `127.0.0.1`, rejects requests without its token or from web pages, and sends nothing off the machine; what an agent does with tool results is up to that agent. A bundle can contain app text, screenshots, paths, package IDs, device serials, or stack traces, so review it before sharing. If an error offers **Report**, choosing it opens `https://androidgradletools.org` with a sanitized error payload in the URL. The site receives that URL when opened; a crash report is submitted only after you press **Submit**. Disable this flow with `android-ide-extension.crashReportEnabled` if preferred.

For reproducible problems, [open a GitHub issue](https://github.com/AndroidGradleTools/android-ide-extension/issues). If it helps your workflow, you can leave an honest [Marketplace review](https://marketplace.visualstudio.com/items?itemName=AndroidGradleTools.android-ide-extension).

## Release notes

### 1.6.2 - 2026-12-30

- Open the device screen from the row of device buttons in the Android panel.
- This README shows the main features in short recordings.

### 1.6.1 - 2026-12-30

- Only the README changed. It no longer calls the extension open source: the extension is free, and its GitHub repository holds the documentation and the issue tracker.

[Full changelog](CHANGELOG.md)
