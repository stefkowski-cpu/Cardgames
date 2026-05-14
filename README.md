# Cardgames

Eine Sammlung von Kartenspielen als reine Single-File-Webanwendung – komplett in
`index.html` (HTML, CSS und Vanilla JavaScript inline, kein Build-Step).

## Merkmale

- **Single-File**: Alles läuft aus einer `index.html`, ohne Build-Tools.
- **SVG-Karten**: Spielkarten werden inline als SVG generiert, keine Bilddateien.
- **Mobile-First**: Primär für iPhone-Hochformat (iOS Safari) optimiert.
- **Persistenz**: Spielstände und Einstellungen via `localStorage`.
- **Profi-KI**: Optionale Gegner-KI über die Anthropic API (Modell `claude-haiku-4-5`).

## Geplante Spiele

- **Skat** nach DSkV-Regeln (Reizen, Farbspiel, Grand, Null inkl. Hand/Ouvert,
  optional Ramsch).

## Spielen

Live über GitHub Pages: https://stefkowski-cpu.github.io/Cardgames/

Lokal: `index.html` einfach im Browser öffnen.

## Entwicklung

Siehe [CLAUDE.md](CLAUDE.md) für Projektregeln, Architektur und Workflow.
