# OPPO A5s (CPH1909) vendor blobs — LineageOS 17.1

Proprietary vendor components for the OPPO A5s / CPH1909 (MediaTek MT6765,
Helio P35), taken from the stock ColorOS 5.2 / Android 8.1 (API 27) firmware
dump and adapted to run under Android 10 / LineageOS 17.1.

This repository is the `vendor/oppo/CPH1909` half of the port. The matching
device tree is `android_device_oppo_CPH1909`, cloned to
`device/oppo/CPH1909`; its `device.mk` pulls this tree in with

```make
$(call inherit-product-if-exists, vendor/oppo/CPH1909/CPH1909-vendor.mk)
```

The two repositories are co-developed. Several HALs that stock ships as blobs
are **built from source in the device tree** (fingerprint shim, power, lights,
face), and a number of blobs here are **patched, relocated or dropped** to
satisfy Android 10's Treble/VNDK rules and the 8.1→10 ABI gaps. Every
deviation is matched by an entry in the device tree's `proprietary-files.txt`.

## Contents

| Path | Description |
| --- | --- |
| `proprietary/` | the adapted stock dump: `vendor/...` blobs plus selected `/system` blobs (MediaTek native libraries, repacked APKs, stub jars, donor IMS jars) |
| `CPH1909-vendor.mk` | ~1470 `PRODUCT_COPY_FILES` rules, `PRODUCT_PACKAGES` for the prebuilt APKs and `PRODUCT_SOONG_NAMESPACES` |
| `Android.mk` | prebuilt APK modules (`BUILD_PREBUILT`, all `LOCAL_CERTIFICATE := platform`) |
| `Android.bp` | generated Soong namespace plus three manual `dex_import` modules (donor IMS boot jars) |
| `BoardConfigVendor.mk` | generated, empty |

Blobs under `proprietary/vendor/...` install to
`$(TARGET_COPY_OUT_VENDOR)/...`; files taken from the stock system partition
live under `proprietary/system/...` and install to
`$(TARGET_COPY_OUT_SYSTEM)/...`, **except** a few deliberately relocated to
`/vendor` through `src:dst` remaps in `proprietary-files.txt` (the libskia
trio, see *ELF dependency closure*).

The 8.1 blobs run against a full-VNDK Android 10 build
(`BOARD_VNDK_VERSION := current`) with SELinux in permissive bring-up mode;
the vendor policy lives in the device tree's `sepolicy/vendor/`.

## How it was generated

From a dump of the matching CPH1909 firmware containing both `vendor/` and
`system/` directories:

```sh
device/oppo/CPH1909/extract-files.sh /path/to/rom-dump
```

That runs the LineageOS `extract-utils` helper and finishes with
`setup-makefiles.sh`, which writes the makefiles/`.bp` listed above. The
committed tree then carries the manual adaptations described in this
document; `proprietary-files.txt` is kept in sync so regeneration reproduces
them (with the noted exceptions).

## Manual deviations from the generated output

`CPH1909-vendor.mk` and `Android.mk` are marked "DO NOT MODIFY" by the
generator, but both were hand-patched and the changes committed. The device
tree's `proprietary-files.txt` was updated to match, so re-running
`setup-makefiles.sh` no longer emits the broken rules.

### A. Blobs dropped because they are built from source elsewhere

* **Generic AOSP duplicates.** `libstdc++.so`, the 64-bit
  `libclang_rt.ubsan_standalone` runtime, `vendor/bin/{grep,sh,toybox_vendor}`,
  `vndservice`/`vndservicemanager` (+ rc), `hw/gralloc.default.so`,
  `libeffects.so`, `mediacas/libclearkeycasplugin.so` and the
  `soundfx/lib{bundlewrapper,downmix,effectproxy,ldnhncr,reverbwrapper,visualizer}.so`
  wrappers are all produced by `base_system.mk`/`base_vendor.mk`; the stock
  copies only created duplicate-rule warnings.
* **The proprietary lights HAL.** `android.hardware.light@2.0-service-mediatek`,
  `android.hardware.light@2.0-impl-mediatek.so`, `lights.mt6765.so` and the
  stock service rc. The device tree builds
  `android.hardware.light@2.0-service.CPH1909` (`light/`), which drives
  `/sys/class/leds/lcd-backlight` directly. CPH1909 registers only the LCD
  backlight (no notification LED, no button backlight), so nothing is lost.
