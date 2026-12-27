# CLAUDE.md — VictorWidget

Notes for AI coding agents working in this repository.

## What this repo is

VictorWidget is a fork of [termux/termux-widget](https://github.com/termux/termux-widget), the Termux add-on that runs scripts from a home-screen widget or shortcut. As of 2026-12-12 it carries **no
Victorious-specific code**: the tree matches upstream. Package id `com.termux.widget`. VictorSuite's README lists it as one of
seven optional companion apps: a public fork with no GitHub Release that has not been tested on a device. VictorSuite also has this feature built in, so this standalone app stays optional.

The upstream README explains setup and usage. Do not rewrite it here.

## Rules

1. **Stay close to upstream.** Every local change makes future syncs from termux/termux-widget harder. Prefer syncing upstream
   over local edits, and keep Victorious-specific changes small and in their own commits.
2. **Signing.** The app declares `android:sharedUserId="com.termux"`, so it installs only next to a Termux app signed
   with the **same key**. In the fleet that app is VictorSuite (also `com.termux`). A build signed with any other
   key will not install beside it.
3. **Standalone and optional.** No fleet integration belongs here unless the owner asks for it.
4. No releases, tags or deploys without the owner's say-so. Publishing a GitHub Release starts
   `github_release_build.yml`, which builds APKs and uploads them to that release.

## Build

```sh
./gradlew assembleDebug        # JDK 17, Android SDK
```

## CI

`.github/workflows/github_action_build.yml` builds debug APKs. As of 2026-12-12 this fork has **no Actions runs at
all**: GitHub keeps workflows switched off on a new fork until the owner turns them on under **Settings > Actions**.
Until then, a PR here gets no build check.

## Open questions for the owner

- Should VictorWidget stay a plain mirror of upstream, or get Victorious changes (branding, a fleet signing key, a release
  channel)? Nothing should change until that is decided.

---
*Victorious Framework*

## Standing documentation rule

Whenever you add a feature, add new code, or merge a PR that changes behavior in this repo, you MUST:

1. Update this repo's README to mirror the change, so a reader knows what the project does now.
2. Record the change for the Fleet Guide handbook (the offline fleet to-do manual maintained by the Fleet Guide bot), so the handbook stays current.

Shared fleet standard: [victorious-fleet CLAUDE.md](https://github.com/Victorious93/victorious-fleet/blob/main/CLAUDE.md) and [fleet-manifest ROADMAP.md](https://github.com/Victorious93/fleet-manifest/blob/main/ROADMAP.md).
