# collective-binaries

Prebuilt binaries that the Collective Swift package downloads as SwiftPM binary targets. The `oidn-2.5.1` release holds
`OpenImageDenoise.xcframework.zip`: Intel Open Image Denoise 2.5.1 for macOS arm64 (Metal device; the CPU device and
TBB are left out). It is repackaged unchanged, apart from install names and an ad hoc re-signature, from the official
upstream asset `oidn-2.5.1.arm64.macos.tar.gz` (https://github.com/RenderKit/oidn/releases/tag/v2.5.1, SHA-256
`98e0aca8e7ab69e9f4f0191582a500fd8b0d9085d68662f18ab6469e934a6efd`). The zip's SwiftPM checksum is
`3754907d73452f9fee6e8575ba0e3d2f3bedbc92a990574754b1118ef6335fc5`. Open Image Denoise is © Intel Corporation, under
the Apache License 2.0 (`LICENSE.txt`); its third-party notices are in `third-party-programs.txt`. Both files are also
inside the xcframework.
