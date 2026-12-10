# User flow

```mermaid
flowchart LR
  S1["1. Owner enters code<br/>at google.com/device"] --> S2["2. Owner picks his channel<br/>and clicks Allow (once)"]
  S2 --> S3["3. Video, title, description,<br/>tags, thumbnail ready"]
  S3 --> S4["4. yt.py upload:<br/>videos.insert + thumbnails.set"]
  S4 --> S5["5. Publish time set<br/>via status.publishAt"]
  S5 --> S6["6. Video goes live on<br/>owner's channel on schedule"]
```
