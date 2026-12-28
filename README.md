# English edition of the documentaries: automatic conversion

Python project that produces a standalone English version of my [Turkish documentaries](https://github.com/zeyrekemir/documentary-video-production) in 4K.

Personal project by Mehmet Emir Zeyrek for his own English YouTube channel. The channel has just started, the first two videos have been online since December 2026. This repository presents the project; the source code is not public.

![Viewer notice before the video](bilder/hinweis.jpg)

## How it works

```mermaid
flowchart LR
  K[Turkish project] --> U[Conversion to English]
  U --> P[Search for remaining Turkish text]
  P --> R[Rendering in 4K]
  S[Speech output EN, recording TR] --> R
  R --> V[Video]
  T[Text files per language] --> B[Titles, descriptions, thumbnails]
```

- **Conversion:** a program copies the project, translates interface and branding and lists every text that is still missing.
- **Check before rendering:** remaining Turkish text is found before any computing time is spent.
- **Subtitles:** taken from the original English recording, not translated back.
- **Languages:** titles, descriptions and thumbnails in 22 languages, including right-to-left scripts.

| Map | 3D reconstruction |
|---|---|
| ![Map with crime scenes](bilder/karte.jpg) | ![3D reconstruction of a traffic stop](bilder/3d-szene.jpg) |

## How the content is handled

The videos are based on footage and documents released by public authorities, supplemented by press reports. Injuries and private details are blurred, reconstructed scenes are labelled.

## Technologies

Python (Pillow, NumPy), FFmpeg, Blender, Whisper, Google Cloud Text-to-Speech, ElevenLabs. Aerial images from USDA/USGS, road data from OpenStreetMap.

## Development

Developed with AI assistance.