* **The legacy power HALs.** `hw/power.mt6765.so` / `power.default.so` are
  not imported: the device tree builds its own `power.mt6765` shim that
  writes `/proc/touchpanel/double_tap_enable` for double-tap-to-wake. The
  stock modules would install to the same path and cannot do DT2W.
* **`vendor/data/misc/ProjectConfig.mk`** — an MTK build-time fragment with
  no runtime purpose.
* **`SysuiDarkThemeOverlay`** (`vendor/overlay`) — a ColorOS dark-theme RRO
  whose main override targets `style/qs_base`, which LineageOS SystemUI does
  not define; the remaining color override is redundant. LOS drives its own
  SystemUI theme.
* **Build-generated / policy files**: `vendor/etc/NOTICE.xml.gz` (copying it
  creates a ninja dependency cycle), the stock **VINTF** data, the **8.1
  SELinux policy**, `mkshrc` and `fs_config*` (see the `proprietary-files.txt`
  header).
* The `/system/vendor` copy of **`aurisys_config.xml`** was reverted; the
  vendor copy is the one loaded.

The stock OPPO **fingerprint** HIDL services (`fps_hal`, `fpay_hal`) are
disabled by override rc files in the device tree. The AOSP
`fingerprint@2.1-service` serves the sensor through the device tree's
`fingerprint.mt6765` shim, which tries the vendor legacy HALs in stock order
(Silead, then Egis). On CPH1909 hardware the Silead probe reads `ChipID=0`
and the shim falls back to **Egis** (the ET520 sensor); the stock
`fingerprint.egis.default.so` + `libRbsFlow.so` remain shipped for that. The
stock fingerprint interface libraries
(`android.frameworks.fingerprintservice@1.0.so`,
`vendor.oppo.hardware.biometrics.fingerprint@2.1.so`/`fingerprintpay@1.0.so`,
`libfpspolicy_fw.so`) are therefore not imported.

### B. Prebuilt APKs (repacked and re-signed)

LineageOS 17.1 rejects `%.apk` entries in `PRODUCT_COPY_FILES`, so the APKs
are `BUILD_PREBUILT` modules in `Android.mk`, added to `PRODUCT_PACKAGES` and
signed with `LOCAL_CERTIFICATE := platform` (not `PRESIGNED`).

* **Eight vendor apps** under `/vendor/app`: `EmCamera`, `LPPeService`,
  `LocationEM2`, `MTKLoggerProxy`, `NlpService`, `RootPA`,
  `WapiCertManager`, `sileadManager` (`LOCAL_VENDOR_MODULE := true`).
* **System APKs:** `SoterService` (`/system/app`) and `ImsService`
  (`/system/priv-app`, privileged, `LOCAL_DEX_PREOPT := false`). The ColorOS
  `OppoSimSettings` app was dropped (nothing shipped depends on it, and AOSP
  Settings covers SIM/mobile-network configuration).

**Why re-sign:** the stock APKs carry OPPO's platform certificate, which
cannot match an unofficial LineageOS build. Several join a platform shared
user (`LPPeService`, `NlpService`, `WapiCertManager`,
`sileadManager`, `SoterService` → `android.uid.system`; `EmCamera`,
`ImsService` → `android.uid.phone`); without re-signing the package manager
rejects them at boot for a shared-user signature mismatch.

**Why repack:** `SoterService` and `EmCamera` are dex-stripped in the stock
image (bytecode only in `oat/arm64/*.vdex`, paired with 8.1 quickened odex
that ART 10 cannot read). Their committed APKs carry an unquickened
`classes.dex` extracted from the vdex (recipe below), and the stock `oat/`
artifacts are not shipped. `ImsService` is the donor APK (section C): it
already contains `classes.dex`; only `META-INF/` was dropped. In every case
the build's platform key replaces the stock signature.

### C. System-side imports kept at stock locations

* **SoterService** (`com.tencent.soter.soterserver`,
  `sharedUserId=android.uid.system`) is the app-side counterpart of the
  Trustonic Soter HAL (`vendor/bin/hw/vendor.trustonic.soter@1.0-service`,
  `vendor.qti.hardware.soter@1.0::ISoter`). The HIDL interface library
  `vendor.qti.hardware.soter@1.0.so` stays at its stock `/system/lib[64]`
  location.
