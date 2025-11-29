# Melodex - Electron Music UI Mockup

This is a simple Electron app demonstrating a Spotify-like music UI mockup. It includes a left sidebar, a main content area with sections like "Liked Songs", "The DIVAS" featured section, recommendations, and a bottom player bar.

## Features
- Clean dark theme (#121212)
- Left sidebar with categories and profile
- Horizontal scrollable sections with cards
- Play/pause using WebAudio (tone simulation)
- Play/pause using WebAudio (tone simulation)
- Play local audio files using the "Local Music" button (📂) in the player bar
	- Click the 📂 button in the bottom player bar to choose one or more audio files from your computer. Use the player controls to play, pause, and navigate through selected local files.
	- When you select a local song that contains embedded album art in its metadata, the app will show that album art in the player and a preview on the right side of the player bar. If no album art is embedded, Melodex uses a bundled placeholder image (`ASSETS/albumart.svg`).
- Like/heart toggles
- Hover effects and play indicator
- Responsive layout

## Install

Make sure you have Node.js installed, then run:

```powershell
npm install
npm start
```

This will open the Electron app. The player uses the WebAudio API to simulate playback with a tone.

## Notes
- This is a UI mockup and not a full music streaming app.
- Assets are placeholders and songs are sample data in `renderer.js`.

Happy exploring! 🎵
# melo
