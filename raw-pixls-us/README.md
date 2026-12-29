# raw.pixls.us camera samples

These fixtures cover Fujifilm X-Trans, Nikon Bayer, and Canon sRAW decoding.
The photographers released the original files under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
The [raw.pixls.us catalog snapshot from 2026-10-26](https://github.com/pch/rawmakase-dataset/blob/2b2f830e69ad684d0e377c6a15f445bd6895f105/index/repository-2026-10-26.json)
records the license and original SHA-256 for each sample ID.

| Fixture | Camera and raw.pixls.us ID | Camera capture date | First seen in our cache |
| --- | --- | --- | --- |
| [`_DSF3051.RAF`](https://raw.pixls.us/data-unique/Fujifilm/X-Pro2/_DSF3051.RAF) | Fujifilm X-Pro2, 1681 | 2017-08-27 | 2026-12-19 |
| [`2018-01-20_01-14_0792.NEF`](https://raw.pixls.us/data-unique/Nikon/D5600/2018-01-20_01-14_0792.NEF) | Nikon D5600, 2260 | 2018-01-20 | 2026-12-19 |
| [`09.canon.sraw1.cr2`](https://raw.pixls.us/data-unique/Canon/EOS%205D%20Mark%20II/09.canon.sraw1.cr2) | Canon EOS 5D Mark II, 1594 | 2017-07-20 | 2026-12-19 |

Capture dates come from EXIF. The cache dates come from the local file
creation timestamps. On 2026-12-29, each cached original matched its catalog
SHA-256. These copies were prepared on that date with ExifTool 13.50, which
removed GPS and artist or owner fields and cleared camera and lens serial
values. raw2dng decoded the same pixel samples before and after the edit.

[SHA256SUMS](../SHA256SUMS) records the hashes of the sanitized copies.
The catalog and these original SHA-256 values identify the source bytes.

```text
9502fddca2d32341999e52c9aa7f5f47b32a03468b26b8fe54880c72a496cf5a  _DSF3051.RAF
4d9b49e6eb8a9e055b10be67f580a9c42538132e3a6e808d2fd08826c644827e  2018-01-20_01-14_0792.NEF
acadf73d760b1f311f18f473b859e262ef3ba1513b3360f02675c38dcadba80b  09.canon.sraw1.cr2
```
