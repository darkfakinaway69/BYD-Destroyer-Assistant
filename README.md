# BYD Destroyer Assistant

A Gemini voice assistant that opens over any screen. It uses your own free API key and needs no Google services.

Works on Android 10 and newer. Only tested on a BYD Destroyer 05 (DiLink 3.0, Android 10). Will work fine with other models too except features which requires [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services)  . I'd like to support other cars too: [send me your car's logs](https://github.com/darkfakinaway69/BYD-Destroyer-Services#get-your-car-supported).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

| | Listening | Answered | File picker |
|---|---|---|---|
| **Neural** | <img src="docs/screenshots/neural_listening-15.webp" alt="Neural, listening"> | <img src="docs/screenshots/neural_answered-15.webp" alt="Neural, with an answer"> | <img src="docs/screenshots/neural_picker-15.webp" alt="Neural, file picker"> |
| **Neural: Destroyer (Cosmos black)** | <img src="docs/screenshots/destroyer_cosmos_black_listening-15.webp" alt="Neural: Destroyer (Cosmos black), listening"> | <img src="docs/screenshots/destroyer_cosmos_black_answered-15.webp" alt="Neural: Destroyer (Cosmos black), with an answer"> | <img src="docs/screenshots/destroyer_cosmos_black_picker-15.webp" alt="Neural: Destroyer (Cosmos black), file picker"> |
| **Material** | <img src="docs/screenshots/material_listening-15.webp" alt="Material, listening"> | <img src="docs/screenshots/material_answered-15.webp" alt="Material, with an answer"> | <img src="docs/screenshots/material_picker-15.webp" alt="Material, file picker"> |
| **Material: Seagull (Sprout green)** | <img src="docs/screenshots/seagull_sprout_green_light_listening-15.webp" alt="Material: Seagull (Sprout green), listening"> | <img src="docs/screenshots/seagull_sprout_green_light_answered-15.webp" alt="Material: Seagull (Sprout green), with an answer"> | <img src="docs/screenshots/seagull_sprout_green_light_picker-15.webp" alt="Material: Seagull (Sprout green), file picker"> |

<details>
<summary><b>More Destroyer colors:</b> Harbor grey (dark & light mode), Arctic white, Quartz blue</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Destroyer: Harbor grey (dark mode)** | <img src="docs/screenshots/destroyer_harbor_grey_dark_listening-15.webp" alt="Destroyer: Harbor grey (dark mode), listening"> | <img src="docs/screenshots/destroyer_harbor_grey_dark_answered-15.webp" alt="Destroyer: Harbor grey (dark mode), with an answer"> | <img src="docs/screenshots/destroyer_harbor_grey_dark_picker-15.webp" alt="Destroyer: Harbor grey (dark mode), file picker"> |
| **Destroyer: Harbor grey (light mode)** | <img src="docs/screenshots/destroyer_harbor_grey_light_listening-15.webp" alt="Destroyer: Harbor grey (light mode), listening"> | <img src="docs/screenshots/destroyer_harbor_grey_light_answered-15.webp" alt="Destroyer: Harbor grey (light mode), with an answer"> | <img src="docs/screenshots/destroyer_harbor_grey_light_picker-15.webp" alt="Destroyer: Harbor grey (light mode), file picker"> |
| **Destroyer: Arctic white** | <img src="docs/screenshots/destroyer_arctic_white_listening-15.webp" alt="Destroyer: Arctic white, listening"> | <img src="docs/screenshots/destroyer_arctic_white_answered-15.webp" alt="Destroyer: Arctic white, with an answer"> | <img src="docs/screenshots/destroyer_arctic_white_picker-15.webp" alt="Destroyer: Arctic white, file picker"> |
| **Destroyer: Quartz blue** | <img src="docs/screenshots/destroyer_quartz_blue_listening-15.webp" alt="Destroyer: Quartz blue, listening"> | <img src="docs/screenshots/destroyer_quartz_blue_answered-15.webp" alt="Destroyer: Quartz blue, with an answer"> | <img src="docs/screenshots/destroyer_quartz_blue_picker-15.webp" alt="Destroyer: Quartz blue, file picker"> |

</details>

<details>
<summary><b>More Seagull colors:</b> Sprout green (dark mode), Delan black, Apricity white, Seashell pink, Arctic blue (dark & light mode)</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Seagull: Sprout green (dark mode)** | <img src="docs/screenshots/seagull_sprout_green_dark_listening-15.webp" alt="Seagull: Sprout green (dark mode), listening"> | <img src="docs/screenshots/seagull_sprout_green_dark_answered-15.webp" alt="Seagull: Sprout green (dark mode), with an answer"> | <img src="docs/screenshots/seagull_sprout_green_dark_picker-15.webp" alt="Seagull: Sprout green (dark mode), file picker"> |
| **Seagull: Delan black** | <img src="docs/screenshots/seagull_delan_black_listening-15.webp" alt="Seagull: Delan black, listening"> | <img src="docs/screenshots/seagull_delan_black_answered-15.webp" alt="Seagull: Delan black, with an answer"> | <img src="docs/screenshots/seagull_delan_black_picker-15.webp" alt="Seagull: Delan black, file picker"> |
| **Seagull: Apricity white** | <img src="docs/screenshots/seagull_apricity_white_listening-15.webp" alt="Seagull: Apricity white, listening"> | <img src="docs/screenshots/seagull_apricity_white_answered-15.webp" alt="Seagull: Apricity white, with an answer"> | <img src="docs/screenshots/seagull_apricity_white_picker-15.webp" alt="Seagull: Apricity white, file picker"> |
| **Seagull: Seashell pink** | <img src="docs/screenshots/seagull_seashell_pink_listening-15.webp" alt="Seagull: Seashell pink, listening"> | <img src="docs/screenshots/seagull_seashell_pink_answered-15.webp" alt="Seagull: Seashell pink, with an answer"> | <img src="docs/screenshots/seagull_seashell_pink_picker-15.webp" alt="Seagull: Seashell pink, file picker"> |
| **Seagull: Arctic blue (dark mode)** | <img src="docs/screenshots/seagull_arctic_blue_dark_listening-15.webp" alt="Seagull: Arctic blue (dark mode), listening"> | <img src="docs/screenshots/seagull_arctic_blue_dark_answered-15.webp" alt="Seagull: Arctic blue (dark mode), with an answer"> | <img src="docs/screenshots/seagull_arctic_blue_dark_picker-15.webp" alt="Seagull: Arctic blue (dark mode), file picker"> |
| **Seagull: Arctic blue (light mode)** | <img src="docs/screenshots/seagull_arctic_blue_light_listening-15.webp" alt="Seagull: Arctic blue (light mode), listening"> | <img src="docs/screenshots/seagull_arctic_blue_light_answered-15.webp" alt="Seagull: Arctic blue (light mode), with an answer"> | <img src="docs/screenshots/seagull_arctic_blue_light_picker-15.webp" alt="Seagull: Arctic blue (light mode), file picker"> |

</details>

<details>
<summary><b>Terminal variants:</b> GLaDOS CRT, Amber CRT, Green CRT, CMD, PowerShell (dark & light mode)</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Terminal: GLaDOS CRT (dark mode)** | <img src="docs/screenshots/terminal_glados_listening-18.webp" alt="Terminal: GLaDOS CRT (dark mode), listening"> | <img src="docs/screenshots/terminal_glados_answered-18.webp" alt="Terminal: GLaDOS CRT (dark mode), with an answer"> | <img src="docs/screenshots/terminal_glados_picker-18.webp" alt="Terminal: GLaDOS CRT (dark mode), file picker"> |
| **Terminal: GLaDOS CRT (light mode)** | <img src="docs/screenshots/terminal_glados_light_listening-18.webp" alt="Terminal: GLaDOS CRT (light mode), listening"> | <img src="docs/screenshots/terminal_glados_light_answered-18.webp" alt="Terminal: GLaDOS CRT (light mode), with an answer"> | <img src="docs/screenshots/terminal_glados_light_picker-18.webp" alt="Terminal: GLaDOS CRT (light mode), file picker"> |
| **Terminal: Amber CRT (dark mode)** | <img src="docs/screenshots/terminal_ice_listening-18.webp" alt="Terminal: Amber CRT (dark mode), listening"> | <img src="docs/screenshots/terminal_ice_answered-18.webp" alt="Terminal: Amber CRT (dark mode), with an answer"> | <img src="docs/screenshots/terminal_ice_picker-18.webp" alt="Terminal: Amber CRT (dark mode), file picker"> |
| **Terminal: Amber CRT (light mode)** | <img src="docs/screenshots/terminal_ice_light_listening-18.webp" alt="Terminal: Amber CRT (light mode), listening"> | <img src="docs/screenshots/terminal_ice_light_answered-18.webp" alt="Terminal: Amber CRT (light mode), with an answer"> | <img src="docs/screenshots/terminal_ice_light_picker-18.webp" alt="Terminal: Amber CRT (light mode), file picker"> |
| **Terminal: Green CRT (dark mode)** | <img src="docs/screenshots/terminal_phosphor_listening-18.webp" alt="Terminal: Green CRT (dark mode), listening"> | <img src="docs/screenshots/terminal_phosphor_answered-18.webp" alt="Terminal: Green CRT (dark mode), with an answer"> | <img src="docs/screenshots/terminal_phosphor_picker-18.webp" alt="Terminal: Green CRT (dark mode), file picker"> |
| **Terminal: Green CRT (light mode)** | <img src="docs/screenshots/terminal_phosphor_light_listening-18.webp" alt="Terminal: Green CRT (light mode), listening"> | <img src="docs/screenshots/terminal_phosphor_light_answered-18.webp" alt="Terminal: Green CRT (light mode), with an answer"> | <img src="docs/screenshots/terminal_phosphor_light_picker-18.webp" alt="Terminal: Green CRT (light mode), file picker"> |
| **Terminal: CMD (dark mode)** | <img src="docs/screenshots/terminal_mono_listening-18.webp" alt="Terminal: CMD (dark mode), listening"> | <img src="docs/screenshots/terminal_mono_answered-18.webp" alt="Terminal: CMD (dark mode), with an answer"> | <img src="docs/screenshots/terminal_mono_picker-18.webp" alt="Terminal: CMD (dark mode), file picker"> |
| **Terminal: CMD (light mode)** | <img src="docs/screenshots/terminal_mono_light_listening-18.webp" alt="Terminal: CMD (light mode), listening"> | <img src="docs/screenshots/terminal_mono_light_answered-18.webp" alt="Terminal: CMD (light mode), with an answer"> | <img src="docs/screenshots/terminal_mono_light_picker-18.webp" alt="Terminal: CMD (light mode), file picker"> |
| **Terminal: PowerShell (dark mode)** | <img src="docs/screenshots/terminal_shell_listening-18.webp" alt="Terminal: PowerShell (dark mode), listening"> | <img src="docs/screenshots/terminal_shell_answered-18.webp" alt="Terminal: PowerShell (dark mode), with an answer"> | <img src="docs/screenshots/terminal_shell_picker-18.webp" alt="Terminal: PowerShell (dark mode), file picker"> |
| **Terminal: PowerShell (light mode)** | <img src="docs/screenshots/terminal_shell_light_listening-18.webp" alt="Terminal: PowerShell (light mode), listening"> | <img src="docs/screenshots/terminal_shell_light_answered-18.webp" alt="Terminal: PowerShell (light mode), with an answer"> | <img src="docs/screenshots/terminal_shell_light_picker-18.webp" alt="Terminal: PowerShell (light mode), file picker"> |

</details>

<details>
<summary><b>Settings screenshots:</b> Material, Neural, Terminal</summary>

![Settings: Appearance and Bubble in three setups](docs/screenshots/appearance-19.webp)

</details>

## Features

- **Voice:** speak or type, and hear the answer in its own language. Gemini's own voice takes a moment to start, so for faster spoken answers use [Google TTS Morphe](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer) (preferred). Other text-to-speech apps work too, like [BYD Destroyer Voice](https://github.com/darkfakinaway69/BYD-Destroyer-Voice), which comes with a GLaDOS voice, or [SherpaTTS](https://f-droid.org/packages/org.woheller69.ttsengine/).
- **Wake word:** "Hey BYD" (also "Hi BYD" and "Hello BYD") or "Hey Jarvis", or [make your own](https://github.com/darkfakinaway69/livekit-wakeword-maker).
- **Personalities**: Default, Formal, Friend, Stoic, JARVIS, GLaDOS, Loyal Servant, Annoyed, Noir Detective, Pirate or Brainrot. Pick one in **Settings → Personality**.
- **Pronouns**: JARVIS, Formal and Loyal Servant can call you by a title. With one of them picked, set she/her, he/him or they/them in **Settings → Pronouns**; when it isn't set, nothing is assumed.
- **Styles:** Neural, Material and Terminal, in many colors.
- **Bubble and widgets:** open it from any screen or from the home screen.
- **Steering wheel button:** single press, double press or hold.
- **Music controls**: pause, resume, next, previous, and "What song is this?". The song's name needs a patched music app or the optional ADB access (**Settings → Setup → Permissions**).
- **Weather**: by [Open-Meteo](https://open-meteo.com/), city names © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Your position, rounded to about 1 km, is only sent when you ask for the weather where you are.
- **Rust core:** from version 1.1.21, the app is made with [Rust](https://www.rust-lang.org/) as its core, with Kotlin on top for the screens.
- **Languages:** English, Español, Русский, 简体中文, Português (Brasil), ไทย, Bahasa Indonesia.

## Install

1. Download the APK from [Releases](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant/releases) and install it.
2. Get a free API key at [Google AI Studio](https://aistudio.google.com/apikey) and paste it in Settings.
3. Set up the button under **Buttons & system access**.
4. On BYD, untick the app under **Disable Autostart**. Do this again after every update, or the button stops working.

## Works with

All optional.

| For | Get |
|---|---|
| Climate by voice | [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) |
| Photos and videos by voice | [BYD Destroyer Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera) takes them by itself. Without it, the device's own camera opens and you press the button |
| Navigate home or to work | [Google Maps patches](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) |
| Songs in the background | [YouTube Music and Spotify patches](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer) with **Assistant autoplay** |
| A better voice | [Google TTS Morphe](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer) (preferred), [BYD Destroyer Voice](https://github.com/darkfakinaway69/BYD-Destroyer-Voice) or [SherpaTTS](https://f-droid.org/packages/org.woheller69.ttsengine/) |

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

## Voice and languages

You don't have to set anything: the voice follows the language of the answer. Wrong accent? In **Settings → Voice & languages**, tick only the languages you use and drag your main one to the top.

## Credits

Google Sans (SIL OFL 1.1), Material Symbols and LiveKit WakeWord (Apache 2.0). Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT).

Not affiliated with BYD or Google. "Gemini" is a trademark of Google LLC. More apps and patches: [darkfakinaway69](https://github.com/darkfakinaway69).
