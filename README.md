# CODE 911 Documentary: englische Ausgabe von KOD 911

Python-Projekt, das die türkischen Dokumentationen von [KOD 911](https://github.com/zeyrekemir/kod-911) als eigenständige englische Fassung in 4K erzeugt.

Eigenes Projekt von Mehmet Emir Zeyrek für den YouTube-Kanal [CODE 911 Documentary](https://www.youtube.com/@CODE911Documentary). Der Kanal ist im Aufbau, die ersten zwei Videos sind seit Dezember 2026 online. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich.

![Titelbild von CODE 911](bilder/titel.jpg)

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

![Hinweis für Zuschauer vor dem Video](bilder/hinweis.jpg)

## Umgang mit den Inhalten

Grundlage sind Aufnahmen und Unterlagen, die Behörden veröffentlicht haben, ergänzt durch Presseberichte. Verletzungen und private Angaben werden unkenntlich gemacht, nachgestellte Szenen sind gekennzeichnet.

## Technik

Python (Pillow, NumPy), FFmpeg, Blender, Whisper, Google Cloud Text-to-Speech, ElevenLabs. Luftbilder von USDA/USGS, Straßendaten von OpenStreetMap.

## Entwicklung

Entwickelt mit Unterstützung von KI.
