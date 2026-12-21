# Changelog

## Unreleased changes since 7.1.0 - 2026-12-17

### ✨ New features

- feat: add a health check so the watchdog restarts a disconnected tunnel [@brenner-tobias](https://github.com/brenner-tobias) ([#1148](https://github.com/homeassistant-apps/app-cloudflared/pull/1148))

### 🐛 Bug fixes

- fix: keep tunnel credentials out of startup logs [@brenner-bot](https://github.com/brenner-bot) ([#1132](https://github.com/homeassistant-apps/app-cloudflared/pull/1132))
- fix: preserve spaces in cloudflared run parameters [@brenner-bot](https://github.com/brenner-bot) ([#1134](https://github.com/homeassistant-apps/app-cloudflared/pull/1134))
- fix: skip backoff after the final Cloudflare API attempt [@brenner-tobias](https://github.com/brenner-tobias) ([#1138](https://github.com/homeassistant-apps/app-cloudflared/pull/1138))
- fix: wait for DNS before connecting to Cloudflare [@brenner-tobias](https://github.com/brenner-tobias) ([#1147](https://github.com/homeassistant-apps/app-cloudflared/pull/1147))
- fix: recover missing local tunnel credentials [@brenner-tobias](https://github.com/brenner-tobias) ([#1152](https://github.com/homeassistant-apps/app-cloudflared/pull/1152))

### 🚀 Enhancements

- refactor: isolate Home Assistant URL detection and define fallback behavior [@brenner-tobias](https://github.com/brenner-tobias) ([#1139](https://github.com/homeassistant-apps/app-cloudflared/pull/1139))
- refactor: build local ingress JSON using typed jq arguments [@brenner-tobias](https://github.com/brenner-tobias) ([#1140](https://github.com/homeassistant-apps/app-cloudflared/pull/1140))
- enhancement: warn about missing Home Assistant proxy settings [@brenner-tobias](https://github.com/brenner-tobias) ([#1151](https://github.com/homeassistant-apps/app-cloudflared/pull/1151))

### 🧰 Maintenance

- fix: migrate the s6 user bundle to the supported directory [@brenner-tobias](https://github.com/brenner-tobias) ([#1146](https://github.com/homeassistant-apps/app-cloudflared/pull/1146))
- build: reuse the dependency layer when startup scripts change [@brenner-tobias](https://github.com/brenner-tobias) ([#1142](https://github.com/homeassistant-apps/app-cloudflared/pull/1142))
- ci: check formatting without writing and remove unused workflow wiring [@brenner-tobias](https://github.com/brenner-tobias) ([#1143](https://github.com/homeassistant-apps/app-cloudflared/pull/1143))
- ci: publish edge images only from the commit CI tested [@brenner-tobias](https://github.com/brenner-tobias) ([#1144](https://github.com/homeassistant-apps/app-cloudflared/pull/1144))

### 📚 Documentation

- docs: clarify remote tunnel options and catch-all configuration [@brenner-tobias](https://github.com/brenner-tobias) ([#1141](https://github.com/homeassistant-apps/app-cloudflared/pull/1141))
- docs: add the IPv6 trusted proxy range [@brenner-tobias](https://github.com/brenner-tobias) ([#1145](https://github.com/homeassistant-apps/app-cloudflared/pull/1145))

### ⬆️ Dependency updates

- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 @[renovate[bot]](https://github.com/apps/renovate) ([#1149](https://github.com/homeassistant-apps/app-cloudflared/pull/1149))
