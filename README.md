# tigr_bootimg

Android boot.img and vendor_boot.img parser and packer in pure Tigr: header v0-v4 for boot, recovery and init_boot images, v3-v4 for vendor_boot. An unmodified image is rebuilt byte for byte.

See [the documentation](bootimg/docs/README.md).

## Install

```sh
daomai install tigr_bootimg
daomai install tigr_fs          # only for bootimg.files
daomai install tigr_win32       # needed by tigr_fs on Windows
```

DaoMai 0.2.4 does not install dependencies, hence the extra lines. The in-memory API needs none of them.

## Import

```python
import bootimg
from bootimg.files import bootimg_file_unpack, bootimg_file_pack
```

## Quick start

```python
from bootimg import bootimg_unpack, bootimg_pack

img = bootimg_unpack(data)       # list[int]
img.cmdline += " quiet"
out = bootimg_pack(img)
```

## Capabilities

- Unpack and pack boot.img header v0-v4, including long command lines, the v4 boot signature, the v1 recovery dtbo, the v2 dtb and the old Samsung layout with a device tree after the second stage.
- Unpack and pack vendor_boot.img v3 and v4 (ramdisk table, fragments, bootconfig).
- Keep the id, header padding and trailing data (AVB footer), so repacking changes nothing you did not change.
- `bootimg_update_id` computes the SHA-1 id mkbootimg writes for v0-v2.
- `bootimg_file_unpack` / `bootimg_file_pack`: a folder with one file per section and a `header.txt`.
- Malformed input raises `ValueError`.

Runtime: DaoMai/Tigr on Windows x64. The ramdisk is not decompressed or parsed (it is cpio plus gzip/lz4); AVB signing is not done.

## Origin

The layouts follow AOSP `system/tools/mkbootimg` (Apache-2.0). No AOSP code is included. See `bootimg/LICENSE-UPSTREAM`.