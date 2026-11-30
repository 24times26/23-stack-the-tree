# 🎄 Stack the Tree

**Tür 23** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Mittwoch, 23. Dezember 2026 · Minigame

> Staple wackelige Christbaumkugeln so hoch wie möglich.

## MVP / PoC

- [x] matter.js-Physik
- [x] Kugel pendelt oben, Tippen lässt sie fallen
- [x] Stapeln auf Plattform; Turm fällt → Ende
- [x] Höhe = Score, Highscore lokal

**Fertig, wenn** Zwei Minuten Spass, Physik ist stabil.

## Optionale Ziel-Funktionen

- [ ] Verschiedene Formen und Gewichte
- [ ] Wind
- [ ] Stern auf der Spitze als Bonus
- [ ] Ergebnis teilen

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: phys · Risiko: Physik-Tuning
- Ähnlichster bekannter Titel: 65% Stack (Ketchapp)

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/23-stack-the-tree/
