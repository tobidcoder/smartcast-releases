# SmartCast

SmartCast is free church presentation software for sermons, worship, and livestreams. It listens on your computer, finds Scripture or song lyrics, and gets them ready for the screen. You can also present your own slides, documents, pictures, video, and audio.

[GitHub Releases](https://github.com/tobidcoder/smartcast-releases/releases) · [System requirements](#system-requirements) · [Features](#features) · [Get started](#get-started) · [Screenshots](#see-it-in-use) · [Donate](#donate)

![SmartCast showing a spoken Scripture reference in Preview and Live](images/01-ai-listening-detects-reference.jpg)

## System requirements

| Platform | Installer | Operating system and hardware |
| --- | --- | --- |
| **Mac** | Apple silicon `.dmg` (ARM64) | **macOS 14 Sonoma or later** for all features. Apple silicon includes the M1 MacBook Air, 13-inch MacBook Pro, and Mac mini from 2020, the 24-inch iMac from 2021, Mac Studio from 2022, and Apple silicon Mac Pro from 2023. Newer Apple silicon models also qualify by architecture. |
| **Windows 11** | `.exe` (x64) | **Windows 11 x64** on an Intel or AMD PC. Voice listening needs **AVX2, FMA, and F16C**. Intel Core i5‑11400 and AMD Ryzen 5 5600 are examples. |
| **Windows 10** | Same x64 installer | Electron supports Windows 10 x64. A complete SmartCast installation and service have yet to be verified on a physical Windows 10 or 11 PC. Microsoft ended standard Windows 10 support on October 14, 2025. |

Check **Apple menu → About This Mac** or **Windows Settings → System → About** for your chip and version. Intel Mac, 32-bit Windows, Windows ARM64, and Linux builds are unavailable.

The macOS 14 requirement comes from SmartCast’s local paraphrase engine. Its Windows counterpart uses the Microsoft Visual C++ v14 x64 runtime. Desktop smoke tests ran on Apple silicon with macOS 15.3. These requirements describe the current installer configuration. [Apple silicon models](https://support.apple.com/en-us/116943) · [Electron platform support](https://github.com/electron/electron#platform-support) · [Microsoft x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/) · [Windows 10 lifecycle](https://support.microsoft.com/en-gb/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)

## Features

| Feature | What you can do |
| --- | --- |
| **Scripture from speech** | Say “John three sixteen,” announce a reference across several pauses, or read part of a verse. SmartCast can use the languages your church selects to interpret mixed-language reference cues. Say “next verse” or “stay on this verse” to control reading follow. |
| **Search and Bible library** | Search by reference, translation name, keywords, or a few remembered words. Browse a whole chapter, highlight the active verse, or show up to three translations together. The installer includes public-domain Bibles such as KJV, ASV, and BSB, with French, Spanish, German, and Brazilian Portuguese starters. The 69 English catalog entries include editions and revisions. Each entry shows whether it is bundled, downloadable, or needs an authorized import. |
| **Worship songs** | Use bundled public-domain hymns, add lyrics by hand, import TXT, DOCX, LRC, or ChordPro files, or transfer a SmartCast song collection. Turn on song following to move through verses and choruses. Unrelated speech leaves the current slide in place. |
| **Present** | Search local files and preview PDFs, PowerPoint `.pptx`, Word `.docx`, text, pictures, and videos. Play audio in the Present workspace. Optional LibreOffice conversion helps preserve Office layouts. |
| **Operator controls** | Choose **Auto**, **Semi-auto**, or **Manual**. Use **Preview** and **Take live**, adjust font and size, highlight words, and move between slides or verse parts. **Black** blanks the screen. **Clear** removes the content and keeps the selected theme visible. |
| **Queue, History, and Run Order** | Drag queued verses or choose a numbered position. Recall material that went live from History. Build a separate service plan, advance through it, count down for speakers, and show timed alerts. |
| **Screens and streams** | Send different views to the congregation, stage, livestream, or vertical display. Choose a theme per output, with animated backgrounds, your own images or videos, and safe-zone guides. |
| **TV and phone** | Open a dedicated TV view by link or QR code, cast its tab in Chrome with Google Cast, or use a wireless display. The TV view uses the selected output’s theme and supported animations. Audience presentations carry a small SmartCast credit at the bottom right. Pair a phone on the same network to control the presentation. |
| **OBS, vMix, and NDI** | Use local browser sources for your stream, or text, JSON, and XML feeds for other integrations. Optional NDI uses the native library on supported machines. |
| **Church setup and support** | Set your country, primary and additional church languages, contact details, and default Bible. Back up or restore your setup. Hosted builds can verify emails, issue licence keys, sync community songs, receive bug reports, and collect opt-in usage and crash counts. |

### Languages and listening

Choose a built-in microphone, an audio interface, or a sound-desk feed in **Settings → Listening**. Both English and multilingual speech models are included. Use the selected church languages or choose a speech language directly. Reference parsing includes English, Spanish, French, Portuguese, German, Yoruba, Hausa, Swahili, Hindi, and Tamil, with typed Igbo references. Speech recognition accuracy varies by language and audio source. The operator interface offers English, Spanish, French, Portuguese, and Nigerian Pidgin, with English fallback.

Licensed editions such as NKJV or The Message can be used with an authorized file. Installed translations are available offline. The bundled song library uses public-domain Open Hymnal selections. [Open Hymnal copying terms](https://openhymnal.org/copying.html)

## Get started

1. Get the installer for your computer when it is published. Current packaging produces unsigned installers, so macOS or Windows may ask you to confirm the install. [SmartCast releases](https://github.com/tobidcoder/smartcast-releases/releases)
2. Complete the church profile and choose the languages used at your services. In a build connected to Fless, confirm the church email, copy the key if needed, and select **Activate**. A distinct church contact can confirm their own address to receive the key. A build configured for local setup shows a key for that computer.
3. Choose your input in **Settings → Listening**. Say “John three sixteen” and look for it in **Scriptures**.
4. Choose **Semi-auto** to review suggestions before they go live, or **Auto** to let confident matches go live. **Manual** leaves presentation to you. Review **Preview** and select **Take live**.
5. Open **Outputs** and assign your projector, stage, and livestream views.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| **Enter** | Activate the focused control. Focus **Take live** to put Preview on screen. |
| **← / →** | Previous or next live verse part or slide. |
| **↑ / ↓** | Step through Preview in Scriptures, Songs, or Present. |
| **B** or **Alt+B** | Black screen. |
| **C** or **Esc** | Clear content. |
| **Ctrl+K / Cmd+K** | Open Scripture search. |

### Connect another screen

- **Projector or monitor.** Connect by HDMI, DisplayPort, or USB-C. Extend the desktop and choose the display under **Outputs**.
- **TV browser.** Go to **Outputs → Connect a device → Smart TV**. Open the link or QR code for the chosen output. Join the same network as the SmartCast computer.
- **Google Cast or wireless display.** Open the dedicated SmartCast view in Chrome and cast that tab to a compatible receiver, or use AirPlay or Miracast from your computer.
- **OBS or vMix.** Copy the browser source URL for the livestream or vertical output. Enable **Send over NDI** on the output if you use an NDI receiver and your computer supports it.
- **Phone remote.** Scan the separate remote QR code to show or hide the current slide, step through content, or enter a Scripture reference.

### Find and share lyrics

Search online by title or paste a lyrics-page link. Search uses LRCLIB, Songs Archive, and African Gospel Lyrics. The app also links to other sources, including Genius and Tonality Music. Use lyrics your church has permission to display. In connected builds, turn on community sharing only for lyrics your church has permission to distribute.

## See it in use

These screenshots show the current desktop app with a sample church profile. The listening examples use replayed transcripts.

### Scripture and the operator workspace

![Long Scripture passage divided into readable parts](images/02-long-verse-divides-into-parts.jpg)

[Live and Preview font controls](images/03-font-size-controls-preview-and-live.jpg) · [Word highlighting](images/highlight-preview-and-live.jpg) · [Scripture search](images/23-search-version-and-glued-numbers.jpg) · [Live transcript and detections](images/detected-inner-scroll.jpg) · [Reorder the Scripture queue](images/29-reorder-scripture-queue.jpg) · [Bible library](images/15-bibles-translations.jpg) · [Microphone and input level](images/24-audio-source-quality-and-level.jpg)

### Songs, presentations, and service planning

![Song slide thumbnails with Preview and Live](images/25-songs-preview-and-live.jpg)

[Find a local file](images/04-files-search-your-computer.jpg) · [Preview a file](images/05-files-slides-preview-then-take-live.jpg) · [Present a PDF and play audio](images/06-pdf-slide-live-with-sound-player.jpg) · [History](images/07-history-everything-that-went-live.jpg) · [Song library](images/08-songs-library-and-slides.jpg) · [Run Order](images/11-run-order-service-plan.jpg) · [Speaker timer](images/12-speaker-timer.jpg) · [Alerts](images/13-alerts.jpg)

### Audience, stage, and livestream

![SmartCast output selection with main screen, livestream, and stage options](images/09-outputs-screens.jpg)

[Audience screen](images/16-audience-screen-output.jpg) · [Livestream lower third](images/17-livestream-lower-third-output.jpg) · [Stage monitor](images/18-stage-monitor-output.jpg) · [Themes and safe zones](images/10-themes-and-safe-zones.jpg) · [Phone remote](images/19-phone-remote.jpg) · [TV connection guide](images/20-connect-smart-tv-qr.jpg) · [NDI connection guide](images/22-connect-ndi-vmix-resolume.jpg)

### Church setup and support

[Church profile setup](images/26-church-setup.jpg) · [Choose church languages](images/28-church-languages.jpg) · [Listening and automation settings](images/14-settings-ai-and-church.jpg) · [Diagnostics and bug reports](images/27-diagnostics-and-support.jpg)

## Offline use, activation, and privacy

Listening, Scripture search, song following, and presentation run on the computer. TV browser views and the phone remote use the local network. Internet access is used for hosted activation and renewal, translation downloads, online lyrics, and optional community or support features.

Fless integration supports church and contact verification, 30-day signed offline leases, device check-ins, bug reports, and staff tools for usage, email status, and licence changes. It requires a configured deployment. Where the service is connected, **Settings → Diagnostics and support** lets you send a bug report and opt in to feature usage and crash counts. Sermon audio, transcripts, and screen content stay on the computer during usage reporting.

## Support and feedback

Report a reproducible problem with your SmartCast version, operating system, and the steps that led to it. Source code is available on request. [GitHub Issues](https://github.com/tobidcoder/smartcast-releases/issues)

## Donate

Use **Donate** in the app header to open the configured support link. SmartCast is free to use in your church, school, charity, or for personal use.

## Licence

SmartCast is source-available under the [PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0). For redistribution or commercial use, ask about a separate licence. Bible translations and song lyrics retain their own terms.

Made with love by Tobiloba Odejinmi for the Gospel.
