# RustDesk Android gesture test 3

An unofficial ARM64 build of [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/c8fcee54fa301850cbe22190e0c2dc38ba4f67bf). The only runtime source change is in `flutter/lib/common.dart`. The Android package ID and label are changed at build time to keep this test installation separate.

## Why narrow the input workaround?

The [original workaround](https://github.com/rustdesk/rustdesk/commit/da4fc7f906836bd191e68f547bb77979d3130625) replays size-1 events as touches. A physical touch can reach [size 1](https://github.com/flutter/flutter/blob/3.24.5/packages/flutter/lib/src/gestures/events.dart#L409-L419) and report a lower size on release. That leaves the replayed contact down. Cancellation also leaves it down.

[Android's accessibility injector](https://github.com/aosp-mirror/platform_frameworks_base/blob/android-15.0.0_r1/services/accessibility/java/com/android/server/accessibility/MotionEventInjector.java#L484-L487) sets both unknown tool type and size 1. [Flutter's Android embedding](https://github.com/flutter/engine/blob/a18df97ca57a249df5d8d68cd0820600223ce262/shell/platform/android/io/flutter/embedding/android/AndroidTouchProcessor.java#L525) maps that type to unknown, which the [remote input filter](https://github.com/rustdesk/rustdesk/blob/1.5.5/flutter/lib/common/widgets/remote_input.dart#L128-L130) excludes. Build 3 only replays events matching both properties. This is a heuristic and does not change cancellation handling for injected events. It adds no tracking or timers. The upstream gesture recognizer is unchanged.

The [patch](gesture.patch) includes Flutter tests for release with a different size, cancellation, and an injected drag. The first two reproduce stale contacts on the stock listener. Device testing is still needed.

## Try the build

Download the ARM64 artifact from a successful [Actions run](../../actions), extract it and verify the APK against SHA256SUMS. The test app uses a temporary build key and package `com.carriez.flutter_hbb.gesturefix3`. It can coexist with the official client and the two earlier tests. Rebuilding the same package with a new key requires removing the previous installation of that package.

In mouse mode, repeat single-finger swipes, lift all fingers between gestures and occasionally pinch. Confirm that a new single-finger drag controls the cursor. If you use Android accessibility gestures, check scrolling separately.

The [workflow](.github/workflows/build.yml) derives from the upstream bridge and Android workflows. Sources and changes are available under [AGPLv3](LICENSE).
