# ⭕ Tic Tac Toe

Ein grafisch aufwendiges Tic-Tac-Toe mit vier Spielmodi, sieben Themes, animierten SVG-Zeichen, Gewinnlinien-Glow, Canvas-Feuerwerk/Konfetti und Sound-Effekten.

**Online spielen:** https://maglat.github.io/tic-tac-toe/

## 🎮 Spielmodi

| Modus | Beschreibung |
|---|---|
| 🎮 **Klassik** | Klassisches 3×3 für zwei Spieler abwechselnd |
| 🤖 **KI** | Du (X) gegen die KI (O) – drei Stufen: **Leicht**, **Mittel**, **Profi** (Minimax, unschlagbar) |
| 🧩 **Ultimate** | 9 Mini-Bretter in einem 3×3-Meta-Brett. Dein Zug bestimmt, in welchem Mini-Brett der Gegner weiterspielen muss. Wer 3 Mini-Bretter in Reihe gewinnt, gewinnt das Spiel |
| 🙃 **Misère** | Wie Klassik, aber wer zuerst 3 in Reihe hat, **verliert** sofort |

## 🎨 Themes

🌆 Neon · 🎄 Weihnachten · 🚀 Weltraum · 🌊 Ozean · 🌲 Wald · 🍩 Süßes · 🍉 Früchte

Jedes Theme ändert Hintergrundverlauf, Orbs, Zellfarben, X/O-Farben, Gewinnlinien-Akzent und Partikelpalette.

## ✨ Effekte & Features

- **Animierte SVG-Symbole**: X und O werden mit Stroke-Draw-Animation gezeichnet, inklusive Glow
- **Gewinnlinie**: Leuchtende Linie über die drei Gewinnfelder, Gewinnzellen pulsieren
- **Canvas-Partikel**: Feuerwerk an den Gewinnfeldern und Konfetti-Regen beim Sieg
- **Sound**: Web-Audio-Synth für Zug, Sieg, Remis – per 🔊/🔇 umschaltbar
- **Live-Skalierung**: Boardgröße wird aus dem verfügbaren Platz berechnet, füllt Smartphone, Tablet und Desktop in Hoch- und Querformat
- **Spielstand**: X-Siege, Remis und O-Siege pro Modus-Session
- **Speicherung**: Theme, Sound und KI-Stufe bleiben im Browser erhalten

## 🕹️ Steuerung

- Feld antippen/klicken zum Setzen
- Modus-Buttons oben: Klassik / KI / Ultimate / Misère (startet neues Spiel, setzt Session-Spielstand zurück)
- KI-Modus: Schwierigkeit Leicht / Mittel / Profi wählbar
- Theme-Dropdown, 🔊/🔇 Sound, 🔄 Neues Spiel

## 🛠️ Technologie

- Eine einzelne `index.html`, keine Build-Tools, keine externen Assets außer der Inter-Schrift
- CSS Grid + Custom Properties für Skalierung und Themes
- SVG mit `pathLength` für Zeichen- und Linienanimationen
- Canvas 2D für Partikel (DPR-aware, max. 2×)
- Web Audio API für Sound

## 📱 Deployment

- ✅ GitHub Pages: https://maglat.github.io/tic-tac-toe/
- Netlify / Vercel / eigener Webserver
- Direkt im Browser öffnen

## 📝 License

Dieses Projekt ist kostenlos zur Verfügung gestellt.
