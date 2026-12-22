# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| boot.img parse and build (header v0-v4) | `bootimg_unpack`, `bootimg_pack`, `BootImage` | windows-x64 |
| vendor_boot.img parse and build (v3-v4) | `vendor_unpack`, `vendor_pack`, `vendor_fragment`, `VendorBoot`, `VendorRamdisk` | windows-x64 |
| Detection and helpers | `bootimg_kind`, `bootimg_compute_id`, `bootimg_update_id`, `sha1`, `os_version_make`, `os_version_text`, `os_patch_text` | windows-x64 |
| Folder unpack and pack | `bootimg.files`: `bootimg_file_unpack`, `bootimg_file_pack` | windows-x64 |

Public import: `bootimg`; install with `daomai install tigr_bootimg`.
Direct dependencies: none for `bootimg`; `bootimg.files` needs `tigr_fs` and `tigr_win32`.

## Scope

Splits an image into its sections and writes them back, byte for byte: kernel, ramdisk (left as stored, still compressed), second stage, recovery dtbo, dtb, boot signature (v4), vendor ramdisk fragments and bootconfig. Header fields, the 32-byte id, non-zero bytes after the header and any trailing data (such as an AVB footer) are kept. Old v0 images whose version field holds a device tree size are handled. Not done: AVB signing, decompressing or parsing the ramdisk.

## Source ownership

Written from the header layouts. No upstream source is copied.

## Upstream references

- AOSP `system/tools/mkbootimg` (`bootimg.h`, `mkbootimg.py`), Apache-2.0: the normative layout. See `LICENSE-UPSTREAM`.