---
name: file-upload
description: When user asks to upload a file, or one is needed for PR descriptions, use skill.
metadata:
  harness: [claude, codex]
  platform: [darwin, linux]
  scope: fleet
  requires: "FILE_HOST_URL, and FILE_HOST_TOKEN or the token file ~/.config/file-upload/token"
---

# File upload

Upload files to your own file host at `FILE_HOST_URL` and return the permanent public URL from
the response body. Authenticate with `FILE_HOST_TOKEN`, or the token in
`~/.config/file-upload/token` when the variable is unset. If the URL or token is missing, tell the user
instead of guessing; never print the token.

## Upload

```bash
curl -sS --fail-with-body -X PUT -T <path-to-file> \
  -H "X-Upload-Token: ${FILE_HOST_TOKEN:-$(cat ~/.config/file-upload/token)}" \
  "$FILE_HOST_URL/<filename>"
```

- Files up to 100 MB each (the most a free-plan Worker accepts). Over that, compress first:
  `ffmpeg -i in.mov -vcodec libx264 -crf 28 out.mp4`.
- The host accepts `PUT /<filename>` with an `X-Upload-Token` header and answers with the public URL.
  A small Cloudflare Worker in front of an R2 bucket is enough.
- Use only the file's basename for `<filename>`, URL-encoded (`login%20flow.mp4`), such as
  `login-flow.mp4`. The server slugifies it and adds a random suffix, so names do not need to be
  unique.
- Treat the response body as the permanent public URL and use it directly.
- On HTTP 401, report that the token is wrong or unset. Do not retry.

## Use the URL in GitHub

- Embed images (`png`, `jpg`, `gif`, `webp`) as `![description](URL)`.
- Link videos (`mp4`, `mov`, `webm`) as `[🎥 screen recording](URL)` because GitHub does not
  inline-play externally hosted video.
- When an inline preview genuinely helps and the clip is shorter than about 30 seconds, also
  upload a GIF preview:

```bash
ffmpeg -i recording.mp4 -vf "fps=10,scale=800:-1" -loop 0 preview.gif
```

Embed the GIF and link the full-quality video below it.
