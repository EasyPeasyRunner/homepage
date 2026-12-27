---
name: tempo-design
description: Designsystem „Tempo“ der Homepage. Vor jeder Gestaltung und vor jeder Veröffentlichung nutzen, also beim Anlegen oder Ändern von Seiten, Inhalten, Bausteinen, Grafiken oder CSS.
---

# Designsystem „Tempo“

Sportlich, modern, klar. Dynamisch wie ein Intervalltraining. Alles, was auf der Homepage veröffentlicht wird, folgt diesem Stil.

## Quelle der Wahrheit

`style.css` enthält die Variablen und Schriften. Nutze die Variablen, schreibe keine Farbwerte oder Schriftnamen direkt in Seiten oder neue Regeln. Kein `style="…"` im HTML, keine zweite CSS-Datei.

## Farben

| Variable | Hell | Dunkel | Verwendung |
|---|---|---|---|
| `--bg` | `#f6f5f1` | `#0c1222` | Seitengrund |
| `--surface` | `#ffffff` | `#151d33` | Karten, Kopfzeile |
| `--text` | `#111a2e` | `#f2f0ea` | Text, Überschriften |
| `--muted` | `#535c70` | `#a9b1c4` | Fließtext, Nebentext |
| `--line` | `#dedbd2` | `#2a3452` | Rahmen, Trennlinien |
| `--accent` | `#c2410c` | `#ff8a4c` | Aktiver Tab, Hauptknopf, Links |
| `--on-accent` | `#ffffff` | `#111a2e` | Text auf Akzent |
| `--second` | `#111a2e` | `#f2f0ea` | Dritter Streifen |
| `--signal` | `#ffb020` | `#ffb020` | Markierungen, Etiketten (Text darauf immer `#111a2e`) |

`--signal` nie als Textfarbe auf hellem Grund verwenden.

## Schrift

- Überschriften: `--font-head` (Archivo), kursiv, Versalien, 900 für `h1`, 800 darunter.
- Text: `--font-body` (Inter), 400 und 700.
- Nur diese Schnitte liegen in `fonts/`. Lade nichts von fremden Servern (auch nicht von Google Fonts).

## Form

- Radius: `--radius` (6 px) für Karten, `--radius-small` (4 px) für Knöpfe und Tabs.
- Abstände im 8-px-Raster.
- Schräge Elemente mit `skewX(-18deg)`: die drei Streifen oben rechts in `main` und der Signalstrich vor `h2`.
- Keine Verläufe als Schmuck, keine Schlagschatten, keine Emojis.

## Bausteine

Noch nicht in `style.css` enthalten sind die folgenden. Ergänze sie dort beim ersten Einsatz.

- **Knopf:** Mindesthöhe 44 px, Schrift 700. Haupt: Grund `--accent`, Text `--on-accent`. Neben: transparent, Rahmen 1 px `--text`.
- **Etikett:** Grund `--signal`, Text `#111a2e`, klein, 700.
- **Kennzahl-Kachel:** Grund `--surface`, Rahmen `--line`, oben kleine Beschriftung in `--muted`, darunter großer Wert in `--font-head` und Einheit klein ohne Versalien. Drei nebeneinander, auf dem Handy umbrechend. Zeige nur echte Werte, erfinde keine.

## Neue Seite

1. Vorhandene Seite als Vorlage nehmen (`header` mit `nav`, dann `main` mit genau einem `h1`).
2. `style.css` verlinken, `lang="de"` setzen.
3. Den Tab in der Navigation **aller** HTML-Dateien ergänzen, `aria-current="page"` nur auf der eigenen Seite.

## Vor dem Veröffentlichen prüfen

- [ ] Nur Variablen und lokale Schriften verwendet
- [ ] Hell und dunkel angesehen
- [ ] Breite 375 px und Desktop angesehen, nichts abgeschnitten oder von den Streifen verdeckt
- [ ] Kontrast mindestens 4,5 : 1, Fokus per Tastatur sichtbar
- [ ] Bilder mit `alt`-Text
- [ ] Deutsch, Du-Form, keine Klardaten (siehe `CLAUDE.md`)
