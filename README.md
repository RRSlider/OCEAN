# OCEAN Browser · Android video downloader

**1.4.0** · [Release notes](https://github.com/RRSlider/OCEAN/releases/tag/v1.4.0) · [Test results](DEVELOPMENT.md)

Browse HTTPS pages, choose a video quality, preview the file and save it for offline playback. OCEAN uses Android System WebView and organizes Browser, Progress, Library and History into four tabs.

Search Library by filename or History by title and site. URL labels hide query strings and fragments. Saved links retain their full destinations.

**[Download OCEAN.apk](https://github.com/RRSlider/OCEAN/releases/latest/download/OCEAN.apk)** · [Release history and checksums](https://github.com/RRSlider/OCEAN/releases)

Android 11 or newer · Stable release · No root required

**Play Protect notice** — A user reported a warning after scanning 0.7.3. The cause is unresolved. The APK installer and its permission were removed in 0.7.4. Google’s assessment of 1.4.0 has not been verified. Keep Play Protect enabled and stop installation if warned.

## Changes in 1.4.0

- Check more player metadata for direct video files, HLS, DASH and captions, including open shadow roots and accessible embedded frames. The picker can recognize the same media URL across different pages when it is queued, active or still saved in the selected folder. New saves store a local identifier for this check.
- Open **Settings → Ads and trackers → Custom filters**. Add a domain such as `ads.example.org` to block that domain and its subdomains, or `example.org##.sponsor` to hide matching elements on one site. One rule per line. Emptying the list resets it. Some ads can still appear.
- Long-press Library videos to select a play queue of up to 100, then choose **Play in OCEAN**. With long-press previews enabled, use **⋮ → Select videos to play**. Normal taps still respect your chosen phone player.
- In OCEAN’s local player, double-tap the left or right side to seek ten seconds, swipe vertically to change videos, or tap **Mini player** on devices with picture-in-picture enabled. These controls do not apply to the private gallery or external players.
- The Library menu includes folder selection and sorting. Swipe left on a transfer to open a cancellation prompt. Choose Keep to leave it running.
- Hold a bookmark to prioritize it on the start page. New bookmarks can use cached site icons. Recent pages are optional when history is enabled.

## Changes in 1.3.0

- Open the tab counter and choose Private. Hold the private tab counter for another tab, or tap it to switch and close. Up to six private tabs share one temporary profile separate from normal tabs. End session closes all private tabs. Private mode does not hide your IP address.
- Hold a supported link and choose Open in background. The new tab waits until you select it before contacting the site.
- Use the shield to request the desktop layout for this host. Websites decide whether to honor it.
- In Settings, choose a black background or export and import bookmarks and display preferences. The JSON backup includes full bookmark links in plain text, which can include private tokens. It excludes sessions, cookies, history and private files.

## Changes in 1.2.1

- Settings now includes Wi-Fi only for download jobs and optional per-transfer speed limits. These controls apply to the transfer queue. Browsing and previews still use the default network. Wi-Fi detection depends on what Android reports to the app.
- Progress shows combined throughput and an approximate remaining time when the total byte count and speed are known.
- Stream choices show approximate sizes (≈) when bitrate and duration are available. Input byte totals precede any container conversion.
- Temporary server errors get bounded retries. If a stream segment expires, OCEAN can reread the original playlist once. A changed playlist can require restarting, and an expired master link still needs a fresh visit.

## Changes in 1.2.0

- Hold the tab counter to open a new tab. Tap it for previews. Scroll up to reveal the address bar, pull down from the top to reload, or use Android Back.
- Open Home, Reload and Bookmarks from the menu. The start page can show up to six saved bookmarks or a minimal view.
- Open the quality picker as a bottom sheet. Selecting a file quality stores that preference for compatible choices. Reset it in Settings.
- Find saved files in Library. Tap Search to filter or use the layout menu for folders. The library listens for file provider changes. Pull down to refresh manually if needed.
- Hold a queued title and drag it to another queue position.

## Bookmarks and tabs

Tap **⋮ → Bookmarks** and choose **Save this page**. The bookmark list is stored on this device and includes the full HTTPS address and title. Tap a bookmark to open it, **+** to open it in a new tab or **×** to remove it with confirmation.

Hold the tab counter to open a new start page. You can also long-press supported HTTPS links and choose **Open in new tab**. OCEAN supports six open tabs.

## Install and try it

1. Download **OCEAN.apk** from this repository’s latest release. GitHub’s automatic ZIP and tar archives contain the documentation and notices.
2. Open the APK. If prompted, allow your browser or file manager to install this app. You can revoke that permission after installation.
3. Open **Settings → Try sample video · MDN**. Review the thumbnail and tap **Save**.
4. Follow the transfer under **Progress**. Open **Library** to play it or find the file in **Downloads/Ocean Downloader** by default.

The single APK includes the browser, native downloader and playback components. Keep Android System WebView up to date. Browsing and downloading work entirely in OCEAN. No external browser or root access is required.

## Download a video from a website

Open a page or share an HTTPS link to OCEAN from another app. The arrow turns teal when OCEAN detects a player or source. Some pages expose the file only after you press Play.

- **Save** — Choose **Download** and tap **Save**. For embedded MP4 links, OCEAN opens the video in a temporary media document and checks its resolution and duration when available. Your original tab stays open. Wait for the file to appear in **Progress** before closing the browser.
- **Video thumbnails** — OCEAN tries the matching player poster first. It can also use the page’s social preview on a single-video page or for a recognized main player with extra preview elements. The browser may request that image from the site. Progress and Library reuse cached previews when available. Library otherwise reads frames locally.
- **Quality** — On supported pages the picker favors a preferred compatible quality or the highest compatible unsaved quality. Sizes appear when the server provides a usable length. A missing size means the server did not confirm it.
- **Preview** — The Save video window shows the filename, host and destination. OCEAN tries to capture a frame from the current player. For a direct file it may fetch up to 512 KiB before you tap Save to extract a frame. A play icon remains when the file needs more data or the server declines the request.
- **Duplicate checks** — OCEAN compares both current transfers, the queue and files in the selected folder. Renaming files or changing URLs can affect matching.
- **Background transfers** — Up to two downloads run at a time. Android can reschedule them after you close OCEAN or reboot and unlock your device. After a force-stop, reopen OCEAN. Resume needs server support for ranges and a matching strong ETag. Changed files may restart. Expired links may need to be refreshed.
- **Playback** — Direct MP4, WebM and MKV files are supported where Android has the necessary codecs. Choose a folder in Library to see existing videos. Tap **Play** to use the existing page player or open a direct MP4 in OCEAN’s Media3 player. **Save buffered video** becomes available when Media3 has cached the complete file. The cache holds up to 512 MiB. The extra **Play & Cache** button for page videos is off by default.

### Save an HLS or MPEG-DASH stream

Start playback, tap the download arrow and choose a quality. If prompted, choose **Open video player**, start playback there and tap the arrow again. The picker shows available codec information and prefers a quality your device reports it can play. Higher resolutions may need a different player. Detected WebVTT and SRT subtitles are listed but are not embedded.

On supported players OCEAN can recover the quality list from a single observed stream by checking the master playlist. If only a few qualities appear, let playback start and reopen the picker. Reloading the page may help if the player skipped the master playlist. OCEAN cannot offer resolutions the site never exposes.

Follow segment progress in **Progress**. For compatible streams OCEAN joins separate audio and video or repackages MPEG-TS as MP4 without re-encoding. Leave room for temporary copies and allow time for processing after the last segment downloads. Look in **Library** for the result.

Use public HTTPS streams you have permission to save. Live, encrypted, changing-format and multi-period DASH streams are unsupported. Some servers require a session or reject byte ranges. File sizes may be unavailable before saving.

## Select public Instagram posts

1. Open an Instagram profile in OCEAN and tap the download arrow. Choose **Scan posts and Reels** or **Quick preview**. From the Reels tab, choose **Scan Reels**.
2. Keep the window open as OCEAN scrolls or tap **Stop and review**. Quick preview offers **Select posts**. Choose up to 30 videos across pages of 20 results, then tap **Queue selected**.
3. Leave the picker open while OCEAN checks each public player. Once queued, transfers can continue in the background. **View progress** shows the individual controls. Repeat selections skip recognized files in the current Library folder and posts already in the queue.

On individual Instagram posts, OCEAN also checks embedded JSON for direct video versions matching the post. Only available files can be offered. Public embeds may offer only one quality, even when a higher resolution exists elsewhere.

Quick preview lists recent videos. The longer scan combines available posts and Reels and removes duplicates. Instagram may stop loading older posts. Signed-in scanning is unverified. For a single public Reel or post, use its direct link and choose **Open public player** if offered. Batch mode checks for a direct MP4 on the public player. Private posts, sign-in requirements, region restrictions and unavailable previews can prevent detection. Use only for content you have permission to save. OCEAN is independent of Instagram.

## Video detection

OCEAN checks video elements, lazy-loaded sources, accessible embedded frames, media links and structured page metadata. Direct links can include MOV, AVI, FLV and WMV. Playback depends on your player. File types appear beside quality labels. Playlists and partial media segments are excluded from the direct file picker. A detected link can still expire or fail verification.

## Browse downloaded videos

Open **Library** to browse the selected folder. The default is a two-column grid. Tap a layout above the videos to switch at any time. OCEAN remembers your choice.

| Layout | What you see |
| --- | --- |
| List | Compact rows with a thumbnail, filename, duration when available and file size |
| Grid | Two columns by default, with a three-column option for more videos at once |
| Feed | Large cards with full-width previews |

Use **Sort** to order by date, name or file size in either direction. OCEAN remembers the selection. In a file’s **⋮** menu, **Open source page** revisits the page when OCEAN recorded a link. This stores a cleaned HTTPS address locally with the download even when browsing history is off. Some pages need parameters that were removed. Older files and imported videos may have no link.

Tap **⋮** beside the layout buttons for grid columns and silent preview controls. The **⋮** on a file opens that video's actions. Search filters the current folder in any layout. Pull down from the top of the videos to rescan.

- **Automatic** starts one muted preview when scrolling settles. List and Grid rotate through visible tiles. Feed previews the video nearest the center. The thumbnail fades into continuous playback. Clips loop when they reach the end.
- **Long press only** waits for you to hold a video. Hold it again to stop. Tap normally to play it with your preferred player.
- **Off** keeps thumbnails still.

**Preview style** is independent of when playback starts. Choose **Continuous** (default) or **Highlights** to sample eight points across a video for about one second each. Clips under 16 seconds play continuously.

Animated previews use local files. Unsupported codecs and other storage providers may show only a still image or placeholder. Previews stop when you scroll, open another window or leave Library. The private gallery stays separate and has no thumbnail previews.

## Play saved videos with your phone’s player

The first time you open a saved or linked video in **Library**, choose a compatible phone player or OCEAN. OCEAN remembers that choice for future downloads without changing Android’s default. If the chosen app is unavailable for a file, choose another compatible app or use the built-in player. If none is available, OCEAN plays the file internally. External players receive read access to the selected file.

Use **Settings → Downloads → Default player** to choose again next time or always use OCEAN.

## Tabs and privacy

- Tap the tab counter for previews. Swipe a row sideways to close it or use ×. Reopen the last closed page from the same session.
- **Settings → Restore normal tabs on launch** is off by default. It stores up to six full URLs locally, separately from history. Turning restoration off clears that session. Pages reload when selected. Forms and back stacks are not restored.
- **Tabs → Private** opens a separate WebView profile with its own cookies. Use **End session** to close it. After an unexpected process exit, leftover private profile data is cleaned on the next private launch. Private windows do not save downloads, tab sessions or browsing history. Private browsing does not hide traffic from websites or network providers. Shared downloads are not a locked gallery.
- **Settings → Dark websites** darkens light pages. Choose **Keep this site light** if colors look wrong.

## Manage downloads and history

- **Progress** runs up to two transfers with up to 30 waiting. Each transfer has its own progress, thumbnail and notification. Move a waiting item to the front or remove it. Pause, resume and cancel affect just the selected item. Pausing keeps its place in the two active slots. Cancelling discards partial data. Links can expire while waiting.
- **Library** shows one folder at a time. Pull down at the top to rescan it. Use **⋮ → Choose download folder** to change locations or reset to **Downloads/Ocean Downloader**. Android limits the default view to files OCEAN can see. An explicitly chosen folder lists its immediate video files. Files moved outside it disappear after refresh.
- **Upgrading** leaves existing files in place. Choose your former **Downloads/OCEAN** folder to view its videos. New downloads use the selected folder. Each queued transfer remembers its original destination. Custom destinations use a temporary MediaStore file and may require space for two copies.
- Website titles and quality labels are used when available. Tap a video to play it. Use **⋮** to share or locate a video. Files downloaded by OCEAN also have rename and confirmed deletion options.
- **History** is off by default. Turn it on to save up to 100 recent page addresses and titles locally. Remove individual entries or clear the list. Turning history off stops new entries and preserves existing ones.

## Private gallery and portable vaults

Open **Library → Private gallery**. Choose where private videos will live before moving them.

- **Local gallery** uses a 6–12 digit PIN and Android Keystore. Uninstalling OCEAN or clearing its data deletes these videos. Upgrading leaves them in place.
- **Create portable vault** lets you choose an empty folder in shared storage, such as a new folder under Documents. Pick a long, unique passphrase of at least 12 characters. Save it somewhere safe. OCEAN needs temporary free space for an encrypted copy during imports.
- To transfer older videos, unlock the portable vault and choose **Import local gallery**. Enter your local PIN. OCEAN copies and verifies the videos, keeping the originals. Repeat imports create duplicates. Check the copies before removing originals.
- For new videos, open **⋮ → Move to private gallery** in Library. Check the destination on the confirmation screen. OCEAN verifies the encrypted copy before removing the original. **Copy to private gallery** leaves the public file visible.

**After reinstalling**, choose **Open existing vault**, grant access to the same folder and enter the passphrase. Keep the entire folder together, including **ocean-v1.key** and every **.vault** file. Do not rename the files. Back up the folder separately. Losing the key file or forgetting the passphrase can permanently prevent recovery. Use a writable location that supports random access. The tested location was local shared storage on Android 15.

**Enable biometric unlock** is optional on compatible devices. Android authenticates you and authorizes a device-bound key. OCEAN receives no fingerprint image. After reinstalling or changing biometric enrollment, use your passphrase or local PIN and enable biometrics again. Any strong biometric enrolled on that device may authorize access.

Titles and video data use Google Tink streaming encryption. Private videos have no thumbnail previews. Unlock to play, export a visible copy or delete. Lock manually or leave the gallery to lock it. It also locks after two minutes of inactivity when playback is stopped. Encrypted file sizes and counts are visible. Moving files cannot erase backups, browsing history, old external thumbnails or notification history. A compromised device may expose unlocked videos.

## Block ads and trackers

Tap the **shield beside the address bar** and switch **Block ads on this site** off if a page refuses to load. OCEAN remembers the hostname and reloads the page. Tap the shield again to restore protection. A teal check means on. An amber slash means off. Third-party cookies stay disabled.

Choose **Protection dashboard** or open **⋮ → Ads and trackers** for a session-only pause, global controls, list updates and blocked request counts by site and source. Counts cover the last 50 sites with blocked requests in this app process. Clear them at any time. Permanent site exceptions are saved separately on your device.

OCEAN includes [EasyList and EasyPrivacy](https://easylist.to/) and checks for replacements over HTTPS when the browser is active and filtering is on. Downloads use the default connection and can use mobile data. Disable **Update every four days** for manual updates. Failed updates leave the last valid rules available. Matching takes place locally. No page addresses or dashboard statistics are sent to the list provider.

OCEAN supports unconditional whole-domain rules and exceptions, including subdomains. It also understands simple host/path prefixes and class or ID hiding rules for one or more sites, plus a limited set of data-attribute selectors. It skips complex syntax and resource-specific rules. Normal tabs can block automatic cross-site navigation after page load. This can affect sign-ins. OCEAN also has built-in domain rules, common ad-slot hiding and pop-up restrictions. Site-specific rules hide some pinned promotions, external recommendations and player links. Hiding an element may leave its network requests intact. Some ads may remain. The lists are by [The EasyList authors](https://easylist.to/) under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). See [notices](licenses/THIRD_PARTY_NOTICES.txt).

## Network behavior

OCEAN follows Android’s default connection. When upgrading from earlier versions, previous in-app connection requirements no longer apply. By default, pending downloads may resume over Wi-Fi or mobile data. Set any required traffic restrictions in Android before installing.

## Player selection

Choose **Settings → Default player** to see compatible apps with their icons and names. Pick an app or OCEAN, or choose on next playback. The first choice is saved for future downloads. External players are installed separately.

## Updates

Use **Settings → App updates** to toggle **Check at launch** or select **Check now**. Checks use Android’s default network to read GitHub release metadata. When a newer version is available, **View on GitHub** opens the release in another app using that app’s network settings. OCEAN does not download or install updates.

## Permissions and privacy

- Internet and network state support browsing, downloads and release checks. The default search engine is DuckDuckGo.
- Notifications show progress, pause, resume, cancel and a playback shortcut. Android notification visibility settings apply. Boot permission supports Android’s persisted download job.
- WebView can retain site cookies and cache. Pending transfers store links and resume information locally. Links can contain private tokens. Downloaded media is visible through Android’s shared storage.
- Report issues with Android version, WebView version and steps to reproduce. Remove private URLs, cookies and identifiers before posting.

## Distribution and licenses

This repository distributes the signed base APK and its documentation. No open-source license is granted for OCEAN’s original code. Bundled libraries retain their own terms. See [third-party notices](licenses/THIRD_PARTY_NOTICES.txt), [Apache License 2.0](licenses/Apache-2.0.txt) and [Boost Software License 1.0](licenses/Boost-1.0.txt), also available in Settings. External apps and services are separate projects.
