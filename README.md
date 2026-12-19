# BYD Destroyer Assistant
A Gemini voice assistant that pops up over any screen, like the stock Gemini overlay, using your own free Gemini API
key. Made for Android 10+ devices **without Google services**. Tested on a BYD Destroyer 05 (DiLink 3.0, Android 10).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/darkfakinaway69)

| | Listening | Answered | File picker |
|---|---|---|---|
| **Neural** | <img src="docs/screenshots/neural_listening-9.webp" alt="Neural, listening"> | <img src="docs/screenshots/neural_answered-9.webp" alt="Neural, with an answer"> | <img src="docs/screenshots/neural_picker-9.webp" alt="Neural, file picker"> |
| **Material** | <img src="docs/screenshots/material_listening-9.webp" alt="Material, listening"> | <img src="docs/screenshots/material_answered-9.webp" alt="Material, with an answer"> | <img src="docs/screenshots/material_picker-9.webp" alt="Material, file picker"> |
| **Terminal<br>GLaDOS** | <img src="docs/screenshots/terminal_glados_listening-9.webp" alt="Terminal GLaDOS, listening"> | <img src="docs/screenshots/terminal_glados_answered-9.webp" alt="Terminal GLaDOS, with an answer"> | <img src="docs/screenshots/terminal_glados_picker-9.webp" alt="Terminal GLaDOS, file picker"> |

<details>
<summary><b>More Terminal variants:</b> Phosphor green, Ice, CMD, PowerShell</summary>

| | Listening | Answered | File picker |
|---|---|---|---|
| **Phosphor green** | <img src="docs/screenshots/terminal_phosphor_listening-9.webp" alt="Phosphor green, listening"> | <img src="docs/screenshots/terminal_phosphor_answered-9.webp" alt="Phosphor green, with an answer"> | <img src="docs/screenshots/terminal_phosphor_picker-9.webp" alt="Phosphor green, file picker"> |
| **Ice** | <img src="docs/screenshots/terminal_ice_listening-9.webp" alt="Ice, listening"> | <img src="docs/screenshots/terminal_ice_answered-9.webp" alt="Ice, with an answer"> | <img src="docs/screenshots/terminal_ice_picker-9.webp" alt="Ice, file picker"> |
| **CMD** | <img src="docs/screenshots/terminal_mono_listening-9.webp" alt="CMD, listening"> | <img src="docs/screenshots/terminal_mono_answered-9.webp" alt="CMD, with an answer"> | <img src="docs/screenshots/terminal_mono_picker-9.webp" alt="CMD, file picker"> |
| **PowerShell** | <img src="docs/screenshots/terminal_shell_listening-9.webp" alt="PowerShell, listening"> | <img src="docs/screenshots/terminal_shell_answered-9.webp" alt="PowerShell, with an answer"> | <img src="docs/screenshots/terminal_shell_picker-9.webp" alt="PowerShell, file picker"> |

</details>

**Settings**, in Material, Neural and Terminal:

![Settings: Appearance and Bubble in three setups](docs/screenshots/appearance-9.webp)

## Features
- **Three looks:** Material or Neural (based on Material 3 Expressive & Neural Expressive), or Terminal (a small window that looks and acts like a real terminal; works with just a keyboard).
- **Themes:** Automatic, Light, Dark or AMOLED black (vivid colors on pure black), with 11 colors (Mono = black and white). Pixel-style picker in Settings.
- **Terminal variants,** each with its own look: GLaDOS (her eye watches you talk), Phosphor (old green monitor), Ice (office mainframe), CMD and PowerShell (like the Windows ones).
- **Personality:** Default or GLaDOS (beta).
- **Voice:** your words show as you speak, answers are read aloud, Gemini notices when you stop talking (on by default). Optional follow-up listening (off by default).
- **Glow** (optional): only while it listens or thinks.
- **Minimize:** shrinks into a floating bubble that keeps working, in your style and color. Terminal has four to pick from. Drag it onto the X to close.
- **New look:** a night star app icon, and the same two stars as the logo, in your color (Nebula, purple-blue, by default).
- **Updates:** checks for a new version once a day, shows what's new and installs it when you tap Install (Settings › Updates). Turn on **Get test versions** for test versions too.
- **Close automatically** after a song starts, an answer, or a problem (off by default; a touch keeps it open).
- **Actions:** navigation (Google Maps' saved Home/Work too; Maps for cars needs the "Saved Home and Work" patch from [google-maps-automotive-for-byd-destroyer](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) 1.5.0+).
- **Google Search answers** with sources, and **attachments** from a built-in photo/file picker that matches your style.
- **Steering-wheel button** (single press, double press or press and hold) and default assistant, even on units that hide those settings (one-time ADB permission).
- **Wake word (off by default):** say "Hey Jarvis" (or import your own openWakeWord model) to open the assistant. Listens on the device only ([openWakeWord](https://github.com/dscripka/openWakeWord) models, CC BY-NC-SA 4.0).
- **Car controls (off by default):** temperature, fan, A/C, recirculation, airflow and defrost (side mirrors too) by voice. Needs the separate [BYD Destroyer Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) app. BYD Destroyer 05 only.
- **Something wrong?** Settings › Troubleshooting › Save log file, then send the file from the Download folder.
- **Languages:** English, Español, Русский, 简体中文, Português (Brasil), ไทย. Want yours? Open an issue.

## Future Plans
1. Add spotify (byd multi patcher) support.
2. Better app icon
3. Please do suggest.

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

With the **Assistant autoplay** patch from [google-maps-automotive-for-byd-destroyer](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer), songs play in the background with a "now playing" card, like Gemini.
- **YouTube Music:** with the patch, plays in the background. Without it, YouTube Music opens and plays.
- **Spotify:** with the patch (1.16.13+), plays in the background. Without it, Spotify opens and plays. **DOESNT WORK YET**
- **Apple Music:** no patch yet. Apple Music opens and plays.

## For patch makers
If background play isn't possible, the app sends `MEDIA_PLAY_FROM_SEARCH` to YouTube Music with these extras:
- `com.overlay.byd.destroyer.assistant.extra.AUTOPLAY` = `true`: play the top result.
- `com.overlay.byd.destroyer.assistant.extra.BACKGROUND` = `true`: don't stay on screen once it plays.
- `com.overlay.byd.destroyer.assistant.extra.CALLER` = `com.overlay.byd.destroyer.assistant`.

## Credits
- Google Sans font: SIL OFL 1.1 · Material Symbols: Apache 2.0
- Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT)

Not affiliated with Google. "Gemini" is a trademark of Google LLC.
