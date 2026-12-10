# User flow

```mermaid
flowchart TD
  S1["1. Owner opens google.com/device<br/>and enters the code"] --> S2["2. Owner selects his channel account<br/>and clicks Allow (one time)"]
  S2 --> S3["3. Finished video, title, description,<br/>tags and thumbnail are prepared"]
  S3 --> S4["4. yt.py upload: resumable videos.insert<br/>+ thumbnails.set"]
  S4 --> S5["5. Publish time set with status.publishAt<br/>(e.g. 17:00 Moscow time)"]
  S5 --> S6["6. Video goes live on the owner's channel<br/>at the scheduled time"]
  S6 --> S7["Owner can revoke access any time<br/>in Google account settings"]
```
