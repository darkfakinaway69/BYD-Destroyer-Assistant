# BYD Destroyer Assistant
A Gemini voice assistant that pops up over any screen, like the stock Gemini overlay, using your own free Gemini API
key. Made for Android 10+ devices **without Google services**. Tested on a BYD Destroyer 05 (DiLink 3.0, Android 10).

![Neural look, AMOLED black, on a car screen](docs/screenshots/car_neural-4.png)

![Material look on a car screen](docs/screenshots/car_material-4.png)

<p>
  <img src="docs/screenshots/neural_amoled-4.png" width="45%" alt="Neural, AMOLED black">
  <img src="docs/screenshots/material-4.png" width="45%" alt="Material">
</p>

## Features
- **Two looks:** Material or Neural (Based on Material 3 Expressive & Neural Expressive design).
- **Voice:** your words show as you speak, answers are read aloud, Gemini notices when you stop talking (Experimental, on by default). Optional follow-up listening (off by default).
- **Minimize:** shrinks into a floating bubble that keeps working. Drag it onto the X to close.
- **Close automatically** after a song starts, an answer, or a problem (off by default; a touch keeps it open).
- **Actions:** navigation (Google Maps' saved Home/Work too; Maps for cars needs the "Saved Home and Work" patch from [byd-app-morphe-patches](https://github.com/darkfakinaway69/byd-app-morphe-patches) 1.5.0+).
- **Google Search answers** with sources, and **attachments** from a built-in photo/file picker.
- **Steering-wheel button** (single press, double press or press and hold) and default assistant, even on units that hide those settings (one-time ADB permission).
- **Something wrong?** Settings â€º Troubleshooting â€º Save log file, then send the file from the Download folder.
- **Languages:** English, EspaÃ±ol, Ð ÑƒÑÑÐºÐ¸Ð¹, ç®€ä½“ä¸­æ–‡, PortuguÃªs (Brasil), à¹„à¸—à¸¢. Want yours? Open an issue.
- **Materials Style: easter egg**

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
Settings â€º Assistant â€º Voice: **Automatic** (default), **This device's voice**, or **Gemini's voice** (needs no voice
app, but is slower and uses your API key). No voice app? Try RHVoice or SherpaTTS (F-Droid), or
[google-tts-microg](https://github.com/fangkampanat/google-tts-microg).

## Music
Music gets quieter while the assistant talks. Pick your music app in Settings â€º Apps; Spotify and others just work.

With the **Assistant autoplay** patch from [byd-app-morphe-patches](https://github.com/darkfakinaway69/byd-app-morphe-patches), songs play in the background with a "now playing" card, like Gemini.
- **YouTube Music:** with the patch, plays in the background. Without it, YouTube Music opens and plays.
- **Spotify:** with the patch (1.16.13+), plays in the background. Without it, Spotify opens and plays.
- **Apple Music:** no patch yet. Apple Music opens and plays.

## For patch makers
If background play isn't possible, the app sends `MEDIA_PLAY_FROM_SEARCH` to YouTube Music with these extras:
- `com.overlay.byd.destroyer.assistant.extra.AUTOPLAY` = `true`: play the top result.
- `com.overlay.byd.destroyer.assistant.extra.BACKGROUND` = `true`: don't stay on screen once it plays.
- `com.overlay.byd.destroyer.assistant.extra.CALLER` = `com.overlay.byd.destroyer.assistant`.

## Credits
- Google Sans font: SIL OFL 1.1 Â· Material Symbols: Apache 2.0
- Button access idea: [kangrio/Assistant](https://github.com/kangrio/Assistant) (MIT)

Not affiliated with Google. "Gemini" is a trademark of Google LLC.
