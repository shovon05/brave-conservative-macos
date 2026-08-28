# Brave Conservative for macOS

<p align="center">
  <strong>A conservative Brave Browser debloat and privacy-configuration profile for macOS.</strong>
</p>

<p align="center">
  <strong>Disable what you don't use. Keep what you do.</strong>
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#what-this-profile-changes">Policies</a> ·
  <a href="#safety-and-data">Safety</a> ·
  <a href="#updating-brave">Updates</a>
</p>

---

## Overview

**Brave Conservative for macOS** is a manually maintained macOS configuration
profile for Brave Browser.

It is designed to disable optional Brave/Chromium features that a user may not
need while deliberately preserving commonly used browser functionality.

The project is inspired by the ideas behind
[Better Brave Browser](https://github.com/NaeemBolchhi/better-brave-browser),
but follows a more conservative philosophy:

> **Remove what you don't use. Keep what you do.**

The profile uses macOS's configuration-profile mechanism and Brave/Chromium
policies. It does **not** replace Brave, modify the Brave application binary,
or install a custom browser build.

> **Not affiliated with, endorsed by, or officially connected to Brave
> Software, Inc. or Better Brave Browser.**

---

# Quick Summary

| Area | Status |
|---|---|
| Brave AI / Leo | **Disabled** |
| Brave Wallet | **Disabled** |
| Brave Rewards | **Disabled** |
| Brave News | **Disabled** |
| Brave Talk | **Disabled** |
| Brave VPN | **Disabled** |
| Web Discovery | **Disabled** |
| Optional analytics / metrics | **Reduced** |
| Brave Password Manager | **Disabled** |
| Address Autofill | **Disabled** |
| Credit-card Autofill | **Disabled** |
| Payment-method queries | **Disabled** |
| Third-party forced extensions | **None** |
| Brave Sync | **Preserved** |
| Tor | **Preserved** |
| DNS | **Preserved** |
| Notifications | **Preserved** |
| Location | **Preserved** |
| Google search suggestions | **Preserved** |
| Bitwarden | **Preserved** |
| Cookies / sessions | **Preserved** |
| Wayback Machine | **Preserved** |
| Existing extensions | **Preserved** |

---

# Current Release

| Item | Value |
|---|---|
| Version | `v1.0.0` |
| Release date | `2026-08-28` |
| Release status | Initial public release |
| Brave tested | `1.93.137` |
| Chromium tested | `151.0.7922.169` |
| macOS tested | `26.6.2` |
| Architecture tested | Apple Silicon (`arm64`) |
| Profile format | macOS `.mobileconfig` |
| Build status | **Manually maintained release artifact** |

> This release is a manually maintained `.mobileconfig` artifact. A
> reproducible source-to-profile build system is planned for a future release.

---

# Why This Project Exists

Brave contains many optional services and integrations that are useful to
some users but unnecessary to others.

Examples include:

- Brave Rewards
- Brave Wallet
- Brave News
- Brave Talk
- Brave VPN
- Brave AI / Leo
- Web Discovery
- Optional product analytics
- Built-in password management
- Browser autofill

Instead of disabling everything indiscriminately, this project tries to
separate:

1. **Features that can safely be disabled for a particular user**
2. **Features that should remain user-controlled**
3. **Policies that should not be used because they would conflict with normal
   browser workflows**
4. **Policies that are unsupported or speculative**

The result is intentionally conservative.

---

# Design Principles

| Principle | Meaning |
|---|---|
| Conservative | Disable only features intentionally selected for removal |
| Transparent | Document every policy and its user impact |
| Reversible | Use a removable macOS configuration profile |
| Non-invasive | Do not patch or replace Brave |
| No forced extensions | Do not install third-party extensions through policy |
| User control | Preserve important browser functionality |
| Auditable | Policy behavior should be documented before adoption |
| Maintainable | Re-check policies as Brave evolves |

---

# What This Profile Changes

## Disabled Policies

The current release contains the following policies.

| Category | Policy | Value | Effect |
|---|---|---:|---|
| AI | `BraveAIChatEnabled` | `false` | Disables Brave AI / Leo |
| AI | `BuiltInAIAPIsEnabled` | `false` | Disables built-in AI APIs |
| AI | `DevToolsGenAiSettings` | `2` | Disables DevTools AI |
| AI | `GenAILocalFoundationalModelSettings` | `1` | Prevents local GenAI model download and may remove an existing local model |
| Wallet | `BraveWalletDisabled` | `true` | Disables Brave Wallet |
| Rewards | `BraveRewardsDisabled` | `true` | Disables Brave Rewards |
| News | `BraveNewsDisabled` | `true` | Disables Brave News |
| Communication | `BraveTalkDisabled` | `true` | Disables Brave Talk |
| VPN | `BraveVPNDisabled` | `true` | Disables Brave VPN |
| Web Discovery | `BraveWebDiscoveryEnabled` | `false` | Disables Web Discovery |
| Analytics | `BraveP3AEnabled` | `false` | Disables Brave P3A |
| Analytics | `BraveStatsPingEnabled` | `false` | Disables Brave Stats Ping |
| Metrics | `MetricsReportingEnabled` | `false` | Disables Chromium metrics reporting |
| Safe Browsing | `SafeBrowsingExtendedReportingEnabled` | `false` | Disables extended Safe Browsing reporting |
| Feedback | `UserFeedbackAllowed` | `false` | Disables browser feedback |
| Promotions | `PromotionalTabsEnabled` | `false` | Disables promotional tabs* |
| Passwords | `PasswordManagerEnabled` | `false` | Disables Brave Password Manager |
| Autofill | `AutofillAddressEnabled` | `false` | Disables address autofill |
| Autofill | `AutofillCreditCardEnabled` | `false` | Disables credit-card autofill |
| Payments | `PaymentMethodQueryEnabled` | `false` | Disables payment-method queries |

\* `PromotionalTabsEnabled` is currently deprecated and may stop having an
effect in a future Brave release.

---

# Brave vs. Chromium Policies

The profile contains both Brave-specific and Chromium-derived policies.

## Brave-specific policies

| Policy | Purpose |
|---|---|
| `BraveAIChatEnabled` | Brave AI / Leo |
| `BraveWalletDisabled` | Brave Wallet |
| `BraveRewardsDisabled` | Brave Rewards |
| `BraveNewsDisabled` | Brave News |
| `BraveTalkDisabled` | Brave Talk |
| `BraveVPNDisabled` | Brave VPN |
| `BraveWebDiscoveryEnabled` | Web Discovery |
| `BraveP3AEnabled` | Brave P3A |
| `BraveStatsPingEnabled` | Brave statistics ping |

## Chromium policies

| Policy | Purpose |
|---|---|
| `BuiltInAIAPIsEnabled` | Built-in Chromium AI APIs |
| `DevToolsGenAiSettings` | DevTools AI |
| `GenAILocalFoundationalModelSettings` | Local GenAI model |
| `MetricsReportingEnabled` | Chromium metrics |
| `SafeBrowsingExtendedReportingEnabled` | Extended Safe Browsing reporting |
| `UserFeedbackAllowed` | Browser feedback |
| `PasswordManagerEnabled` | Built-in password manager |
| `AutofillAddressEnabled` | Address autofill |
| `AutofillCreditCardEnabled` | Credit-card autofill |
| `PaymentMethodQueryEnabled` | Payment-method queries |

Keeping these groups separate helps users understand which behavior comes from
Brave and which comes from the Chromium policy framework.

---

# Intentionally Preserved

A key part of this project is what it **does not** manage.

The following features are intentionally left outside the profile.

| Feature | Status | Reason |
|---|---|---|
| Brave Sync | Preserved | User-controlled |
| Tor | Preserved | User-controlled |
| Notifications | Preserved | User-controlled |
| Location | Preserved | User-controlled |
| DNS | Preserved | User-controlled |
| Google search suggestions | Preserved | User preference |
| Cookies | Preserved | Avoid session/login changes |
| Website sessions | Preserved | Avoid unnecessary re-login behavior |
| Bookmarks | Preserved | No profile-data modification |
| History | Preserved | No profile-data modification |
| Existing extensions | Preserved | User-controlled |
| Bitwarden | Preserved | Dedicated password manager |
| Wayback Machine | Preserved | Useful browser functionality |

---

# No Forced Extensions

This project deliberately does **not** force-install third-party extensions.

It does **not** install:

- I Still Don't Care About Cookies
- DuckDuckGo Search & Tracker Protection
- Tabliss
- Any other third-party extension

This is intentional.

Users should decide which extensions they trust and install.

There is no extension force-install policy in the current release.

---

# Bitwarden

The built-in Brave Password Manager is disabled because this project is suitable
for users who prefer a dedicated password manager such as
[Bitwarden](https://bitwarden.com/).

The profile does **not** manage or disable Bitwarden.

### Intended setup

```text
┌──────────────────────────┐
│ Brave Password Manager   │
│            OFF           │
└──────────────────────────┘

┌──────────────────────────┐
│ Bitwarden                │
│            ON            │
└──────────────────────────┘
```

Bitwarden remains a normal user-installed browser extension.

---

# Autofill

The profile disables Brave's built-in autofill/payment-related mechanisms.

| Feature | Status |
|---|---|
| Address autofill | Disabled |
| Credit-card autofill | Disabled |
| Payment-method queries | Disabled |

This is intended for users who do not want Brave to remember or suggest this
information.

This project does not attempt to control Bitwarden's own autofill behavior.

---

# Sidebar

The Brave Sidebar is intentionally **not controlled** by the profile.

The Sidebar can be turned off through Brave's normal user interface.

However, this project does not add an unsupported or invented policy intended
to remove the Sidebar item from Brave's browser menu.

> Unsupported policies are not included merely because they appear in
> unofficial guides or configuration files.

---

# How It Works

The project uses macOS configuration profiles and browser policy settings.

It does **not** modify the Brave application itself.

### This project does not modify

- `Brave Browser.app`
- Brave executables
- Brave source code
- Browser databases
- Cookies
- Login/session data
- Brave Sync data

### Architecture

```text
┌─────────────────────────────┐
│ macOS Configuration Profile │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Browser Policies      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Selected features disabled  │
└─────────────────────────────┘
```

Brave remains the normal official Brave Browser application.

---

# Installation

## Requirements

| Requirement | Details |
|---|---|
| Operating system | macOS |
| Browser | Brave Browser |
| CPU | Intel or Apple Silicon |
| Permission | Ability to install configuration profiles |

---

## 1. Back Up Brave

A backup is strongly recommended before installing a configuration profile.

Completely quit Brave:

```text
Cmd + Q
```

Then run:

```bash
cp -a "$HOME/Library/Application Support/BraveSoftware/Brave-Browser" \
"$HOME/Desktop/Brave-Browser-Backup"
```

Verify:

```text
Desktop/
└── Brave-Browser-Backup/
```

Keep the backup until all tests pass.

---

## 2. Download the Profile

Download the latest `.mobileconfig` file from the
[GitHub Releases](../../releases) page.

Example filename:

```text
Brave-Conservative-macOS-v1.0.0.mobileconfig
```

> Review the profile before installing it.

---

## 3. Install the Profile

Double-click the downloaded `.mobileconfig` file.

macOS will indicate that the configuration profile has been downloaded.

Open:

```text
System Settings
└── General
    └── Device Management
```

Select the Brave Conservative profile.

Review the profile contents and then choose **Install**.

---

# Verification

After installation, open Brave and visit:

```text
brave://policy
```

Select:

```text
Reload policies
```

The installed policies should appear with values matching the release profile.

### Expected policy values

| Policy | Expected value |
|---|---:|
| `BraveAIChatEnabled` | `false` |
| `BuiltInAIAPIsEnabled` | `false` |
| `DevToolsGenAiSettings` | `2` |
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

A correctly installed managed policy should normally show:

```text
Source: Platform
Applies to: Machine
Level: Mandatory
Status: OK
```

---

# Functional Verification

After installation, verify the features intentionally left outside the profile.

| Test | Expected result |
|---|---|
| Brave Sync | Existing Sync configuration remains available |
| Tor | Tor Private Window still works |
| Bitwarden | Extension still works |
| DNS | Existing DNS behavior remains |
| Google search suggestions | Suggestions still appear |
| Notifications | Website notifications still work |
| Location | Website location permissions still work |
| Cookies | Existing sessions remain |
| Extensions | Existing extensions remain |
| Bookmarks | Existing bookmarks remain |

> **Do not reset Brave Sync while testing.**

---

# Safety and Data

The configuration profile does not intentionally delete normal Brave user data.

It does not target:

- Cookies
- Bookmarks
- History
- Brave Sync data
- Website sessions
- Existing extensions
- Bitwarden data

## Local AI model exception

The `GenAILocalFoundationalModelSettings` policy is different from a normal
feature toggle.

It prevents the local foundational AI model from being downloaded and may
remove an existing local model.

This does **not** mean that the normal Brave browsing profile is deleted.

A backup is still recommended before installation.

---

# Login and Re-login Behavior

The profile does not intentionally clear cookies or website sessions.

Therefore, installing or removing the profile should not inherently require
users to log into websites again.

However, session invalidation can still occur independently because:

- Websites can expire sessions.
- Websites can require a new login for security reasons.
- Browser updates can change behavior.
- Account providers can invalidate sessions.

The profile itself does not reset Brave Sync.

---

# Brave Updates

Brave remains independently updateable because this project does not modify the
Brave application.

However, policies are not permanent APIs.

A future Brave/Chromium release may:

1. Continue supporting a policy.
2. Deprecate a policy.
3. Replace a policy.
4. Change a policy's behavior.
5. Remove a policy.

Therefore, after a major browser update:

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
Check policy status
     │
     ▼
Run functional tests
```

Do not assume that every policy in this release will remain supported forever.

---

# Deprecated Policies

Some policies may eventually become deprecated.

For example:

```text
PromotionalTabsEnabled
```

is currently treated as deprecated by the tested Brave release.

A future release may ignore it.

When a policy becomes obsolete, it should be reviewed and removed or replaced in
a future release rather than relying on undocumented behavior.

---

# Removing the Profile

To remove the profile:

```text
System Settings
└── General
    └── Device Management
```

Select the installed Brave Conservative profile and remove it.

Then:

1. Quit Brave.
2. Reopen Brave.
3. Visit:

```text
brave://policy
```

4. Select **Reload policies**.
5. Confirm the managed policies are gone.

Removing the profile removes the policy layer. It is not the same as resetting
Brave or deleting the browser profile.

---

# Recovery

If something behaves unexpectedly:

1. Quit Brave.
2. Remove the configuration profile.
3. Reopen Brave.
4. Check `brave://policy`.
5. Verify that the policies have disappeared.
6. Restore the Brave profile backup only if necessary.

Keep the backup until the system has been fully tested.

---

# Security Model

The project uses macOS configuration policies instead of modifying Brave's
binary.

| Approach | Used by this project |
|---|---:|
| Modify Brave binary | No |
| Patch application files | No |
| Replace Brave with custom build | No |
| Install unknown browser build | No |
| Force third-party extensions | No |
| Use macOS policy system | Yes |
| Removable | Yes |
| Brave application remains updateable | Yes |
| Intentionally delete normal user data | No |

### Important

A `.mobileconfig` profile is a privileged configuration mechanism.

Users should review the profile before installation and should only install
profiles from sources they trust.

---

# Threat Model

This project primarily targets:

- Unused built-in Brave features
- Optional Brave services
- Optional product analytics
- Browser metrics
- Promotional browser functionality
- Built-in password management when a dedicated password manager is used
- Built-in address/payment autofill
- Unwanted forced extensions in alternative configurations

This project does **not** claim to protect against:

- Malware
- Browser vulnerabilities
- Malicious extensions
- Compromised websites
- Operating-system compromise
- Account compromise
- Network-level surveillance
- All browser fingerprinting
- All forms of tracking

This is a configuration/debloat project, not a complete security solution.

---

# Policy Provenance

Every policy included in the profile should be backed by one of:

1. Official Brave documentation
2. Official Chromium policy documentation
3. Brave source code
4. Chromium source code
5. A documented, reproducible behavior observed in the supported release

Unsupported or speculative policy names should not be added.

When a policy is changed, its source and expected behavior should be reviewed
again.

---

# Compatibility

Current release testing:

| Brave | Chromium | macOS | Architecture | Status |
|---|---|---|---|---|
| `1.93.137` | `151.0.7922.169` | `26.6.2` | Apple Silicon | Tested |

Future versions should be considered:

| Status | Meaning |
|---|---|
| Tested | Explicitly tested with this project version |
| Untested | No validation performed |
| Incompatible | Known policy or behavior conflict |

> **Untested does not mean incompatible.**

---

# Release Artifacts

Each public release should contain:

```text
Brave-Conservative-macOS-vX.Y.Z.mobileconfig
```

Example:

```text
Brave-Conservative-macOS-v1.0.0.mobileconfig
```

Future releases may also publish:

```text
SHA256SUMS
```

so users can verify downloaded artifacts.

---

# Current Build Model

The current release is a **manually maintained `.mobileconfig` artifact**.

At present, the repository does not claim that the profile can be reproduced
automatically from a source policy definition.

The planned architecture is:

```text
Policy source
     │
     ▼
Build script
     │
     ▼
.mobileconfig
     │
     ▼
Validation
     │
     ▼
GitHub Release
```

A future release may add automated profile generation and validation.

---

# Planned Improvements

## v1.x

- Add machine-readable policy definitions
- Add policy provenance links
- Add detailed policy documentation
- Add compatibility documentation
- Add installation screenshots
- Add testing documentation
- Rename release artifacts consistently

## v2.x

- Add reproducible profile generation
- Add automated `.mobileconfig` validation
- Add protected-policy checks
- Add GitHub Actions CI
- Add SHA-256 release checksums
- Add automated release validation

---

# Protected Features

The following are intentionally protected from accidental policy changes:

```text
Tor
DNS
Notifications
Location
Google search suggestions
Brave Sync
Wayback Machine
Existing extensions
```

Future contributions should not disable these features without an explicit
design discussion and documented justification.

---

# Contributing

Contributions are welcome.

Before proposing a new policy, document:

| Requirement | Required information |
|---|---|
| Policy name | Exact policy identifier |
| Vendor | Brave or Chromium |
| Supported version | Brave/Chromium version |
| Function | What the policy changes |
| User impact | What users lose/gain |
| Data impact | Whether user data can be affected |
| Session impact | Whether logins/sessions may change |
| Update behavior | Whether future browser updates may affect it |
| Source | Official documentation or source code |

Unsupported or speculative policies should not be added.

---

# Security Policy

If you discover a policy that:

- weakens browser security,
- unexpectedly affects user data,
- changes authentication behavior,
- installs an extension,
- disables a protected feature,
- or behaves differently from the documentation,

please report it through the project's GitHub issue tracker.

Do not publish sensitive information in a public issue.

---

# Versioning

This project follows Semantic Versioning where practical:

```text
MAJOR.MINOR.PATCH
```

### MAJOR

Changes to the project's policy philosophy or compatibility that require
significant review.

### MINOR

New policies or meaningful configuration changes.

### PATCH

Documentation corrections, compatibility fixes, and minor policy corrections.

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

- I Still Don't Care About Cookies
- DuckDuckGo Search & Tracker Protection
- Tabliss
- Forced third-party extensions
- Sidebar policy
- Unsupported or speculative policies
- Brave application modifications

---

# Repository Structure

The current release is intentionally simple:

```text
brave-conservative-macos/
│
├── README.md
│
└── Brave-Conservative-macOS-v1.0.0.mobileconfig
```

The planned project structure is:

```text
brave-conservative-macos/
│
├── README.md
├── CHANGELOG.md
├── LICENSE
├── SECURITY.md
│
├── profiles/
│   └── Brave-Conservative-macOS-v1.0.0.mobileconfig
│
├── policies/
│   ├── brave.yaml
│   └── chromium.yaml
│
├── scripts/
│   ├── build_profile.py
│   └── validate_profile.py
│
├── docs/
│   ├── POLICIES.md
│   ├── COMPATIBILITY.md
│   └── TESTING.md
│
└── .github/
    └── workflows/
        └── validate.yml
```

---

# Disclaimer

This project is provided **as-is**, without warranty.

Brave Browser and related trademarks belong to Brave Software, Inc.

This project is independent and is not affiliated with or endorsed by
Brave Software, Inc. or Better Brave Browser.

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
