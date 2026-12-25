# Bookshelf universal feature sync

This public repository builds the reviewed application source and synthetic tests for Bookshelf 1.8.1 (build 18), targeting iPhone and iPad on iOS/iPadOS 17 or later.

The next source input is `藏书-iPhone-iPad-功能同步版-源码-v10.zip.b64`, with `phone-feature-sync-source-manifest-v10.json`. This candidate is not a delivered release. Freezing source does not claim that native builds or runtime checks have passed.

Every successful build must execute all 3,953 available native assertions in that run, compile the complete production ARM simulator app, launch its synthetic PDF reader probe on both iPhone and iPad simulators, and compile and verify the universal unsigned device IPA. The unchanged 86 historical local-DINO assertions are separately identified and their exact inputs verified. The runtime probes are not XCTest UI tests or physical-device tests.

Reader evidence must retain all 15 checks, eight viewport measurements and reader state stages, five manual viewport snapshots, manual zoom/anchor comparisons, and explicit page/view/scroll coordinate diagnostics. A missing or failed gate prevents IPA publication.

Only application source and synthetic test material are public. No personal library, books, PDFs, catalogues, photographs, embeddings, model files, certificates or account credentials are included. The generated IPA is unsigned and requires the user's own authorized signing and installation process.
