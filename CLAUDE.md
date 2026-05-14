# Projektregeln Cardgames

## Workflow
- Always push directly to main branch.
- Never create claude/ branches or pull requests.
- Reihenfolge bei jeder Änderung: git add → git commit → git push origin main.
- Nach jedem abgeschlossenen Schritt committen und pushen, nicht stapeln.

## Architektur
- Single-File-Prinzip: Alles in index.html. HTML, CSS, JS inline. Kein Build-Step.
- Externe Libraries nur per CDN, nur wenn unverzichtbar.
- Bestehende Funktionalität niemals verändern, nur ergänzen.

## Tech-Stack
- Vanilla JS, kein Framework
- SVG-Karten inline generiert, keine Bilddateien
- localStorage für Persistenz
- Anthropic API für Profi-KI: Modell claude-haiku-4-5, Endpoint https://api.anthropic.com/v1/messages, Header anthropic-dangerous-direct-browser-access: true
- Pricing Haiku 4.5: $1/MTok input, $5/MTok output. Mit Prompt-Caching nutzen.

## Mobile / iOS Safari
- iPhone-Hochformat als primäres Layout.
- Touch-Targets min. 44x44 px.
- CSS-Variablen mit Hex-Fallback.
- -webkit-text-fill-color bei Buttons.
- -webkit-tap-highlight-color: transparent global.
- touch-action: manipulation auf interaktiven Elementen.

## Skatregeln
- Regelwerk: DSkV (Deutscher Skatverband).
- Reizen, Farbspiel, Grand, Null (inkl. Hand, Ouvert), optional Ramsch.
- Spielwertberechnung: Grundwert × (Spitzen + Spiel + Modifikatoren).
- Bei Unsicherheit konservativ entscheiden, im Kommentar markieren.

## Deployment
- GitHub Pages aus main, Root.
- URL: https://stefkowski-cpu.github.io/Cardgames/

## Don'ts
- Keine Feature-Branches.
- Keine Build-Tools.
- Keine Bilddateien für Karten.
- API-Key niemals hardcoden.
