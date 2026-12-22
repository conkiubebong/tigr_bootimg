# bootimg

Split Android `boot.img`, `recovery.img`, `init_boot.img` and `vendor_boot.img` into their sections and build them back, byte for byte. Everything is a `list[int]` of byte values.

## Contents

- [Quick start](quick-start.md)
- [Format notes](format.md)

## API

| Function | What it does |
| --- | --- |
| `bootimg_kind(data)` | `"boot"`, `"vendor"` or `""` |
| `bootimg_unpack(data) -> BootImage` | split a boot image (v0-v4); raises `ValueError` |
| `bootimg_pack(img) -> list[int]` | build the bytes |
| `bootimg_update_id(img)` | recompute the 32-byte id of v0-v2 after changing sections |
| `vendor_unpack(data) -> VendorBoot` | split a vendor_boot image (v3-v4) |
| `vendor_pack(v) -> list[int]` | build the bytes |
| `vendor_fragment(v, i)` | bytes of vendor ramdisk fragment `i` (v4) |
| `os_version_make / os_version_text / os_patch_text` | pack and show the `os_version` field |
| `bootimg.files.bootimg_file_unpack(src, dir)` | unpack to a folder (`header.txt` plus one file per section) |
| `bootimg.files.bootimg_file_pack(dir, dst)` | pack that folder |