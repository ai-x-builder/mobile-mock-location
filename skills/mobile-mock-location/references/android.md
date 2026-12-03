# Mock Location on Physical Android Devices

## Identify the target

Look for `adb` on `PATH` first. You can also check `platform-tools/adb` under `ANDROID_HOME` or `ANDROID_SDK_ROOT`, or `~/Library/Android/sdk/platform-tools/adb` on macOS. Assign the executable path to `ADB`.

```bash
"$ADB" devices -l
"$ADB" -s "$SERIAL" shell cmd location help
```

Choose a physical device in the `device` state and assign its serial number to `SERIAL`. Entries that start with `emulator-` are emulators. For remote connections or an uncertain device type, check `getprop ro.kernel.qemu` and the device model. If the state is `unauthorized`, ask the user to approve debugging on the phone. If the device does not appear, check its USB or wireless debugging connection.

The device's help output should list `add-test-provider`, `set-test-provider-enabled`, `set-test-provider-location`, and `remove-test-provider`. If the ROM lacks these commands or rejects mock locations from the shell, use the mock location app workflow below. [ADB documentation](https://developer.android.com/tools/adb) · [AOSP location commands](https://android.googlesource.com/platform/frameworks/base/+/android16-release/services/core/java/com/android/server/location/LocationShellCommand.java)

## Inspect the GPS provider

Run the following command before and after each operation. In AOSP, `gps provider [mock]:` indicates an active GPS mock. The `identity=` field identifies the caller, and `last mock location=` shows the injected coordinates.

```bash
"$ADB" -s "$SERIAL" shell dumpsys location | awk '
  /^[[:space:]]*[[:alnum:]_.-]+ provider( \[mock\])?:[[:space:]]*$/ {
    gps = ($0 ~ /^[[:space:]]*gps provider/)
    if (gps || $0 ~ /\[mock\]/) print
    next
  }
  gps && /^[[:space:]]*(identity=|last mock location=)/ { print }
'
```

If another app is already simulating location, identify that app and use its controls to stop simulation or change the location. If the GPS mock identity belongs to the ADB shell, usually starting with `2000/`, use the commands below to change or clear it. Check `cmd location is-location-enabled` to see whether system location is enabled for the current Android user. A single ADB injection sends one GPS update through the Android framework. If the target app uses the Google Play services Fused Location Provider, check what the app reports after requesting a fresh location. Use a mock location app that supports that provider if needed. [Google location API](https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient)

## Grant temporary permission

Setting and clearing a mock location both require `android:mock_location` for the shell. The examples below use a standard ADB shell with UID 2000 on system user 0. First verify the calling identity with `"$ADB" -s "$SERIAL" shell id -u`.

```bash
"$ADB" -s "$SERIAL" shell cmd appops get --user 0 com.android.shell android:mock_location
```

Record the original package-level `MOCK_LOCATION:` mode. If the output is `No operations.`, use the initial mode reported under `Default mode:` (`deny` in AOSP). If a UID-level override appears, use the effective mode to determine whether the operation can proceed. If a UID-level restriction blocks the operation, use the mock location app workflow. Run the following command when permission is needed.

```bash
"$ADB" -s "$SERIAL" shell cmd appops set --user 0 com.android.shell android:mock_location allow
```

After the device operation succeeds or fails, restore any permission this operation changed. Set `PREVIOUS_MODE` to the mode you recorded and use `get` to verify the restoration. The GPS mock can stay active after you restore the permission. When you need to clear it later, grant temporary permission again for that operation.

```bash
"$ADB" -s "$SERIAL" shell cmd appops set --user 0 com.android.shell android:mock_location "$PREVIOUS_MODE"
```

[Android AppOps modes](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android16-release/core/java/android/app/AppOps.md)

## Set or change the mock location

If GPS currently uses the real provider, add and enable a mock GPS provider. If a shell-owned mock GPS provider already exists, skip adding it, enable it, and update the coordinates.

```bash
"$ADB" -s "$SERIAL" shell cmd location providers add-test-provider gps --requiresSatellite
"$ADB" -s "$SERIAL" shell cmd location providers set-test-provider-enabled gps true
"$ADB" -s "$SERIAL" shell cmd location providers set-test-provider-location gps \
  --location "${LATITUDE},${LONGITUDE}"
```

Check each command's result, then inspect the GPS provider and `last mock location`. If setting the coordinates fails after this operation added a provider, remove the newly added provider before restoring the AppOp. If the app needs a fresh timestamp, inject the current coordinates again.

## Restore the actual location

If the shell owns the GPS mock, grant temporary permission as described above, then run the following command.

```bash
"$ADB" -s "$SERIAL" shell cmd location providers remove-test-provider gps
```

Confirm that the provider output changed from `gps provider [mock]:` to `gps provider:`, then restore the AppOp. With insufficient permission, some systems can return exit code 0 while leaving the mock provider in place. Verify the result against the device state. If other providers are still mocked, identify their sources and use their corresponding stop procedures. To verify real location, request a fresh location and wait for the result.

## Use a mock location app

On the device, go to **Developer options → Select mock location app** and choose an installed mock location app. Open it and start simulating with the coordinates. To restore real location, stop simulation in that app and return to the same developer option. Select **None** or restore the selection from before the operation, then request a fresh location to verify the result. If the user needs to act on the device, provide the exact steps and menu path. [Android developer options](https://developer.android.com/studio/debug/dev-options)
