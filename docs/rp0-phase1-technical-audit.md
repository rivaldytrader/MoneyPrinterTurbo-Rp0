# RP0 Phase 1 — Technical audit

Audit scope: repository structure and provider/rendering entry points on branch `feat/rp0-cloud-mobile-foundation`. This is a source inspection, not a live deployment or runtime test.

## Findings

### 1. Existing application shape

- The application already has a Streamlit WebUI at `webui/Main.py`.
- A FastAPI/ASGI entry point exists at `app/asgi.py`; the root `main.py` is the API startup entry.
- The existing Dockerfile installs FFmpeg and starts the Streamlit WebUI. The Compose file exposes WebUI and API on loopback-bound ports for local use; this is not, by itself, a public cloud deployment configuration.
- The WebUI is already split into feature modules for script, material, audio, subtitle, generation and task management. A second independent UI framework is not needed for the first mobile iteration; responsive/browser testing should come first.

### 2. Qwen integration

- Qwen already exists as an LLM provider definition and adapter.
- The current Qwen adapter uses Alibaba Cloud DashScope SDK calls and requires a DashScope API key.
- Therefore, the Qwen Android application is not automatically connected to MoneyPrinterTurbo. Copy/paste of text and prompts from the Qwen app is the no-credential, no-integration first step.
- Any direct Qwen API mode must be clearly labeled as an external API and may consume quota or incur cost. Do not assume it is free.

### 3. Video generation and Wan 2.2

- The material registry distinguishes stock-video providers from AI-video providers.
- Existing AI-video implementations are provider-specific cloud integrations in `app/services/`; the repository does not expose a ready-to-use Wan 2.2 local inference runtime through the inspected registry.
- No Wan 2.2 endpoint should be guessed or silently substituted. A Wan adapter requires a verified, documented endpoint or a separate self-hosted inference machine.
- The Samsung Galaxy A04s (3 GB RAM) is only the control device. Running Wan 2.2 weights or the full rendering stack on the phone is out of scope.

### 4. Rendering, audio and subtitles

- Video composition is implemented in `app/services/video.py`, with `app/services/render_backend.py` providing a backend contract and a MoviePy implementation.
- Task orchestration is in `app/services/task.py`; material acquisition/download is in `app/services/material.py`.
- Voice generation and subtitle cue creation are in `app/services/voice.py`. Edge TTS is a current dependency, alongside other provider integrations.
- FFmpeg is a runtime requirement for the existing container path. Large local speech-recognition models should not be enabled by default on the phone.

### 5. Cost and security constraints

- The upstream provider architecture explicitly requires paid requests to be preflighted and confirmed, and ambiguous paid submissions must not be retried as new jobs.
- Credentials must remain in runtime secrets/configuration, never in committed files, task history, logs or public examples.
- Stock providers and free quotas must be checked against current provider terms before describing a workflow as free. The repository code alone cannot guarantee ongoing free availability.

## Recommended implementation order

1. Preserve the upstream Streamlit and FastAPI entry points; add a mobile-friendly browser workflow within the existing WebUI.
2. Support a manual prompt/script field so the Qwen Android app can be used via copy/paste without credentials.
3. Add a deployment profile only after selecting a cloud runtime whose current free-tier limits have been verified. The default Compose ports are loopback-only and should not be exposed publicly without authentication and secure configuration.
4. Reuse existing stock-footage, TTS, subtitle and rendering stages first; validate the end-to-end workflow with mock/offline tests.
5. Design a Wan adapter only after a concrete endpoint/runtime is selected. Require explicit cost/credit confirmation for hosted inference.

## Validation status

- Completed: source and architecture documentation inspection; provider, service, WebUI and container entry-point mapping.
- Not completed: Python test suite, Docker build, live provider calls, public cloud deployment, Android browser verification.
- No production code or provider behavior was changed in this audit.
