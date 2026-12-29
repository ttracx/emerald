# Where Emerald fits

```mermaid
flowchart TB
  BL[Blood by Anomaly: language, compiler, packages] --> EM[Emerald]
  TX[TXF: colours and brand rules] --> EM
  TX --> TE[TXF Emerald: thox/txf]
  EM --> TE
  TE --> AP
  EM --> AP[New and converted apps]
  EM --> PL[Emerald plugin for coding agents]
  PL --> AP
```

| Connection | Direction | What crosses it |
|---|---|---|
| Blood | In | Source by merge; compiler binaries and packages by version, checksum verified |
| TXF | In | Colour values, copied by hand. Nothing updates them automatically |
| TXF Emerald | Out | Components as a Git dependency pinned to a commit; HTML and styles to a browser |
| Coding agents | Out | Skills and agents in `plugins/emerald-engineering/` |
| Apps built with Emerald | Out | Templates, handoff file, native or WebAssembly binaries |

No THOX product depends on Emerald today. It collects no data and stores nothing outside the projects it creates and Blood's cache in `~/.cache/blood`.
