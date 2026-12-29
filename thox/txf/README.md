# TXF Emerald

Interface components for Emerald apps, and a variant of THOX Experience Fabric (TXF) 5.1. They render to HTML with no JavaScript, and a page carries its own styles and icons, so it loads nothing from anywhere else.

![The gallery's Parts page in the dark theme](../../docs/previews/txf-parts-dark.png)

## Use it

Start a project that already has it:

```sh
emerald new my-app --template txf
```

To add it to a project you have, copy the `html`, `http` and `txf` lines from a new project's `package.blood`. All three have to come from the same commit, because the engine refuses `html` from two sources. Then run `emerald pkg lock`.

A page is one value, and each component is a function that returns HTML:

```rust
txf.page(txf.Page {
    title: "Notes", heading: "Notes"
    body: txf.card("Backup", txf.actions([
        txf.Button { label: "Back up now", does: .Submit { name: "do", value: "backup" }, emphasis: .Primary }
    ]))
})
```

Test each page with `assert txf.audit(page) == []`.

## Components

| Group | Functions |
|---|---|
| Page | `page`, `audit`, `menu`, `breadcrumb`, `steps`, `stack`, `grid`, `card` |
| Actions | `button`, `icon_button`, `actions`, `dialog` |
| Inputs | `text_field`, `choice_field`, `segmented`, `checkbox`, `policy_toggle` |
| Where work runs | `route_chip`, `consent`, `consent_panel`, `composer` |
| Status | `badge`, `notice`, `operation`, `receipt`, `region_state`, `skeleton` |
| Content | `text`, `facts`, `table`, `file_list`, `history`, `message`, `device_card`, `settings` |

`emerald map thox/txf --docs` in this repository prints each one with its documentation.

## What the variant changes

TXF's colours, words and four themes are the same. The difference is where the rules live. In TXF they are written guidance. Here the types and `audit` hold most of them.

| Rule | Here |
|---|---|
| An unreported location is never shown as Local | `Route` has `Known`, `Unknown` and `Unavailable`, with no default |
| Work never moves to a hosted service silently | `composer` submits `send=review` for any place off the device. The server answers with `consent_panel` |
| A review names the place, the data, the reason and how long | `Consent` does not compile with one missing |
| A disabled control says why | `Access.Blocked` needs a reason and prints it |
| A busy form can't be sent twice | `Access.Busy` disables the button |
| Stopping is not Stopped | They are separate states of `Progress` |
| A setting on another device shows what that device confirmed | `Policy.Pending` keeps the old value on screen |
| One main action in each region, one heading, a dock of five at most | `audit` reports it |

It also looks different in a few ways:

- **Cut corners** mark the main action and the selected item, after the emerald cut. Browsers without CSS `corner-shape` show TXF's round corners.
- **Control edges** use a new `boundary` colour with 3:1 contrast. TXF's `border` is under 2:1 in the two standard themes, which suits dividers but not the edge of a text box.
- **Text** is 16 px for body, 14 px for labels and 13 px for captions. TXF's dense Portal profile is 15, 13 and 12.
- **Icons** are Lucide drawings inside the page, not a font. Your app has to carry [their licence](../../NOTICE.md#lucide).

This is a variant, not a change to the TXF standard. Colours were copied from TXF at commit `cc99279` and don't update by themselves.

## Your part

- **Check the review again on the server.** Showing it grants nothing. Compare `request` with exactly what is about to be sent, as `accept` in [`gallery/main.blood`](../gallery/main.blood) does, and sign it with a secret key.
- **Protect forms that change something** against requests from other sites. The components add no token.
- **Dialogs** open through the `command` attribute, which older browsers lack. Don't put the only route to something in one.

## Tested

23 tests cover this package and the gallery: text at 4.5:1 and control edges at 3:1 in all four themes, 7:1 for main text in the contrast themes, escaping, and `audit` on every gallery screen. In Chrome 159 with scripts off, the review, settings, dialogs, keyboard focus and theme choice worked, and nothing overflowed from 320 to 1024 px wide.

Not tested: Safari, Firefox, and any screen reader.
