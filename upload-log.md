# Echo Upload: end-to-end upload run (Dec 10, 2026)

```
$ python yt.py whoami
UCdFjNXrhqMLwHFGzKjelLVw  Эхо Судеб | Истории из жизни

$ python yt.py upload --video "Мелкие цифры — видео.mp4" --title "«Сдайте ключ от сейфа»..." \
    --desc-file desc.txt --tags "..." --privacy private --thumb "Мелкие цифры — обложка.jpg"
uploaded 9% ... 45% ... 81% ... 90%
VIDEO_ID wIxjIx_I88s https://youtu.be/wIxjIx_I88s
status: {'uploadStatus': 'uploaded', 'privacyStatus': 'private', 'selfDeclaredMadeForKids': False}
thumbnail set
```

- Endpoints: videos.insert (resumable upload), thumbnails.set, videos.update (status.publishAt), videos.list, channels.list
- OAuth: Google device flow, scope https://www.googleapis.com/auth/youtube, single user (the channel owner)
- The video is locked to private because the project is not audited yet; publishAt is ignored.
