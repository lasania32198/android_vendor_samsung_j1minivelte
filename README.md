# Samsung Galaxy J1 Mini Prime SM-J106F vendor files

This repository contains the proprietary files staged for the J106F device
tree. The intended Android source checkout path is **`vendor/samsung`**.
The device-specific files live under `vendor/samsung/j1minivelte/`.

The generated copy makefile is located at
`vendor/samsung/j1minivelte-vendor-blobs.mk`. The device wrapper is
`vendor/samsung/j1minivelte/j1minivelte-vendor.mk` and includes that root
makefile. Proprietary source files live under
`vendor/samsung/j1minivelte/proprietary/`.

The bring-up branch corrects the source paths to match the committed
`j1minivelte/proprietary/` directory. Its copy list has been checked
against the repository tree: all 197 referenced source files exist.

This validates repository path consistency only. It does not prove that
every blob matches the exact SM-J106F stock firmware or that the Android 9
vendor interface is compatible. Keep device-specific extraction provenance
and firmware validation as separate bring-up tasks.

An obsolete generated makefile referencing OMAP4 / PowerVR SGX540 was
removed from the active bring-up branch. Do not reintroduce it for the
Spreadtrum SC9830I / Mali-based J106F.