* **IMS (VoLTE):** `ImsService` (`com.mediatek.ims`) is the Android 10 build
  from the Realme C2 (RMX1941, MT6765, QP1A.190711.020) dump used as this
  tree's IMS donor, repacked/re-signed. The stock 8.1 CPH1909 APK cannot be
  reused: it overrides the 8.1 `com.android.ims.ImsCallProfile`/`ImsServiceBase`
  API, whereas Android 10's `ims-common` uses
  `android.telephony.ims.ImsCallProfile`. The donor targets API 29 and serves
  the modern binder through `MtkDynamicImsService extends
  android.telephony.ims.ImsService`.
  Three donor boot jars are installed as Soong `dex_import` modules
  (`Android.bp`) and added to `PRODUCT_BOOT_JARS` by the device tree:
  `mediatek-ims-base.jar` (the `IMtkImsService`/`IMtkImsCallSession`/`IMtkImsUt`
  AIDL stubs), `mediatek-common.jar`
  (`OperatorCustomizationFactoryLoader`) and `mediatek-ims-common.jar`
  (`MtkImsManager`/`MtkImsManagerEx`). They were checked to define no
  `android.*`/`com.android.*` class, so they cannot shadow platform classes.
  Donor provenance: `Mediatek-leaks/realme_rmx1941_dump`, branch
  `RMX1941EX_11.C.55_1550_202103222012`; SHA-256:
  `mediatek-common.jar 00d717c744129587543d5b17dd05d4aca374464c9f8554651d06adb92d11b4ac`,
  `mediatek-ims-base.jar bd7984727b168ab6f24c61038966faa8806f175a286d9f80e17c41184a8d9878`,
  `mediatek-ims-common.jar 0375391321ada522d9b73eaa6c04f349799843c72c285e416b966026ab175c18`,
  repacked `ImsService.apk dcdb72621a3c80a0b7b9e50a9d66e321633b73dd7d9b384f9e3853be088c21a0`.
  Alongside the Java stack: `system/lib/libimsma*.so` (32-bit),
  `system/bin/vtservice` (32-bit) and its dependency closure
  (`libmtk_vt_service.so`, `libsource.so`, `libsink.so`,
  `libcomutils.so`, `libsignal.so`, `libvt_avsync.so`) plus
  `/system` copies of the
  `vendor.mediatek.hardware.videotelephony@1.0` HIDL client library
  are donor builds (symbol-audited against each other and against
  `vtservice`); the donor `libimsma_socketwrapper.so` links
  `libnetd_client.so` directly, retiring the `libims_abi_v28` shim.
  The graphics closure libs (`libdpframework_mtk.so`, `libged_sys.so`,
  `libgralloc_extra_sys.so`, `libion_mtk_sys.so`, `libion_ulit_sys.so`,
  `libpq_prot_mtk.so`, `libshowlogo.so`) and the `/system` copies of
  `vendor.mediatek.hardware.{pq@2.0,power@1.1}` stay stock: they serve
  the stock vendor graphics stack and are not DT_NEEDED by the donor
  VT chain. `libsysenv_system.so` also stays stock: its only consumer
  `libshowlogo` takes zero symbols from it (presence-only DT_NEEDED,
  disasm-verified). The VoLTE daemons (`volte_{imcb,imsm_93,stack,ua}`)
  and `libvolte_{core,xdmc}_shr.so` / `libipsec_ims_shr.so` come from the same
  donor ROM, so the app Java API and native daemon protocol match. The 8.1
  `mtk.md1.status` modem trigger is retained; the donor `volte_md_status`
  daemon is not installed.
  The RIL HAL is likewise the donor Android 10 set (`mtkfusionrild`,
  `libmtk-ril.so`, `librilfusion.so`, the `libmtk*` support closure and
  `vendor.mediatek.hardware.mtkradioex@1.0`-`1.3` /
  `radio_op@1.1`-`2.0`, 64-bit only): the stock 8.1 RIL registered no
  `IMtkRadioEx` instance, so the donor app's `getMtkRadioProxy` threw
  `NoSuchElementException`, `getProvisionedValue` failed with
  `RADIO_NOT_AVAILABLE` and IMS never registered (VoLTE-only carriers such
  as Jio then have no voice at all). The donor `libmtk-ril.so` ships with
  `AT+EAIC=3` (EAIC patch below) and needs no Parcel-ABI patches.
  `libsysenv.so` is deliberately kept stock: the donor build drops
  `sysenv_set_in_user`, which the stock `sysenv_daemon` calls, and the
  donor RIL set uses no new-only libsysenv symbols (its only libsysenv
  references are leaked libc++ symbols, resolved from `libc++.so`).
  The ColorOS stub jars (`com.coloros.statistics.jar`, `coloros.support.jar`,
  `com.nearme.romupdate.bugly.jar`) and
  `system/etc/permissions/com.coloros.libraries.xml` were dropped (309-byte
  manifest-only files, not boot jars, no shipped app references them). The
  stock `ims-common.jar` stub is dropped too: it overwrote the real AOSP boot
  jar and produced a broken `boot-ims-common.art/.oat`. The donor APK's
  `<uses-library>` entries are all `required="false"`; its
  signature|privileged permissions are allowlisted by the device tree's
  `configs/permissions/privapp-permissions-ims.xml`.
