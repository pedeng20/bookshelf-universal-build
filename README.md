# Bookshelf universal app build

Public application source and synthetic tests for the local Bookshelf iPhone/iPad reader. Minimum iOS/iPadOS 17; version 1.8.0, build 17.

This repository contains only application source snapshots, synthetic regression fixtures, and the macOS build workflow. Personal books, PDF files, museum photographs, library catalogs, feature vectors, AI model weights, and signing credentials are not included.

Current source archive SHA256: `148b5c7bca4626782f411dbdb34cfa935380769a818a6fbb5c2b443bcafa5e7b`. The older source snapshot is used only to verify unchanged historical test inputs.

Run the workflow to compile the complete arm64 simulator and device targets. The resulting unsigned IPA requires signing before installation. Native tests and device tests are reported separately.
