# Development queue

In order. Start at the top.

1. Port one real app with the `emerald-convert-app` skill. Until this happens, the conversion workflow is untested beyond a three-file sample.
2. Run the quick start on macOS and on Linux arm64.
3. Publish 0.1.0 with `emerald` binaries and checksums for each platform tested.
4. Teach `convert` to read `Package.swift`, `Gemfile`, `pom.xml` and Poetry tables.
5. Add a `desktop` template on `pkg/ui`, built and photographed on a real desktop.
6. Replace `docs/assets/ui.png` with a green capture.
7. Decide whether THOX.ai hosts its own engine builds, so error output is green for everyone.
