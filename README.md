## BYD Destroyer 05 Suite

Apps and [Morphe](https://morphe.software) patches made to work together on BYD Destroyer 05 (DiLink) head units without Google services:

**Apps**
- **[BYD Destroyer Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant)** — A Gemini voice assistant overlay using your own API key, with custom themes, wake word support, and hands-free car control.
- **[BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)** — Background service that reads live car data and **integrates climate control into BYD Destroyer Assistant's voice commands**. It also powers **real-time battery, fuel, and range estimates inside the patched Google Maps Automotive** EV/Hybrid planner and Car info live card.
- **[BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera)** — Pixel Camera-based app for taking photos, Night shots, videos, and time lapses for fun (not intended for continuous dashcam security recording), with HDR, 22 color palettes, and voice control via BYD Destroyer Assistant.

**Morphe Patches**
- **[Google Maps Automotive](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer)** — MicroG-RE & Android 10 support, EV/Hybrid battery & fuel planner, 3D vehicle icon, voice engine, Now playing & Car info live cards, and BYD Destroyer Assistant button integration.
- **[YouTube Music & Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer)** — Adds Now playing live card & lyrics support for the patched Google Maps Automotive, and BYD Destroyer Assistant autoplay integration for BYD head units.
- **[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer)** — MicroG-RE, Android 10, and USB drive support for Files by Google on DiLink head units.
- **[Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer)** — Runs Google's Files (DocumentsUI) on Android 10 BYD head units with internal storage, Downloads, SD card, and USB drive support.

---

# BYD Destroyer Assistant
A Gemini voice assistant that pops up over any screen, like the stock Gemini overlay, using your own free Gemini API
key. Made for Android 10+ devices **without Google services**. Tested on a BYD Destroyer 05 (DiLink 3.0, Android 10).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

| | Listening | Answered | File picker |
|---|---|---|---|
| **Neural** | <img src="docs/screenshots/neural_listening-12.webp" alt="Neural, listening"> | <img src="docs/screenshots/neural_answered-12.webp" alt="Neural, with an answer"> | <img src="docs/screenshots/neural_picker-12.webp" alt="Neural, file picker"> |
| **Material** | <img src="docs/screenshots/material_listening-12.webp" alt="Material, listening"> | <img src="docs/screenshots/material_answered-12.webp" alt="Material, with an answer"> | <img src="docs/screenshots/material_picker-12.webp" alt="Material, file picker"> |
| **Terminal<br>GLaDOS** | <img src="docs/screenshots/terminal_glados_listening-12.webp" alt="Terminal GLaDOS, listening"> | <img src="docs/screenshots/terminal_glados_answered-12.webp" alt="Terminal GLaDOS, with an answer"> | <img src="docs/screenshots/terminal_glados_picker-12.webp" alt="Terminal GLaDOS, file picker"> |
| **GLaDOS<br>light** | <img src="docs/screenshots/terminal_glados_light_listening-12.webp" alt="Terminal GLaDOS light, listening"> | <img src="docs/screenshots/terminal_glados_light_answered-12.webp" alt="Terminal GLaDOS light, with an answer"> | <img src="docs/screenshots/terminal_glados_light_picker-12.webp" alt="Terminal GLaDOS light, file picker"> |

<details>
<summary><b>More Terminal variants:</b> Phosphor green, Ice, CMD, PowerShell (with light versions)</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Phosphor green** | <img src="docs/screenshots/terminal_phosphor_listening-12.webp" alt="Phosphor green, listening"> | <img src="docs/screenshots/terminal_phosphor_answered-12.webp" alt="Phosphor green, with an answer"> | <img src="docs/screenshots/terminal_phosphor_picker-12.webp" alt="Phosphor green, file picker"> |
| **Phosphor green light** | <img src="docs/screenshots/terminal_phosphor_light_listening-12.webp" alt="Phosphor green light, listening"> | <img src="docs/screenshots/terminal_phosphor_light_answered-12.webp" alt="Phosphor green light, with an answer"> | <img src="docs/screenshots/terminal_phosphor_light_picker-12.webp" alt="Phosphor green light, file picker"> |
| **Ice** | <img src="docs/screenshots/terminal_ice_listening-12.webp" alt="Ice, listening"> | <img src="docs/screenshots/terminal_ice_answered-12.webp" alt="Ice, with an answer"> | <img src="docs/screenshots/terminal_ice_picker-12.webp" alt="Ice, file picker"> |
| **Ice light** | <img src="docs/screenshots/terminal_ice_light_listening-12.webp" alt="Ice light, listening"> | <img src="docs/screenshots/terminal_ice_light_answered-12.webp" alt="Ice light, with an answer"> | <img src="docs/screenshots/terminal_ice_light_picker-12.webp" alt="Ice light, file picker"> |
| **CMD** | <img src="docs/screenshots/terminal_mono_listening-12.webp" alt="CMD, listening"> | <img src="docs/screenshots/terminal_mono_answered-12.webp" alt="CMD, with an answer"> | <img src="docs/screenshots/terminal_mono_picker-12.webp" alt="CMD, file picker"> |
| **CMD light** | <img src="docs/screenshots/terminal_mono_light_listening-12.webp" alt="CMD light, listening"> | <img src="docs/screenshots/terminal_mono_light_answered-12.webp" alt="CMD light, with an answer"> | <img src="docs/screenshots/terminal_mono_light_picker-12.webp" alt="CMD light, file picker"> |
| **PowerShell** | <img src="docs/screenshots/terminal_shell_listening-12.webp" alt="PowerShell, listening"> | <img src="docs/screenshots/terminal_shell_answered-12.webp" alt="PowerShell, with an answer"> | <img src="docs/screenshots/terminal_shell_picker-12.webp" alt="PowerShell, file picker"> |
| **PowerShell light** | <img src="docs/screenshots/terminal_shell_light_listening-12.webp" alt="PowerShell light, listening"> | <img src="docs/screenshots/terminal_shell_light_answered-12.webp" alt="PowerShell light, with an answer"> | <img src="docs/screenshots/terminal_shell_light_picker-12.webp" alt="PowerShell light, file picker"> |

</details>

**Settings**, in Material, Neural and Terminal:

![Settings: Appearance and Bubble in three setups](docs/screenshots/appearance-12.webp)

## Features
- **Three looks:** **Neural**, **Material**, or **Terminal** (a clean window that acts like a real terminal and works with just a keyboard).
- **Classic & Expressive variants:** Neural and Material each offer **Classic** (original clean look) and **Expressive** (rotating iridescent gradient, breathing glow, and voice-reactive listening animations).
- **Themes & colors:** Automatic, Light, Dark, or AMOLED black (Classic), with 20 colors including **Nebula** (default), **Sapphire** (matches the app icon), vivid Red through Magenta, and Mono.
- **Terminal variants:** GLaDOS (pulsing amber eye), Phosphor (softened CRT scanlines), Ice (clean mainframe), CMD, and PowerShell — each with a light theme and a button-group picker in Settings.
- **Personality:** Default or GLaDOS.
- **Voice:** live words as you speak, spoken answers, automatic end-of-speech detection (on by default), and optional follow-up listening.
- **Glow** (optional): smooth moving inner edge rim and soft outer glow while listening or thinking.
- **Floating bubble (Minimize):** shrinks into a bubble with **independent Classic / Expressive animation** — seven shapes for Material and Neural (Cookie, Circle, Squircle, Sunny, Clover, Pill, Edge tab), four for Terminal. Drag onto the X to close.
- **App icon & logo:** centered EV Cyan-Sapphire star pair sized to stock Google app proportions, with matching Assistant Settings gear icon and dark-mode background.
- **Wake word:** say "Hey Jarvis" or make/import your own `.tflite` model with [openwakeword-maker](https://github.com/darkfakinaway69/openwakeword-maker) (up to two words); listens on-device while keeping music playing ([openWakeWord](https://github.com/dscripka/openWakeWord), CC BY-NC-SA 4.0).
- **Updates:** daily update check with progress and one-tap install (Settings › Updates); optional **Get test versions** toggle.
- **Close automatically** after a song starts, an answer, or a problem (off by default; a touch keeps it open).
- **Actions:** navigation (including Google Maps saved Home/Work with the "Saved Home and Work" patch from [google-maps-automotive-for-byd-destroyer](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) 1.5.0+), Google Search answers with sources, and built-in photo/file picker.
- **Steering-wheel button** (single, double, or press and hold) and default assistant, even on head units that hide those settings (one-time ADB permission).
- **Car controls:** temperature, fan, A/C, recirculation, airflow, and defrost (side mirrors too) by voice. Needs [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services). BYD Destroyer 05 only.
- **Troubleshooting:** Settings › Troubleshooting › Save log file writes a diagnostic report to Download.
- **Languages:** English, Español, Русский, 简体中文, Português (Brasil), ไทย. Want yours? Open an issue.

## Future Plans
1. New assistant styles

## Setup
1. Install the APK.
2. Get a free API key at [Google AI Studio](https://aistudio.google.com/apikey) and paste it in Settings.
3. In **Buttons & system access**, set up the voice button and default assistant.
4. **BYD DiLink: untick the app under Disable Autostart. DON'T FORGET TO DO THIS AFTER EVERY UPDATE OR ELSE BUTTON WILL STOP WORKING.**

## Reading answers aloud
Settings › Answers › Voice: **Automatic** (default), **This device's voice**, or **Gemini's voice** (needs no voice
app, but is slower and uses your API key). No voice app? Try RHVoice or SherpaTTS (F-Droid), or
[google-tts-microg](https://github.com/fangkampanat/google-tts-microg).

## Music
![Neural look playing a song, with the now playing card](docs/screenshots/neural_music-5.webp)

Music gets quieter while the assistant talks. Pick your music app in Settings › Apps; Spotify and others just work.

With the **Assistant autoplay** patch from [ytmusic-spotify-for-byd-destroyer](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer) (for YouTube Music or Spotify), songs play in the background with a "now playing" card, like Gemini.
- **YouTube Music:** with the patch, plays in the background. Without it, YouTube Music opens and plays.
- **Spotify:** with the patch (1.16.13+), plays in the background. Without it, Spotify opens and plays. **NOT YET TESTED**

## Make a patch for your music app
Apple Music, Deezer, Tidal or any other player can play songs straight from the assistant with a small patch.

1. Pick the app in Settings › Apps › Music app. It's listed if it opens for "play from search" (`android.media.action.MEDIA_PLAY_FROM_SEARCH`); most music apps do.
2. When you ask for a song, the assistant sends that intent to the app with:
   - `SearchManager.QUERY` (`query`): what to play, e.g. "Bohemian Rhapsody Queen".
   - `com.gil.byd.destroyer.assistant.extra.AUTOPLAY` = `true`: play the top result right away instead of showing the search.
   - `com.gil.byd.destroyer.assistant.extra.BACKGROUND` = `true`: once it plays, leave the screen so what was open before shows again.
   - `com.gil.byd.destroyer.assistant.extra.CALLER` = `com.gil.byd.destroyer.assistant`: who asked (for your logs).
3. In your patch, where the app receives that intent:
   ```kotlin
   val query = intent.getStringExtra(SearchManager.QUERY)
   if (intent.getBooleanExtra("com.gil.byd.destroyer.assistant.extra.AUTOPLAY", false)) {
       // search for query and start the first result
   }
   if (intent.getBooleanExtra("com.gil.byd.destroyer.assistant.extra.BACKGROUND", false)) {
       // once the song plays: activity.moveTaskToBack(true)
   }
   ```
   Without a patch the app simply ignores the extras and opens its search.

Working examples: the "Assistant autoplay" patch for YouTube Music and Spotify in [ytmusic-spotify-for-byd-destroyer](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer). Playing with no screen at all (and the "now playing" card) works only with those two for now. Made a patch for another app? Open an issue.

## Credits
- Google Sans font: SIL OFL 1.1 · Material Symbols: Apache 2.0
- Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT)

Not affiliated with Google. "Gemini" is a trademark of Google LLC.
