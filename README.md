# BYD Destroyer Assistant
A Gemini voice assistant that pops up over any screen, like the stock Gemini overlay, using your own free Gemini API
key. Made for Android 10+ devices **without Google services**. Tested on a BYD Destroyer 05 (DiLink 3.0, Android 10).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

| | Listening | Answered | File picker |
|---|---|---|---|
| **Neural** | <img src="docs/screenshots/neural_listening-11.webp" alt="Neural, listening"> | <img src="docs/screenshots/neural_answered-11.webp" alt="Neural, with an answer"> | <img src="docs/screenshots/neural_picker-11.webp" alt="Neural, file picker"> |
| **Material** | <img src="docs/screenshots/material_listening-11.webp" alt="Material, listening"> | <img src="docs/screenshots/material_answered-11.webp" alt="Material, with an answer"> | <img src="docs/screenshots/material_picker-11.webp" alt="Material, file picker"> |
| **Terminal<br>GLaDOS** | <img src="docs/screenshots/terminal_glados_listening-11.webp" alt="Terminal GLaDOS, listening"> | <img src="docs/screenshots/terminal_glados_answered-11.webp" alt="Terminal GLaDOS, with an answer"> | <img src="docs/screenshots/terminal_glados_picker-11.webp" alt="Terminal GLaDOS, file picker"> |
| **GLaDOS<br>light** | <img src="docs/screenshots/terminal_glados_light_listening-11.webp" alt="Terminal GLaDOS light, listening"> | <img src="docs/screenshots/terminal_glados_light_answered-11.webp" alt="Terminal GLaDOS light, with an answer"> | <img src="docs/screenshots/terminal_glados_light_picker-11.webp" alt="Terminal GLaDOS light, file picker"> |

<details>
<summary><b>More Terminal variants:</b> Phosphor green, Ice, CMD, PowerShell (with light versions)</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Phosphor green** | <img src="docs/screenshots/terminal_phosphor_listening-11.webp" alt="Phosphor green, listening"> | <img src="docs/screenshots/terminal_phosphor_answered-11.webp" alt="Phosphor green, with an answer"> | <img src="docs/screenshots/terminal_phosphor_picker-11.webp" alt="Phosphor green, file picker"> |
| **Phosphor green light** | <img src="docs/screenshots/terminal_phosphor_light_listening-11.webp" alt="Phosphor green light, listening"> | <img src="docs/screenshots/terminal_phosphor_light_answered-11.webp" alt="Phosphor green light, with an answer"> | <img src="docs/screenshots/terminal_phosphor_light_picker-11.webp" alt="Phosphor green light, file picker"> |
| **Ice** | <img src="docs/screenshots/terminal_ice_listening-11.webp" alt="Ice, listening"> | <img src="docs/screenshots/terminal_ice_answered-11.webp" alt="Ice, with an answer"> | <img src="docs/screenshots/terminal_ice_picker-11.webp" alt="Ice, file picker"> |
| **Ice light** | <img src="docs/screenshots/terminal_ice_light_listening-11.webp" alt="Ice light, listening"> | <img src="docs/screenshots/terminal_ice_light_answered-11.webp" alt="Ice light, with an answer"> | <img src="docs/screenshots/terminal_ice_light_picker-11.webp" alt="Ice light, file picker"> |
| **CMD** | <img src="docs/screenshots/terminal_mono_listening-11.webp" alt="CMD, listening"> | <img src="docs/screenshots/terminal_mono_answered-11.webp" alt="CMD, with an answer"> | <img src="docs/screenshots/terminal_mono_picker-11.webp" alt="CMD, file picker"> |
| **CMD light** | <img src="docs/screenshots/terminal_mono_light_listening-11.webp" alt="CMD light, listening"> | <img src="docs/screenshots/terminal_mono_light_answered-11.webp" alt="CMD light, with an answer"> | <img src="docs/screenshots/terminal_mono_light_picker-11.webp" alt="CMD light, file picker"> |
| **PowerShell** | <img src="docs/screenshots/terminal_shell_listening-11.webp" alt="PowerShell, listening"> | <img src="docs/screenshots/terminal_shell_answered-11.webp" alt="PowerShell, with an answer"> | <img src="docs/screenshots/terminal_shell_picker-11.webp" alt="PowerShell, file picker"> |
| **PowerShell light** | <img src="docs/screenshots/terminal_shell_light_listening-11.webp" alt="PowerShell light, listening"> | <img src="docs/screenshots/terminal_shell_light_answered-11.webp" alt="PowerShell light, with an answer"> | <img src="docs/screenshots/terminal_shell_light_picker-11.webp" alt="PowerShell light, file picker"> |

