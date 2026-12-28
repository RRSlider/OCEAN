# OCEAN Browser · Android video downloader

**0.7.6** · [Release notes](https://github.com/RRSlider/OCEAN/releases/tag/v0.7.6) · [Test results](DEVELOPMENT.md)

Browse HTTPS pages, choose a video quality, preview the file and save it for offline playback. OCEAN uses Android System WebView and organizes Browser, Progress, Completed and History into four tabs.

**[Download OCEAN.apk](https://github.com/RRSlider/OCEAN/releases/latest/download/OCEAN.apk)** · [Release history and checksums](https://github.com/RRSlider/OCEAN/releases)

Android 11 or newer · Experimental · No root required · VPN off by default

**Play Protect notice** — A user reported a warning after scanning 0.7.3. The cause is unresolved. The APK installer and its permission were removed in 0.7.4. Google’s assessment of 0.7.6 has not been verified. Keep Play Protect enabled and stop installation if warned.

## Bookmarks and tabs

Tap **☆** beside the address bar and choose **Save this page**. The bookmark list is stored on this device and includes the full HTTPS address and title. Tap a bookmark to open it, **+** to open it in a new tab or **×** to remove it with confirmation.

Tap **+** beside Tabs to open a new start page. You can also long-press supported HTTPS links and choose **Open in new tab**. OCEAN supports six open tabs.

## Install and try it

1. Download **OCEAN.apk** from this repository’s latest release. GitHub’s automatic ZIP and tar archives contain the documentation and notices.
2. Open the APK. If prompted, allow your browser or file manager to install this app. You can revoke that permission after installation.
3. Open **Settings → Try sample video · MDN**. Review the thumbnail and tap **Save**.
4. Follow the transfer under **Progress**. Open **Completed** to play it or find the file in **Download/OCEAN**.

The single APK includes the browser, native downloader and playback components. Keep Android System WebView up to date. Browsing and downloading work entirely in OCEAN. No external browser, VPN or root access is required.

## Download a video from a website

Open a page or share an HTTPS link to OCEAN from another app. The arrow turns teal when OCEAN detects a player or source. Some pages expose the file only after you press Play.

- **Save** — Choose **Download** and tap **Save**. For embedded MP4 links, OCEAN opens the video in a temporary media document and checks its resolution and duration when available. Your original tab stays open. Wait for the file to appear in **Progress** before closing the browser.
- **Video thumbnails** — OCEAN tries the matching player poster first. It can also use the page’s social preview on a single-video page or for a recognized main player with extra preview elements. The browser may request that image from the site. Progress and Completed reuse cached previews when available. Completed otherwise reads frames locally.
- **Quality** — On supported pages the picker favors the highest available unsaved quality. Sizes appear when the server provides a usable length. A missing size means the server did not confirm it.
- **Preview** — The Save video window shows the filename, host and destination. OCEAN tries to capture a frame from the current player. For a direct file it may fetch up to 512 KiB before you tap Save to extract a frame. A play icon remains when the file needs more data or the server declines the request.
- **Duplicate checks** — OCEAN compares the current transfer, saved files and linked downloads. Renaming files or changing URLs can affect matching.
- **Background transfers** — One native download runs at a time. Android can reschedule it after you close OCEAN or reboot and unlock your device. After a force-stop, reopen OCEAN. Resume needs server support for ranges and a matching strong ETag. Changed files may restart. Expired links may need to be refreshed.
- **Playback** — Direct MP4, WebM and MKV files are supported where Android has the necessary codecs. Add existing files through Completed. Tap **Play** to use the existing page player or open a direct MP4 in OCEAN’s Media3 player. **Save buffered video** becomes available when Media3 has cached the complete file. The cache holds up to 512 MiB. The extra **Play & Cache** button for page videos is off by default.

Use OCEAN for material you have permission to save. Some sites restrict direct requests or use streaming playlists, encrypted media or unsupported players. OCEAN does not assemble playlists, remove DRM or convert formats.

## Play saved videos with your phone’s player

The first time you open a saved or linked video in **Completed**, choose a compatible phone player or OCEAN. OCEAN remembers that choice for future downloads without changing Android’s default. If the chosen app is unavailable for a file, choose another compatible app or use the built-in player. If none is available, OCEAN plays the file internally. External players receive read access to the selected file.

Use **Settings → Downloads → Default player** to choose again next time or always use OCEAN.

## Manage downloads and history

- **Progress** lets you pause, resume or cancel. A paused transfer stays paused until resumed. Servers without safe resume support can require a restart. Cancelling discards partial data.
- **Completed** asks before permanently deleting an OCEAN file. Removing a linked file leaves its original intact.
- **History** is off by default. Turn it on to save up to 100 recent page addresses and titles locally. Remove individual entries or clear the list. Turning history off stops new entries and preserves existing ones.

## Block ads and trackers

**Settings → Ads and trackers** is on by default. The browser checks requests against a local list of known ad and tracking domains, hides common ad placeholders and restricts new windows. Filtering runs on the device and requires no extra app or VPN.

If a video player or sign-in stops working, open Settings while viewing that page, select **Ads and trackers → Allow ads on this site**, then tap **Apply and reload**. The exception applies to the current hostname. You can also see the blocked request count for that page. Third-party cookies stay disabled.

The built-in list has limited coverage. Ads served alongside the video by the same host may still appear. The filter only applies inside OCEAN.

## Optional VPN setup

**New in 0.7.6** — Install [OCEAN VPN](https://github.com/RRSlider/OCEAN-VPN) separately to use VPN Gate with its integrated engine. Choose **Settings → VPN settings → Open OCEAN VPN** to enable Require Android VPN and launch the companion. Connect, then return to Browser. Include Browser if you select specific apps. Finish or cancel active transfers before changing modes. Volunteer relays log connection information. Read the companion’s privacy notes first.

OCEAN starts with **Off · Use device network** on a fresh installation. An existing Android VPN may still route traffic. OCEAN does not include a VPN service.

1. Install a VPN client you trust. Connect through that app, approve Android’s prompt and make sure OCEAN is included if your VPN uses per-app routing.
2. Open **Settings → VPN settings → Require Android VPN**. Return to OCEAN from Android settings.
3. Reopen VPN settings and look for **Active VPN**. OCEAN checks the Android VPN transport and an HTTPS connectivity check. A blocked check can prevent access. If the VPN drops, OCEAN waits for a working connection. Reconnect in your VPN app.
4. To allow ordinary traffic again, finish or cancel any active transfer, choose **Off · Use device network** and confirm. The selection persists across restarts. Disconnect separately in the VPN client if necessary.

The in-app guide is under **Settings → How to set up a VPN**. This app-level check cannot enforce a device firewall or protect other apps. For device-wide blocking, review Android’s always-on VPN and block-without-VPN options.

**Optional integrations** — Automatic VPN Gate requires a separately installed, signature-compatible OCEAN Directory helper and OpenVPN for Android. The control is unavailable without the helper. Neither is distributed here. Directory requests can occur before a tunnel exists. Volunteer relays may route other apps and [log traffic](https://www.vpngate.net/en/about_abuse.aspx).

## Updates

Use **Settings → App updates** to toggle **Check at launch** or select **Check now**. Checks use your selected network to read GitHub release metadata. When a newer version is available, **View on GitHub** opens the release in another app using that app’s network settings. OCEAN does not download or install updates.

## Permissions and privacy

- Internet and network state support browsing, downloads, release checks and optional VPN detection. The default search engine is DuckDuckGo. VPN mode checks connectivity through connectivitycheck.gstatic.com.
- Notifications report transfer progress. Boot permission supports Android’s persisted download job. The directory permission is for the optional relay helper.
- WebView can retain site cookies and cache. Pending transfers store links and resume information locally. Links can contain private tokens. Downloaded media is visible through Android’s shared storage. A VPN does not guarantee anonymity.
- Report issues with Android version, WebView version and steps to reproduce. Remove private URLs, cookies and identifiers before posting.

## Distribution and licenses

This repository distributes the signed base APK and its documentation. No open-source license is granted for OCEAN’s original code. Bundled libraries retain their own terms. See [third-party notices](licenses/THIRD_PARTY_NOTICES.txt), [Apache License 2.0](licenses/Apache-2.0.txt) and [Boost Software License 1.0](licenses/Boost-1.0.txt), also available in Settings. External apps and services are separate projects.
