# Quick start

```python
from bootimg import bootimg_unpack, bootimg_pack, bootimg_update_id

img = bootimg_unpack(data)          # data: list[int] read from boot.img
print(img.version, img.page_size, img.cmdline)
img.cmdline = img.cmdline + " androidboot.selinux=permissive"
img.ramdisk = new_ramdisk           # your own (compressed) ramdisk bytes
bootimg_update_id(img)              # v0-v2 only
out = bootimg_pack(img)
```

With folders (Windows; needs `tigr_fs` and `tigr_win32`):

```python
from bootimg.files import bootimg_file_unpack, bootimg_file_pack

kind = bootimg_file_unpack("boot.img", "boot_dir")   # edit boot_dir\ramdisk.img, header.txt ...
bootimg_file_pack("boot_dir", "boot_new.img")
```

An unmodified image packs back to the identical bytes.