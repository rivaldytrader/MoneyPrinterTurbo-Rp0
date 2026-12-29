# RP0 My Original Voice Workflow

## Purpose

Use a user's own recorded narration as the video voiceover in MoneyPrinterTurbo-Rp0. This workflow is distinct from text-to-speech and voice cloning: the uploaded audio is used directly.

## Current implementation

- The WebUI audio panel already provides an **Upload Voiceover** mode.
- Supported upload extensions are WAV, MP3, M4A, AAC, FLAC, and OGG.
- The generation submission path stages the uploaded audio inside the task directory and sets `VideoParams.custom_audio_file`.
- The task pipeline uses that audio directly and skips TTS synthesis.
- The CLI exposes `--custom-audio-file PATH`, which also skips TTS.
- The WebUI preview now selects an audio MIME type based on the uploaded file extension, instead of labelling every upload as MP3.

## Colab workflow

Open [rp0_my_voice_workflow.ipynb](../notebooks/rp0_my_voice_workflow.ipynb) in Google Colab and run its cells in order.

The notebook:

1. Checks out or verifies the RP0 development branch and syncs the locked project dependencies.
2. Reuses `/content/sample_voice_16k.wav` when present, or asks the user to upload an audio file.
3. Normalizes the narration to mono 16 kHz WAV with FFmpeg.
4. Accepts an optional local background video. If none is supplied, it uses an existing smoke-test clip or generates a synthetic test pattern.
5. Runs the CLI with `--custom-audio-file`, local materials, `--voice-name no-voice`, `--bgm-type none`, and subtitles disabled.
6. Downloads the resulting MP4.

No TTS, AI music, or remote AI video-generation provider is selected by this workflow. A real uploaded background video is required for a real content video; the generated test pattern is only for checking the pipeline.

## Subtitle behavior

Subtitles are disabled in the first workflow run. Uploaded audio has no TTS word-timing object. The task service can transcribe custom audio when the Whisper subtitle provider is explicitly configured, but a script supplied for video generation may also be used to correct the transcript. Therefore, do not enable this path until the script has been checked against the actual spoken recording. A separate Indonesian Whisper workflow should be validated before it becomes the default.

## Privacy and storage

- The personal recording must not be committed to GitHub or embedded in the notebook.
- In Colab, the uploaded recording and generated MP4 are held in the temporary runtime filesystem.
- Download the final MP4 or move it to user-controlled persistent storage before the runtime ends.
- The local voiceover workflow does not create a reusable voice-clone model.

## Scope boundary

This delivers **My Original Voice**. It does not deliver **My Voice Clone**. Cloning requires a separate model/runtime decision and must not silently upload the user's reference recording to a third-party service or incur paid API charges.
