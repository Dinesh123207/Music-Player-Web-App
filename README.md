<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Music-Player-Web-App — Project Banner" />
</p>

# Music Player Web App (Django)

## Detailed Summary

Full-stack Django music streaming & player web application located in `music-player-master/`. Includes separate `authentication/` and `musicapp/` apps, media asset serving (`media/`), static CSS/JS UI (`static/`, `templates/`), and SQLite storage (`db.sqlite3`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  USER["Browser Audio Player"] --> DJ["Django (musicplayer/)"]
  DJ --> AUTH["authentication/"]
  DJ --> APP["musicapp/"]
  DJ --> MEDIA["media/ & static/"]
  DJ --> DB["db.sqlite3"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. User authenticates via authentication app"] --> B["2. Browses/searches tracks served by musicapp"]
  B --> C["3. Browser streams audio file from media/"]
  C --> D["4. Playback state & playlists managed in Django templates"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python, Django (`music-player-master/`) |
| **Database** | SQLite (`db.sqlite3`) |
| **Frontend** | HTML, CSS, Django Templates, Static Media |

## Getting Started

```bash
cd music-player-master
pip install -r requirements.txt
python manage.py runserver
```
