# Brave Conservative for macOS

<p align="center">
  <strong>A conservative, privacy-focused Brave Browser configuration for macOS.</strong>
</p>

<p align="center">
  Disable what you don't use. Keep what you do.
</p>

---

## Overview

**Brave Conservative for macOS** is a macOS configuration profile designed
to selectively disable unnecessary Brave and Chromium features without
modifying the Brave application itself.

The project is inspired by the ideas behind
[Better Brave Browser](https://github.com/NaeemBolchhi/better-brave-browser),
but takes a more conservative approach.

Instead of aggressively disabling browser functionality or forcing third-party
extensions, this project focuses on:

- Reducing unnecessary Brave services
- Reducing optional telemetry and metrics
- Disabling unused built-in features
- Removing unnecessary autofill functionality
- Keeping the user's existing browser configuration intact
- Avoiding forced third-party extensions
- Using macOS's supported configuration-profile mechanism

> **Not affiliated with, endorsed by, or officially connected to Brave Software,
> Inc. or Better Brave Browser.**

---

## Philosophy

The project follows one simple principle:

> **Remove what you don't use. Keep what you do.**

Brave is already privacy-focused. This project is not intended to replace
Brave's privacy model or turn Brave into a different browser.

Instead, it provides a conservative layer of configuration for users who
want a cleaner Brave installation.

### Design goals

| Goal | Approach |
|---|---|
| Debloat Brave | Disable unused built-in services |
| Reduce telemetry | Disable selected analytics/metrics |
| Preserve functionality | Avoid policies that affect commonly used features |
| Protect existing configuration | Don't modify browser databases |
| Avoid extension bloat | No forced third-party extensions |
| Easy rollback | Use a removable macOS configuration profile |
| Update-friendly | Keep Brave itself unmodified |

---

# Current Release

| Item | Value |
|---|---|
| Version | `v1.0.0` |
| Release date | `2026-08-28` |
| Status | Initial release |
| Brave tested | `1.93.137` |
| Chromium tested | `151.0.7922.169` |
| macOS tested | `26.6.2` |
| Architecture | Apple Silicon (`arm64`) |

> **Compatibility note:** Brave and Chromium policies can change between
> releases. Always verify `brave://policy` after major Brave updates.

---

# What This Profile Changes

## Disabled Features

The following policies are explicitly disabled.

| Category | Policy | Value | Effect |
|---|---|---:|---|
| AI | `BraveAIChatEnabled` | `false` | Disables Brave AI / Leo |
| AI | `BuiltInAIAPIsEnabled` | `false` | Disables built-in AI APIs |
| AI | `DevToolsGenAiSettings` | `2` | Disables DevTools AI |
| AI | `GenAILocalFoundationalModelSettings` | `1` | Prevents local GenAI model download |
| Wallet | `BraveWalletDisabled` | `true` | Disables Brave Wallet |
| Rewards | `BraveRewardsDisabled` | `true` | Disables Brave Rewards |
| News | `BraveNewsDisabled` | `true` | Disables Brave News |
| Communication | `BraveTalkDisabled` | `true` | Disables Brave Talk |
| VPN | `BraveVPNDisabled` | `true` | Disables Brave VPN |
| Web Discovery | `BraveWebDiscoveryEnabled` | `false` | Disables Web Discovery |
| Analytics | `BraveP3AEnabled` | `false` | Disables P3A |
| Analytics | `BraveStatsPingEnabled` | `false` | Disables Brave Stats Ping |
| Analytics | `MetricsReportingEnabled` | `false` | Disables Chromium metrics |
| Safe Browsing | `SafeBrowsingExtendedReportingEnabled` | `false` | Disables extended reporting |
| Feedback | `UserFeedbackAllowed` | `false` | Disables browser feedback |
| Promotions | `PromotionalTabsEnabled` | `false` | Disables promotional tabs* |
| Passwords | `PasswordManagerEnabled` | `false` | Disables Brave Password Manager |
| Autofill | `AutofillAddressEnabled` | `false` | Disables address autofill |
| Autofill | `AutofillCreditCardEnabled` | `false` | Disables credit-card autofill |
| Payments | `PaymentMethodQueryEnabled` | `false` | Disables payment-method queries |

\* `PromotionalTabsEnabled` is currently marked **Deprecated** and may stop
having an effect in a future Brave release.

---

# Intentionally Preserved

This profile deliberately avoids controlling several browser features.

| Feature | Status |
|---|---|
| Brave Sync | Preserved |
| Tor | Preserved |
| Notifications | Preserved |
| Location | Preserved |
| DNS | Preserved |
| Google search suggestions | Preserved |
| Cookies | Preserved |
| Website sessions | Preserved |
| Bookmarks | Preserved |
| History | Preserved |
| Existing extensions | Preserved |
| Bitwarden | Preserved |
| Wayback Machine | Preserved |

This is one of the project's main differences from more aggressive Brave
debloat configurations.

---

# No Forced Extensions

This profile does **not** install or force any third-party extensions.

It intentionally excludes:

- **I Still Don't Care About Cookies**
- **DuckDuckGo Search & Tracker Protection**
- **Tabliss**
- Any other third-party extension

Your existing extensions remain under your control.

There is no extension force-install policy in this configuration.

---

# Bitwarden

Brave's built-in Password Manager is disabled because this configuration is
designed for users who prefer a dedicated password manager such as
[Bitwarden](https://bitwarden.com/).

The profile does **not** disable or modify Bitwarden.

### Intended setup

```text
Brave Password Manager
        │
        ▼
       OFF

Bitwarden
        │
        ▼
        ON
