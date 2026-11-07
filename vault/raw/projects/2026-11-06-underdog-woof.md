# Underdog Woof TTS capture

## Sources

- User link: https://underdog.ai/woof (this two-voice model's landing demo runs the one-voice model in the browser)
- Hugging Face model card: https://huggingface.co/ConwayResearch/Underdog-Woof

## What this is

Woof is a small English text-to-speech model from Underdog (Automaton Research Inc. dba Underdog AI). Two artifacts:

- One-voice model: 31.7 MB, runs in the landing page's browser demo and offline once loaded; int8 PyTorch weights.
- Two-voice model: 40.6 MB single weights file with Juno and Mira voices, on Hugging Face under ConwayResearch, runnable with numpy only.

Architecture: 38.24M parameters total (22.95M speech model + 15.3M audio decoder adapted from Kyutai's Mimi codec). 24 kHz mono output. A built-in rule-based Python normalizer reads phone numbers, dates, times, money, codes, doses and URLs the way people say them. Long text is split into sentences and pieces are retried up to three times when a draw fails length or silence checks. A seed produces deterministic audio.

## Benchmarks (self-published, self-run)

The WER is measured with Woof reading a script, qwen3.8-omni-flash transcribing the audio, and gemma-4-31b-it counting word errors against the source on the public Gradium TTS Hard Cases set (500 English sentences).

- Two-voice Woof: 1.42% (Mira), with Juno at 1.53%. Self-declared 25% fewer errors than Fish Audio Drama 3 (41.5 GB, 35.9B parameters), which scores 1.89% under their same setup.
- One-voice Woof: 2.06%, about equal to Drama 3.
- Speed (Apple M5 Max, one CPU thread): two-voice Juno 13.8x real time, Mira 7.2x, peak memory 402 MB and 601 MB, from numpy. One-voice int8 through PyTorch: 18x real time, 852 MB peak.
- Scale chart by download size puts one-voice Woof at 30.7M parameters, and lists Kokoro 82M at 327 MB, NeuTTS Air 748M at 1.50 GB, Qwen3-TTS 0.6B at 2.51 GB, VibeVoice 1.5B at 5.41 GB, Sesame CSM 1B at 6.21 GB, Dia 1.6B at 6.44 GB, Orpheus 3B at 15.1 GB, and Fish Audio Drama 3 at 41.5 GB. Caveats on that chart: some models also need a separate audio decoder that is not counted, and a couple of Woof bars are drawn wider than scale for visibility.
- Their separate table scores Pocket TTS at 8.07%, Phonon 31m at 2.16% (4-bit GGUF, 55.1 MB), ElevenLabs Flash v2.5 at 6.63%, MiniMax Speech 2.8 Turbo at 4.63%, Kokoro 82M at 5.17%, and a separate Whisper-transcribed LFM3-Audio-2B run at 20.1%. Every number on that table was produced by Underdog's own runs, not published by the other makers.

## License, the binding part

The Hugging Face card publishes the Underdog Non-Commercial License 1.0. The landing page also says "open weights for non-commercial use, under CC BY-NC 4.0. It is not Apache 2.0."

- Free for personal projects, research, teaching, and non-profits, including publishing generated audio.
- Credit required: "Underdog Woof" or "underdog.ai" in published titles or descriptions, and "Voice by Underdog Woof" in products using it.
- Commercial use, ads, monetized videos, and paid products require a license from license@conway.tech.
- No training, fine-tuning, or distillation of speech or audio models from Woof or its output.
- Free to use through Underdog's own apps.

Training data: LibriTTS-R and Emilia-YODAS, both CC-BY 4.0, with attributions in the NOTICE file.

## Relevance notes for the vault's own projects

- Elias voice ideas currently use Kokoro, which the card scores at 5.17% WER under Underdog's setup. Switching a commercial project to Woof would require a commercial license, so a license decision precedes any accuracy argument.
- Pocket TTS has its own earlier capture [src-2026-08-26-002]; the paradee 8M parameter single-voice model is also already in the vault [src-2026-10-08-001]. Phonon appears here as the maker of a separate 31m TTS model (55.1 MB 4-bit GGUF, 2.16% WER), distinct from the Phonon dictation app captured as [src-2026-11-06-002].

## Scope

Nothing was installed, downloaded, played, or generated. All accuracy, speed, and comparison numbers are the vendor's own methodology and runs.
