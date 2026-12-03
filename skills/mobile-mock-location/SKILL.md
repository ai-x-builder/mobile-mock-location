---
name: mobile-mock-location
description: Set or change a mock location on a connected iPhone, Android phone, or HarmonyOS phone by city, landmark, or coordinates. Clear the mock location to restore the device's actual location. Use for debugging mobile location features.
---

# Mock Location on Physical Phones

When the user asks you to set, change, or restore a location, perform the requested operation. When they ask how to do it, check the applicable commands and provide steps they can copy.

## Identify the target device

- For iPhone, follow the [iOS guide](references/ios.md) and use Xcode's `devicectl`.
- For Android, follow the [Android guide](references/android.md) and use `adb` from Android SDK Platform Tools.
- For native HarmonyOS, follow the [HarmonyOS guide](references/harmonyos.md) and use `hdc` with the device's `testhelper`. For earlier HarmonyOS devices that support ADB debugging, follow the Android guide to check whether location mocking is available.
- When the user refers to "the connected phone," check which physical devices are available. Start with the target already identified in the conversation. If more than one device still matches, ask the user to select one. When restoring location, start with the method most recently used to mock location on that device.

## Resolve and validate coordinates

Use the user's labels or context to distinguish latitude from longitude, then convert both to decimal degrees. Latitude ranges from −90 to 90, and longitude ranges from −180 to 180. Resolve place names or landmarks using a reliable geographic source. When given only a city, choose a representative point and report the coordinates used. If the coordinate order or place name remains ambiguous, ask the user to clarify.

After confirming the operation on the device, report the device and location used. If app behavior needs verification, have the target app request a fresh location fix and report what the app confirmed separately from what the location service confirmed.
