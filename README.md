::: {align="center"}
`<img src="mcsr-apk/www/assets/logo.png" alt="MCSR Analyzer" width="112">`{=html}

# ⛏️ MCSR Analyzer

### Your MCSR Ranked stats, all in one place.

Track ranked performance, understand your gameplay patterns, compare
players, and follow player activity right from your Android device.

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#-installation)
[![App](https://img.shields.io/badge/App-MCSR%20Analyzer-86CE34?style=for-the-badge)](#-key-features)
[![Build](https://img.shields.io/badge/Package-APK-171717?style=for-the-badge&logo=android)](#-installation)

**Analyze your runs. Track your progress. Keep climbing.**
:::

------------------------------------------------------------------------

## 🌌 About MCSR Analyzer

**MCSR Analyzer** is a companion app for players in the Minecraft
Speedrunning Ranked (MCSR) community. It helps you explore ranked
statistics, review match history, and understand performance trends
using the match data available to the app.

Go beyond Elo. Review win rate, performance trends, win times, seed
statistics, and the activity of players you follow.

All of this is presented in a dashboard designed to make important
information easy to find from a single Android app.

## ✨ Key Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  🔎 **Player Analyzer**              Search for a player by Minecraft
                                      username and view their ranked
                                      profile summary.

  🏆 **Rank & Elo**                   Check current Elo, rank, peak Elo,
                                      and leaderboard position when
                                      available.

  📊 **Match Statistics**             Review wins, losses, win rate,
                                      streaks, Elo changes, and match
                                      statistics.

  📈 **Elo Trend**                    Track Elo progression across the
                                      available matches.

  ⏱️ **Win Time**                     Explore winning times and their
                                      distribution.

  🌱 **Seed Insights**                Review statistics by seed category,
                                      including Overworld and
                                      Nether/Bastion when data is
                                      available.

  🧠 **Coach**                        Get a performance summary and
                                      suggestions for areas to improve
                                      based on match history.

  🔬 **Deep Dive Timeline**           Compare phase timings with an
                                      opponent when timeline data is
                                      available.

  🤖 **AI Analysis**                  Generate additional analysis
                                      through a configured AI service.

  ⚔️ **Head to Head**                 Compare two players.

  🌍 **Leaderboard**                  Browse top players and the weekly
                                      race when the data service is
                                      available.

  ⭐ **Following**                    Save players you want to keep an
                                      eye on.

  🔔 **Following & Alerts**           Track player activity and receive
                                      notifications for supported events.

  📤 **Share & CSV Export**           Share a player summary or export
                                      match data.

  🎨 **Appearance**                   Choose the app's visual theme.
  -----------------------------------------------------------------------

## 🧭 Explore the App

### 🔎 Player Analyzer

Enter a Minecraft username to open a player's dashboard. Depending on
the available data, the profile can include:

-   Player username and avatar.
-   Rank and Elo.
-   Peak Elo.
-   Leaderboard position, when available.
-   Online status or last activity, when available.
-   Performance summary and playstyle tags.
-   Recent match history.

The app loads up to **100 recent matches** for player analysis. Results
depend on the data provided by the MCSR Ranked service.

### 📊 Statistics Dashboard

Get an overview of player performance through several statistics:

-   Total wins and losses.
-   Win rate.
-   Current and best win streak.
-   Total Elo change across the loaded matches.
-   Average winning time and its distribution.
-   Seed-based statistics.
-   Frequently encountered opponents.
-   Activity and winning-time patterns.

Use the season selector to view **This Season** or **All Seasons**,
depending on the options available in the app.

### 🏅 Rank Ladder

The app currently displays rank tiers using the following Elo ranges:

  Rank                        Elo
  ---------------- --------------
  Coal I                   0--399
  Coal II                400--499
  Coal III               500--599
  Iron I--III            600--899
  Gold I--III          900--1,199
  Emerald I--III     1,200--1,499
  Diamond I--III     1,500--1,999
  Netherite                2,000+

These ranges reflect the rank rules currently built into the app. If the
MCSR ranking system changes, the displayed tiers may be updated in a
future app release.

### 🧠 Coach & Improvement Plan

Coach reviews match data and turns it into performance insights that are
easier to understand.

Depending on the available data, the analysis may cover:

-   Result consistency.
-   Win rate and streaks.
-   Performance by seed category.
-   Average winning time.
-   Match result patterns.
-   Areas that may deserve more practice.

Coach needs a sufficient number of matches. Its main analysis becomes
available after at least **5 matches**, while some individual insights
may require a larger sample.

Coach provides data-based observations, not guaranteed results or a
substitute for reviewing gameplay directly.

### 🔬 Deep Dive Timeline

Want to understand where a match was won or lost? Deep Dive Timeline
compares your phase timings with your opponent's when timeline data is
available.

It can help identify:

-   Time differences between phases.
-   Phases where the analyzed player fell behind.
-   Timing comparisons between wins and losses.
-   Summaries of specific events, when supported by the available data.

**Note:** A positive time difference means the analyzed player was
slower than the opponent. Results depend on the completeness of the
match timeline data.

### ⚔️ Head to Head

Enter another player's username to compare the two players. This feature
is designed for a quick player-to-player overview.

### 🌍 Leaderboard & Weekly Race

Browse top players and weekly race standings from the global section.
Standings and remaining time are based on the information provided by
the data service.

### ⭐ Following & Alerts

Add players to your Following list to make their activity easier to
track.

The app supports several alert types:

  Alert                    What it tracks
  ------------------------ --------------------------------------------------
  🟢 Online / In a Match   Detected online activity or public matches.
  ⚔️ Match Results         New match results and Elo changes.
  🏅 Rank Up               When a player moves into a higher rank tier.
  💎 New Peak Elo          When a player reaches a newly detected Elo peak.

Additional controls include:

-   Enable or disable all alerts.
-   Configure alerts by category.
-   Mute individual players.
-   Snooze alerts for one hour or resume them.
-   View recent activity.
-   Send a test alert.
-   Unfollow players.

The app checks activity while it is open and also supports Android
background alerts. Background checks use an Android service and may be
affected by internet connectivity, notification permissions, and device
battery policies.

### 🤖 AI Analysis

AI Analysis provides additional insights based on statistics and match
data sent through the app's supporting service.

Available options in AI Settings may include:

-   Selecting a provider.
-   Configuring an API key.
-   Selecting a model.
-   Loading available models.
-   Setting a custom base URL for compatible services.
-   Enabling Token Saver.
-   Testing the connection before generating an analysis.

Provider and model availability depends on the AI service configuration.
AI usage may require an API key and may incur fees from the selected
provider.

## 📲 Installation

Follow these steps to install MCSR Analyzer on your Android device.

1.  Open the **Releases** page of this repository.
2.  Download the APK file from the release you want to install.
3.  Open the APK file using your file manager.
4.  If Android asks for permission to install apps from that source,
    review and allow it in your device settings.
5.  Continue with the installation.
6.  Open MCSR Analyzer once installation is complete.

> \[!WARNING\] Download APK files only from this project's official
> repository or release source. Android may display a warning when
> installing apps outside the Play Store. Make sure you trust the source
> before continuing.

## 🔔 Notification Permissions

To receive alerts, allow notifications for MCSR Analyzer through the
Android permission prompt or your device's app settings.

On Android 13 and later, notification permission must be granted
explicitly.

If background alerts are not working as expected:

-   Make sure app notifications are allowed.
-   Make sure the Following & Alerts master switch is enabled.
-   Check the alert settings for the player.
-   Make sure the player is not muted or snoozed.
-   Review battery optimization and background activity restrictions on
    your device.

Android and device-vendor battery management may delay background
checks. Notifications are therefore not guaranteed to arrive instantly.

## ⚙️ App Settings

### Appearance

Change the app's visual theme through the Settings menu.

### Following

Manage followed players and their alert preferences. The Following list
is stored locally on your device and supports up to **25 players**.

### AI Settings

Configure the provider, API key, model, and available AI options through
the supporting service.

## 🌐 Connectivity & Data Availability

MCSR Analyzer requires an internet connection to retrieve player data,
matches, leaderboards, activity, avatars, and analysis services.

Keep in mind:

-   Data availability depends on MCSR Ranked and the supporting services
    used by the app.
-   Online and live-match information depends on the activity data that
    can be detected.
-   Timeline and some insights only appear when the match data supports
    them.
-   AI Analysis requires a configured AI service.
-   Network or external service issues may prevent some information from
    loading.

MCSR Analyzer is a community companion app and is not an official
Minecraft or Mojang service.

## 🔒 Data & Privacy

Some preferences are stored locally on your device, including:

-   Recent username search history.
-   Following list.
-   Alert preferences.
-   Following activity history.
-   Appearance theme.

Player and match data are retrieved through the network services used by
the app. If you use AI Analysis, a statistics or match summary may be
sent to the configured AI service for processing.

Do not enter API keys into devices or services you do not trust. Review
the privacy terms of the AI provider you use.

## 🧩 Troubleshooting

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}A player cannot be found`</strong>`{=html}
```{=html}
</summary>
```
-   Check the username spelling.
-   Make sure your internet connection is working.
-   Try again in a few minutes.
-   The MCSR Ranked data service may be experiencing an outage.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Statistics or matches are missing`</strong>`{=html}
```{=html}
</summary>
```
-   Make sure match data is available for the player.
-   Try changing the season or match type filter.
-   Some statistics require a sufficient number of matches.
-   Some data may not be available from the source service.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}A player avatar is not loading`</strong>`{=html}
```{=html}
</summary>
```
Avatars depend on UUID resolution and external image services. Try again
when your connection is stable.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Notifications are not showing up`</strong>`{=html}
```{=html}
</summary>
```
-   Check Android notification permissions.
-   Make sure Following & Alerts is enabled.
-   Review the alert category settings.
-   Make sure the player is not muted or snoozed.
-   Check your device's background and battery restrictions.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}AI Analysis is failing`</strong>`{=html}
```{=html}
</summary>
```
-   Check your provider configuration and API key.
-   Make sure the selected model is available.
-   Use the Save & Test feature.
-   Check your connection, usage limits, and AI provider status.

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}The app cannot be installed or
updated`</strong>`{=html}
```{=html}
</summary>
```
-   Make sure the APK finished downloading.
-   Check whether your Android version is compatible.
-   If an update is rejected, check whether the new APK was signed with
    the same signing key as the installed version.
-   Avoid uninstalling the app until you understand that locally stored
    data may be erased.

```{=html}
</details>
```
## 📝 Changelog

### v26

-   Rank colors now display correctly in the light theme.
-   Improved the Following & Alerts button layout.
-   Added a new update popup.
-   Background alerts can continue running when the app is closed, with
    Android service support.

### Previous Updates

-   Moved the flag closer to the player's username.
-   Combined Following & Alerts into one menu.
-   Added an update popup with a forced-update mechanism after falling
    three versions behind.
-   Updated rank names to use rank-specific colors.
-   Added Android system notifications while the app is open.
-   Fixed NaN buttons and overflowing Match IDs.

See [`CHANGELOG.md`](mcsr-apk/CHANGELOG.md) for the release notes
available in the source project.

## 💬 Feedback & Contributions

Found a bug, have a feature idea, or want to share feedback?

Use the **Issues** section of this repository if it is enabled. Include
the following information to help investigate the problem:

-   App version.
-   Android version and device.
-   Steps to reproduce the issue.
-   Screenshot or error message, if relevant.

Do not include API keys, tokens, or personal information in bug reports.

------------------------------------------------------------------------

::: {align="center"}
### ⛏️ Keep your runs sharp.

**MCSR Analyzer**

*Built for runners who want to understand every run, not just the final
Elo.*
:::
