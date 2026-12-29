# Development queue

In order. Start at the top.

1. Finish the first real conversion. One part of a private THOX app is ported and proven beside its original; putting it to use is its owner's decision. `bsqlite` can't write to a database that holds another extension's virtual table, which blocks that.
2. Use Emerald Agent on a real project with a larger local model, and note where it goes wrong. Streaming answers is the likely next step.
3. Check TXF Emerald in Safari and Firefox, and with VoiceOver, using the gallery.
4. Run the quick start on Linux arm64, then add that platform to a release.
5. Check the native TXF components with VoiceOver and with reduced motion on.
6. Teach `convert` to read `Package.swift`, `Gemfile`, `pom.xml` and Poetry tables.
7. Run `emerald plant` and the quick start on a Mac, then cut release 0.2.0 with programs for both platforms. `plant` is on `main` under 0.1.0 until then.
8. Let `convert` plan one part of an app: a folder inside it, with the manifests found above that folder. Both real ports were one part, and both plans listed the whole app.
9. After a third port that writes JSON, decide whether a writer with serde_json's form belongs in `thox/`. Two ports have written their own.
10. Add a `desktop` template on `pkg/ui`, built and photographed on a real desktop.
11. Replace `docs/assets/ui.png` with a green capture.
12. Decide whether THOX.ai hosts its own engine builds, so error output is green for everyone.
