# All-in-One Downloader API

Ek chhota Flask API jo kisi bhi video link ka info nikaal ke download links return karta hai.
Andar se ye savethevideo ke upstream API ko call karta hai (task create → poll → result parse).

## Endpoints

| Method | Path | Description |
| ------ | ---- | ----------- |
| GET | `/` | API info aur usage |
| GET | `/api?url=<video_url>` | Download links extract karo |
| POST | `/api` with JSON `{"url": "..."}` | Wahi kaam, JSON body ke saath |

### Example

```
GET /api?url=https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

Response:

```json
{
  "success": true,
  "task_id": "...",
  "source_url": "...",
  "count": 1,
  "videos": [
    {
      "title": "...",
      "url": "...",
      "ext": "mp4",
      "format": "...",
      "format_id": "...",
      "thumbnail": "...",
      "description": "...",
      "webpage_url": "...",
      "formats": [
        { "url": "...", "ext": "mp4", "format": "...", "format_id": "...", "protocol": "https" }
      ]
    }
  ]
}
```

Error hone par `success: false` aur `error` field aata hai (400 / 502 / 500 status ke saath).

## Local run

```bash
pip install -r requirements.txt
python main.py
# http://localhost:5000
```

## Deploy (Vercel)

Repo me `vercel.json` already hai, to:

```bash
vercel
```

Ya Vercel dashboard me repo import kar do — build setting apne aap detect ho jayegi.

## Files

- `main.py` — Flask app (routes + upstream call + result parsing)
- `requirements.txt` — flask, requests
- `vercel.json` — Vercel config
