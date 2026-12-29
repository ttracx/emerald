# Where Emerald fits

```mermaid
flowchart TB
  BL[Blood by Anomaly: language, compiler, packages] --> EM[Emerald]
  TX[TXF: colours and brand rules] --> EM
  TX --> TE[TXF Emerald: thox/txf]
  EM --> TE
  TE --> AP
  EM --> AP[New and converted apps]
  EM --> AG[Emerald Agent] --> AP
  MO[A model you run] --> AG
  EM --> PL[Emerald plugin for coding agents]
  PL --> AP
```

| Connection | Direction | What crosses it |
|---|---|---|
| Blood | In | Source by merge; compiler binaries and packages by version, checksum verified |
| TXF | In | Colour values, copied by hand. Nothing updates them automatically |
| TXF Emerald | Out | Components as a Git dependency pinned to a commit; HTML and styles to a browser |
| Emerald Agent | Both | The messages, project notes and file contents it needs go to the model address you choose. Changes and commands come back for approval |
| Quiet Precision | In | The review method and the `quiet-precision/review-1` format, rebuilt in `thox/agent/review.blood` |
| Coding agents | Out | Skills and agents in `plugins/emerald-engineering/` |
| Apps built with Emerald | Out | Templates, handoff file, native or WebAssembly binaries |

Emerald Agent sends text to the model address you choose and keeps no conversations. No THOX product depends on Emerald today. Otherwise Emerald collects no data and stores nothing outside the projects it creates and Blood's cache in `~/.cache/blood`.
