# RustDesk Android gesture test

An unofficial ARM64 test build based on [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/c8fcee54fa301850cbe22190e0c2dc38ba4f67bf). See [upstream issue 16241](https://github.com/rustdesk/rustdesk/issues/16241).

The patch keeps the 200 ms guard against accidental pans when lifting one finger after a pinch. Continued motion cannot extend that interval. The regression tests include 50 simulated pinch, lift, move and cancel cycles.

The [build workflow](.github/workflows/build.yml) uses the pinned upstream sources and submodule, applies [gesture.patch](gesture.patch), and changes the Android application ID and label. Its bridge and Android steps derive from the upstream CI workflows. Sources and changes are available under [AGPLv3](LICENSE).

## Testing

Download the ARM64 artifact from a successful [Actions run](../../actions), extract it and check the APK against SHA256SUMS. The test app uses a temporary build key and the separate package name `com.carriez.flutter_hbb.gesturefix2`. It can coexist with the official client. A later build with a different key requires removing the previous test app first.

In mouse mode, pinch with two fingers, lift one and continuously move the other. Check that cursor motion resumes after the guard interval. Also test repeated pinches and releasing both fingers before starting a new drag.

## Test build 2

On Android this build bypasses the app-wide accessibility workaround that replayed touches with size 1. This may change input injected by accessibility services. If Android reuses a contact slot after a missing release, the app cancels the abandoned Flutter contact.

The local overlay shows active touches (T), cumulative size-1 downs (S), recovered slot reuses (R), and the last moving gesture's finger count (G). G only updates during motion. No touch coordinates or session details are logged by the overlay.
