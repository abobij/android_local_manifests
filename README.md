# LineageOS 17.1 Local Manifest for HP Pro/Elite x3 (`raptor` / `falkon`)

## Usage

Initialize a LineageOS 17.1 tree, copy `hp.xml` into `.repo/local_manifests/`, and sync:

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --git-lfs
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/abobij/android_local_manifests/lineage-17.1/hp.xml -o .repo/local_manifests/hp.xml
repo sync -c --no-tags --force-sync -j$(nproc)
```

Then build for your target:

```bash
source build/envsetup.sh
lunch lineage_raptor-userdebug   # or lineage_falkon-userdebug
mka bacon
```

## Notes

- Includes [proprietary_vendor_hp](https://github.com/abobij/proprietary_vendor_hp) and forked platform repositories with legacy 7.1.2/8.1.0 compatibility fixes (RenderEngine, HWUI, Camera/OMX Mapper 2.0, Bluetooth init order, Display ColorManager fallback, Settings model display).
- Re-extracting blobs from a running device is supported via `device/hp/{raptor,falkon}/extract-files.sh`.
