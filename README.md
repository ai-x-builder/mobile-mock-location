# mobile-mock-location

An Agent Skill for setting, changing, and clearing mock locations on physical iPhone, Android, and HarmonyOS devices. Use a city, a landmark, or decimal latitude and longitude to test location-dependent app behavior.

## Install

With Node.js 22.20 or later, run this command in your terminal.

```sh
npx skills add ai-x-builder/mobile-mock-location -g
```

Choose which agents to install for if prompted. Add `--agent '*'` to install for all supported agents. The `-g` flag installs the skill across projects. Omit it to install in the current project.

From a local checkout of this repository, use `.` in place of `ai-x-builder/mobile-mock-location`.

## Set or restore a location

Run your agent on the computer connected to your phone. Make sure the device is paired or authorized for debugging, then ask the agent to use the skill.

```text
Use the mobile-mock-location skill to set my connected iPhone's location to Kunming.
Use the mobile-mock-location skill to set my Android phone's location to latitude 25.04, longitude 102.71.
Use the mobile-mock-location skill to clear the mock location on my connected HarmonyOS phone.
```

If more than one connected phone matches, specify its name or model. To verify what your app receives, have it request a fresh location fix after setting or clearing the mock.

## Platform requirements

| Platform | Requirements | Guide |
| --- | --- | --- |
| iPhone | macOS with Xcode and a paired iPhone. The `devicectl` location commands were verified with Xcode 27.1. | [iPhone](skills/mobile-mock-location/references/ios.md) |
| Android | Android SDK Platform Tools (`adb`) and USB or wireless debugging. If the device does not support mock locations from the shell, use a mock location app. | [Android](skills/mobile-mock-location/references/android.md) |
| HarmonyOS | `hdc` and a device running HarmonyOS 7.0.0 (API 26) or later that exposes the `testhelper` location commands. For earlier devices with ADB support, check the Android guide. | [HarmonyOS](skills/mobile-mock-location/references/harmonyos.md) |

## License

[MIT](LICENSE)
