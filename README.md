# Circuscompany Character DNA & Visual QA PoC (`Ppuri-ADN`)

> **Multimodal Character DNA, Original Kids' Music & Automated Visual QA Gates** — tailored for **Circuscompany** (`WAGZAK`, `WAGZAK RUN`, `WAGZAK PLAY`, `Quiga`).
>
> Built by **Sergio Adrián Pérez Villarreal** (`sergio@talentico.com.mx`, Nuevo León, México).

---

## Overview

Scaling generative AI assets across children's EdTech apps without deterministic schemas and pre-release QA gates creates anatomical drift, broken localization, and cluttered UI. This static proof-of-concept demonstrates:

1. **Canonical Character DNA (`dna/character_dna.json`):** Locks 3D-clay visual identity, brand HEX palette (`#7A4E2D`, `#6BBF59`, `#FFFFFF`, `#F4A29E`), single upper tooth, 3-leaf crown sprout, and explicit `"ears_allowed": false`.
2. **Deterministic QA Gate & Rejection Log (`dna/qa_rubric.json`):** Documents rules `QA-01` through `QA-05` and quarantines three real generative takes where the model hallucinated ears (`QA-04` auto-reject).
3. **Multimodal Kids' Media Alignment:** Features the approved hero showcase video, four multi-angle turnaround reference sheets, three scene adaptability stills, and two original children's songs (`씨앗에서 새싹으로 ("From Seed to Sprout")` and `Upbeat Dance Track`).
4. **Audit-to-Orchestration Bridge:** Directly maps findings from the 2-hour Circuscompany Product, UX, QA, and Localization Audit to architectural & QA controls—including a persistent `EN` / `ES` / `KR` language switcher saved in `localStorage` and an interactive Korean-speaking Ppuri bot introducing `https://wagzak.io/`.

---

## Repository Folder Map

```text
Ppuri-ADN/
├── index.html                                  # Zero-backend single-page showcase (HTML5 + Tailwind CDN + vanilla JS)
├── README.md                                   # Repository documentation & asset map
├── .gitignore                                  # Excludes raw local staging files and OS artifacts
├── dna/
│   ├── character_dna.json                      # Canonical Ppuri 3D-clay character DNA & never-do guardrails
│   └── qa_rubric.json                          # Deterministic QA verification rules (QA-01 to QA-05)
├── docs/
│   ├── sergio_perez_resume_en_es.pdf          # Bilingual Resume / CV (EN & ES, 4 Pages)
│   ├── sergio_perez_application_en.pdf         # Multi-Agent AI Orchestrator Application
│   └── circuscompany_audit_report_en.pdf       # Product, UX, QA, and Localization Audit Report
└── assets/
    ├── og-preview.jpg                          # OpenGraph social preview card (1200x630, < 300KB)
    ├── video/
    │   ├── hero_showcase.mp4                   # Approved main showcase video (QA passed)
    │   ├── ppuri_bot_loop.mp4                  # Muted looping video for floating Korean-speaking Ppuri bot
    │   ├── qa_reject_01_ears.mp4               # Rejected take #01 (QA-04: hallucinated ears)
    │   ├── qa_reject_02_ears.mp4               # Rejected take #02 (QA-04: side ears & 2-leaf drift)
    │   ├── qa_reject_03_ears.mp4               # Rejected take #03 (QA-04: profile ear artifact)
    │   └── posters/
    │       ├── hero_poster.jpg
    │       ├── ppuri_bot_poster.jpg
    │       ├── qa_reject_01.jpg
    │       ├── qa_reject_02.jpg
    │       └── qa_reject_03.jpg
    ├── turnaround/
    │   ├── character_view_01.png               # Angle View 01 — Front / Hero Reference
    │   ├── character_view_02.png               # Angle View 02 — Three-Quarter / 6-Pose Reference
    │   ├── character_view_03.png               # Angle View 03 — Side / 9-Emotion Consistency
    │   └── character_view_04.png               # Angle View 04 — Rear / 360° Full Turnaround
    ├── scenes/
    │   ├── scene_01.png                        # Forest app discovery scene still
    │   ├── scene_02.png                        # Rhythm & dance groove scene still
    │   └── scene_03.png                        # Active play movement scene still
    └── audio/
        ├── calm_kids_track.mp3                 # 씨앗에서 새싹으로 ("From Seed to Sprout")
        ├── dance_track.mp3                     # Upbeat Dance Track (Original Kids' Song)
        ├── ppuri_adventure.mp3                 # 뿌리의 모험 (interactive clay stage audio with lip-sync)
        ├── ppuri_bot_voice.mp3                 # Trimmed hover-only voice clip for Ppuri bot
        └── sergio_message_kr.mp3               # Korean audio for Sergio's personal closing message
    └── ui/
        └── golden_play_btn.png                 # Cutout glowing golden play medallion button
    └── interactive/
        └── ppuri_clay_stage.html               # Interactive 3D-clay Ppuri face sandbox module
```

---

## QA Gate Rules Summary (`dna/qa_rubric.json`)

| Rule ID | Check | Severity | Enforcement |
| :--- | :--- | :--- | :--- |
| `QA-01` | Visual Style & Matte 3D-Clay Shader Consistency | `HIGH` | Flag & re-anchor |
| `QA-02` | Color Palette (`#7A4E2D`, `#6BBF59`), 3-Leaf Sprout & Single Tooth | `HIGH` | Reject & re-anchor |
| `QA-03` | Persistent Locale State (`EN`/`ES`/`KR`) & 100% UI String Parity | `CRITICAL` | Block release |
| `QA-04` | Anatomical Integrity & Zero Ear Hallucination (`ears_allowed: false`) | `CRITICAL` | `AUTO_REJECT` |
| `QA-05` | Container Bounds, Layout Hygiene & Child-Safe Media Pacing | `HIGH` | Hold release |

---

## Local Preview & Deployment

### Preview Locally
Run any static file server from the repository root (zero build step or dependencies required):

```bash
python -m http.server 8080
```

Then open `http://localhost:8080/` in your browser.

### Replace or Drop In Updated Assets
Keep filenames identical inside `assets/video/`, `assets/turnaround/`, `assets/scenes/`, `assets/audio/`, and `docs/` and reload—`index.html` binds directly to those canonical paths.

### Deploy
- **GitHub Pages:** Push to `main` on `https://github.com/Arcano3Ai/Ppuri-ADN` and enable GitHub Pages from the root branch (`/`).
- **Vercel / Static Hosting:** Deploy the root directory directly with no build command needed.

---

## Author & Contact

- **Sergio Adrián Pérez Villarreal**
- Email: `sergio@talentico.com.mx`
- Location: Nuevo León, México
- Repository: `https://github.com/Arcano3Ai/Ppuri-ADN`
