## BYD DESTROYER SUITE

Apps, [Morphe](https://morphe.software) patches, and tools made to work together on BYD Destroyer 05 (DiLink) head units without Google services:

**Apps**
- **[BYD Destroyer Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant)** — A Gemini voice assistant overlay using your own API key, with custom themes (default **Dusty Nebula**), permanent bubble mode, wake word support, and hands-free car & camera control.
- **[BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)** — Background service that reads live car data and **integrates climate control into BYD Destroyer Assistant's voice commands**. It also powers **real-time battery, fuel, and range estimates inside the patched Google Maps Automotive** EV/Hybrid planner and Car info live card, plus home screen widgets for car status, tyres, levels, and fuel use.
- **[BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera)** — Pixel Camera-based app for taking photos, Night shots, videos, and time lapses for fun (not intended for continuous dashcam security recording), with HDR, 22 color palettes, and voice control via BYD Destroyer Assistant.
- **[BYD Destroyer Launcher](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher)** — A Material 3 home screen with widgets, a floating dock, and an apps list, with car cards from BYD Destroyer Services.

**Morphe Patches**
- **[Google Maps Automotive](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer)** — MicroG-RE & Android 10 support, EV/Hybrid battery & fuel planner, 3D vehicle icon, voice engine, Now playing & Car info live cards, and BYD Destroyer Assistant button integration.
- **[YouTube Music & Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer)** — Adds Now playing live card & lyrics support for the patched Google Maps Automotive, and BYD Destroyer Assistant autoplay integration for BYD head units.
- **[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer)** — MicroG-RE, Android 10, and USB drive support for Files by Google on DiLink head units.
- **[Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer)** — Runs Google's Files (DocumentsUI) on Android 10 BYD head units with internal storage, Downloads, SD card, and USB drive support.
- **[Google TTS Morphe](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer)** — Google's text-to-speech voices in 81 languages and variants on head units without Google services, for the patched Google Maps Automotive, BYD Destroyer Assistant, BYD Destroyer Services, and other apps.

**Tools**
- **[LiveKit wake word maker](https://github.com/darkfakinaway69/livekit-wakeword-maker)** — Generates custom on-device `.onnx` wake word models on your own Windows PC, free, for BYD Destroyer Assistant 1.1.12 and newer. An NVIDIA graphics card is recommended; without one it takes many hours.

---

# BYD Destroyer Assistant
A Gemini voice assistant that pops up over any screen, like the stock Gemini overlay, using your own free Gemini API
key. Made for Android 10+ devices **without Google services**. Tested on a BYD Destroyer 05 (DiLink 3.0, Android 10).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

| | Listening | Answered | File picker |
|---|---|---|---|
| **Neural** | <img src="docs/screenshots/neural_listening-13.webp" alt="Neural, listening"> | <img src="docs/screenshots/neural_answered-13.webp" alt="Neural, with an answer"> | <img src="docs/screenshots/neural_picker-13.webp" alt="Neural, file picker"> |
| **Neural: Destroyer (Cosmos black)** | <img src="docs/screenshots/destroyer_cosmos_black_listening-1.webp" alt="Neural: Destroyer (Cosmos black), listening"> | <img src="docs/screenshots/destroyer_cosmos_black_answered-1.webp" alt="Neural: Destroyer (Cosmos black), with an answer"> | <img src="docs/screenshots/destroyer_cosmos_black_picker-1.webp" alt="Neural: Destroyer (Cosmos black), file picker"> |
| **Material** | <img src="docs/screenshots/material_listening-13.webp" alt="Material, listening"> | <img src="docs/screenshots/material_answered-13.webp" alt="Material, with an answer"> | <img src="docs/screenshots/material_picker-13.webp" alt="Material, file picker"> |
| **Terminal: GLaDOS (dark mode)** | <img src="docs/screenshots/terminal_glados_listening-13.webp" alt="Terminal: GLaDOS (dark mode), listening"> | <img src="docs/screenshots/terminal_glados_answered-13.webp" alt="Terminal: GLaDOS (dark mode), with an answer"> | <img src="docs/screenshots/terminal_glados_picker-13.webp" alt="Terminal: GLaDOS (dark mode), file picker"> |

<details>
<summary><b>More Destroyer colors:</b> Harbor grey (dark & light mode), Arctic white, Quartz blue</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Destroyer: Harbor grey (dark mode)** | <img src="docs/screenshots/destroyer_harbor_grey_dark_listening-1.webp" alt="Destroyer: Harbor grey (dark mode), listening"> | <img src="docs/screenshots/destroyer_harbor_grey_dark_answered-1.webp" alt="Destroyer: Harbor grey (dark mode), with an answer"> | <img src="docs/screenshots/destroyer_harbor_grey_dark_picker-1.webp" alt="Destroyer: Harbor grey (dark mode), file picker"> |
| **Destroyer: Harbor grey (light mode)** | <img src="docs/screenshots/destroyer_harbor_grey_light_listening-1.webp" alt="Destroyer: Harbor grey (light mode), listening"> | <img src="docs/screenshots/destroyer_harbor_grey_light_answered-1.webp" alt="Destroyer: Harbor grey (light mode), with an answer"> | <img src="docs/screenshots/destroyer_harbor_grey_light_picker-1.webp" alt="Destroyer: Harbor grey (light mode), file picker"> |
| **Destroyer: Arctic white** | <img src="docs/screenshots/destroyer_arctic_white_listening-1.webp" alt="Destroyer: Arctic white, listening"> | <img src="docs/screenshots/destroyer_arctic_white_answered-1.webp" alt="Destroyer: Arctic white, with an answer"> | <img src="docs/screenshots/destroyer_arctic_white_picker-1.webp" alt="Destroyer: Arctic white, file picker"> |
| **Destroyer: Quartz blue** | <img src="docs/screenshots/destroyer_quartz_blue_listening-1.webp" alt="Destroyer: Quartz blue, listening"> | <img src="docs/screenshots/destroyer_quartz_blue_answered-1.webp" alt="Destroyer: Quartz blue, with an answer"> | <img src="docs/screenshots/destroyer_quartz_blue_picker-1.webp" alt="Destroyer: Quartz blue, file picker"> |

</details>

<details>
<summary><b>More Terminal variants:</b> GLaDOS (light mode), Phosphor green, Ice, CMD, PowerShell (dark & light mode)</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Terminal: GLaDOS (light mode)** | <img src="docs/screenshots/terminal_glados_light_listening-13.webp" alt="Terminal: GLaDOS (light mode), listening"> | <img src="docs/screenshots/terminal_glados_light_answered-13.webp" alt="Terminal: GLaDOS (light mode), with an answer"> | <img src="docs/screenshots/terminal_glados_light_picker-13.webp" alt="Terminal: GLaDOS (light mode), file picker"> |
| **Terminal: Phosphor green (dark mode)** | <img src="docs/screenshots/terminal_phosphor_listening-13.webp" alt="Terminal: Phosphor green (dark mode), listening"> | <img src="docs/screenshots/terminal_phosphor_answered-13.webp" alt="Terminal: Phosphor green (dark mode), with an answer"> | <img src="docs/screenshots/terminal_phosphor_picker-13.webp" alt="Terminal: Phosphor green (dark mode), file picker"> |
| **Terminal: Phosphor green (light mode)** | <img src="docs/screenshots/terminal_phosphor_light_listening-13.webp" alt="Terminal: Phosphor green (light mode), listening"> | <img src="docs/screenshots/terminal_phosphor_light_answered-13.webp" alt="Terminal: Phosphor green (light mode), with an answer"> | <img src="docs/screenshots/terminal_phosphor_light_picker-13.webp" alt="Terminal: Phosphor green (light mode), file picker"> |
| **Terminal: Ice (dark mode)** | <img src="docs/screenshots/terminal_ice_listening-13.webp" alt="Terminal: Ice (dark mode), listening"> | <img src="docs/screenshots/terminal_ice_answered-13.webp" alt="Terminal: Ice (dark mode), with an answer"> | <img src="docs/screenshots/terminal_ice_picker-13.webp" alt="Terminal: Ice (dark mode), file picker"> |
| **Terminal: Ice (light mode)** | <img src="docs/screenshots/terminal_ice_light_listening-13.webp" alt="Terminal: Ice (light mode), listening"> | <img src="docs/screenshots/terminal_ice_light_answered-13.webp" alt="Terminal: Ice (light mode), with an answer"> | <img src="docs/screenshots/terminal_ice_light_picker-13.webp" alt="Terminal: Ice (light mode), file picker"> |
| **Terminal: CMD (dark mode)** | <img src="docs/screenshots/terminal_mono_listening-13.webp" alt="Terminal: CMD (dark mode), listening"> | <img src="docs/screenshots/terminal_mono_answered-13.webp" alt="Terminal: CMD (dark mode), with an answer"> | <img src="docs/screenshots/terminal_mono_picker-13.webp" alt="Terminal: CMD (dark mode), file picker"> |
| **Terminal: CMD (light mode)** | <img src="docs/screenshots/terminal_mono_light_listening-13.webp" alt="Terminal: CMD (light mode), listening"> | <img src="docs/screenshots/terminal_mono_light_answered-13.webp" alt="Terminal: CMD (light mode), with an answer"> | <img src="docs/screenshots/terminal_mono_light_picker-13.webp" alt="Terminal: CMD (light mode), file picker"> |
| **Terminal: PowerShell (dark mode)** | <img src="docs/screenshots/terminal_shell_listening-13.webp" alt="Terminal: PowerShell (dark mode), listening"> | <img src="docs/screenshots/terminal_shell_answered-13.webp" alt="Terminal: PowerShell (dark mode), with an answer"> | <img src="docs/screenshots/terminal_shell_picker-13.webp" alt="Terminal: PowerShell (dark mode), file picker"> |
| **Terminal: PowerShell (light mode)** | <img src="docs/screenshots/terminal_shell_light_listening-13.webp" alt="Terminal: PowerShell (light mode), listening"> | <img src="docs/screenshots/terminal_shell_light_answered-13.webp" alt="Terminal: PowerShell (light mode), with an answer"> | <img src="docs/screenshots/terminal_shell_light_picker-13.webp" alt="Terminal: PowerShell (light mode), file picker"> |

</details>

<details>
<summary><b>Settings screenshots:</b> Material, Neural, Terminal</summary>

![Settings: Appearance and Bubble in three setups](docs/screenshots/appearance-14.webp)

</details>

## Features
- **Three looks:** Neural, Material, or Terminal.
- **Classic & Expressive variants:** Neural and Material each offer Classic (clean and simple) and Expressive (rotating iridescent gradient, breathing glow, and voice-reactive listening animations).
- **Destroyer variant** (Neural): the look of the BYD Destroyer 05, with a red light line, silver buttons, and four car colors: Cosmos black, Harbor grey, Arctic white, and Quartz blue.
- **Terminal variants:** GLaDOS (pulsing amber eye), Phosphor (softened CRT scanlines), Ice (clean mainframe), CMD, and PowerShell, each with dark and light modes.
- **Themes & colors:** Automatic, Light, Dark, or AMOLED black (Classic, Material Expressive, and Terminal). Pick Dusty Nebula (default), Nebula, Aurora, Prism, Sapphire, vivid Red through Magenta, or Mono.
- **Personality:** Default or GLaDOS.
- **Voice:** live words as you speak, spoken answers ([each in its own language](#how-spoken-answers-pick-their-language), if your voice app has it), automatic end-of-speech detection (on by default), and optional follow-up listening.
- **Wake word:** say "Hey Jarvis" or import your own `.onnx` model (up to two words), trained with [LiveKit WakeWord 2](https://github.com/livekit/livekit-wakeword). Listens on-device, keeps your music playing, and lets you set how strict it is.
- **Glow** (optional): a smooth moving inner edge and a soft outer glow while listening or thinking.
- **Floating bubble:** Off, When minimized, or Always on (stays on screen and can be tucked into the side edge as a pull handle). Seven designs for Neural and Material, four for Terminal.
- **Home screen widgets:** talk or type to the assistant from your home screen.
- **App icon & logo:** rounded two-star icon sized like the stock Google apps, with a matching gear icon for Assistant Settings and a dark-mode background.
- **Actions:** navigation, Google Search answers with sources, and a built-in photo/file picker. Google Maps' saved Home and Work need the "Saved Home and Work" patch from [google-maps-automotive-for-byd-destroyer](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer).
- **Car controls** (BYD Destroyer 05 only): temperature, fan, A/C, recirculation, airflow, and defrost (side mirrors too) by voice. Needs [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services).
- **Camera:** take a photo, video, night photo, or timelapse by voice. Needs [BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera).
- **Steering-wheel button** (single press, double press, or press and hold) and default assistant, even on head units that hide those settings (one-time ADB permission).
- **Close automatically** after a song starts, an answer, or a problem (off by default; a touch keeps it open).
- **Updates:** daily checks and one-tap install in Settings › Updates, with a direct GitHub link if reinstalling is needed. Optional **Get test versions** toggle.
- **Troubleshooting:** Settings › Troubleshooting › Save log file writes a diagnostic report to Download.
- **Languages:** English, Español, Русский, 简体中文, Português (Brasil), ไทย, Bahasa Indonesia (from 1.1.20). Want yours? Open an issue.

## Future Plans
1. New assistant styles

## Setup
1. Install the APK.
2. Get a free API key at [Google AI Studio](https://aistudio.google.com/apikey) and paste it in Settings.
3. In **Buttons & system access**, set up the voice button and default assistant.
4. **BYD DiLink: untick the app under Disable Autostart. DON'T FORGET TO DO THIS AFTER EVERY UPDATE OR ELSE BUTTON WILL STOP WORKING.**

## Apps that work with the assistant
All optional:

| For | Get | What it adds |
|---|---|---|
| **Navigation** | [Google Maps patches](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) | "Navigate home" and "Navigate to work" use the places saved in Google Maps, and Maps' Gemini button opens the assistant. |
| **Music** | [YouTube Music & Spotify patches](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer) | Songs play in the background with a "now playing" card. Needs the **Assistant autoplay** patch (not yet tested with Spotify). |
| **Spoken answers** | **First choice: [Google TTS Morphe](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer)** (81 languages and variants). Otherwise [SherpaTTS](https://f-droid.org/packages/org.woheller69.ttsengine/), then other voice apps such as [RHVoice](https://f-droid.org/packages/com.github.olga_yakovleva.rhvoice.android/) | Reads answers aloud with a voice on your device. Without one, Gemini's voice is used: slower, and it uses your API key. |
| **Climate** | [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) | Temperature, fan, A/C, airflow, and defrost by voice. BYD Destroyer 05 only. |
| **Camera** | [BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera) | Photos, videos, night photos, and timelapses by voice. BYD Destroyer 05 only. |

Pick your navigation and music apps in Settings › Apps. Without a patch, YouTube Music and Spotify open on the screen to play. Pick the voice in Settings › Answers › Voice, and the voice app and its languages under **Voice app** and **Voice language** below it.

<details>
<summary><b>For developers:</b> make a patch for your music app</summary>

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

</details>

## How spoken answers pick their language
*New in 1.1.20, available now as a test version (Settings › Updates › **Get test versions**).*

Ask in Indonesian and hear an Indonesian voice, then ask in English and hear an English one. The assistant picks the language again for every answer, on your device and without internet.

**1. Choose the languages (optional)**

Settings › Answers › **Voice language** lists the languages of your voice app:

| You choose | What you hear |
|---|---|
| **Automatic** (default) | Each answer in its own language. |
| **One language** | Every answer with that voice, also answers in other languages. |
| **Several languages** | Each answer in whichever of them it's written in. Drag them into the order you like: the one at the top also reads everything else. |

**2. The assistant recognizes the answer's language**

- **Languages with their own alphabet**, such as Thai, Russian, Chinese, or Arabic, are told apart by their letters.
- **Languages with Latin letters** are told apart by their common small words, such as "the", "yang", or "und".
- **Casual answers** ("Sige, tapos na", "Klar, mach ich"), with the small words people use when chatting, are also recognized in English, Spanish, Portuguese, Filipino, German, French, Italian, Indonesian, and Malay.
- **Answers too short to tell**, such as "OK!", are read in the language of your question. If that's unclear too, the assistant uses your car's language, or the highest one in your list if you ticked several.

**3. A voice that has the language reads it**

1. Your voice app, if it has the language.
2. If not, [Google TTS Morphe](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer) or Google's own text-to-speech, if installed.
3. If not, Gemini's voice, which starts a little later. With Voice set to **This device's voice**, your voice app reads the answer anyway and may sound wrong.

**Good to know**
- Some languages need a download in the voice app first. The list marks them.
- With Voice set to **Gemini's voice**, the Voice language setting isn't used.
- Very short answers and answers full of song titles or names can still get the wrong voice. Ticking only the languages you use helps.

## Credits
- Google Sans font: SIL OFL 1.1 · Material Symbols: Apache 2.0 · LiveKit WakeWord: Apache 2.0
- Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT)

Not affiliated with Google. "Gemini" is a trademark of Google LLC.
