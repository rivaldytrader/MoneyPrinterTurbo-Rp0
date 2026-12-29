# RP0 Cloud-Mobile Implementation Plan

## Goal

Build a zero-budget-first, mobile-controlled video creation workflow on top of MoneyPrinterTurbo. The Android phone is the control and review device; it is not expected to host Python, FFmpeg, large language models, or video diffusion models.

"Rp0" means the default workflow must not require a paid API or paid subscription. Free-tier quotas, availability, regional access, and provider terms can change, so no cloud GPU or third-party model is described as permanently free.

## Device constraints

Target controller: Samsung Galaxy A04s, Android, 3 GB RAM, limited free storage.

Consequences:
- Do not install the full Python dependency stack or download model weights to the phone.
- Keep the mobile UI lightweight and browser-based.
- Store source media and rendered output in cloud/session storage where possible.
- Provide explicit cleanup and download steps because phone storage is constrained.

## Architecture

1. Mobile web control surface
   - Responsive project form, job status, preview, and download links.
   - No model inference in the browser.
2. Script and prompt stage
   - First release supports manual prompt/script input, including text drafted in the Qwen Android app and pasted into the form.
   - Optional LLM API adapters may be added later; they must be disabled until configured and must clearly label any paid/quota-limited provider.
   - Do not treat the Qwen Android app as an API endpoint.
3. Media acquisition
   - Reuse MoneyPrinterTurbo's existing stock-footage workflow where its provider credentials and free quotas are available.
   - Keep user-uploaded media as a fallback.
4. Video generation adapter interface
   - Define provider-neutral job submission/status/result contracts.
   - Wan 2.2 is an optional adapter only when a legitimate endpoint or self-hosted runtime is configured.
   - Never silently call a paid endpoint. Require explicit cost/quota confirmation before submission.
5. Audio and subtitles
   - Prefer existing no-cost options already supported by the upstream project, such as Edge TTS where available.
   - Keep subtitle generation lightweight; avoid downloading large Whisper models by default.
6. Rendering
   - Run FFmpeg and composition on the cloud worker, not the phone.
7. Storage and delivery
   - Use temporary task storage with retention/cleanup guidance.
   - Do not commit generated media, credentials, local config, or caches.

## Delivery phases

### Phase 1 — repository foundation
- Preserve upstream behavior.
- Document the mobile/cloud split and provider cost rules.
- Add a dedicated feature branch and keep changes focused.

### Phase 2 — free-tier deployment proof
- Compare available cloud runtimes and verify their current free-tier limits before selecting one.
- Build a minimal smoke test that starts the existing WebUI/API and confirms a browser can reach it.
- Treat free-tier availability as best-effort, not an SLA.

### Phase 3 — mobile workflow
- Add a compact mobile-first project form and job status view.
- Support manual Qwen-app copy/paste without storing Qwen credentials.

### Phase 4 — media pipeline
- Verify the existing stock footage, TTS, subtitle, and FFmpeg stages independently.
- Add offline/mocked tests for provider errors and missing credentials.

### Phase 5 — optional Wan integration
- Implement only after identifying a documented, accessible endpoint or a self-hosted runtime.
- Add explicit cost confirmation, quota warnings, timeout handling, and job polling.
- Keep the stock-footage workflow usable when Wan is unavailable.

### Phase 6 — validation
- Run relevant offline tests and `git diff --check`.
- Test on a desktop/cloud runtime and verify the UI from an Android browser.
- Record which provider checks were mocked versus live.

## Non-goals and safety rails

- No claim that Wan 2.2 inference can run on the Galaxy A04s.
- No assumption that Qwen Android exposes an API to third-party applications.
- No paid API calls, cloud GPU purchases, or subscription activation without explicit user approval.
- No secrets in source files, commits, logs, screenshots, or public configuration.
- Do not replace the upstream project wholesale; extend existing modules and preserve upstream workflows.

## Phase 1 acceptance criteria

- A dedicated feature branch exists.
- This plan is linked from the documentation index.
- No production provider behavior or existing configuration is changed in Phase 1.
