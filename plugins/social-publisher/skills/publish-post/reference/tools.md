# Tools

Tools version: 1

Write each block below to `.social-publisher/tools/<file name>` exactly as it appears, then write `1` to `.social-publisher/tools/VERSION`. Standard library only. None of these helpers publishes anything: they upload bytes and print the ids you need for the final call.

## split_upload.py

Uploads a file in byte ranges to a list of upload URLs, the way TikTok and LinkedIn ask for it. Prints one JSON line per part (and LinkedIn's ETags, which the finalize call needs).

```python
#!/usr/bin/env python3
"""Upload a file in byte ranges.

Usage:
  python3 split_upload.py tiktok   FILE UPLOAD_URL CHUNK_SIZE
  python3 split_upload.py linkedin FILE INSTRUCTIONS_JSON

tiktok:   PUT each chunk to the same URL with a Content-Range header.
          The last chunk absorbs the remainder (TikTok's rule).
linkedin: INSTRUCTIONS_JSON is the saved initializeUpload response.
          PUT each [firstByte, lastByte] range to its uploadUrl and
          print the ETags in order, as finalizeUpload expects them.
"""
import json
import os
import sys
import time
import urllib.request


def put(url, data, headers, tries=3):
    for attempt in range(tries):
        try:
            req = urllib.request.Request(url, data=data, method="PUT", headers=headers)
            with urllib.request.urlopen(req, timeout=300) as r:
                return r.status, r.headers.get("ETag")
        except urllib.error.HTTPError as e:
            if 400 <= e.code < 500:
                raise SystemExit(f"HTTP {e.code}: {e.read()[:300]!r}")
            if attempt == tries - 1:
                raise
        except OSError:
            if attempt == tries - 1:
                raise
        time.sleep(2 * (attempt + 1))


def tiktok(path, url, chunk):
    size = os.path.getsize(path)
    chunk = int(chunk)
    count = max(1, size // chunk)
    with open(path, "rb") as f:
        for i in range(count):
            start = i * chunk
            end = size - 1 if i == count - 1 else start + chunk - 1
            f.seek(start)
            data = f.read(end - start + 1)
            status, _ = put(url, data, {
                "Content-Type": "video/mp4",
                "Content-Length": str(len(data)),
                "Content-Range": f"bytes {start}-{end}/{size}",
            })
            print(json.dumps({"part": i, "range": [start, end], "status": status}))


def linkedin(path, instructions_path):
    value = json.load(open(instructions_path))
    value = value.get("value", value)
    etags = []
    with open(path, "rb") as f:
        for i, ins in enumerate(value["uploadInstructions"]):
            f.seek(ins["firstByte"])
            data = f.read(ins["lastByte"] - ins["firstByte"] + 1)
            status, etag = put(ins["uploadUrl"], data, {"Content-Type": "application/octet-stream"})
            etags.append(etag)
            print(json.dumps({"part": i, "status": status}))
    print(json.dumps({"video": value["video"], "uploadToken": value.get("uploadToken", ""), "uploadedPartIds": etags}))


if __name__ == "__main__":
    if len(sys.argv) >= 5 and sys.argv[1] == "tiktok":
        tiktok(sys.argv[2], sys.argv[3], sys.argv[4])
    elif len(sys.argv) >= 4 and sys.argv[1] == "linkedin":
        linkedin(sys.argv[2], sys.argv[3])
    else:
        raise SystemExit(__doc__)
```

## x_media_upload.py

Uploads a video to X in parts (initialize, append, finalize) and waits until X has processed it. Prints the media id. It does not post.

```python
#!/usr/bin/env python3
"""Upload a video to X and print its media id. Does not post.

Usage: python3 x_media_upload.py FILE
Reads X_ACCESS_TOKEN (OAuth 2.0 user token with media.write) from the
environment. Load it from .social-publisher/credentials.env first.
"""
import json
import os
import sys
import time
import urllib.request
import uuid

API = "https://api.x.com/2/media/upload"
CHUNK = 4 * 1024 * 1024


def call(url, token, data=None, headers=None, method="POST"):
    h = {"Authorization": f"Bearer {token}"}
    h.update(headers or {})
    req = urllib.request.Request(url, data=data, method=method, headers=h)
    try:
        with urllib.request.urlopen(req, timeout=300) as r:
            body = r.read()
            return json.loads(body) if body else {}
    except urllib.error.HTTPError as e:
        raise SystemExit(f"HTTP {e.code} on {url}: {e.read()[:400]!r}")


def multipart(fields, file_bytes):
    boundary = uuid.uuid4().hex
    out = b""
    for k, v in fields.items():
        out += f"--{boundary}\r\nContent-Disposition: form-data; name=\"{k}\"\r\n\r\n{v}\r\n".encode()
    out += (f"--{boundary}\r\nContent-Disposition: form-data; name=\"media\"; filename=\"chunk\"\r\n"
            "Content-Type: application/octet-stream\r\n\r\n").encode() + file_bytes + b"\r\n"
    out += f"--{boundary}--\r\n".encode()
    return out, f"multipart/form-data; boundary={boundary}"


def main(path):
    token = os.environ.get("X_ACCESS_TOKEN") or sys.exit("X_ACCESS_TOKEN is not set")
    size = os.path.getsize(path)
    init = call(f"{API}/initialize", token, json.dumps({
        "media_type": "video/mp4", "total_bytes": size, "media_category": "tweet_video",
    }).encode(), {"Content-Type": "application/json"})
    media_id = init["data"]["id"]
    with open(path, "rb") as f:
        index = 0
        while True:
            chunk = f.read(CHUNK)
            if not chunk:
                break
            body, ctype = multipart({"segment_index": index}, chunk)
            call(f"{API}/{media_id}/append", token, body, {"Content-Type": ctype})
            index += 1
    fin = call(f"{API}/{media_id}/finalize", token)
    info = fin.get("data", {}).get("processing_info")
    while info and info.get("state") in ("pending", "in_progress"):
        time.sleep(max(1, int(info.get("check_after_secs", 5))))
        st = call(f"{API}?command=STATUS&media_id={media_id}", token, method="GET")
        info = st.get("data", {}).get("processing_info")
    if info and info.get("state") == "failed":
        raise SystemExit(f"X could not process the video: {info}")
    print(json.dumps({"media_id": media_id, "segments": index}))


if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit(__doc__)
    main(sys.argv[1])
```

## save_tokens.py

Reads a token response (JSON) on stdin and writes the chosen fields into `.social-publisher/credentials.env`, without printing any secret. Prints only which keys it updated.

```python
#!/usr/bin/env python3
"""Store tokens from an OAuth response without printing them.

Usage: <token request> | python3 save_tokens.py ENV_FILE KEY=json_field [KEY=json_field ...]
Example: curl ... | python3 save_tokens.py .social-publisher/credentials.env \
           X_ACCESS_TOKEN=access_token X_REFRESH_TOKEN=refresh_token
Nested fields use dots (data.access_token).
"""
import json
import os
import sys


def pick(obj, path):
    for part in path.split("."):
        if not isinstance(obj, dict) or part not in obj:
            return None
        obj = obj[part]
    return obj


def main(env_path, pairs):
    raw = sys.stdin.read()
    try:
        data = json.loads(raw)
    except ValueError:
        raise SystemExit("The response was not JSON. Nothing saved. Check the request (not printing it here).")
    lines = open(env_path).read().splitlines() if os.path.exists(env_path) else []
    updated = []
    for pair in pairs:
        key, field = pair.split("=", 1)
        value = pick(data, field)
        if value is None:
            continue
        lines = [l for l in lines if not l.startswith(key + "=")]
        lines.append(f"{key}={value}")
        updated.append(key)
    if not updated:
        errors = {k: data.get(k) for k in ("error", "error_description", "message") if isinstance(data, dict) and k in data}
        raise SystemExit(f"No token fields found. Nothing saved. {errors}")
    fd = os.open(env_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    with os.fdopen(fd, "w") as f:
        f.write("\n".join(lines) + "\n")
    print("updated: " + ", ".join(updated))


if __name__ == "__main__":
    if len(sys.argv) < 3:
        raise SystemExit(__doc__)
    main(sys.argv[1], sys.argv[2:])
```
