# Emerald TXF component usage

This is the quick API reference for the consumer-side component package. Read the [software expression specification](./EMERALD-TXF-QUIET-PRECISION.md) for design rules and authority boundaries.

| Dark | Light |
|---|---|
| ![The component example in the dark theme: a status chip, a callout, a recovery panel and three kinds of button](../previews/native-txf-dark.png) | ![The same example in the light theme](../previews/native-txf-light.png) |

*Drawn on a Mac from `pkg/ui/examples/txf_quiet_precision.blood`. Sample text.*

## Import surface

Components are available in namespace ui.kit:

- txf_button
- txf_status_badge
- txf_card
- txf_callout
- txf_divider
- txf_recovery

Semantic tokens are available in namespace ui.tokens.txf.

## Example

```blood
ui.kit.txf_button(mut v, "save", "Save changes", .Primary, theme, false, .Save)
ui.kit.txf_status_badge(mut v, "state", "Verified", .Ready, theme)
ui.kit.txf_card(mut v, "details", .Base, theme, 16.0, 10.0) { mut v =>
    v.text("title", "Workspace", ui.StyleId.none())
    ui.kit.txf_divider(mut v, "separator", theme)
    ui.kit.txf_callout(mut v, "next", "NEXT STEP", "Review the result before publishing.", .Info, theme)
    ui.kit.txf_recovery(mut v, "recovery", "Conversion paused", "The source scan could not read one file.", "The source tree is unchanged and the inventory is saved.", "Review the unreadable file, then retry the scan.", "Review file", theme, .Some(.Review))
}
```

The final button argument is the app's message variant. Status labels must be truthful and remain visible without color.
