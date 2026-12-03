# Mock Location on Physical iPhones

## Identify the target

```bash
xcrun devicectl list devices --filter "Reality = 'physical'" --timeout 10
```

Match the iPhone by the name, model, or identifier the user specifies. If they ask for "the connected phone" and there is only one available paired iPhone, use it. The `available (paired)` status can indicate that the phone is connected by cable and the CoreDevice tunnel has yet to be established. If multiple iPhones match, run `xcrun devicectl device info details --device "$DEVICE_ID" --timeout 10` to check each device's connection status and transport. Ask the user to select a device if the result is still ambiguous. Set `DEVICE_ID` to the selected device's UDID.

## Set a mock location

```bash
xcrun devicectl device simulate location coordinate \
  --device "$DEVICE_ID" --latitude "$LATITUDE" --longitude "$LONGITUDE" --timeout 15
```

Check the exit status and reported coordinates, then report the device, place, and coordinates. Fixed-coordinate simulation stays active until cleared. To check the reported location on the device, open Maps and tap the current location button to check the blue dot.

## Restore the actual location

```bash
xcrun devicectl device simulate location clear --device "$DEVICE_ID" --timeout 15
```

Confirm that the command succeeded, then report that the simulated location was cleared. If the location was set earlier in the same conversation, start with the device selected for that operation and check its connection again.

## Troubleshoot command failures

- If the command is unavailable, run `xcodebuild -version`, `xcode-select -p`, and `xcrun devicectl device simulate location --help` to check whether the active Xcode installation provides `coordinate` and `clear`. Both subcommands were verified with Xcode 27.1.
- For connection or permission issues, use `device info details` to check pairing, connection status, Developer Mode, and the `Simulate Device Location` capability. If the phone needs to be unlocked, trusted, or put into Developer Mode, identify the specific action and retry once it is ready. When an operation fails, convey the meaning of the error reported by Xcode.

[Apple's command-line documentation for devices](https://developer.apple.com/documentation/xcode/interacting-with-devices-using-the-command-line)