* **Fingerprint/face framework stub jars** (309-byte empty jars):
  `android.frameworks.fingerprintservice-V1.0-java.jar`,
  `vendor.oppo.hardware.biometrics.fingerprint-V2.1-java.jar`,
  `ifaamanager.jar`, `android.frameworks.faceservice-V1.0-java.jar`,
  `vendor.oppo.hardware.biometrics.face-V1.0-java.jar` (stock-layout parity;
  nothing loads them). The face HIDL interface itself is built from source in
  the device tree (`interfaces/vendor/hardware/biometrics/face/1.0/`), and
  `android.frameworks.faceservice@1.0.so` is shipped for the stock `face_hal`
  backend the source proxy forwards to.
* **MediaTek `/system` native libraries** (audio, Bluetooth, DRM, NVRAM,
  display, radio, GNSS, camera, …) stay in `proprietary/system/` and copy to
  the system partition, including
  `vendor.mediatek.hardware.camera.device@1.1.so`. The API-27 MTK framework
  JARs and precompiled ART/OAT/VDEX artifacts are excluded. The 8.1
  `vendor/lib/libmediacodecservice.so` is excluded too: nothing links to it,
  and the Android 10 OMX service uses the platform
  `libstagefright_omx.so`/`libstagefright_xmlparser.so`.

### D. ELF dependency closure and VNDK fixes

Android 10 merged/removed platform libraries and enforces Treble linker
namespaces, so several 8.1 blobs needed `DT_NEEDED` repairs (via `patchelf`)
and a few compatibility libraries had to be shipped. All were verified
against the built image's dependency closure.

* **`libbase-v28.so`** — the 8.1 `libbase` with its SONAME patched so it does
  not shadow platform VNDK-SP `libbase.so`, shipped into `/vendor/lib[64]`
  and `/system/lib[64]`. Blobs importing the 5-argument
  `android::base::LogMessage` constructor removed in AOSP 10
  (`android.hardware.sensors@1.0-impl-mediatek`, `libnvram`, `libsysenv`,
  `android.hardware.drm@1.0-service.widevine`,
  `android.hardware.wifi@1.0-service`) had `DT_NEEDED libbase.so` rewritten.
* **`libutilscallstack.so`** added to camera libraries that import
  `android::CallStack` (`gralloc.mt6765`, `hwcomposer.mt6765`, `libsrv_um`,
  `libion_ulit`, `libmtkcam_stdutils`, `libmtkcam_debugutils`); the library is
  platform VNDK.
* **The libskia trio** (`libskia.so`, `libMMListParser.so`,
  `libgraphics2d_ext.so`) installed **only to `/vendor/lib[64]`** through a
  `system/...:vendor/...` remap: `libhwuiext.so` needs `libskia.so`, which
  needs the two MTK-only libraries, while AOSP `libhwui` links Skia
  statically (a `/system` copy would only add a reverse-Treble dependency).
* **`libLLVM.so`** (`/vendor/lib64`) for `vendor/bin/rs2spir`; AOSP 10 renamed
  its LLVM to `libLLVM_android.so`, so the legacy name is vendor-local.
