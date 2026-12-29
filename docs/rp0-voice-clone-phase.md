# RP0 My Voice Clone — Experimental Phase

## Goal

Generate new Indonesian narration from a user's own reference recording, then bring the generated WAV back into the existing MoneyPrinterTurbo-Rp0 custom-audio workflow.

This phase is separate from My Original Voice:
- My Original Voice uses the user's existing recording directly.
- My Voice Clone generates new speech from text while conditioning on the user's reference recording.

## Selected model

The candidate is OpenBMB VoxCPM2:
- The official model supports Indonesian among 30 languages.
- It supports controllable voice cloning from a reference WAV.
- The official model card lists approximately 8 GB VRAM for inference.
- The model/code license is Apache-2.0; use remains subject to the license and usage restrictions.

Official model documentation: https://openbmb.cn/docs/en/models/voxcpm/voxcpm-2

## Compute plan

The Samsung Galaxy A04s (3 GB RAM) and the tested Colab CPU runtime are not suitable targets for loading the full 2B model locally. The experimental notebook uses Kaggle's interactive GPU notebook environment.

Notebook: [rp0_voice_clone_kaggle.ipynb](../notebooks/rp0_voice_clone_kaggle.ipynb)

The current Kaggle GPU announcement describes GPU T4x2 with two separate 16 GB GPUs. The model notebook uses only GPU 0 and requires at least 8 GB VRAM on that device. GPU access is quota-limited and may be queued; availability is not guaranteed.

The official VoxCPM2 package requires Python >=3.10 and <3.13, so the notebook creates a separate Python 3.12 environment. The official Hugging Face config defaults to BF16; the notebook changes only the downloaded local copy to FP16 for T4 compatibility. This hardware-specific path must be validated on the actual Kaggle session before it is treated as supported.

## Privacy and cost boundaries

- The user's reference voice must be uploaded to a Private Kaggle Dataset, never a public dataset.
- Do not commit personal voice samples, transcripts, model weights, API tokens, or generated personal audio to GitHub.
- The notebook downloads open model weights from Hugging Face and runs inference locally in the interactive Kaggle session.
- This is a one-off model evaluation workflow, not a persistent API, tunnel, public WebUI, or always-on content-generation service. Follow Kaggle's current accelerator-use rules and stop the session after testing.
- Do not configure the repository's existing voxcpm provider for the Rp0 path. The current integration points to https://api.modelbest.cn/v1 and requires an API key/model ID; ModelBest's published model table lists VoxCPM2 usage in credits. It is therefore a hosted paid route, not the no-cost local route.

## Test protocol

1. Create a private Kaggle Dataset containing sample_voice_16k.wav.
2. Import the notebook into Kaggle, attach the private dataset, select GPU T4x2, and enable Internet.
3. Confirm the allocated GPU and available storage.
4. Install the supported Python 3.12 / CUDA PyTorch environment.
5. Download VoxCPM2 weights, set the local model config dtype to FP16 for T4, and run a short Indonesian text.
6. Listen for speaker similarity, Indonesian pronunciation, pacing, pauses, clipping, and unnatural artifacts.
7. Download my_voice_clone.wav from notebook output and test it as --custom-audio-file in MoneyPrinterTurbo-Rp0.

Dedicated handoff notebook: [rp0_voice_clone_video_workflow.ipynb](../notebooks/rp0_voice_clone_video_workflow.ipynb). Download the WAV from Kaggle to the phone, upload it into the Colab notebook, provide the exact narration transcript, and upload a permitted background video. Kaggle and Colab runtimes are separate; the file does not transfer automatically.

## Acceptance criteria

**User validation received:** the user confirmed that the generated voice result matches the reference voice. This passes the initial subjective voice-similarity check for the tested sample and text. It does not establish quality across all scripts, environments, or long-form narration.

The phase is not complete until the user confirms:
- The generated audio plays.
- The voice timbre resembles the reference speaker sufficiently for the user's intended use.
- Indonesian pronunciation is understandable.
- No paid API or unexpected credit usage occurred.
- The WAV can be passed into the existing video pipeline without breaking audio/video timing.

## Next engineering step

1. Run the dedicated [My Voice Clone to Video notebook](../notebooks/rp0_voice_clone_video_workflow.ipynb) in Colab.
2. Upload the `my_voice_clone.wav` file downloaded from Kaggle and a background video you are permitted to use.
3. Enter the exact narration transcript so Whisper can produce Indonesian subtitles, then render and download the MP4.
4. Confirm voice similarity, pronunciation, subtitle accuracy, and audio/video synchronization in the final video.
5. Only after repeated successful end-to-end tests should a provider-neutral local inference adapter or a carefully scoped external worker be designed for the main WebUI. Do not silently turn the Kaggle session into a permanent backend. Any future paid or hosted provider requires separate explicit consent.
