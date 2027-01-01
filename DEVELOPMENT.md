# OCEAN 1.4.0 release checks

The stable download remains on [Releases](https://github.com/RRSlider/OCEAN/releases/latest). OCEAN 0.7.0 uses a single browser and downloader. No separate browser is required.

## Checks for 1.4.0

The signed APK was installed on a Moto G7 Power running Android 15. The physical display remained off.

- On a verified Japanese VPN connection, two live pages returned the expected five choices (144p, 240p, 480p, 720p and 1080p) and a single 720p choice. The five-choice case included estimates and recovered the list after the test removed the master playlist from observations. The single stream had no size estimate. No site video was queued or saved. Playback time did not advance while asleep, so these were detection and picker checks.
- Checked visible promotion links, remaining same-site cards, custom host blocking, cosmetic rules and rejection of invalid filters. A local WebView fixture exposed direct and playlist sources in an open shadow root.
- Verified the Library menu offered folder selection, multi-selection supported two tiles, and the local player played a generated silent 25-second clip on a virtual surface. A simulated vertical swipe advanced the queue. Removed the clip after testing. Android reported picture-in-picture capability but did not enter PiP with the phone asleep. The floating window remains unverified.
- Navigation, playlist parsing, rate limiting and backup parser checks passed. The UI has not had a screen-on visual review. No real download or end-to-end duplicate test was run in this release.

## Checks for 1.3.0

Screen-off checks on Android 15 covered deferred tabs, desktop mode by hostname, an in-memory bookmark backup round trip and rejection of non-HTTPS links. A separate test copy exercised private tab creation, switching, closure and secure window flags. Those UI checks used a single test process and did not validate process cleanup or forensic erasure. The signed app uses its dedicated private process. System file picker interaction was not tested.

## Checks for 1.2.1

The Moto passed the navigation checks, a local HLS range fixture (2,000 input bytes), unsupported playlist rejection, size and ETA calculations, and simulated rate limiting. Android reported Wi-Fi on the active VPN. No media file was downloaded. Live server failures, switching to cellular and sustained transfer speeds have not been tested in this build.

## Checks for 1.2.0

Ran the Java regression suite and installed the signed build over 1.1.1 on a Moto G7 Power. With the screen off, instrumentation exercised long-press tab creation, all four destinations, collapsed Library search and the anchored download sheet, including handle retention after content replacement. No transfer started. Visual appearance and physical gestures have not been assessed on the display.

## Checks for 1.1.1

- Tested two playback pages on a Moto G7 Power with a verified Japan VPN exit. The test used normal playback and playlist inspection. No videos were saved.
- The first picker showed 144p, 240p, 480p, 720p and 1080p. The repeat test removed the master playlist from observations and cleared resource timing entries. The picker recovered all five choices from one rendition.
- The second player reported a single 720p level. The picker matched the displayed video height.
- Checked visible promotion links before and after filtering. External recommendation cards disappeared while same-site cards remained. These checks cover the observed layouts only.

## Checks for 1.1.0

Tested on a Moto G7 Power running Android 15 through a Japanese VPN endpoint.

- Two full HLS downloads ran concurrently before the final filter changes. The first saved 1080p AV1 and AAC in MP4 (869,307,873 bytes). The second repackaged 720p H.264 and AAC from MPEG-TS into MP4 (457,294,373 bytes). Packet timestamps covered both hour-long recordings. This checks continuity, not subjective playback quality.
- With the final APK, both players started and the first, middle and last media samples downloaded. One player exposed five qualities from 144p to 1080p on the last run. Earlier runs sometimes exposed only a subset.
- The final build recognized both files and their tracks in Completed. The stream parser accepted a byte-range fixture and rejected encrypted, live and gap fixtures.
- A separate browser profile reproduced a 30-second pre-roll and four visible advertising frames. With updated filtering the main video played instead and the other page retained only its player frame. Site promotions may remain.
- Public one-minute DASH and HLS samples with separate audio produced MP4 files with both tracks. Subtitle and MOV detection were checked separately.
- Four signed-out Instagram posts exposed one matching 720p file each. Signed-in quality availability was not tested.
- The installed APK matched the release candidate byte for byte. The signing certificate matched 1.0.4.

## Checks for 1.0.4

508 existing checks and 12 new stream checks passed. The signed APK matched the installed Moto build byte for byte. Alignment and signature verification passed with the same signing certificate as 1.0.3.

Two concurrent background transfers finished on a Moto G7 Power over a Japanese VPN connection. Both appeared in Completed. Packet timestamps confirmed that video and audio durations matched each playlist to within a second.

| Format | Video and audio | Parts | Duration | Bytes |
| --- | --- | ---: | ---: | ---: |
| Fragmented MP4 | 720p AV1 and AAC | 934 | 1:02:10 | 315,021,139 |
| MPEG-TS | 720p H.264 and AAC | 372 | 1:01:51 | 480,469,344 |

These tests covered two supported sources. They do not establish compatibility with every HLS player or Android decoder.

## Checks for 1.0.3

508 local checks passed. The signed APK matched the Moto installation and passed alignment and signature checks with the same certificate as 1.0.2.

On a signed-out Moto G7 Power using a Japanese VPN connection, Quick preview returned six videos. The combined scan found twelve distinct videos including the original six. Instagram prompted for sign-in or its app. No videos were queued. A controlled test returned 52 unique results across five overlapping sets. Selections persisted across three result pages. Signed-in scanning and complete account coverage remain unverified.

## Checks for 1.0.2

505 local checks passed. The 1.0.2 downloader resumed a paused 20 MB transfer at byte 102524 with HTTP 206 and matched the original SHA-256. Verified the signed APK, alignment and signing certificate continuity. On a Moto G7 Power with Android 15, Highlights sampled eight positions in a local clip and looped after about 8.35 seconds of observation. Actual positions depend on available keyframes. Switching back restored continuous playback. Detection found both direct formats on the MDN example. A controlled WebView fixture exposed lazy-loaded media in an open shadow root, nested structured video metadata and 720p and 1080p variants for a single post. Four live public Instagram embeds each offered only one direct file matching a previously tested 720p download.

### Download timing

The 1.0.2 transfer code was timed before the final preview-only change. Tests used the same phone and Japanese VPN connection, alternating which app went first. Each time runs from the final save tap to observing the complete file, excluding page load and picker time. Both apps saved all five files with matching SHA-256 hashes.

| Nominal sample | OCEAN | Video Downloader 2.8.0 |
| --- | ---: | ---: |
| 1 MB | 2.09 s | 4.54 s |
| 2 MB | 2.60 s | 4.03 s |
| 5 MB | 4.96 s | 4.13 s |
| 10 MB | 7.56 s | 6.17 s |
| 20 MB, background | 11.61 s | 11.08 s |

One run per size. Caching, server load and VPN variability can affect the results. The difference does not establish a sustained speed advantage.

## Checks for 1.0.1

505 local checks passed. The APK passed signature and alignment checks and used the same certificate as 1.0.0. The installed APK matched the release file byte for byte.

Moto G7 Power, Android 15, Japanese VPN connection. Tests covered six sort orders, persistence across tabs, reopening the MDN source page from a saved WebM, muted previews in all three layouts and player release in the background. Playback position advanced continuously across 15 samples taken about 400 ms apart on one local clip. A file copied in from outside OCEAN did not appear under Android’s default storage access.

## Checks for 1.0.0

The signed APK passed 494 local checks, APK signature verification and ZIP alignment. The signing certificate matched 0.9.3. The phone received an in-place update. The update comparison recognized 1.0.0 as newer than 0.9.3.

On a Moto G7 Power with Android 15, instrumentation checked the two-column default, three columns, List, Feed, filename search, empty results, pull-to-refresh and settings persistence across a process restart. The preview test observed moving frames, sampling at multiple points, rotation between visible tiles and handing playback over to a new video after scrolling. Long-press mode and disabled previews also passed.

Opening a file menu or the locked private gallery stopped the preview. Backgrounding released the player. A normal tap opened the player picker. The test did not choose a new default player. Tests used four local portrait videos. They do not establish performance on every device, library size or codec. Play Protect classification was not verified.

## Checks for 0.9.3

494 local checks passed. Moto G7 Power tests on Android 15 used a Japanese VPN connection. The embedded MDN HTML video demo exposed MP4 and WebM in OCEAN. Both transfers wrote data concurrently. The queued third file started when the first slot opened. The WebM matched the same file downloaded using another Android downloader, byte for byte. The comparison covered file integrity. Transfer speed was not benchmarked.

Separate tests covered queue reordering and removal, duplicate suppression, cancelling one transfer, and pausing another while its neighbor finished. The paused transfer resumed via HTTP 206 at its saved offset. A fixture checked lazy sources, Open Graph and structured data against ads, cleartext links, playlist and byte-range exclusions.

Two public profile previews each listed six videos. Two selected posts from one profile downloaded concurrently and decoded on the phone with audio. Repeating the selection skipped both. Private content, a full profile archive and all possible site layouts were outside the test.

## Checks for 0.9.2

478 local checks passed. On a Moto G7 Power with Android 15, an isolated OCEAN installation used the same compiled DEX code as the signed release. The tester enabled fingerprint unlock, locked the gallery and unlocked it with a second touch. Cancelling another prompt kept it locked.

The test moved a disposable MP4 into a portable vault in shared Documents storage and uninstalled the isolated app. The encrypted video and key file retained identical SHA-256 hashes. After reinstalling, the tester granted folder access again. OCEAN rejected a wrong passphrase and restored the original title and all 1,128,375 video bytes using the correct passphrase. Biometric authorization did not persist across reinstall.

Further checks covered playback after recovery, importing a local PIN gallery, byte-for-byte export, deleting the portable copy and reopening the intact local original. The regular installation was upgraded in place. Other document providers and cross-device recovery were not tested.

## Checks for 0.9.1

478 local checks passed. On a Moto G7 Power running Android 15, the signed build passed PIN mismatch and wrong PIN checks, unlock, explicit lock, background lock, the inactivity callback and the secure window flag check. The test used a disposable MP4 and temporary gallery. It checked that a move removed the sample from Completed, a copy preserved the original, the encrypted file did not contain the title in plaintext and a missing input did not leave a partial import.

Additional checks covered reading across encrypted segments, rejecting a modified segment, playback progress, byte-for-byte public export and permanent deletion. Tests ran with the physical display off. They did not assess visual layout, wait out the full timeout or cover every storage provider. The private gallery uses a PIN. No biometric enrollment is needed.

## Checks for 0.9.0

478 local checks passed. On a Moto G7 Power running Android 15, two queued sample downloads each finished at 1,128,375 bytes. Tested preview capture, closing a live tab, restoring normal tabs, dark page styling, the site switch and the dashboard. Both live pages exposed a title, blocked 20 requests each and reached video ready state 4. Counts vary by visit. These were player readiness checks, not complete playback or download tests for those pages.

Device checks during development covered a separate private WebView profile, a private test cookie absent from normal browsing, selecting a writable folder, custom filename cleanup, resuming from a notification, the completion Play action, and rescanning after moving or deleting a file. No cellular, exhaustive site compatibility or independent Play Protect test was performed.

## Checks for 0.8.0

Passed 465 local checks. The signed APK on a Moto G7 Power running Android 15 passed site toggle, site isolation, dashboard, clear-count and filter refresh checks. On two live pages via Japan, the browser blocked 20 and 19 requests respectively. Both HTML video elements reported ready state 4 with a source and no media error. Counts change between visits. These checks do not establish full playback, downloads or compatibility with every anti-adblock page.

## Checks for 0.7.9

Passed 452 local checks including domain matching, search, title privacy and transfer diagnostics. The signed APK passed on-device smoke tests on a Moto G7 Power running Android 15. A separate instrumented build tested two live pages over Japan. Both reached video ready state 4. The updated filter blocked 18 requests per page in this run. The earlier runs blocked one and two. Third-party advertising varies between visits. No full video download or Play Protect verdict was tested.

## Checks for 0.7.8

Tested the icon picker on a Moto G7 Power with Gallery, mpv, VLC Nightly and OCEAN. All 142 local checks passed.

## Checks for 0.7.7

Upgraded 0.7.6 in place on a Moto G7 Power running Android 15. Checked the simplified Settings screen, saved the MDN flower sample, confirmed the 1,128,375-byte file appeared in Completed, verified H.264 video at 960 × 540 with AAC audio and removed the test file using Delete. The installed APK matched the release APK byte for byte.

142 local checks passed across download labels, filtering, range requests, save requests and saved quality detection. This release follows Android’s default network. Cellular handoff and independent Play Protect assessment were not tested.

## Checks for 0.7.5

The Moto G7 Power passed 25 offline checks. Another 142 local checks covered download messages, quality matching, filters, save requests and range handling. An offline test app exercised the main screens, tabs, bookmarks, settings and quality picker with sample content. The paused quality was marked and its download action disabled. The picker now exits safely if its page address disappears. The earlier notes below describe checks at each development stage. Live network behavior, TalkBack navigation and large-font layout were outside this visual pass.

## Checks for 0.7.4

An offline test app on a Moto G7 Power passed 25 checks covering player discovery, selection, read-only file access, reset, history, deletion, pause, checkpoint restoration and cancellation. The worker was started directly after verifying job registration. Automatic scheduling, playback handoff and visual layout remain unverified. The display remained off.

The updater passed 13 release URL and version tests. The APK signature and alignment were verified. The manifest no longer requests package installation. The Play Protect classification remains unverified.

## Checks for 0.7.3

- The quality selector passed 95 controlled checks across 360p, 480p, 720p, 1080p and 1440p. A live 720p selection reported a 722-pixel height. The first media document timed out. A retry passed verification and started an HTTP 206 MP4 transfer.
- An isolated phone test decoded the page preview and confirmed the same image was cached for Progress. The full transfer and Completed image were still pending at publication.
- All 11 Android bookmark storage and URL checks passed, along with 10 range checks, 11 filtering checks and file recognition checks. The screen stayed off for these tests. Tab and bookmark layouts and interactions still need visual verification.
- Completed distinguishes unknown file sizes from zero-byte files. Five Android cursor checks passed.

## Thumbnail checks for 0.7.2

A screen-off Moto G7 Power test used a local WebView fixture with a red poster, blue social preview and black opening frame. The picker selected red first and blue after removing the poster. The black frame was rejected. Both pending and completed file extraction returned visible frames. This checks image selection in isolation. Live websites and visual layout were not tested.

## Thumbnail checks for 0.7.1

An isolated test app on a Moto G7 Power used a local sample with the display off. It extracted a 480×270 picker frame, a 320×180 pending frame and a 360×203 completed frame. Cache reuse and rejection of invalid image data passed. Visual layout remains unchecked.

## Previous release (0.7.0)

## What changed

- **Save from a video page** — OCEAN opens a selected embedded MP4 in a temporary media document. It checks the file against available duration and resolution information before starting the background transfer. The original page stays open. Closing the preparation dialog cancels the check.

- **Network transport** — Native file downloads use Android’s Chromium-based HttpEngine on Android 14 and newer. Each engine is bound to the network selected by OCEAN. Android 11–13 retain the previous HTTPS client. The system engine can have a different Chromium version from WebView. A working page player does not imply file download access.

- **Completed** opens saved and linked videos in your preferred Android video player. If you have several players and no default, Android offers a choice. Turn off **Settings → Downloads → Use phone player for saved videos** to use OCEAN instead.

- **Download** opens the OCEAN save window. The quality picker and progress view no longer launch or track another browser.
- **Play** on a detected MP4 uses the existing page player when available. OCEAN requests a preview frame from that player when browser permissions allow it. On direct MP4 links, Play opens the built-in Media3 player.
- **Save buffered video** becomes available for a fully cached MP4 in the Media3 player. The temporary cache holds up to 512 MiB. It cannot save arbitrary WebView buffers.
- **Settings → Ads and trackers** controls a built-in domain list, common ad placeholders and new windows. Allow a specific site if filtering affects a player or sign-in. The list is limited and does not cover every ad.
- **Server refusals** are reported separately for pages and downloads. The player stops retrying HTTP 401 and 403 responses.

## Verification

| Check | Result |
| --- | --- |
| Native MP4 transfer and buffered save | Both matched the MDN sample byte for byte |
| Existing page player | One media request for playback and thumbnail on the Android test fixture |
| Ad filtering | Fixture request blocked and placeholder hidden. Eleven host matching checks passed |
| Chromium transport on Android 15 | Full sample and HTTP 206 response from byte 65,536 matched independent SHA-256 checks. A separate restricted media request returned HTTP 403 and produced no file. |
| Download integrity | Ten range checks passed. MP4, WebM and MKV recognized. HTML rejected |
| Standalone MP4 document | Verified a 720p transfer against an independent copy by SHA-256. Rechecked the integrated preparation step against the file length and first 32 KiB. Playback alone does not guarantee a download. |
| Broader compatibility | Needs more testing on different devices and WebView versions |

## Reproduce the checks

1. In Settings, try the MDN video. Tap Play, wait for the buffer to fill, save, and check Completed.
2. On a page you control with a direct MP4, check that the arrow opens the picker. Play should use the current video. Save should show progress in OCEAN.
3. Compare playback with filtering on and with a site exception. Check that the exception applies only to that host.
4. On a controlled endpoint that returns HTTP 403, confirm that OCEAN reports the refusal and leaves no partial file in Completed.

When reporting an issue, include the Android and WebView versions, the action that failed, and the displayed status. Keep session cookies, private links and signed media URLs out of reports.

## Development checks after 0.7.2

Completed now shows “Size unknown” when a provider omits the file size, returns null or reports a negative value. A real zero-byte file still displays zero. The development build compiled and all five Android cursor checks passed on a Moto G7 Power, including a large file size. Visual verification of the row text is pending. The installed stable app was unchanged.

## Development checks after 0.7.4

An offline WebView fixture reproduced a hidden sign-in frame when its query string mentioned an ad domain. Removing the broad cosmetic selector restored the frame. Network filtering still matches ad and tracker hostnames. The build and 36 filter checks passed.

On the Moto with the screen off, the fixture compared filtering enabled, disabled, exempted and re-enabled. Ad visibility followed the selected setting. The sign-in form, local video readiness, adapted local quality check and download link remained available. Scripted pop-ups without a user gesture remained blocked in every mode. Visual layout, real authentication, user-initiated windows and end-to-end transfers were outside this check.

### Duplicate detection for rounded resolutions

Development now recognizes a saved video by its measured height and an explicit filename quality label within two pixels. This prevents a 722-pixel file labelled 720p from appearing available again in the quality picker. The build, 55 saved-quality checks, 36 filter checks, 10 range checks and file recognition checks passed locally. Visual confirmation of the Saved indicator and disabled download button is pending.

### Paused transfer labels

Both quality pickers now distinguish paused downloads from active ones. A paused copy still prevents duplicate downloads. Trying to save another file while paused directs you to Progress to resume or cancel. The development build, 10 label checks, 55 duplicate checks and 36 filter checks passed. Visual checks of the paused badge and tab at large font sizes remain pending.

### Accessible actions and tab controls

Custom text buttons now expose the Android button role and support keyboard focus. The selected section and active browser tab expose their selection state. Close buttons include the tab number and title. A screen-off Moto fixture verified the accessibility delegate’s button role and checked the detached view’s focus, click handling, label and state changes. The development build passed. Full accessibility tree inspection, TalkBack navigation and visual layout remain pending.

### Save video and tab changes

The download listener now ignores inactive tabs. A delayed duplicate check cannot reopen a previous page’s Save video dialog after navigation, switching tabs or choosing a newer video. The development build and eight request lifecycle checks passed, including two tabs with the same URL. Filter, duplicate and download label regression checks also passed. Visual testing during a live tab switch is pending.

### Download failure messages

Progress and notifications now distinguish sign-in requests, unavailable files, rate limits and server errors. The message area can grow with the text. Local checks covered 33 download label cases, 10 range cases, 55 saved-quality cases, 36 filter cases and eight save request cases. The build passed. Real server responses and visual wrapping remain unverified.
