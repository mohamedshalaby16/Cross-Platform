# SoundCloud Clone — Cross-Platform Music App

A full-featured music streaming client built in Flutter: audio playback with a persistent queue, social feed, playlists and albums, direct messaging, notifications, and paid subscriptions. Runs from one codebase on Android and iOS.

> **Demo:** _add 3–4 screenshots here (login, home feed, player, library) and a short GIF of playback with the queue open._

---

## Features

- **Authentication** — email signup with verification, login, password recovery and change, Google OAuth, and a WebView-based captcha step
- **Audio** — streaming playback with a queue, background audio session handling, and recently-played history
- **Library** — playlists, albums, liked tracks, reposts, following and followers
- **Social** — activity feed, comments, direct messaging, push-style notifications
- **Subscriptions** — paid tiers via Stripe
- **Discovery** — stations, personalised album and playlist sections

## Architecture

**Riverpod for state**, with one provider per domain (auth, queue, feed, playlists, messages, subscriptions, engagement). Keeping state out of widgets meant the player's queue could survive navigation without lifting state through the widget tree or reaching for a global singleton.

**Typed models over raw JSON.** Every API response deserialises into a model class, so a backend field change surfaces as a parse error at the boundary rather than a null-dereference three screens deep.

**Mock data layer.** The app ships with mock tracks, albums, playlists, stations and users, so the UI could be developed and demoed independently of backend availability — which mattered on a team project where frontend and backend progressed at different speeds.

**Design tokens centralised** in `constants/` (colours, dimensions, text styles, theme) rather than scattered across widgets.

**Secure storage** for auth tokens via `flutter_secure_storage`, not shared preferences.

```
lib/
  constants/    design tokens and theme
  models/       typed API models
  providers/    Riverpod state, one per domain
  screens/      auth, home, feed, library, player, messages
  navigation/   bottom nav and routing
  mock_data/    offline development fixtures
```

## Stack

Flutter · Dart · Riverpod · just_audio + audio_session · Dio · Stripe · Google Sign-In · flutter_secure_storage · GitHub Actions CI

## Running it

```bash
flutter pub get
flutter run
```

## My contribution

This was a multi-role team project delivered through feature branches and pull requests, with a GitHub Actions pipeline running analysis and tests on every PR. My work covered:

- The complete authentication flow — signup, email verification, login, password recovery and change, and Google OAuth integration
- Playlist management
- Synchronised audio playback against the team's REST API

## What I'd do differently

- The mock data layer and the live API layer are reachable from the same providers; a single repository interface with two implementations would make the swap explicit and testable.
- Coverage is thin — the CI runs analysis and tests, but the provider logic deserves real unit tests around queue transitions and token refresh.
