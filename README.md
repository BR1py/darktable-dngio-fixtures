# DNGIO test images

This repository stores the nine sanitized raw image fixtures used by
[darktable-dngio](https://github.com/BR1py/darktable-dngio). BR1py supplied the
images and dedicated them under [CC0 1.0 Universal](LICENSE.md).
[SHA256SUMS](SHA256SUMS) identifies the approved image bytes.

The files use Git LFS. Install Git LFS before cloning, then run `git lfs pull`
if needed. The DT fork points its `.lfsconfig` at this repository so its
fixtures download into `tests/dngio/fixtures/` automatically during checkout.
GitHub restricts new LFS uploads within public fork networks; this standalone
repository keeps image storage independent of the upstream darktable network.

Author fields use BR1py. Camera/lens serial values and private directory paths
have been cleared. Do not replace these images with unsanitized originals.

The test code, fixture roles, checksum/privacy checks, and instructions for
running the suite live in the DT fork's `tests/dngio/` directory. This image
repository contains no Adobe SDK sources or application code.
