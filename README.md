# Mobile Recovery QA Portfolio

[![Mobile Recovery QA](https://github.com/EugeneM321/mobile-recovery-qa-portfolio/actions/workflows/qa.yml/badge.svg?branch=main)](https://github.com/EugeneM321/mobile-recovery-qa-portfolio/actions/workflows/qa.yml)

*Independent, AI-assisted QA demonstration using synthetic data.*

An independent QA case study for a synthetic mobile feed. A delayed response must never replace newer content on screen or in the cache. If a refresh fails, the app must retain usable data and offer a retry.

**How it is verified:** The local HTTP harness holds and releases responses in a known order. Node.js host tests use a controlled clock and injected storage adapters for timeout and Retry, offline cache restoration, invalid payloads and request IDs, and storage failures. The historical Android emulator run provides separate evidence of visible behavior.

## Quick Review

| Evidence | Result |
| --- | --- |
| [Android manual run](docs/test-runs/2026-11-24-pixel3a-api34-local.md) | 12/12 Pass on local Pixel 3a, Android 14 / API 34. Ready for release on this target. |
| [API automation](tests/feed-api.test.mjs) | 4 passed in main CI. Covers baseline, 503 recovery, interruption, and out-of-order HTTP 200 responses. |
| [Client-state regression](tests/feed-state.test.mjs) and [recovery cases](tests/feed-recovery.test.mjs) | 9 host tests passed in main CI. Late v1 leaves the visible and cached v2 snapshot intact. |
| [Mobile Recovery QA CI](https://github.com/EugeneM321/mobile-recovery-qa-portfolio/actions/runs/46077696582) | Passing Ubuntu run with separate API and state JUnit reports. See the [workflow](.github/workflows/qa.yml). |
| [MOB-R03 traceability](docs/risk-and-traceability.md#flagship-traceability) | Requirement → M11 on Pixel 3a → A04 ordering → client-state regression → CI. |
| [Controlled failure investigation](docs/failure-investigation.md) | Removing the revision guard rolled visible and cached state back to v1. The retest with the guard passed. |
| [Device matrix](docs/device-matrix.md) | iOS and physical-device execution remain Not Run. The [blocked workspace run](docs/test-runs/2026-11-24-android-v1.md) records the earlier virtualization limitation. |

See the [test strategy](docs/test-strategy.md) and [12 manual cases](docs/manual-test-cases.md) for the full QA scope.

## Quick start

**Host regression suite** (Node.js 24, no emulator required).

```sh
npm ci
npm test
```

Run the suites separately with `npm run test:api` and `npm run test:state`. The harness starts a fresh local server on ephemeral ports for each case. Host state tests use isolated storage adapters and a controlled timer. They cover stale-response ordering, fresh-controller restore, timeout and Retry, malformed or mismatched responses, corrupt cache, and storage errors. CI publishes separate API and state JUnit summaries. Android permissions, lifecycle, and assistive-technology behavior still require device or emulator evidence.

**Android demo** (requires Android SDK tooling and a running emulator). Start the API in one terminal, then build and launch the Expo / React Native app in another.

```sh
npm run api
```

```sh
npm run android
```

The emulator connects to `http://10.0.2.2:3000/feed`. See [native setup and diagnostic controls](docs/local-demo.md) for embedded-bundle builds for offline relaunch and the exact held-response sequence.

## Project boundaries


The app, API, fixtures, tests, logs, and evidence were created for this portfolio using synthetic data. The project excludes client source code, production endpoints, real user data, historical credentials, private logs, and proprietary assets.

## Technical walkthrough

**Trace an out-of-order refresh.** Start with the [failure investigation](docs/failure-investigation.md). Follow the held v1 response and the newer v2 response, then explain how the host tests check visible state and cache. CI runs host tests. The historical Android emulator run provides separate device evidence. Physical-device and iOS behavior remain unverified.

[Back to the portfolio index](https://github.com/EugeneM321/qa-automation-portfolio)
