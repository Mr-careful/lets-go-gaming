# LET'S GO GAMING

A browser-first gaming platform designed to grow into an installable Android gaming app.

## Play

- Live site: https://mr-careful.github.io/lets-go-gaming/
- Repository: https://github.com/Mr-careful/lets-go-gaming

## Current release

The current version is a lightweight Progressive Web App (PWA). It includes an arcade lobby, six mini-games, local player profile and scores, and a full-screen mobile game mode.

**Important:** player data is currently stored on the device/browser. Online accounts, cloud saves, global leaderboards, online multiplayer, a native Android package, and a full 3D football game are not part of the current release.

## Product direction

The long-term goal is one consistent gaming platform with:

1. Instant browser play.
2. An installable Android experience.
3. A shared player identity and cloud-saved progress.
4. A growing library of polished games.
5. Online competition and multiplayer, introduced only after the core platform is reliable.

## Engineering principles

- Mobile-first controls and layouts; desktop support must remain intact.
- Keep the lobby, game runtime, player data, and platform services separate as the codebase grows.
- Each game should have clear loading, playing, paused, game-over, and restart states where appropriate.
- Never describe a feature as online, synced, multiplayer, or native unless it has actually been implemented.
- Keep the web build playable without requiring an account.
- Protect the existing working release: changes are developed on feature branches and reviewed through pull requests.

## Planned technical direction

The platform will adopt a modular structure in stages rather than rewriting the working app all at once.

- **Web shell:** semantic HTML, responsive CSS, accessible controls, PWA manifest and service worker.
- **2D games:** evaluate Phaser for games that benefit from a dedicated browser game engine.
- **Advanced games:** evaluate Godot for selected titles, based on export size, browser performance, Android performance, and input support.
- **Android delivery:** retain the PWA as the first installable route; assess a Capacitor wrapper or engine-native Android export when the game architecture justifies it.
- **Accounts and cloud data:** evaluate Supabase for authentication, player profiles, cloud saves, and leaderboard records.
- **Multiplayer:** add only after a server-authoritative design, abuse protection, and reconnect behavior are defined.

These are planned choices, not claims that the integrations are already active.

## Quality gates before a public release

- [ ] No broken game launch, restart, close, or back-navigation flows.
- [ ] Touch, keyboard, and pointer controls work where supported.
- [ ] Layouts work in portrait and landscape without clipped controls.
- [ ] Loading, empty, error, pause, and end states are understandable.
- [ ] Scores and profile data behave predictably after refresh and offline use.
- [ ] PWA install and offline fallback are verified on real devices.
- [ ] No secrets or private credentials are committed to the repository.
- [ ] Browser console has no uncaught errors during normal play.

## Contributing

Work on a feature branch, keep changes focused, and open a pull request into `main`. The live site should only receive changes after review and approval.
