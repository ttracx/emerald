# Development queue

In order. Start at the top.

1. Finish the first real conversion. One part of a private THOX app is ported and proven beside its original; putting it to use is its owner's decision. `bsqlite` can't write to a database that holds another extension's virtual table, which blocks that.
2. Use Emerald Agent on a real project with a larger local model, and note where it goes wrong. Streaming answers is the likely next step.
3. Check TXF Emerald in Safari and Firefox, and with VoiceOver, using the gallery.
4. Run the quick start on Linux arm64, then add that platform to a release.
5. Check the native TXF components with VoiceOver and with reduced motion on.
6. Teach `convert` to read `Package.swift`, `Gemfile`, `pom.xml` and Poetry tables.
7. Add a `desktop` template on `pkg/ui`, built and photographed on a real desktop.
8. Replace `docs/assets/ui.png` with a green capture.
9. Decide whether THOX.ai hosts its own engine builds, so error output is green for everyone.
