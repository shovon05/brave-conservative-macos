# Brave Conservative for macOS

<p align="center">
  <strong>A conservative, privacy-focused Brave Browser configuration for macOS.</strong>
</p>

<p align="center">
  <strong>Disable what you don't use. Keep what you do.</strong>
</p>

---

## Overview

**Brave Conservative for macOS** is a macOS configuration profile designed to selectively disable unnecessary Brave and Chromium features without modifying the Brave application itself.

The project is inspired by the ideas behind [Better Brave Browser](https://github.com/NaeemBolchhi/better-brave-browser), but takes a more conservative approach.

Instead of aggressively disabling browser functionality or forcing third-party extensions, this project focuses on:

- Reducing unnecessary Brave services
- Reducing optional telemetry and metrics
- Disabling unused built-in features
- Removing unnecessary autofill functionality
- Keeping the user's existing browser configuration intact
- Avoiding forced third-party extensions
- Using macOS's supported configuration-profile mechanism

> **Not affiliated with, endorsed by, or officially connected to Brave Software, Inc. or Better Brave Browser.**

---

## Philosophy

The project follows one simple principle:

> **Remove what you don't use. Keep what you do.**

Brave is already privacy-focused. This project is not intended to replace Brave's privacy model or turn Brave into a different browser.

Instead, it provides a conservative configuration layer for users who want a cleaner Brave installation.

### Design goals

| Goal | Approach |
|---|---|
| Debloat Brave | Disable unused built-in services |
| Reduce telemetry | Disable selected analytics and metrics |
| Preserve functionality | Avoid policies that affect commonly used features |
| Protect existing configuration | Do not modify browser databases |
| Avoid extension bloat | No forced third-party extensions |
| Easy rollback | Use a removable macOS configuration profile |
| Update-friendly | Keep the Brave application unmodified |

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

> **Compatibility note:** Brave and Chromium policies can change between releases. Always verify `brave://policy` after major Brave updates.

---

# What This Profile Changes

## Disabled Features

The following policies are explicitly disabled.

| Category | Policy | Value | Effect |
|---|---|---:|---|
| AI | `BraveAIChatEnabled` | `false` | Disables Brave AI / Leo |
| AI | `BuiltInAIAPIsEnabled` | `false` | Disables built-in AI APIs |
| AI | `DevToolsGenAiSettings` | `2` | Disables DevTools AI |
| AI | `GenAILocalFoundationalModelSettings` | `1` | Prevents local GenAI model download and can remove an existing local model |
| Wallet | `BraveWalletDisabled` | `true` | Disables Brave Wallet |
| Rewards | `BraveRewardsDisabled` | `true` | Disables Brave Rewards |
| News | `BraveNewsDisabled` | `true` | Disables Brave News |
| Communication | `BraveTalkDisabled` | `true` | Disables Brave Talk |
| VPN | `BraveVPNDisabled` | `true` | Disables Brave VPN |
| Web Discovery | `BraveWebDiscoveryEnabled` | `false` | Disables Web Discovery |
| Analytics | `BraveP3AEnabled` | `false` | Disables P3A |
| Analytics | `BraveStatsPingEnabled` | `false` | Disables Brave Stats Ping |
| Analytics | `MetricsReportingEnabled` | `false` | Disables Chromium metrics reporting |
| Safe Browsing | `SafeBrowsingExtendedReportingEnabled` | `false` | Disables extended reporting |
| Feedback | `UserFeedbackAllowed` | `false` | Disables browser feedback |
| Promotions | `PromotionalTabsEnabled` | `false` | Disables promotional tabs* |
| Passwords | `PasswordManagerEnabled` | `false` | Disables Brave Password Manager |
| Autofill | `AutofillAddressEnabled` | `false` | Disables address autofill |
| Autofill | `AutofillCreditCardEnabled` | `false` | Disables credit-card autofill |
| Payments | `PaymentMethodQueryEnabled` | `false` | Disables payment-method queries |

\* `PromotionalTabsEnabled` is currently reported as **Deprecated** and may stop having an effect in a future Brave release.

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

This is a core design principle of the project.

---

# No Forced Extensions

This profile does **not** install or force any third-party extensions.

It intentionally excludes:

- **I Still Don't Care About Cookies**
- **DuckDuckGo Search & Tracker Protection**
- **Tabliss**
- Any other third-party extension

Users should be able to decide which extensions they trust and install.

There is no extension force-install policy in this configuration.

---

# Bitwarden

Brave's built-in Password Manager is disabled because this configuration is designed for users who prefer a dedicated password manager such as [Bitwarden](https://bitwarden.com/).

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
```

Bitwarden's extension remains under the user's control.

---

# Autofill

The profile disables Brave's built-in autofill and payment-related mechanisms:

| Feature | Status |
|---|---|
| Address autofill | Disabled |
| Credit-card autofill | Disabled |
| Payment-method queries | Disabled |

This is intended for users who do not want Brave to maintain or suggest this information.

---

# Sidebar

The Brave Sidebar is intentionally **not controlled by this profile**.

The Sidebar can be turned off through Brave's normal settings, but this project does not use an unsupported or invented enterprise policy to remove the Sidebar entry from Brave's menu.

This is intentional.

> Unsupported policies are not included merely because they appear in unofficial guides or configuration files.

---

# How It Works

This project does **not** modify the Brave application.

It does not patch or replace:

- `Brave Browser.app`
- Brave executables
- Brave source code
- Browser databases
- Cookies
- Login/session data
- Brave Sync data

Instead, macOS installs a configuration profile containing browser policies.

```text
┌─────────────────────────────┐
│ macOS Configuration Profile │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Brave Policies        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Selected features disabled  │
└─────────────────────────────┘
```

Brave itself remains the normal official Brave Browser application.

---

# Installation

## Requirements

| Requirement | Details |
|---|---|
| Operating System | macOS |
| Browser | Brave Browser |
| CPU | Intel or Apple Silicon |
| Permissions | Ability to install configuration profiles |

---

## 1. Install Brave

Install Brave normally if it is not already installed.

Do not replace the Brave application with a modified binary.

---

## 2. Back Up Your Brave Profile

Before installing the configuration profile, create a backup.

Quit Brave completely:

```text
Cmd + Q
```

Then run:

```bash
cp -a "$HOME/Library/Application Support/BraveSoftware/Brave-Browser" \
"$HOME/Desktop/Brave-Browser-Backup"
```

You should now have:

```text
Desktop/
└── Brave-Browser-Backup/
```

Keep this backup until you have verified that everything works correctly.

---

## 3. Download the Configuration Profile

Download the latest `.mobileconfig` file from the [Releases](../../releases) section.

Example:

```text
Brave-Conservative-macOS-v1.0.0.mobileconfig
```

> **Always inspect a configuration profile before installing it.**

---

## 4. Install the Profile

Double-click the downloaded `.mobileconfig` file.

macOS should display a message indicating that the configuration profile has been downloaded.

Open:

```text
System Settings
└── General
    └── Device Management
```

Select the Brave Conservative profile.

Review the profile before selecting **Install**.

---

# Verify Installation

After installation, open Brave and visit:

```text
brave://policy
```

Select:

```text
Reload policies
```

The policies should appear under the browser policy section.

### Expected values

| Policy | Expected value |
|---|---:|
| `BraveAIChatEnabled` | `false` |
| `BraveNewsDisabled` | `true` |
| `BraveRewardsDisabled` | `true` |
| `BraveWalletDisabled` | `true` |
| `BraveVPNDisabled` | `true` |
| `BraveTalkDisabled` | `true` |
| `BraveWebDiscoveryEnabled` | `false` |
| `BraveP3AEnabled` | `false` |
| `BraveStatsPingEnabled` | `false` |
| `MetricsReportingEnabled` | `false` |
| `PasswordManagerEnabled` | `false` |
| `AutofillAddressEnabled` | `false` |
| `AutofillCreditCardEnabled` | `false` |
| `PaymentMethodQueryEnabled` | `false` |
| `DevToolsGenAiSettings` | `2` |

A correctly installed macOS policy should normally show:

```text
Source: Platform
Applies to: Machine
Level: Mandatory
Status: OK
```

---

# Verify Important Browser Functions

The profile intentionally does not control these features.

After installation, verify them manually:

| Feature | Expected behavior |
|---|---|
| Brave Sync | Existing Sync configuration remains available |
| Tor | Private Window with Tor continues to work |
| Bitwarden | Extension continues to work |
| DNS | Existing DNS configuration remains unchanged |
| Google suggestions | Search suggestions continue to appear |
| Notifications | Website notifications continue to work |
| Location | Website location permissions continue to work |
| Cookies | Existing sessions remain available |
| Extensions | Existing extensions remain installed |
| Bookmarks | Existing bookmarks remain available |

> **Do not reset Brave Sync while testing.**

---

# What This Profile Does NOT Do

This project does not:

- Modify Brave's application binary
- Patch Brave's source code
- Remove Brave features from the executable
- Install third-party extensions
- Delete browsing history
- Delete cookies
- Delete bookmarks
- Reset Brave Sync
- Disable Tor
- Disable DNS
- Disable notifications
- Disable location
- Disable Google search suggestions
- Disable Bitwarden
- Disable Safe Browsing itself

---

# Data Safety

The profile is designed not to intentionally delete normal Brave user data.

It does not target:

- Cookies
- Bookmarks
- History
- Brave Sync data
- Website sessions
- Existing extensions
- Bitwarden data

### Local AI model exception

The `GenAILocalFoundationalModelSettings` policy affects Chromium's local GenAI model.

It prevents the model from being downloaded and can remove an existing local foundational model.

This does **not** mean that your normal Brave browsing profile is deleted.

As always, maintain a backup before making major browser changes.

---

# Login and Session Behavior

This profile does not intentionally clear cookies or website sessions.

Therefore, installing or removing the profile should not inherently require users to log into websites again.

However:

- Websites can independently expire sessions.
- Browser updates can change behavior.
- Individual websites may invalidate sessions for unrelated reasons.

Brave Sync is not disabled or reset by this profile.

---

# Brave Updates

Brave itself can continue receiving normal updates.

The configuration profile and the Brave application are separate.

A future Brave release may:

1. Continue supporting the existing policies.
2. Deprecate a policy.
3. Replace a policy.
4. Change policy behavior.
5. Remove a policy.

Therefore, after a major Brave update:

```text
Brave Update
     │
     ▼
brave://policy
     │
     ▼
Reload policies
     │
     ▼
Check Status
     │
     ▼
Verify important features
```

Do not assume that every policy will remain supported indefinitely.

---

# Removing the Profile

To remove the configuration:

```text
System Settings
└── General
    └── Device Management
```

Select:

```text
Brave Conservative for macOS
```

Then remove the profile.

After removal:

1. Quit Brave.
2. Reopen Brave.
3. Visit:

```text
brave://policy
```

4. Select **Reload policies**.
5. Confirm that the managed policies have disappeared.

Removing the profile does **not** mean resetting Brave.

It removes the policy layer.

---

# Backup and Recovery

Before installing a new profile version, create a fresh backup:

```bash
cp -a "$HOME/Library/Application Support/BraveSoftware/Brave-Browser" \
"$HOME/Desktop/Brave-Browser-Backup"
```

If something behaves unexpectedly:

1. Quit Brave.
2. Remove the configuration profile.
3. Reopen Brave.
4. Check `brave://policy`.
5. Restore the Brave profile backup only if necessary.

Do not immediately delete your backup.

---

# Security Model

This project uses macOS configuration profiles rather than modifying the Brave application.

| Approach | Project |
|---|---:|
| Modify Brave binary | No |
| Patch application files | No |
| Replace Brave with custom build | No |
| Install unknown browser build | No |
| Force third-party extensions | No |
| Use macOS policy system | Yes |
| Reversible | Yes |
| Brave updates normally | Yes |
| Intentionally delete user data | No |

### Security recommendation

Always inspect `.mobileconfig` files before installing them.

Never install a configuration profile from an untrusted source.

---

# Policy Design Principles

A policy should only be added when its behavior is understood.

Before adding a new policy, document:

| Requirement | Description |
|---|---|
| Policy name | Exact policy identifier |
| Supported version | Brave/Chromium versions |
| Function | What the policy changes |
| Data impact | Whether user data can be affected |
| Session impact | Whether login/session state can change |
| Update behavior | Whether future updates may affect it |
| Source | Official documentation or source-code evidence |

Unsupported or speculative policies should not be added.

---

# Versioning

The project follows Semantic Versioning where practical:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
v1.0.0
```

### MAJOR

Significant changes to the project's policy philosophy or compatibility.

### MINOR

New policies or meaningful configuration changes.

### PATCH

Documentation changes, compatibility fixes, or minor policy corrections.

---

# Changelog

## v1.0.0 — 2026-08-28

### Added

Initial macOS configuration profile.

### Disabled

- Brave AI / Leo
- Built-in AI APIs
- Local GenAI foundational model
- DevTools AI
- Brave Wallet
- Brave Rewards
- Brave News
- Brave Talk
- Brave VPN
- Web Discovery
- P3A
- Brave Stats Ping
- Chromium Metrics Reporting
- Safe Browsing Extended Reporting
- Brave User Feedback
- Promotional Tabs
- Brave Password Manager
- Address Autofill
- Credit-card Autofill
- Payment Method Queries

### Preserved

- Brave Sync
- Tor
- Notifications
- Location
- DNS
- Google search suggestions
- Cookies
- Website sessions
- Existing extensions
- Bitwarden
- Wayback Machine
- Bookmarks
- History

### Deliberately excluded

- Forced third-party extensions
- Sidebar policies
- Unsupported Brave policies
- Brave application modifications

---

# Repository Structure

```text
brave-conservative-macos/
│
├── README.md
├── CHANGELOG.md
├── LICENSE
│
├── profiles/
│   └── Brave-Conservative-macOS-v1.0.0.mobileconfig
│
└── docs/
    ├── POLICIES.md
    └── COMPATIBILITY.md
```

---

# Contributing

Contributions are welcome.

Before proposing a new policy, please provide:

1. Exact policy name
2. Supported Brave/Chromium version
3. What the policy changes
4. Whether it affects existing user data
5. Whether it affects login/session state
6. Whether it survives Brave updates
7. Official documentation or source-code evidence

Unsupported or speculative policies should not be added.

---

# Disclaimer

This project is provided **as-is**, without warranty.

Brave Browser and related trademarks belong to Brave Software, Inc.

This project is an independent configuration project and is not affiliated
with or endorsed by Brave Software, Inc. or Better Brave Browser.

Always review configuration profiles before installing them.

---

# License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies of the
Software, subject to the conditions of the MIT License.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
