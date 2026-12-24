# Samsung Galaxy J1 Mini Prime SM-J106F vendor files

This repository contains the proprietary files staged for the J106F device
tree. The active LineageOS bring-up branch stores source blobs beneath
`j1minivelte/proprietary/`.

The generated copy makefile is `j1minivelte-vendor-blobs.mk` at the
repository root. The device wrapper at
`j1minivelte/j1minivelte-vendor.mk` includes it from the expected Android
source path `vendor/samsung/j1minivelte/j1minivelte-vendor-blobs.mk`.

The bring-up branch corrects the source paths to match the committed
`proprietary/` directory. Its copy list was checked against the Git tree:
all 197 referenced source files exist in the repository.

This validates repository path consistency only. It does not prove that
every blob matches the exact SM-J106F stock firmware or that the Android 9
vendor interface is compatible. Keep device-specific extraction provenance
and firmware validation as separate bring-up tasks.

An obsolete generated makefile referencing OMAP4 / PowerVR SGX540 was
removed from the active bring-up branch. Do not reintroduce it for the
Spreadtrum SC9830I / Mali-based J106F.
