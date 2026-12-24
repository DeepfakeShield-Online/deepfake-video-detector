[![DeepFakeShield — Deepfake Video Detector](https://raw.githubusercontent.com/DeepfakeShield-Online/deepfake-video-detector/main/banner.svg)](https://deepfakeshield.online/deepfake-video-detector/)

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-E65516?style=for-the-badge)](https://deepfakeshield.online/) [![API reference](https://img.shields.io/badge/API_reference-313236?style=for-the-badge)](https://deepfakeshield.online/deepfake-detection-api/docs/) [![Try online](https://img.shields.io/badge/Try_online-505156?style=for-the-badge)](https://deepfakeshield.online/deepfake-video-detector/)

> [!IMPORTANT]
> **🔑 Get your API key at [deepfakeshield.online](https://deepfakeshield.online/)**
>
> Sign in and open the [Developer Dashboard](https://deepfakeshield.online/dashboard/developers). Generate a key or use **Copy** to copy your existing key anytime. One key works for image, video and face liveness checks.
>
> Keep your key on your server. Send it with each request as `Authorization: Bearer YOUR_API_KEY`.

# Deepfake Video Detector API

Has someone altered a face in a video? Send an MP4 or MOV clip to DeepFakeShield and use the result to decide which recordings deserve a closer look.

| DeepFakeShield REST API | Accepted media | Default limits | Per completed check |
| --- | --- | --- | --- |
| `POST /v1/video/check` | MP4 or MOV | 50 MiB · 60 seconds · 2,073,600 pixels | **5 credits** |

## 💡 Use cases

- **Newsrooms** · Check a viral interview clip and compare it with the full recording before quoting the speaker.
- **Content moderation** · Prioritize reported videos for human review when the detector flags facial manipulation.
- **Impersonation reports** · Examine a suspected fake endorsement and confirm it through the person’s official channels.

> [!TIP]
> Choose a segment where the face is clearly visible. A facial check cannot verify the audio or the speaker’s claims.

## 🚀 Get started

Choose one example for your first check. Both downloadable scripts handle the upload and wait for the result. Each new upload starts a separate job.

**[Node.js](#nodejs) · [Python](#python) · [cURL](#curl)**

<a id="nodejs"></a>

### 🟢 Run the JavaScript example with Node.js

**[Download check.js](https://github.com/DeepfakeShield-Online/deepfake-video-detector/raw/refs/heads/main/check.js)** · [View source](check.js) · Node.js 22+ · No npm packages required

Save `check.js` and your sample in the same folder. Open a terminal there and check your version with `node --version`. Copy your key from the [developer dashboard](https://deepfakeshield.online/dashboard/developers). Run one of the following commands and paste the key at the hidden prompt. Skip this step if `DEEPFAKESHIELD_API_KEY` is already set.

**Windows PowerShell**

```powershell
$env:DEEPFAKESHIELD_API_KEY = [System.Net.NetworkCredential]::new('', (Read-Host 'API key' -AsSecureString)).Password
```

**Bash on Linux or macOS**

```bash
read -rs -p 'API key: ' DEEPFAKESHIELD_API_KEY && export DEEPFAKESHIELD_API_KEY
echo
```

In the same terminal, replace `clip.mp4` with your filename and run this command.

```bash
node check.js clip.mp4
```

The script uploads your file, prints the job ID and polls for a JSON result. Each completed check costs **5 credits**. Resume an existing job with `node check.js --job YOUR_JOB_ID` to avoid another upload. Use `node check.js --help` for usage. Keep the key on your server and close the terminal when finished.

<a id="python"></a>

### 🐍 Run the Python example

**[Download check.py](https://github.com/DeepfakeShield-Online/deepfake-video-detector/raw/refs/heads/main/check.py)** · [View source](check.py) · Python 3.9+ · No packages to install

1. Save the script and your video in the same folder. Open a terminal there.
2. Run the command below, replacing `clip.mp4` with your filename. On Windows, use `py` if `python` is unavailable. On macOS or Linux, use `python3` if needed.
3. Paste your key from the [developer dashboard](https://deepfakeshield.online/dashboard/developers) at the hidden prompt and press Enter. If you already set `DEEPFAKESHIELD_API_KEY`, the script uses it automatically.

```bash
python check.py clip.mp4
```

The script uploads your file to DeepFakeShield, prints a job ID and waits for JSON results. Each completed check uses **5 credits**. Only upload media you have permission to share. Keep your key private.

**Interrupted?** Run `python check.py --job YOUR_JOB_ID` to retrieve the result without submitting another upload. For help, run `python check.py --help`.

## 🔌 Integrate the API into your application

The examples below use an environment variable. The standalone script above also works without one.

### 1. Configure your API key

Choose an [API credit pack](https://deepfakeshield.online/deepfake-detection-api/). Website credits and API credits have separate balances. Use a server-side secret manager in production. For a local test, set the variable in your terminal using the placeholder below as a guide.

```bash
# Bash
export DEEPFAKESHIELD_API_KEY='YOUR_API_KEY'
```

```powershell
# Windows PowerShell
$env:DEEPFAKESHIELD_API_KEY = 'YOUR_API_KEY'
```

Keep the real key out of Git, shell history, frontend code and issue reports. Use only media you have permission to upload.

### 2. Python integration with Requests

Install Requests with `python -m pip install requests`. Save this example as `example.py` and run `python example.py clip.mp4` from the folder containing your sample. Each new run submits a new job.

```python
import os, sys, time, uuid
from pathlib import Path
import requests

base = "https://api.deepfakeshield.online/v1"
headers = {"Authorization": "Bearer " + os.environ["DEEPFAKESHIELD_API_KEY"]}
request_id = str(uuid.uuid4())
print("Request ID:", request_id)
path = Path(sys.argv[1])
with path.open("rb") as media:
    response = requests.post(
        base + "/video/check",
        headers={**headers, "Idempotency-Key": request_id},
        files={"media": (path.name, media)}, timeout=120,
    )
response.raise_for_status()
job_id = response.json()["job_id"]
print("Job ID:", job_id)
for attempt in range(60):
    time.sleep(min(2 + attempt, 5))
    response = requests.get(f"{base}/jobs/{job_id}", headers=headers, timeout=30)
    response.raise_for_status()
    job = response.json()
    if job["status"] == "completed":
        print(job["result"], job.get("confidence"), job.get("details"))
        break
    if job["status"] not in ("pending", "processing"):
        raise SystemExit(job["status"])
else:
    raise SystemExit(f"Resume polling job {job_id} later.")
```

<a id="curl"></a>

### 3. Submit a request with cURL

In Bash, submit once. HTTP 202 means the upload was accepted. Copy the returned `job_id` into the second command.

```bash
REQUEST_ID=$(python -c 'import uuid; print(uuid.uuid4())')
curl -sS 'https://api.deepfakeshield.online/v1/video/check' \
  -H "Authorization: Bearer $DEEPFAKESHIELD_API_KEY" \
  -H "Idempotency-Key: $REQUEST_ID" \
  -F 'media=@clip.mp4'
```

```bash
JOB_ID='REPLACE_WITH_JOB_ID'
curl -sS "https://api.deepfakeshield.online/v1/jobs/$JOB_ID" \
  -H "Authorization: Bearer $DEEPFAKESHIELD_API_KEY"
```

## 📊 Reading the result

Repeat only the GET every 2–5 seconds while the status is `pending` or `processing`. Stop on `completed`, `failed` or `model_not_configured`.

Illustrative excerpt from a completed response

```json
{
  "status": "completed",
  "result": "fake",
  "confidence": 0.87,
  "credits_charged": 5
}
```

A fake result flags the clip for review. Compare it with the original recording before drawing conclusions. Confidence is a model score. A completed check consumes credits regardless of the verdict.

## 🛠️ Troubleshooting

| HTTP | Next step |
| --- | --- |
| 401 or 402 | Check the bearer key or API balance with `GET /v1/balance`. |
| 409 | Reuse a request ID only for an uncertain retry with identical bytes and the same model. |
| 413 or 415 | Check the size and format against the table above. |
| 429 | Respect `Retry-After` and reduce concurrency. Resume an existing job by ID. |

## 🌐 Explore DeepFakeShield

**[Try the video detector online](https://deepfakeshield.online/deepfake-video-detector/)** · [API credit packs](https://deepfakeshield.online/deepfake-detection-api/) · [All developer guides](https://github.com/DeepfakeShield-Online)

[Full API reference](https://deepfakeshield.online/deepfake-detection-api/docs/) · [Deepfake Image Detector](https://github.com/DeepfakeShield-Online/deepfake-image-detector) · [Face Liveness Detector](https://github.com/DeepfakeShield-Online/face-liveness-detector)

## 💬 Contact & Support

Need help integrating the API, understanding a detection result, or choosing a credit pack? Reach the DeepFakeShield team through any of these channels.

- 📧 **Email** · [contact@deepfakeshield.online](mailto:contact@deepfakeshield.online)
- 💬 **WhatsApp** · [+1 (786) 490-7472](https://wa.me/17864907472)
- ✈️ **Telegram** · [@deepfakeshield_online](https://t.me/deepfakeshield_online)

For API issues, include the endpoint and HTTP status code if available. Please leave out API keys and personal data.
