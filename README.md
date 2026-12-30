# 📚 Pauki Tower – Knowledge Stack

![Screenshot](docs/screenshot.png)

**Genre:** 3D Stacking / Tower · **Engine:** Three.js (lokal, kein CDN) · **Plattform:** CrazyGames HTML5 / Browser · **Branding:** FragPauki.de (nur Text/Maskottchen, keine externen Links)

Staple Wissensbücher, treffe Perfect Drops und wachse per Quiz.

## ▶️ Spielen
`index.html` im Browser öffnen (file:// geht) oder Ordner auf statischem Hosting/Vercel deployen. Kein Build, keine Installation.

## 🎮 Steuerung
Klick/Tap/Space: Buch fallen lassen. P Pause, Mute Button.

## ✨ Features
- X/Z Achsen Wechsel, Überhang fällt
- Perfect Combo bis ×5, Wachstum
- Quiz alle 5 Etagen Mathe/Englisch/Bio
- Kamera steigt, Rekord localStorage
- Pauki auf Wolke, Sterne, Wolken
- WebAudio + Mute, Touch+Maus

## 📚 Dokumentation
- [Gameplay & Balancing](docs/GAMEPLAY.md)
- [Steuerung](docs/CONTROLS.md)
- [CrazyGames SDK v3 & Einreichung](docs/CRAZYGAMES.md)
- [Entwicklung & Architektur](docs/DEVELOPMENT.md)
- [Changelog](CHANGELOG.md)

## 📦 CrazyGames ZIP
`pauki-tower-crazygames.zip` enthält `index.html` + `three.min.js`.
SHA256: `ec34fee887d38ff31ab8eddd339c513194efb42171c35913ce8c3ae8a1635cb4`

## 🧩 CrazyGames SDK v3
`<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>` defensiv: `init()` try/catch, `gameplayStart()` Play/Resume, `gameplayStop()` Pause/Game Over, alle Aufrufe guarded. Ohne SDK läuft lokal alles.

## 🧪 Test
Headless Chromium/Puppeteer 1280×720, Play + Gameplay simuliert, Screenshot geprüft, keine JS-Fehler.

## 🤖 Entstehung
Design/Balancing mit Arena API Modell `gpt-6.3-astra`, Ergebnis geprüft/angepasst.

## 📄 Lizenz
Proprietär © FragPauki / Maximilian Diekmann. Keine Weiterverwendung ohne Erlaubnis.
