# android_device_leica_x6886 (`vendor/infinix/leicacamera`)

Prebuilt Leica / MIUI Camera 5.0 port for **Infinix Hot 60 Pro+ (`X6886` / `MT6789`)** packaged for AOSP / LineageOS-based ROM builds.

```bash
git clone https://github.com/userrinn/android_device_leica_x6886.git vendor/infinix/leicacamera
```

## Contents

- `MiuiCamera` (`com.android.camera`) in `/system_ext/priv-app/MiuiCamera` (overrides `Aperture` and `Camera2`)
  - Uses the pinned `0b5b532` bootstrap APK loading `libx6886_camera_compat.so` (v43 6-DEX compatibility loader, 16KB aligned) from `x6886-camera-compat`.
- `MiuiExtraPhoto` (`com.miui.extraphoto`) in `/system_ext/priv-app/MiuiExtraPhoto`
- Both `MiuiCamera.apk` and `MiuiExtraPhoto.apk` are pre-aligned (16KB) and signed with the AOSP/Shinkai `platform` key (`certificate: "platform"` is retained in `Android.bp` so ROM builds always match the target platform certificate).
- Prebuilt arm64 JNI libraries for both apps in their respective `lib/arm64/` directories (including `libx6886_camera_compat.so` under `MiuiCamera/lib/arm64/`).
- Privileged permissions (`privapp-permissions-miuicamera.xml`, including `DUMP` and `MANAGE_USB` for Android 17), default runtime permissions (`default-permissions-miuicamera.xml`), and hidden-API whitelist (`miuicamera-hiddenapi-package-whitelist.xml`)
- Camera scene detection config (`vendor/etc/camera/sceneDetection.xml`) and RAW capability XML (`vendor/etc/permissions/android.hardware.camera.raw.xml`)
- Camera `system_ext` and `vendor` properties (`vendor.camera.aux.packagelist`, `persist.vendor.camera.privapp.list`); KJ7-specific multicam/advance overrides are removed.

> Note: `MiuiScanner.apk` from the original Magisk port is intentionally omitted because it declares `<uses-library android:name="miui-stat.jar" android:required="true"/>` without shipping `miui-stat.jar`. Camera operation does not depend on it.

## Integration

In `device/infinix/X6886/BoardConfig.mk`:
```makefile
-include vendor/infinix/leicacamera/BoardConfig.mk
```

In `device/infinix/X6886/device.mk`:
```makefile
$(call inherit-product-if-exists, vendor/infinix/leicacamera/leicacamera.mk)
```

## Git LFS Notice

`MiuiCamera.apk` exceeds GitHub's 100 MiB file limit (`*.apk` and `*.so` are configured in `.gitattributes` for Git LFS). Ensure `git-lfs` is installed and initialized before pushing this repository to GitHub (`git lfs install`).
