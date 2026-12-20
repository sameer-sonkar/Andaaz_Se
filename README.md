# Andaaz Se

Turn a cooking video into an editable recipe. When the cook says “thoda sa”, replay the gesture, pin the useful moment and write what a first-time cook should see.

[Open the live demo](https://54.90.134.13/) · [Try Dadi’s gajar ka halwa](https://54.90.134.13/#example) · [Deploy to EC2](#deploy-to-ec2)

The demo accepts **MP4, MOV and WebM videos up to 15 minutes and 2 GiB**. You can try the sample without uploading a family recording.

## How a video becomes a recipe

You can record a family member cooking or upload a video you already have. The browser sends it to the [API](backend/main.py) and checks on the job while a [background worker](backend/worker.py) prepares the clip, transcribes the narration and drafts the recipe.

Here’s how the live demo handles two lines from a halwa recipe.

- **“Add a little ghee.”** The app adds ghee to the ingredient list, leaves the amount blank and flags the step for review. It looks for movement near those words to suggest a moment you can replay.
- **“Stir the carrots until the water dries up.”** The app keeps “until the water dries up” as the cue for when to move on.

You can [compare frames](frontend/components/Evidence.tsx), pin the moment that shows the texture best and edit the instructions. The original transcript stays available alongside your edits. Save the recipe to **My cookbook** and use **Cook mode** to follow it one step at a time.

## Tech stack

| Part | What we used | What it does |
| --- | --- | --- |
| [Frontend](frontend/package.json) | Next.js 16, React 19, TypeScript, CSS and Lucide React | Node.js 24 builds the interface as static files. React handles recording, recipe review and the cookbook in the browser. |
| Browser features | [MediaRecorder](frontend/components/Capture.tsx) and the [Web Speech API](frontend/components/Reader.tsx) | The browser records video and audio. In Cook mode, it can read each step aloud. |
| [Backend](backend/main.py) | Python 3.12, FastAPI, Uvicorn and Pydantic | Uvicorn runs FastAPI, which serves the site, accepts uploads and reports job progress. Pydantic validates recipe edits. |
| [Video processing](backend/media.py) | FFmpeg and PyAV | FFmpeg converts recordings to MP4 and extracts one preview frame per second. PyAV checks the duration and audio track. |
| [Speech and motion](backend/engines.py) | faster-whisper and NumPy | On the demo’s CPU, Whisper produces timestamped English text. NumPy compares nearby frames to find movement around phrases like “this much.” |
| [Recipe generation](backend/recipe.py) | Python pattern matching | The CPU engine finds cooking actions, ingredients, quantities and cues. It links each draft step to its source in the transcript. |
| [Storage](backend/store.py) | SQLite and the local filesystem | SQLite holds the job queue, transcripts and recipes. Processed videos and frames live on disk. |
| [Deployment](#deploy-to-ec2) | Docker, Ubuntu, Amazon EC2, EBS, Nginx and Certbot | One container runs the app on EC2. EBS keeps recipes across updates. Nginx serves the site over HTTPS and Certbot renews the certificate. |
| [Testing](requirements-dev.txt) | pytest, FastAPI TestClient, Playwright and the TypeScript compiler | Tests cover the API, recipe logic and [browser workflow](tests/browser_flow.py). The compiler checks frontend types. |

### Optional AI engines

The live demo uses the CPU. Two other [processing modes](#what-runs-where) can describe what appears on screen and use the [frame matcher](ml/src/align.py) to rank images for each step.

- The [GPU pipeline](ml/inference.py) runs on PyTorch and CUDA. Whisper transcribes the audio. Hugging Face Transformers runs Qwen2.5-VL to caption frames and Qwen2.5 to write the recipe. [Tesseract](ml/src/ocr.py) can also read on-screen labels.
- The [AWS pipeline](#optional-aws-processing) uses Boto3 to work with Amazon S3 and Amazon Transcribe. A Strands agent sends the transcript and selected frames to Amazon Bedrock.

## How we use AWS

The public demo runs on **Amazon EC2** in N. Virginia (`us-east-1`). With `ENGINE=cpu`, faster-whisper transcribes the recording and our Python code turns it into recipe steps on the same instance. We tested the full upload-to-recipe flow with the [synthetic speech clip](tests/fixtures/speech.mp4).

| Service | Role in the deployment |
| --- | --- |
| Amazon EC2 | An Ubuntu `m7i-flex.large` instance runs Nginx and Docker. FastAPI serves the exported Next.js site and processes one video at a time in a background worker. |
| Amazon EBS | A 50 GiB gp3 disk backs the Docker volumes. `andaaz-recipes` holds the SQLite database, processed clips and frames. `andaaz-whisper` caches the speech model. |
| Amazon VPC security groups | HTTP and HTTPS reach Nginx on ports 80 and 443. SSH is restricted to the administrator’s IP. Docker publishes the app on `127.0.0.1:8000` for Nginx. |
| AWS IAM | An [EC2 instance role](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) supplies temporary credentials to Boto3 when the AWS processing engine is enabled. |

### Optional AWS processing

The [AWS adapter](backend/aws.py) matches speech to what the cook does on screen. **We haven't verified this path end to end.** Amazon Bedrock returned `Operation not allowed` when we tested model access, so we configured the demo to use the CPU. Failed AWS jobs do not automatically retry on the CPU.

1. FFmpeg extracts mono audio. The backend uses **Boto3** to put the WAV file in a private **Amazon S3** bucket under `andaaz/`. The full video stays on EC2.
2. **Amazon Transcribe** returns word timestamps for Hindi (`hi-IN`) or Indian English (`en-IN`). The worker reads the transcript from S3 and groups the words into numbered segments.
3. We use the **Strands Agents** Python SDK to send those segments and up to 16 timestamped frames to **Amazon Bedrock**. The agent asks the model for recipe steps, the speech segments behind each step and visual cues.
4. The [frame matcher](ml/src/align.py) ranks the candidate moments for each step. The cook can replay and correct the match before saving.

The worker tries to delete the Transcribe job, audio and transcript after transcription. Supplying your own timestamped transcript skips these AWS calls.

## Start on Windows

1. Extract the packaged app to a writable folder. For a Git clone or GitHub source ZIP, follow the [frontend build steps](#development) first.
2. Install 64-bit Python 3.12 or use your existing Python 3.11 or 3.13 installation.
3. Double-click **Start-Windows.bat**. On the first run it creates a local virtual environment, installs the Python packages and opens [the app](http://127.0.0.1:8000). Keep the terminal open. Press Ctrl+C to finish.

The packaged app includes a built Next.js frontend. You only need Node.js to change or rebuild it. Run from the extracted folder. If using PowerShell, the equivalent command is `py -3.13 launch.py` for Python 3.13. On macOS or Linux run `python3 launch.py`. Port 8000 must be free.

### Prepare for the demo

Run `python launch.py --prepare` once online using the same user account as the demo. This installs dependencies, downloads the default multilingual Whisper base model (about 148 MB) and transcribes the included English test clip. The test pattern and synthetic voice exercise the pipeline. They do not demonstrate visual cooking accuracy. Set `HF_HUB_OFFLINE=1` in .env after the download for offline use.

- Choose **Sample recipe** to explore the handwritten halwa example. It uses an illustrative photo and authored steps.
- Choose **Upload video** or **Record** for an actual draft. The server normalizes the video to H.264/AAC MP4. A browser that cannot play the original format may still play the processed clip.
- Pick Hindi, English or automatic detection. Give the dish a name. CPU mode translates speech into English and groups it into draft instructions. Recipe names default to “Family recipe” on CPU.
- Use **½× speed** and **Compare before & after**. Click a thumbnail or scrub the video and click **Pin**. A suggested moment can be wrong, especially with a moving camera.
- Check measurements, revise the instructions and add missing cues. Mark reviewed steps, then save. **Cook mode** shows one step at a time. Read-aloud uses the voices available in the browser.
- If speech is unclear, upload again and select **Use my own timestamped transcript**. Add one line per step. This mode skips model downloads and external inference.

```text
00:00 Warm a little ghee in the pan.
00:05 Add the grated carrots and stir until the strands soften.
00:14 Pour in the milk.
```

**Privacy and storage.** Ask permission before filming or uploading. The live demo processes recordings on EC2. A random HTTP-only cookie identifies your cookbook. Clearing cookies or switching browsers or hosts gives you a different cookbook. The app keeps drafts, frames and processed recordings for 30 days from the last save by default, under `var/` locally or `/data` in Docker. Cleanup runs hourly. Delete a recipe sooner from **My cookbook**. Export JSON for recipe data and transcript, or print to PDF for a permanent cooking copy. Neither export embeds the entire recording.

## What runs where

| Mode | Speech and frames | What to check |
| --- | --- | --- |
| CPU, default | Faster Whisper, phrase splitting, common ingredient names, explicit amounts and cue words. Samples local motion near vague language. | Motion can be a camera move. The CPU path does not identify objects, infer spoon sizes or translate a gesture into grams. |
| Manual transcript | User-provided timestamps, original frames and local motion analysis. | Text remains in the supplied language. Each line becomes a step. |
| GPU, optional | The original ml/inference.py CLI invokes Whisper, Qwen vision and text, grounding, and optional yellow-label OCR. | Requires a dedicated CUDA environment. Weak captions and unit conflicts need review. |
| AWS, optional | S3, Amazon Transcribe, a Strands agent using a multimodal Bedrock model, then the original frame matcher. | Cloud charges apply. Only enable after configuring access controls, retention and consent. |

All modes save the draft separately from the supporting evidence. GPU and AWS adapters call the supplied ml/src/align.py matcher on frame captions with its existing weights. A candidate is a suggestion. An unmatched frame stays marked for review. The archived benchmark in ml/results/RESULTS.md measures caption ranking on its particular test set. It provides no end-to-end accuracy estimate for this app.

## Development

Use Python 3.12 and Node 24 for parity with the build. The application runs as a single FastAPI process with a background worker and durable SQLite queue. Client routes use URL fragments, so the built interface works without a separate Node server.

```sh
python -m venv .venv
# On Windows use .venv\Scripts\activate.bat in Command Prompt
# On POSIX shells use source .venv/bin/activate
python -m pip install -r requirements-dev.txt
cd frontend
npm ci
npm run build
npm run check
cd ..
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

For hot reload leave FastAPI running and run `npm run dev` inside frontend in another terminal. Use [the Next.js dev server](http://127.0.0.1:3000). It forwards /api to port 8000. Run `npm run build` again to refresh frontend/out. A fresh Git clone requires this build because generated outputs are ignored. The distribution ZIP already has it.

### Docker

Run `docker compose up --build` from the project root to build the CPU app. Open [the local app](http://127.0.0.1:8000). The named recipes and speech volumes retain data and downloaded models when the container restarts. Use `docker compose down` to stop it. The supplied Compose file is for a local CPU deployment.

## Deploy to EC2

### 1. Set up the server

Launch an Ubuntu x86-64 instance with a public address. The [demo configuration](#how-we-use-aws) is a starting point. In the [security group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html), allow TCP 80 and 443 for web traffic and TCP 22 from your IP only. Keep port 8000 closed to the internet.

Connect over SSH as `ubuntu`. Install [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) and Nginx, then clone or copy this repository to the instance. Run the Docker commands below from the folder containing `Dockerfile`.

### 2. Configure the app

Create a private `.env` file on the instance with `umask 077 && nano .env`. Replace `kitchen.example.org` throughout this guide with your hostname or public IP. Use the host alone in `PUBLIC_HOST`, without a scheme, port or path.

```dotenv
ENGINE=cpu
WHISPER_MODEL=base
RETENTION_DAYS=30
TMPDIR=/data
PUBLIC_HOST=kitchen.example.org
SECURE_COOKIE=1
PUBLIC_ACCESS=1
ACCESS_PASSWORD=
```

**Anyone can upload videos with these settings.** For a private deployment, set `PUBLIC_ACCESS=0` and give `ACCESS_PASSWORD` a long, unique value. The username is `cook`. Keep passwords and AWS keys out of the repository.

### 3. Build and run the container

The image below includes both CPU and AWS dependencies. The Dockerfile builds the frontend and packages it with FastAPI. Docker keeps the database and media in one volume and the downloaded Whisper model in another.

```sh
sudo docker build --build-arg REQUIREMENTS=requirements-aws.txt -t andaaz-se:demo .
sudo docker run -d --name andaaz-cpu --restart unless-stopped --init \
  --env-file .env -p 127.0.0.1:8000:8000 \
  -v andaaz-recipes:/data -v andaaz-whisper:/models \
  --cap-drop ALL --security-opt no-new-privileges \
  andaaz-se:demo
```

Once the container starts, run `curl -fsS http://127.0.0.1:8000/healthz`. Expect `{"ok":true}`. The first CPU transcription needs internet access to download the model.

### 4. Serve the site over HTTPS

- **Domain name.** Point its DNS record at the instance, set `server_name` in Nginx and follow the [Certbot Nginx instructions](https://certbot.eff.org/instructions?os=snap&ws=nginx).
- **Public IP, as used by the demo.** Follow the [short-lived IP certificate guide](https://letsencrypt.org/2026/03/11/shorter-certs-certbot). Keep `/.well-known/acme-challenge/` available on port 80 and configure Nginx to reload after each renewal. If the IP changes, update the certificate, Nginx and `PUBLIC_HOST`.

In the HTTPS `server` block, replace the default `location /` with the following settings. The extra 2 MiB allows for multipart form data around a 2 GiB video. Disabling [request buffering](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_request_buffering) lets Nginx forward the upload as it arrives.

```nginx
client_max_body_size 2050M;
client_body_timeout 1800s;

location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_request_buffering off;
    proxy_read_timeout 1800s;
    proxy_send_timeout 1800s;
}
```

### 5. Check the deployment

```sh
sudo nginx -t && sudo systemctl reload nginx
curl -fsS https://kitchen.example.org/healthz
curl -fsS https://kitchen.example.org/api/config
```

For a private site, add `-u cook` to the second curl command and enter the password when prompted. With the settings above, `/api/config` should return `{"engine":"cpu","days":30,"maxBytes":2147483648,"maxSeconds":900}`.

The health check confirms that FastAPI is reachable. To test transcription and recipe generation, open the site, upload [speech.mp4](tests/fixtures/speech.mp4) without manual notes and check that a draft appears.

### Optional setup for Amazon Transcribe and Bedrock

1. Create a private, encrypted S3 bucket in the same region as Transcribe. Set an [S3 Lifecycle rule](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) on `andaaz/` to expire files left by interrupted jobs, including older versions if versioning is enabled.
2. Attach an EC2 role with the [bucket, Transcribe and Bedrock permissions](docs/OPERATIONS.md#aws-setup). For Docker, require IMDSv2 and set the [metadata response hop limit](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html) to 2 so the container can retrieve role credentials.
3. Verify [model access](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-prereq.html) in the chosen region. Choose a model that supports image input and tool use. We tried [Amazon Nova Pro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-pro.html) (`amazon.nova-pro-v1:0`) in `us-east-1`.
4. In `.env`, change `ENGINE` to `aws`. Set `AWS_REGION` to the bucket region, `TRANSCRIBE_BUCKET` to the bucket name and `BEDROCK_MODEL_ID` to your model or inference profile ID. Enable password protection during testing because each visitor can start billable jobs.
5. [Recreate the container](#updating-the-deployment), upload a short clip and check the transcript, recipe steps and S3 cleanup.

If Nova rejects the [adapter’s](backend/aws.py) 6,000-token output setting, try `max_tokens=5000` and rebuild the image. This matches the [Nova request schema](https://docs.aws.amazon.com/nova/latest/userguide/complete-request-schema.html). An `Operation not allowed` response on even a short text prompt warrants checking model access separately.

### Updating the deployment

Pushing to GitHub leaves the running container unchanged.

1. Pull or copy the new files to EC2 and repeat the Docker build command. Skip the build if only `.env` changed.
2. Wait for uploads and processing jobs to finish, then run `sudo docker stop andaaz-cpu && sudo docker rm andaaz-cpu`.
3. Repeat the Docker run command with the same named volumes. Keep one worker per data volume and check `/api/config` again.

## Project map

| Location | Purpose |
| --- | --- |
| frontend/app, components, lib | Next.js App Router, React with TypeScript, camera, recipe reviewer and cookbook |
| backend/main.py, store.py, worker.py | HTTP routes, browser-scoped storage, queue, retention and error handling |
| backend/media.py, engines.py, recipe.py, aws.py | Video normalization, CPU and GPU adapters, evidence checks and cloud integration |
| tests/, scripts/ | Automated tests, browser flow and model preparation |
| docs/ | Deployment, API, verification and demo notes |

See [the demo plan](docs/DEMO.md), [deployment and API notes](docs/OPERATIONS.md) and [test report](docs/VERIFICATION.md).

## Credits

The original model and notebooks are supplied by the project team. See ml/data/DATA.md for provenance. The opening kitchen photograph was generated for this interface. The halwa walkthrough is illustrative. Local DM Sans, Fraunces and Caveat fonts have their OFL notices under frontend/public/assets. Icons use lucide-react. Check the original sample imagery, datasets and model licenses before making the repository public. The server never publishes the archived results directory.
