# Build patches

The platform patches are those of `device/samsung/chagalllte`: apply its
`patches/README.md` without the `vendor/samsung/chagalllte` lines.

Then, from the Android source root, with `vendor/samsung/chagallwifi` at
elim-garak-dev/android_vendor_samsung_chagallwifi
5a2d2008e321b112657b91c78b48c271f4c5d87b:

```sh
git -C vendor/samsung/chagallwifi am ../../../device/samsung/chagallwifi/patches/vendor_samsung_chagallwifi/0001-chagallwifi-Apply-the-blob-edits-of-extract-files.sh.patch
git -C vendor/samsung/chagallwifi am ../../../device/samsung/chagallwifi/patches/vendor_samsung_chagallwifi/0002-chagallwifi-Stop-installing-the-legacy-IR-HAL.patch
```

Do not reapply patches already present in the source tree.
