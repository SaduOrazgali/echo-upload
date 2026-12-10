# Architecture

```mermaid
flowchart LR
  A["Channel owner<br/>(single user)"] -->|"runs"| B["Echo Upload script yt.py<br/>(private cloud workspace)"]
  B -->|"OAuth 2.0 device flow<br/>scope: youtube"| C["Google OAuth server"]
  C -->|"refresh token<br/>(stored privately)"| B
  B -->|"videos.insert, thumbnails.set,<br/>videos.update publishAt,<br/>videos.list, channels.list"| D["YouTube Data API v3"]
  D --> E["Owner's channel<br/>Эхо Судеб"]
```
