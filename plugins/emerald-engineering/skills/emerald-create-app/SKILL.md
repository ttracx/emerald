---
name: emerald-create-app
description: Create a new Emerald app from scratch - a command-line tool, JSON API, web app or library, with working tests, TXF styling and an agent handoff. Use when someone asks to build, start or scaffold something in Emerald or Blood.
---

# Create an Emerald app

The result is a running slice with tests, not a skeleton. Read the emerald skill first if you haven't written Blood in this session.

## 1. Pick the shape

| They want | Template | You get |
|---|---|---|
| A command, script or batch job | `cli` | Parsed arguments, exit codes |
| A backend other software calls | `api` | Typed JSON routes and a generated client |
| Screens people use in a browser | `txf` | Typed TXF components, answered on the server, no JavaScript |
| One page beside a JSON API | `web` | A hand-written page and the API in one binary |
| Code other Emerald projects import | `lib` | A library and its tests |

If the request fits two, take the smaller one and say which you took. Native desktop windows use `pkg/ui` and have no template: read `emerald guide ui` first, because Linux needs extra system libraries.

Before building anything larger than a small tool, write down in the README: who it is for, what it must do, what it won't do, what data it holds, and how you'll know it works. Ask only about a gap that would change the design.

## 2. Create it and prove the starting point

```sh
emerald doctor
emerald new my-app --template web
cd my-app
emerald pkg lock      # api, web and txf; needs network access to GitHub
emerald test
```

`emerald new` refuses a directory that already has files. Stop and fix the setup if this first test does not pass; nothing you add later will be trustworthy.

## 3. Build one slice end to end

Take the single most important thing the app does and carry it through every layer before starting a second:

1. Write the contract: a `service` with typed input, output and failures.
2. Write a failing test against it, using `provide` for files, time, network and storage.
3. Implement the `layer` until it passes.
4. Connect the edge: route, command or page. In a page, handle loading, empty and error states.

For storage, add `sql` and `sql.sqlite` with `emerald pkg add NAME --dry-run`, then follow the grants it prints. Give each dependency only the `caps` it asks for.

`api`, `web` and `txf` listen on `127.0.0.1` only. Opening that wider, adding sign-in or storing personal data is a decision for the person, so ask.

### Screens with `txf`

The [component list](https://github.com/ttracx/emerald/blob/main/thox/txf/README.md) and [four finished screens](https://github.com/ttracx/emerald/blob/main/thox/gallery/pages.blood) are the reference. Copy the nearest screen and change it.

- Say what you know. Use `Route.Unknown` for a place nothing has reported, never `Local`.
- Give each blocked control its real reason, in words the person can act on.
- When something leaves the device, answer with `consent_panel`, and compare the returned `request` with exactly what you are about to send.
- Add `assert txf.audit(page) == []` for every page and state.
- Missing a component? Build it from the existing ones in your app first. Don't add colours or a second stylesheet.
- Keep `NOTICE.md`: it holds the licence of the icons.

## 4. Prove it runs

Tests don't show that the program starts. Build it, run it and use it once:

```sh
emerald check && emerald lint && emerald test
emerald build -o dist/my-app
./dist/my-app
```

For `api` and `web`, call a route with `curl` while it runs. For a page, look at it.

For anything with an interface, check it by keyboard alone, with visible focus, at phone width and with reduced motion. For anything on a network, test a slow, failed and cancelled request.

## 5. Hand it over

Delete the greeting example once real code replaces it. Then fill in `.agents/HANDOFF.md` using the emerald-team-handoff skill. Report what runs, what you checked and what is missing, in that order.
