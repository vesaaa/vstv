<div align="center">
    <h1>VsTV</h1>
    <p><strong>Tiny · Starts instantly · No ads</strong></p>
    <p>An <strong>all-in-one live TV</strong> app for TVs and set-top boxes · built for the remote and for touch</p>
<div align="center">

![GitHub repo size](https://img.shields.io/github/repo-size/vesaaa/vstv)
![GitHub Repo stars](https://img.shields.io/github/stars/vesaaa/vstv)
![GitHub all releases](https://img.shields.io/github/downloads/vesaaa/vstv/total)
<br>
🚀 <strong>Under 10 MB</strong> | ⚡ <strong>Opens in a second</strong> | 📺 <strong>4K / multicast / replay</strong> | 🤖 <strong>AI live subtitles</strong>
<br>
🏠 <a href="https://www.vstvapp.com/"><strong>Website</strong></a> | 🌐 <a href="README.md"><strong>简体中文</strong></a> | <strong>English</strong> | 💬 <a href="https://t.me/vsshare_chat"><strong>Telegram group</strong></a>
</div>
</div>

> [!TIP]
> **Year-end offer: VsTV for Apple, lifetime Pro for $2.99 (regular $4.99)**
>
> - One-time purchase, not a subscription. Works on iPhone, iPad, Mac and Apple TV with the same Apple Account.
> - Unlocks AI subtitles, replay, picture-in-picture, unlimited playlists, and sending playlists between phone and TV. The basics are free, and every new install gets a 7-day full trial.
> - **How to get it**: on iPhone, iPad or Mac, tap **[Buy with code VSTV299](https://apps.apple.com/redeem?ctx=offercodes&id=6837317396&code=VSTV299)**, or in the App Store tap your profile picture → "Redeem Gift Card or Code" and enter **`VSTV299`**. No need to buy again for Apple TV: sign in with the same account.
> - Limited to 500 redemptions. Download: [App Store](https://apps.apple.com/app/id6837317396). The Android app stays free.

**VsTV** lets you watch live channels on **smart TVs, set-top boxes, tablets and phones**: switching channels, multiple lines per channel, the program guide, replay, favorites, split screen, AI subtitles and more, all inside the app.

**VsTV does not include or provide any playlists or content.** After installing, add playlist addresses you are legally entitled to use.

> [!NOTE]
> **English interface**: from version 2.8.6, VsTV can show its interface in English. New installs follow the system language (Chinese if the system is Chinese, English otherwise). Change it any time on the TV in **Settings → Interface → Language**, or on a phone in **Settings → Appearance → Language**. Version 2.8.5 and earlier are Chinese only.
>
> The [user guide](https://github.com/vesaaa/vstv/blob/main/docs/README.md) and the Telegram group are in Chinese.

---

## ✨ What's new in 2.7

- **🎨 New settings screen**: menu on the left, content on the right, 9 categories at a glance (Playlist, Guide, Playback, Interface, Favorites & merging, AI subtitles, Network, Advanced, About). Move through the menu to preview each page, press Right to enter and Left to go back. Options that used to take several presses now open a list from the right side. All descriptions rewritten in plain language.
- **🏷️ Picture and sound badges**: under the channel name in the quick panel, a row of badges shows 4K / 1080p, HDR10 / HLG / Dolby Vision, 50 / 60 fps, Dolby Atmos, Audio Vivid, 5.1 / 7.1 channels and so on.
- **🤖 AI subtitles**: live translation of foreign-language programs into Chinese subtitles, using Alibaba Cloud Model Studio, Google Gemini or OpenAI, or tvgo running on your own mini PC for **local translation with no key and no cost**.
- **➕ Easier to add playlists**: Find automatically, Scan with phone, Enter address and Ask for help, all in one place. **Find automatically** locates tvgo and rtp2httpd on your network in seconds.
- **🤝 Ask for help / share playlists**: for relatives who can't add a playlist themselves, the TV shows a 4-digit number, and family members can send a playlist to it from their own VsTV.
- **🖼️ New logo**: new app icon and TV banner; themed icon that follows the system colors on Android 13 and later.

Full release notes: **[Releases](https://github.com/vesaaa/vstv/releases)**.

---

## 🌟 Highlights

- **🚀 Light and fast**: the regular APK is under 10 MB with no unnecessary libraries. Memory use is tuned for low-end boxes (such as the S905 series), so it starts fast, switches channels fast and stays smooth.
- **🛰️ Native multicast (carrier IPTV)**:
  - Plays `udp://` and `rtp://` multicast addresses directly, **no udpxy or other relay needed**. Connect the box to the IPTV network and 4K multicast streams just play.
  - Acquires the system multicast lock and enlarges the receive buffer automatically to reduce packet loss and artifacts.
- **🔗 Many playlists, automatic line switching**: add several playlists, and channels with the same name from different sources merge into multiple lines. If one line fails, VsTV tries the next and remembers the one that works.
- **👨‍👩‍👧‍👦 Favorites-only mode for elders and kids**: add frequently watched channels to Favorites, turn on "Favorites only", and only those channels show up and are switched through. No more "I can't find the channel".
- **⏲️ Replay and timeshift**: supports the common carrier `catchup` templates, up to **7 days** back. Seek, fast-forward and rewind in replay, and jump back to live with one press.
- **📺 Split screen**: side by side or a 2×2 grid, up to four live channels at once.
- **🔊 Dolby and Audio Vivid**: Dolby Digital / Dolby Digital Plus and audio passthrough; the Audio Vivid build also plays **Audio Vivid (AV3A)** sound.
- **🔐 Encrypted channels**: supports the common ClearKey-encrypted channels found in playlists, using the playlist's own request headers first.
- **🪟 Picture-in-picture**: keeps playing in a small window when you press Home or switch apps (on by default on phones and tablets).

---

## 🚀 Getting started

> The [user guide](https://github.com/vesaaa/vstv/blob/main/docs/README.md) (in Chinese) covers adding playlists, the guide and replay, favorites and merged channels, AI subtitles, FAQs and more.

1. Download the right APK from **[Releases](https://github.com/vesaaa/vstv/releases)** and install it on your TV or box (see "Download and install" below).
2. On first launch, "Add playlist" opens automatically. Pick one way:
   - **Find automatically**: finds tvgo (default port 16677) and rtp2httpd (default port 5140) on the same network; pick one and you're done. rtp2httpd needs a playlist set up in its own configuration first.
   - **Scan with phone**: scan the QR code on the TV with your phone, enter the playlist on the web page, and send it to the TV.
   - **Enter address**: type the playlist address with the remote.
   - **Ask for help**: the TV shows a 4-digit number; family or friends add the playlist for you from their own VsTV.
3. Choose a program guide in **Settings → Guide**: use a built-in template or enter your own XMLTV address.

To add more playlists later, go to **Settings → Playlist → Add playlist**.

---

## 🎮 Controls

| Action | Remote | Phone / tablet touch |
|------|--------|----------------|
| Change channel | Up / Down (or number keys to jump to a channel) | Swipe up / down |
| Switch line | Left / Right | Swipe left / right (seek in replay) |
| Open the channel list | OK | Tap |
| Open the quick menu | Menu, or hold Down | Double-tap |
| Switch playlist quickly | Hold OK | Hold about 0.8 s |
| Back / close a panel | Back (Esc on a keyboard) | Back gesture |

Settings open from the **quick menu**. In settings, move up and down in the left menu, press Right to enter a page, press Left or Back to return to the menu, and press Back again on the menu to close settings.

---

## 🛠️ How to use the features

### 1. Carrier multicast (UDP / RTP)
1. Enter addresses like `udp://@239.x.x.x:xxxx` or `rtp://239.x.x.x:xxxx` in the playlist.
2. The TV or box must be on the IPTV network (usually the modem's IPTV port, or a VLAN set up on the router).
3. Nothing else to configure; VsTV handles multicast reception.

### 2. Merging playlists
1. Add several playlists (for example one for national channels and one for local ones).
2. Channels with the same name (such as "CCTV1") merge automatically and show as "Line 1 / 2 / 3…" in the channel list; switch with Left / Right.

### 3. Elder mode (Favorites only)
1. **Mark favorites**: in the channel list, hold OK on a channel to add it to Favorites.
2. **Turn it on**: go to **Settings → Favorites & merging** and turn on **"Favorites only"**.
3. **Result**: only favorite channels are shown, and Up / Down only switches among them.

### 4. Switching playlists quickly
While watching, **hold OK** (or hold about 0.8 s on touch) to see your saved playlists, and pick one to switch right away without opening settings. Hold a playlist in that list to share it with someone. The quick menu has the same "Switch playlist" entry.

### 5. Ask for help and share playlists
- **Ask for help**: in **Settings → Playlist → Add playlist → Ask for help**, the TV shows a 4-digit number.
- **Add a playlist for someone**: the helper holds a channel group or playlist in their own VsTV, chooses **"Share playlist"**, enters the 4-digit number, and once the other TV confirms, the playlist is added.

### 6. AI subtitles
Live translation of foreign-language programs into Chinese subtitles; Chinese programs can be subtitled too. **Subtitles are always in Chinese**; other target languages aren't available. Choose in **Settings → AI subtitles → Translation service**:

- **TVGO local translation (recommended, free)**: uses tvgo with AI translation turned on, running on your own mini PC or NAS. **No key, no cost**. Supports Mandarin, Cantonese, English, Japanese and Korean. Once you've added such a tvgo playlist, it can translate any channel; settings show its status (ready, downloading the model, not enabled, and so on).
- **Alibaba Cloud Model Studio**: detects the program language automatically; you need your own API key:
  1. Open **[Alibaba Cloud Model Studio](https://bailian.aliyun.com)**, activate the service, and **choose the China (Beijing) region** (international keys don't work).
  2. Create an **API key** and note the **workspace ID** (like `ws-xxxxxxxx`).
  3. Enter them in VsTV **Settings → AI subtitles**, or choose "Enter key on phone" and paste them on the web page after scanning.
  4. Alibaba Cloud charges by listening time; turn subtitles off when you're not watching foreign-language programs.
- **Google Gemini / OpenAI (ChatGPT)**: detect the program language automatically; you use your own API key, they charge by time, and your network must be able to reach them:
  - Create a Gemini key in **[Google AI Studio](https://aistudio.google.com)**. On the free tier, Google may use what is sent to improve its products.
  - Create an OpenAI key at **[platform.openai.com](https://platform.openai.com)** and add credit first. A ChatGPT subscription doesn't include API use.

To use it, open **quick menu → AI subtitles** while watching. It applies to the current channel only and turns off when you change channels.

Notes:
- With subtitles on, the picture runs a few seconds behind live ("Subtitle lead time", adjustable from 3 to 8 seconds) so subtitles line up with the sound.
- Subtitle size, position, style (short / long lines) and whether to show the original text as well can all be changed in settings. Subtitles take two lines at most; long sentences are shown in parts.
- Dolby audio can be translated on any device; Audio Vivid audio needs the Audio Vivid build.
- AI subtitles aren't available in split screen or for DASH / RTSP playlists yet.

### 7. Web settings
On the same network, open **`http://<TV IP>:1616`** in a phone or computer browser to change playlists, the guide and other settings; they're the same settings as on the TV. The exact address and a QR code are in **Settings → Network**.

---

## 📡 Supported playlists

Common live TV playlist formats:

- **Standard M3U playlists** (most common)
  - Typical structure: `#EXTM3U` + `#EXTINF` + stream address, with common extensions such as `catchup` replay templates and request headers.
  - Example: `http://example.com/live.m3u`
- **TVBox-style TXT playlists**
  - Supports the `group name,#genre#` + `channel name,address` structure.
  - Supports multiple lines per channel (`address1#address2`) and resolution suffixes (such as `address$1920×1080`; anything after `$` is ignored).
  - Example:
    - `News,#genre#`
    - `CCTV1,http://a.example/live1.m3u8#http://b.example/live1.m3u8`
- **tvgo**: a live TV service running on a mini PC or NAS. "Find automatically" finds it in one step, and with AI translation turned on it also provides free local AI subtitles.
- **rtp2httpd playlists**
  - Enter the playlist address rtp2httpd outputs (such as `http://192.168.1.1:5140/playlist.m3u`), or find it with "Find automatically".
  - Relative paths in the list (such as `/rtp/...`) are completed into full addresses automatically.

### Streaming protocols

The player is built on **Media3 (ExoPlayer)** and detects the protocol from each channel's address. If the server returns a different format than expected, VsTV retries another way automatically.

| Protocol | Typical address | Notes |
|------|-------------|------|
| **UDP / RTP** | `udp://`, `rtp://` | Native multicast, no relay needed |
| **HLS** | `.m3u8` | Most common for IPTV; multiple audio tracks can be switched |
| **DASH** | `.mpd` | MPEG-DASH |
| **Smooth Streaming** | `.ism`, `Manifest` | Microsoft Smooth Streaming |
| **RTSP** | `rtsp://` | Including carrier RTSP replay / on-demand |
| **Single files** | `.mp4`, `.mkv`, etc. | Progressive playback |

**Decoding**: includes [mediax](https://github.com/vesaaa/mediax) (FFmpeg-based software decoding). When hardware decoding isn't available, software decoding takes over, improving compatibility with H.265 / HEVC and other sources across devices. The Audio Vivid build also includes AV3A (Audio Vivid) software decoding. Whether something plays still depends on the source's codec and the device's power.

---

## ✅ Features

- [x] Up / Down channel switching, number keys, reversible direction
- [x] Program guide, with automatic fallback across several guide addresses
- [x] Replay / timeshift with seeking, fast-forward and rewind
- [x] Multiple playlists and lines, automatic switching when a line fails
- [x] Find playlists on your network (tvgo, rtp2httpd), add with your phone, ask for help, share playlists
- [x] Favorites and "Favorites only" elder mode
- [x] Split screen (side by side / 2×2 grid)
- [x] Picture-in-picture
- [x] AI subtitles (TVGO local translation / Alibaba Cloud Model Studio / Google Gemini / OpenAI)
- [x] Picture and sound badges, detailed "Decoding & stream" info
- [x] Dolby audio, audio passthrough, Audio Vivid (AV3A, Audio Vivid build)
- [x] Multiple audio tracks
- [x] Adjustable aspect ratio and interface size
- [x] Proxy
- [x] Web settings in the browser (`http://<device IP>:1616`)
- [x] In-app update check (picks the matching APK automatically)
- [x] Start at boot (depends on the system)
- [x] Subtitles: WebVTT, SRT, DVB, PGS, CEA-608
- [x] Chinese and English interface (from 2.8.6)
- [ ] ASS / SSA subtitles (not supported yet)

---

## 📦 Download and install

Download APKs from **[Releases](https://github.com/vesaaa/vstv/releases)**. Each release has **four** APKs; pick the one for your device:

| File | Use it for |
|------|----------|
| **`vstv-<version>-arm.apk`** | **The default choice** for most TVs, boxes and phones (ARM devices). Shows as **VsTV** on the home screen. |
| **`vstv-<version>-arm-av3a.apk`** | **Audio Vivid build**: the `arm` build plus Audio Vivid (AV3A) software decoding, larger in size. Install it if you need Audio Vivid channels; it can be installed over the `arm` build. |
| **`vstv-<version>-x86_64.apk`** | **x86_64** devices (such as some Android emulators on PCs); no Audio Vivid decoding. |
| **`vstv-<version>-HarmonyOS.apk`** | For **Huawei Vision** smart screens and other devices that need a different package name. Shows as **Z视介** on the home screen. Its data is separate from the regular build; don't mix update packages. |

Beta versions (tags ending in `-betaN`) only come as the `arm-av3a` APK.

**In-app updates**: check for updates in **Settings → About**. VsTV downloads the APK that matches the build type and device architecture you have installed (if you have the Audio Vivid build, it only updates to the Audio Vivid build).

---

## 📱 Requirements

- **Devices**: common TV and box brands (TCL, Hisense, Coocaa, Xiaomi, Huawei Vision, Honor and others), plus Android phones and tablets; some HarmonyOS devices run it through the Android compatibility layer.
- **System**: Android 5 or later; actual playback depends on the device's decoders and the source.
- **No Google services needed**: install the APK from a USB drive, remote push, the web, or a file manager.

### Good to know

- Plain **http** addresses are supported, so common IPTV and guide links work.
- The web settings page uses **port 1616** and loads from public CDNs (such as jsDelivr), so the network must be able to reach them.
- On Android 8 and later, allow this app to **install unknown apps** in system settings, or in-app updates may do nothing.
- **Start at boot** relies on a system broadcast; some brands also require allowing auto-start / background running in system settings.

---

## 💬 Community and feedback

Join the **[Telegram group](https://t.me/vsshare_chat)** (mostly Chinese-speaking) for questions, suggestions and bug reports.

---

## Disclaimer

1. **VsTV** (repository **vstv**) is provided **"as is"** as a general-purpose player. The authors and contributors are **not liable** for any direct, indirect, incidental or consequential damages arising from its use, including but not limited to device failure, data loss, data charges, service interruption, or disputes over content compliance.
2. The app **does not include, provide or distribute any playlists or content**; users must import and use only addresses they are legally entitled to use.
3. Content comes from third-party addresses configured by the user. The app **does not control, review, host, cache or redistribute** that content; it only plays it locally.
4. Users are responsible for making sure their playlist addresses, content and use comply with local laws and terms of service, and bear all risks and liability that result.
5. This disclaimer does not exclude liability that cannot be excluded by law. If you do not agree, **do not use** this software.

---

## Acknowledgments

- The **maintainers of the public guide data sources** used by the built-in optional guide templates.
- [mytv-android](https://github.com/sakana164/mytv-android) and contributors
- [my-tv](https://github.com/lizongying/my-tv) and its [reference design](https://github.com/lizongying/my-tv/issues/594)
- [Media3 / ExoPlayer](https://github.com/androidx/media), [Jellyfin FFmpeg extension](https://github.com/jellyfin/jellyfin-androidx-media)

VsTV is maintained independently and has no upstream / downstream or automatic sync relationship with these projects; they're listed here with thanks.
