# Englische Ausgabe der Dokumentationen: automatische Umstellung

Python-Projekt, das meine [türkischen Dokumentationen](https://github.com/zeyrekemir/documentary-video-production) als eigenständige englische Fassung in 4K erzeugt.

Eigenes Projekt von Mehmet Emir Zeyrek für einen eigenen englischsprachigen YouTube-Kanal. Der Kanal ist im Aufbau, die ersten zwei Videos sind seit Dezember 2026 online. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

![Hinweis für Zuschauer vor dem Video](bilder/hinweis.jpg)

## Ablauf

```mermaid
flowchart LR
  K[Türkisches Projekt] --> U[Umstellung auf Englisch]
  U --> P[Suche nach übrigem türkischem Text]
  P --> R[Rendern in 4K]
  S[Sprachausgabe EN, Aufnahme TR] --> R
  R --> V[Video]
  T[Textdateien je Sprache] --> B[Titel, Beschreibungen, Vorschaubilder]
```

- **Umstellung:** Ein Programm kopiert das Projekt, übersetzt Oberfläche und Marke und listet alle Texte auf, die noch fehlen.
- **Prüfung vor dem Rendern:** Bleibt türkischer Text übrig, fällt das auf, bevor Rechenzeit verbraucht wird.
- **Untertitel:** Stammen aus der englischen Originalaufnahme und nicht aus einer Rückübersetzung.
- **Sprachen:** Titel, Beschreibungen und Vorschaubilder in 22 Sprachen, auch von rechts nach links.

| Karte | 3D-Rekonstruktion |
|---|---|
| ![Karte mit Tatorten](bilder/karte.jpg) | ![Nachgestellte Verkehrskontrolle in 3D](bilder/3d-szene.jpg) |

## Umgang mit den Inhalten

Grundlage sind Aufnahmen und Unterlagen, die Behörden veröffentlicht haben, ergänzt durch Presseberichte. Verletzungen und private Angaben werden unkenntlich gemacht, nachgestellte Szenen sind gekennzeichnet.

## Technik

Python (Pillow, NumPy), FFmpeg, Blender, Whisper, Google Cloud Text-to-Speech, ElevenLabs. Luftbilder von USDA/USGS, Straßendaten von OpenStreetMap.

## Entwicklung

Entwickelt mit Unterstützung von KI.
