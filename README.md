# Arabic Video Transcriber

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Bassel-Nubiaa/arabic-video-transcriber/blob/main/arabic_video_transcriber.ipynb)

A Google Colab notebook that turns Arabic videos into text files. Upload one or more videos,
press **Run all**, and download one `.txt` transcript per video.

I built it to stop re-watching requirements meetings: reading a transcript is faster than
watching an hour of recording.

## How to use it

1. Click **Open in Colab** above.
2. Press **Runtime → Run all**.
3. When **Choose Files** appears under step 2, select your videos.
4. When it finishes, press the download buttons under step 4.

For more videos in the same session, run steps 2, 3 and 4 again. Download your transcripts
before closing the tab: Colab deletes the files when the session ends.

## Privacy

- The speech model runs inside your own Colab session. No transcription service receives
  your videos.
- Uploaded videos and transcripts live only in the session's temporary storage and are deleted
  when the session ends.
- The videos are processed on Google's Colab servers. If your recordings must not leave your
  own computer, this notebook is not suitable as it is.

## How it works

| Step | What happens |
|---|---|
| 1. Download the model | Installs the tools and loads an Arabic speech model (about 4.7 GB) onto the GPU, then runs a short self-test |
| 2. Upload | Receives one or more video files |
| 3. Transcribe | ffmpeg extracts the voice as 16 kHz mono; Silero VAD finds the speech and skips silence; the model transcribes pieces of up to about 28 seconds, in batches that shrink if the GPU runs out of memory |
| 4. Download | One button per transcript, plus a zip when there are several |

## Requirements

- A Google account.
- A Colab GPU. The free T4 works; free GPUs are sometimes unavailable, in which case the
  notebook says so and you can try again later.

## Limitations

- Arabic only.
- Plain text, without timestamps or speaker names.
- The model is downloaded again in each new session.

## Credits and licences

- Speech model: [Audar-ASR-V1-Turbo](https://huggingface.co/audarai/Audar-ASR-V1-Turbo) by AudarAI,
  under the AudarAI Community License v1.0. It allows research and limited commercial use;
  large-scale or enterprise use needs a licence from AudarAI. Check its terms before using it
  at work.
- [qwen-asr](https://pypi.org/project/qwen-asr/) to load and run the model.
- [Silero VAD](https://github.com/snakers4/silero-vad) for speech detection.
- [ffmpeg](https://ffmpeg.org/) for audio extraction.

This notebook is released under the MIT License (see `LICENSE`). The model is not included and
keeps its own licence.
