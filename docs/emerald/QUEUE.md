# Development queue

In order. Start at the top.

1. Port one real app with the `emerald-convert-app` skill. Until this happens, the conversion workflow is untested beyond a three-file sample.
2. Use Emerald Agent on a real project with a larger local model, and note where it goes wrong. Streaming answers is the likely next step.
3. Check TXF Emerald in Safari and Firefox, and with VoiceOver, using the gallery.
4. Run the quick start on macOS and on Linux arm64.
5. Publish 0.1.0 with `emerald` binaries and checksums for each platform tested.
6. Teach `convert` to read `Package.swift`, `Gemfile`, `pom.xml` and Poetry tables.
7. Add a `desktop` template on `pkg/ui`, built and photographed on a real desktop.
8. Replace `docs/assets/ui.png` with a green capture.
9. Decide whether THOX.ai hosts its own engine builds, so error output is green for everyone.
