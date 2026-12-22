# Format notes

Little endian, sections padded to `page_size`.

| Header | Layout |
| --- | --- |
| boot v0-v2 | header page(s), kernel, ramdisk, second, [recovery_dtbo v1+], [dtb v2]; page size from the header (512..1 MiB, power of two) |
| boot v3-v4 | 4096-byte header page, kernel, ramdisk, [boot signature v4]; command line 1536 bytes |
| vendor v3 | header (2112 bytes), vendor ramdisk, dtb |
| vendor v4 | adds the vendor ramdisk table (108 bytes per entry) and bootconfig |

Details that matter for a faithful repack:

- v0-v2 command line: 512 bytes plus 1024 bytes of `extra_cmdline`; `BootImage.cmdline` joins them.
- v0-v2 `id`: 32 bytes, SHA-1 over each section followed by its size. Packing keeps the stored id; call `bootimg_update_id` after changes.
- Old Samsung style v0: the version field (offset 40) holds the device tree size and the device tree follows the second stage. It is returned in `dtb`.
- Non-zero bytes after the header in its page are kept in `header_pad`; data after the last section (for example an AVB footer) is kept in `tail`.
- v1 `recovery_dtbo_offset` is recomputed on packing.