* **Platform `libsuspend`** for `kpoc_charger` (`autosuspend_enable()`
  / `autosuspend_disable()` are exported by LOS 17.1's `libsuspend`); the
  stock 8.1 copy was removed because it duplicated the platform install rule.
* **`libbacktrace.so` + `libunwind.so`** (vendor-local) for
  `aee_aedv`/`aee_aedv64`/`libudf`, whose `Backtrace::Create` no longer exists
  compatibly in AOSP 10's libbacktrace.
* **`liblog-v28.so`** (stock 8.1 liblog, SONAME rewritten) for `aee_aedv`'s
  legacy logprint API, with its `DT_NEEDED liblog.so` rewritten.
* **VNDK namespace `DT_NEEDED` trims** so vendor processes reference only
  vendor-local or LLNDK/VNDK libraries: `sound_trigger.primary.mt6765` and
  `audio.usb.mt6765` (drop `libaudioclient`/`libmedia`),
  `libabfadp`/`libfactoryfmjni` (drop `libmedia`), the OPPO face service
  (drop `libkeystore_binder`), `libPolarrRender`/`libmpbase` (drop
  `libandroid`), `libwapi` (`libkeystore_binder` → `libkeystore-wifi-hidl`).
* **OMX video codec ABI** — `libMtkOmxVdecEx.so`, `libMtkOmxVenc.so` and
  `libcam.client.so` (32/64-bit) got `DT_NEEDED libcamera_abi_v28.so`: the
  Android 10 platform changed `GraphicBufferMapper::lock()`'s signature and
  stopped exporting `Fence::~Fence()`, and without the shim the OMX service
  failed with `ComponentNotFound` / `cannot locate symbol`. The shim lives in
  the device tree (`compat/camera_abi`), which also fixes the `Fence`
  destructor ABI (see the device README, *Hardware video decode crash*).

### E. Other shipped fixes

* **`vendor/etc/public.libraries.txt`** so the linker exposes the MTK vendor
  libraries to apps.
* **KPOC charger** — `system/bin/kpoc_charger` + rc, `libshowlogo.so`,
  `libsysenv_system.so`.
* **init rc adaptation** in the blob rc files: absolute import paths,
  `mount_all` split into early/late stages, A/B boot-region support removed,
  legacy sdcard symlinks / CD-ROM mount removed, dead factory/meta tools
  removed.
* **Connectivity kernel modules** — the kernel builds the wmt/wlan/bt/gps/fm
  drivers into `vmlinux`, so the stock `.ko` `insmod` lines in
  `init.{wmt,wlan,bt,gps,fmradio}_drv.rc` are disabled (loading them again
  caused duplicate registrations and a `bt_drv.ko` fault in
  `wakeup_source_add()` right after the OEM logo). The `gps_drv.ko` /
  `fmradio_drv.ko` property markers the vendor HALs read are kept.

## Binary blob patches

These are byte-level edits to stock binaries, committed here and **reapplied
by the device tree's `extract-files.sh`** after any re-extraction (the tools
live in `device/oppo/CPH1909/tools/`):

| Blob | Patch | Why |
| --- | --- | --- |
| `vendor/lib/hw/audio.primary.mt6765.so` | single `mov r0, #0x300` → `#0x200` in `AudioALSAHardware::open()` (`tools/patch-audio-hal-version.py`) | report legacy `audio_hw_device` version 2.0 |
| `vendor/lib64/libmtk-ril.so` | replaced with the donor (Realme C2 RMX1941, QP1A) Android 10 build and EAIC mode digit flipped to 3 (`tools/patch-mtk-eaic-mode.py`, device tree) | the stock 8.1 RIL registers no `mtkradioex` service, so the donor `com.mediatek.ims` fails `getMtkRadioProxy` (`NoSuchElementException`) and IMS provisioning returns `RADIO_NOT_AVAILABLE` — IMS never registers; being native to Android 10 it also retires the old 8.1 `Parcel` (104 B vs 120 B) instruction patches |
| `system/lib/libmtk_vt_wrapper.so`, `system/lib64/libmtk_vt_wrapper.so` | replaced with the donor (Realme C2 RMX1941, QP1A) builds from `P-Salik-Dumps/realme_rmx1941_dump` (sha256 64-bit `f4aea31f…`, 32-bit `803905eb…`) | donor `ImsService.apk` calls `nUpdateNetworkTable`/`nSetCameraParametersWithSim`, which the stock 8.1 library does not export; invoking an unresolved native segfaulted `com.mediatek.ims` on every start. Donor lib exports exactly the APK's 18 natives with the same DT_NEEDED closure (drop-in). Marked `-` in `proprietary-files.txt` so re-extraction keeps the donor copies |
| `vendor/lib/libMtkOmxVdecEx.so`, `.../libMtkOmxVenc.so`, `.../libcam.client.so`, `.../lib64/libcam.client.so` | `patchelf --add-needed libcamera_abi_v28.so` | 8.1 camera/OMX ABI symbols removed in Android 10 |
| `vendor/lib/libstfaceunlockocl.so` | two conditional branches at `0x4a3164`/`0x4a3acc` (`ble`) changed to unconditional branches (`b`) (`tools/patch-stface-unlock-ocl.py`) | stop the SDK>27 override from renaming the GPU family to `GE8320p` and selecting v10 BEXE kernels (`0x0d01000a`) that stock `libPVROCL` rejects; keep the v9 `GE8320` kernels (`0x0d010009`) |

