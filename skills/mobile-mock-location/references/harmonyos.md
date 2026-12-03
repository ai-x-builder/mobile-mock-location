# Mock Location on Physical HarmonyOS Devices

## Identify the device and tools

Use `hdc` on your PATH or the copy bundled with the SDK in DevEco Studio or HarmonyOS Command Line Tools. On macOS, the DevEco SDK is under `Contents/sdk/default` in the app bundle. Check `HarmonyOS/toolchains` or `openharmony/toolchains`. If you installed `hdc` separately, check its installation directory. Set `HDC` to the executable path. [Huawei HDC documentation](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc/)

```bash
"$HDC" list targets -v
"$HDC" -t "$TARGET" shell param get const.product.software.version
"$HDC" -t "$TARGET" shell param get const.ohos.apiversion
"$HDC" -t "$TARGET" shell testhelper --version
"$HDC" -t "$TARGET" shell testhelper help
```

Select the connected physical device from the list and set `TARGET` to its connection identifier. If the list is empty or the connection is unauthorized, check Developer Options, confirm USB or wireless debugging is on, and look for an authorization prompt on the device. A `HUAWEI HDC Device` entry in the macOS USB device tree confirms USB enumeration. Use `hdc list targets -v` to confirm the debugging connection.

Huawei provides `testhelper` starting with HarmonyOS 7.0.0 (API 26.0.0). The help output on the device must list `enable-location-mock`, `set-mocked-locations`, and `disable-location-mock`. Confirm support from the result on that physical device. If a command is missing or the device reports that it is unsupported, report the device version and the specific result. Use the DevEco emulator only if the user accepts emulator verification. [Huawei testhelper guide](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/testhelper-guidelines/) · [API version mapping](https://developer.huawei.com/consumer/cn/doc/doccenter-release-notes/upgrade-adaptation)

## Set a mock location

After verifying the WGS‑84 coordinates, use a single GPX 1.1 waypoint for the fixed location. Create the file in a local temporary directory and upload it to `/data/local/tmp` on the device. Use an absolute remote path and a `.gpx` extension. The example uses a unique temporary filename so you can remove only the files created for this run.

```bash
TEMP_DIR=$(mktemp -d "${TMPDIR:-/tmp}/mobile-mock-location.XXXXXXXX")
LOCAL_GPX="$TEMP_DIR/location.gpx"
REMOTE_GPX="/data/local/tmp/${TEMP_DIR##*/}.gpx"

cat > "$LOCAL_GPX" <<GPX
<?xml version="1.0" encoding="UTF-8"?>
<gpx version="1.1" creator="Mobile Mock Location" xmlns="http://www.topografix.com/GPX/1/1">
  <wpt lat="$LATITUDE" lon="$LONGITUDE"/>
</gpx>
GPX
```

Run each command individually and check its output. Enable location mocking after the upload succeeds. If you know that `testhelper` is already mocking the device location, submit the new waypoint directly.

```bash
"$HDC" -t "$TARGET" file send "$LOCAL_GPX" "$REMOTE_GPX"
"$HDC" -t "$TARGET" shell testhelper enable-location-mock
"$HDC" -t "$TARGET" shell testhelper set-mocked-locations "$REMOTE_GPX"
```

Check for `Enable location mock successfully.` after enabling and `Set mocked locations successfully.` after setting the coordinates. If you enabled location mocking during this run but could not set the coordinates, undo the change with the restore command. When finished, remove the uploaded GPX and the local temporary file. Once the service confirms success, you can report that the mock location is set. To verify app behavior, have a debug-signed app request a fresh location fix. Check the coordinates and Location Kit's `isFromMock` field if the device returns it. [Huawei location simulation on a physical device](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-mock-location) · [Location Kit API](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-geolocationmanager/)

## Restore the actual location

```bash
"$HDC" -t "$TARGET" shell testhelper disable-location-mock
```

Check for `Disable location mock successfully.` If you also need to verify app behavior, request a fresh location and check its `isFromMock` field and location result.
