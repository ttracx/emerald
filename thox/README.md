# THOX packages

| Folder | What it is |
|---|---|
| [`txf/`](txf/README.md) | TXF Emerald: typed interface components with THOX Experience Fabric styling |
| [`gallery/`](gallery/) | A local app that shows every component and four whole screens |

They live outside `pkg/` because that folder belongs to Blood, whose tools list and publish what is in it.

```sh
blood test thox/
blood run gallery.main     # then open http://127.0.0.1:8090
```