The audio HAL reports 2.0 so `supportsAudioPatches()` is false and
AudioFlinger routes via `stream->setParameters("routing=<device>")` instead of
the stock `createAudioPatch()`. The latter logged
`+routing createAudioPatch Mixer->a` / `routing=10` and failed with EPERM
(`-setParameters(), do nothing, return`) because the mix-port handle it looks
up was not registered in the HAL's stream vectors; playback stayed silent
until a reboot reset the audio state. With the 2.0 patch the patch path is
never used. Verified on device: clean playback with no
`createAudioPatch`/`routing=`/EPERM lines. (Dock-audio forcing and a
temporary 3.0 restore were both tried and ruled out; see the device README.)

The RIL patch fixes the `stack corruption detected (-fstack-protector)` abort
in `RilOemClient::executeThermal()`: the 8.1 blob's Parcel writes
`mOpenAshmemSize` past the end of its 104-byte object, onto the stack canary
(thermal handlers) or past the heap allocation (AGPS handlers). Details in
the device README, *RIL Parcel ABI*.

## Repacking the APKs

`SoterService` and `EmCamera` are repacked the same way. `ImsService` is the
donor APK from section C: copy it from the donor dump, drop `META-INF/`, and
rebuild the zip with `classes.dex`/`resources.arsc` stored. `vdexExtractor` is
a host tool from <https://github.com/anestisb/vdexExtractor>
(`./make.sh gcc`).

```sh
# 1. Unquicken the stock vdex (example: SoterService).
mkdir -p /tmp/repack
vdexExtractor -i /path/to/dump/system/app/SoterService/oat/arm64/SoterService.vdex \
    -o /tmp/repack -f
# /tmp/repack/SoterService_classes.dex now has a valid checksum and signature.

# 2. Rebuild the APK from the stock manifest/resources plus that dex.
#    Drop META-INF (the build re-signs). classes.dex/resources.arsc stay STORED.
python3 - <<'PY'
import zipfile

src = '/path/to/dump/system/app/SoterService/SoterService.apk'
dst = 'vendor/oppo/CPH1909/proprietary/system/app/SoterService/SoterService.apk'
dex = '/tmp/repack/SoterService_classes.dex'

with zipfile.ZipFile(src) as zin:
    entries = [(i, zin.read(i.filename)) for i in zin.infolist()
               if not i.filename.startswith('META-INF/')]
with zipfile.ZipFile(dst, 'w') as zout:
    for info, data in entries:
        comp = zipfile.ZIP_STORED if info.filename in ('resources.arsc',) else zipfile.ZIP_DEFLATED
        zout.writestr(info.filename, data, comp)
    zout.writestr('classes.dex', open(dex, 'rb').read(), zipfile.ZIP_STORED)
PY
```

For `SoterService` the source is `system/app/SoterService/...`; for
`EmCamera`, `vendor/app/EmCamera/...`.

## Regenerating

```sh
device/oppo/CPH1909/setup-makefiles.sh
```

should re-emit:

* APKs as prebuilt modules (each APK entry omits `;PRESIGNED`, so the
  generator emits `LOCAL_CERTIFICATE := platform`);
