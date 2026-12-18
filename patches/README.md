# Build patches

## Repositories

| Path | Source | Branch or revision |
| --- | --- | --- |
| device/samsung/chagallwifi | eightscrow/android_device_samsung_chagallwifi | lineage-24.0 |
| device/samsung/chagall-common | eightscrow/android_device_samsung_chagall-common | lineage-24.0 |
| device/samsung/universal5420-common | eightscrow/android_device_samsung_universal5420-common | lineage-24.0 |
| hardware/samsung | eightscrow/android_hardware_samsung | lineage-24.0 |
| kernel/samsung/exynos5420 | eightscrow/android_kernel_samsung_exynos5420 | lineage-24.0-chagallwifi |
| vendor/samsung/chagallwifi | elim-garak-dev/android_vendor_samsung_chagallwifi | 5a2d2008e321b112657b91c78b48c271f4c5d87b |

## Shared patches and other sources

The platform patches, common vendor patches and additional source pins
are maintained in `eightscrow/android_device_samsung_chagalllte`
(`lineage-24.0`, `patches/README.md`). Apply that list without the
`vendor/samsung/chagalllte` lines.

## chagallwifi vendor patches

From the Android source root, with `vendor/samsung/chagallwifi` at
`5a2d2008e321b112657b91c78b48c271f4c5d87b`:

```sh
git -C vendor/samsung/chagallwifi am ../../../device/samsung/chagallwifi/patches/vendor_samsung_chagallwifi/0001-chagallwifi-Apply-the-blob-edits-of-extract-files.sh.patch
git -C vendor/samsung/chagallwifi am ../../../device/samsung/chagallwifi/patches/vendor_samsung_chagallwifi/0002-chagallwifi-Stop-installing-the-legacy-IR-HAL.patch
```

Do not reapply patches already present in the source tree.