</details>

**Settings**, in Material, Neural and Terminal:

![Settings: Appearance and Bubble in three setups](docs/screenshots/appearance-11.webp)

## Features
- **Three looks:** Material or Neural (based on Material 3 Expressive & Neural Expressive), or Terminal (a small window that looks and acts like a real terminal; works with just a keyboard).
- **Themes:** Automatic, Light, Dark or AMOLED black (vivid colors on pure black), with 20 colors, bright Red to Magenta included (Mono = black and white). Pixel-style picker in Settings.
- **Terminal variants,** each with its own look: GLaDOS (her glowing eye watches you talk), Phosphor (old green monitor), Ice (office mainframe), CMD and PowerShell (like the Windows ones). Each one also comes in light.
- **Personality:** Default or GLaDOS (beta).
- **Voice:** your words show as you speak, answers are read aloud, Gemini notices when you stop talking (on by default). Optional follow-up listening (off by default).
- **Glow** (optional): only while it listens or thinks.
- **Minimize:** shrinks into a floating bubble that keeps working, in your style and color. Material and Neural have seven shapes (Cookie, Circle, Squircle, Sunny, Clover, Pill, Edge tab), Terminal four. Drag it onto the X to close.
- **New look:** a night star app icon, and the same two stars as the logo, in your color (Nebula, purple-blue, by default).
- **Updates:** checks for a new version once a day, shows what's new and installs it when you tap Install (Settings › Updates). Turn on **Get test versions** for test versions too.
- **Close automatically** after a song starts, an answer, or a problem (off by default; a touch keeps it open).
- **Actions:** navigation (Google Maps' saved Home/Work too; Maps for cars needs the "Saved Home and Work" patch from [google-maps-automotive-for-byd-destroyer](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) 1.5.0+).
- **Google Search answers** with sources, and **attachments** from a built-in photo/file picker that matches your style.
- **Steering-wheel button** (single press, double press or press and hold) and default assistant, even on units that hide those settings (one-time ADB permission).
- **Wake word (off by default):** say "Hey Jarvis" (or import your own openWakeWord model; up to two words) to open the assistant. Listens on the device only ([openWakeWord](https://github.com/dscripka/openWakeWord) models, CC BY-NC-SA 4.0).
- **Car controls (off by default):** temperature, fan, A/C, recirculation, airflow and defrost (side mirrors too) by voice. Needs the separate [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) app. BYD Destroyer 05 only.
- **Something wrong?** Settings › Troubleshooting › Save log file, then send the file from the Download folder.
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
   - `com.overlay.byd.destroyer.assistant.extra.AUTOPLAY` = `true`: play the top result right away instead of showing the search.
   - `com.overlay.byd.destroyer.assistant.extra.BACKGROUND` = `true`: once it plays, leave the screen so what was open before shows again.
   - `com.overlay.byd.destroyer.assistant.extra.CALLER` = `com.overlay.byd.destroyer.assistant`: who asked (for your logs).
3. In your patch, where the app receives that intent:
   ```kotlin
   val query = intent.getStringExtra(SearchManager.QUERY)
   if (intent.getBooleanExtra("com.overlay.byd.destroyer.assistant.extra.AUTOPLAY", false)) {
       // search for query and start the first result
   }
   if (intent.getBooleanExtra("com.overlay.byd.destroyer.assistant.extra.BACKGROUND", false)) {
       // once the song plays: activity.moveTaskToBack(true)
   }
   ```
   Without a patch the app simply ignores the extras and opens its search.

Working examples: the "Assistant autoplay" patch for YouTube Music and Spotify in [ytmusic-spotify-for-byd-destroyer](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer). Playing with no screen at all (and the "now playing" card) works only with those two for now. Made a patch for another app? Open an issue.

## Credits
- Google Sans font: SIL OFL 1.1 · Material Symbols: Apache 2.0
- Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT)

Not affiliated with Google. "Gemini" is a trademark of Google LLC.