* nothing for the donor `mediatek-{common,ims-base,ims-common}.jar` files
  (not part of the extraction manifest) — their `dex_import` modules are
  manual additions to `Android.bp`; re-add them if it is regenerated (they
  must be Soong modules: `PRODUCT_BOOT_JARS` rejects Make `JAVA_LIBRARIES`
  prebuilts);
* the Soter/IMS `/system` entries (interface-library copies, permissions,
  repacked privileged modules);
* the fingerprint/face framework stubs and their permissions XML;
* the `src:dst` remaps for the libskia trio;
* no `NOTICE.xml.gz`, VINTF, 8.1 SELinux, `mkshrc` or `fs_config*` rules.

Re-running `extract-files.sh` overwrites the repacked APKs with the stock
dex-stripped ones and restores the unpatched binaries, so **re-apply the
repack and the binary patches** afterwards. For `ImsService` re-extraction
installs the unusable 8.1 APK; replace it with the donor APK again. The
donor `mediatek-*.jar` files are not in the manifest and survive.

Sanity checks before trusting a regenerated tree:

```sh
grep '\.apk.*TARGET_COPY_OUT_VENDOR' CPH1909-vendor.mk          # empty
grep 'NOTICE\.xml\.gz' CPH1909-vendor.mk                        # empty
grep -E 'lights\.mt6765|light@2\.0-impl-mediatek' CPH1909-vendor.mk  # empty
unzip -l proprietary/system/app/SoterService/SoterService.apk   # lists classes.dex
grep -A12 'LOCAL_MODULE := SoterService' Android.mk             # platform
grep -A13 'LOCAL_MODULE := ImsService' Android.mk               # platform, privileged
grep 'LOCAL_CERTIFICATE := PRESIGNED' Android.mk                # empty
readelf -d proprietary/vendor/lib64/hw/android.hardware.sensors@1.0-impl-mediatek.so | grep base  # libbase-v28
sha1sum proprietary/vendor/lib/hw/audio.primary.mt6765.so       # 48817e09… when patched
```

## PowerVR GLES support libraries: stock

The GPU support libraries in `vendor/lib{,64}/` are the **stock 8.1** blobs:

```
libusc.so  libglslcompiler.so  libgpu_aux.so  libgralloc_extra.so  libged.so
```

A partial kang from CPH2185 was attempted and reverted. Disassembly showed
the kanged `libGLESv2_mtk.so` is PVR **1.11@5425693** while this kernel and
`libsrv_um.so` are **1.9@4971894**; the kanged GLES core imports 1.11-only
`PVRSRV*` symbols the stock server library does not export. The kanged
`glDrawArrays` retains the same `GL_INVALID_ENUM` (0x500) mode-validation
path as stock, so the kang did not address the confirmed crash mechanism.
Porting the whole 1.11 stack would also need the 4.9.190 kernel BSP from
`https://github.com/eun0115/kernel_oppo_CPH2185`, which is not a drop-in for
this 4.9.80 kernel.

`libgpud.so` (added only for the kanged `libgpu_aux`) was removed with its
install rules. The stock `libgpu_aux.so` needs only the stock
`vendor.mediatek.hardware.mms@1.5_vendor.so`, which is present.

The SystemUI `GL_INVALID_ENUM` abort is not addressed by replacing these
blobs. It is the PowerVR texture-swizzle path: the device tree patches
`external/skia` and sets `ro.skia.ignore_swizzle=true` so Skia swizzles in
shader code instead of using the driver's texture-unit state (device README,
*Display and GPU*). The stock 1.9 GLES/EGL blobs stay untouched.

## Notes

* The blob list (`proprietary-files.txt`) is owned by the **device tree**, not
  this repository. Its header documents the deliberate exclusions (VINTF, 8.1
  SELinux, `mkshrc`, build-generated
  `public.libraries.txt`/`fs_config*`/`NOTICE.xml.gz`).
* `vendor/etc/permissions/pms_sysapp_removable_vendor_list.txt` and
  `vendor/etc/ipsec/ssl/openssl.cnf` are zero-length in the stock dump and are
  carried over as-is.
* `setup-makefiles.sh` must be executable (mode 100755); `extract-files.sh`
  invokes it directly.
* The source-built HALs (fingerprint shim, power, lights, face) and the
  device-side sepolicy/overlay/ramdisk live in the device tree; this
  repository only carries the blobs they depend on.
