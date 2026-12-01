<div align="center">
  <img src="assets/banner.jpg" alt="Awesome Text-to-Speech" width="100%">
  <h1>🔊 Awesome Text-to-Speech (TTS)</h1>
  <p>A curated list of the best Text-to-Speech, speech synthesis, and voice-cloning research — models, papers, benchmarks, and toolkits, with a focus on 2025–2026.</p>
  <p>
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
    <a href="https://github.com/ai4s-research/awesome-text-to-speech/stargazers"><img src="https://img.shields.io/github/stars/ai4s-research/awesome-text-to-speech?style=social" alt="GitHub Stars"></a>
    <a href="https://github.com/ai4s-research/awesome-text-to-speech/network/members"><img src="https://img.shields.io/github/forks/ai4s-research/awesome-text-to-speech?style=social" alt="GitHub Forks"></a>
    <a href="https://github.com/ai4s-research/awesome-text-to-speech/commits/main"><img src="https://img.shields.io/github/last-commit/ai4s-research/awesome-text-to-speech" alt="Last Commit"></a>
  </p>
</div>

---

**Text-to-speech (TTS)** has shifted from pipeline acoustic models to codec language models, flow matching, and full-duplex speech LLMs. This list tracks the models, papers, codecs, benchmarks, and toolkits that matter — with a bias toward 2025–2026 work and open weights you can actually run.

> Found a great model or paper we missed? [Contributions welcome](CONTRIBUTING.md).

---

## 📚 Contents

- [Surveys & Overviews](#-surveys--overviews)
- [Zero-shot & Large-scale TTS Models](#-zero-shot--large-scale-tts-models)
- [Voice Cloning & Speaker Adaptation](#-voice-cloning--speaker-adaptation)
- [Expressive, Controllable & Emotional TTS](#-expressive-controllable--emotional-tts)
- [Streaming, Real-time & Efficient TTS](#-streaming-real-time--efficient-tts)
- [Multilingual & Low-resource TTS](#-multilingual--low-resource-tts)
- [Neural Audio Codecs](#-neural-audio-codecs)
- [Singing Voice Synthesis](#-singing-voice-synthesis)
- [Benchmarks & Datasets](#-benchmarks--datasets)
- [Open-source Toolkits & Implementations](#-open-source-toolkits--implementations)
- [Commercial & Closed Systems](#-commercial--closed-systems)
- [Related Awesome Lists](#-related-awesome-lists)

## 📖 Surveys & Overviews

- [A Survey on Neural Speech Synthesis](https://arxiv.org/abs/2106.15561) — The canonical Tan et al. reference that fixed the text-analysis → acoustic-model → vocoder framing; dated on the LLM era but still the standard background read (2021).
- [Towards Controllable Speech Synthesis in the Era of Large Language Models: A Systematic Survey](https://arxiv.org/abs/2412.06602) — First survey to treat controllability as the through-line, tracing the shift from hand-engineered control knobs to natural-language-prompt control (2024).
- [WavChat: A Survey of Spoken Dialogue Models](https://arxiv.org/abs/2411.13577) — 60-page deep dive cleanly separating cascaded vs. end-to-end voice-dialogue stacks; the most thorough conversational-speech reference (2024).
- [Recent Advances in Speech Language Models: A Survey](https://arxiv.org/abs/2410.03751) — ACL 2025 survey of end-to-end SpeechLMs that drop the text bottleneck and generate speech directly (2024).
- [On The Landscape of Spoken Language Models: A Comprehensive Survey](https://arxiv.org/abs/2504.08528) — Heavyweight unifying SLM survey (Watanabe, Livescu, Dupoux, Lee, Adi); the single best overview if you read only one (2025).
- [From Turn-Taking to Synchronous Dialogue: A Survey of Full-Duplex Spoken Language Models](https://arxiv.org/abs/2509.14515) — The first survey focused on full-duplex (overlap / barge-in) speech models; exactly the right scope for the post-Moshi wave (2025).
- [Recent Advances in Discrete Speech Tokens: A Review](https://arxiv.org/abs/2502.06490) — IEEE TPAMI-accepted review splitting acoustic vs. semantic tokens; the cleanest theory companion to the codec literature below (2025).
- [Discrete Audio Tokens: More Than a Survey!](https://arxiv.org/abs/2506.10274) — Massive multi-institution survey that also runs its own benchmark of tokenizers; the most current *empirical* tokenizer reference (2025).
- [Voice Cloning: Comprehensive Survey](https://arxiv.org/abs/2505.00579) — Spans speaker adaptation, few-/zero-shot and multilingual cloning plus misuse and detection; the closest thing to a dedicated zero-shot-TTS survey (2025).

## 🚀 Zero-shot & Large-scale TTS Models

### Foundational

- [VALL-E: Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers](https://arxiv.org/abs/2301.02111) — Recast TTS as language modeling over EnCodec tokens with 3-second-prompt cloning; the origin point of the entire codec-LM TTS wave (2023).
- [VALL-E 2: Human Parity Zero-Shot Text to Speech Synthesizers](https://arxiv.org/abs/2406.05370) — First codec-LM TTS to claim human parity; its Repetition-Aware Sampling fixes VALL-E's infinite-loop failure mode (research-only) (2024).
- [NaturalSpeech 3: Zero-Shot Speech Synthesis with Factorized Codec and Diffusion Models](https://arxiv.org/abs/2403.03100) — Factorizes speech into content/prosody/timbre/acoustic subspaces (FACodec) so attributes become individually promptable instead of entangled (2024).
- [E2 TTS: Embarrassingly Easy Fully Non-Autoregressive Zero-Shot TTS](https://arxiv.org/abs/2406.18009) — Strips TTS down to flow-matching + vocoder with no duration model, aligner, or G2P, yet beats Voicebox/NaturalSpeech 3; the conceptual parent of F5-TTS (2024).
- [F5-TTS: A Fairytaler that Fakes Fluent and Faithful Speech with Flow Matching](https://arxiv.org/abs/2410.06885) — Made the E2 recipe actually trainable (ConvNeXt text refinement + inference-time Sway Sampling) and became the de-facto open-weights zero-shot cloner (2024).

### 2025-2026 flagship systems

- [CosyVoice 2: Scalable Streaming Speech Synthesis with Large Language Models](https://arxiv.org/abs/2412.10117) — Swaps VQ for finite scalar quantization (near-100% codebook use) and adds chunk-aware causal flow matching so one model does both streaming and non-streaming (2024).
- [CosyVoice 3: Towards In-the-wild Speech Generation via Scaling-up and Post-training](https://arxiv.org/abs/2505.17589) — Scales 0.5B→1.5B and 10k→1M hours, adds differentiable-reward RL post-training to harden zero-shot synthesis on messy real-world speech (2025).
- [Llasa: Scaling Train-Time and Inference-Time Compute for Llama-based Speech Synthesis](https://arxiv.org/abs/2502.04128) — Shows you can ditch the bespoke TTS stack for a single standard LLaMA + one VQ codec and ride LLM scaling laws, including verifier-guided inference search (2025).
- [MegaTTS 3: Sparse Alignment Enhanced Latent Diffusion Transformer for Zero-Shot Speech Synthesis](https://arxiv.org/abs/2502.18924) — ByteDance; a sparse-alignment scheme gives the DiT soft boundary hints instead of forced alignment, hitting strong quality in ~8 steps (2025).
- [MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder](https://arxiv.org/abs/2505.07916) — A learnable speaker encoder needing no reference transcript enables truly *intrinsic* zero-shot cloning across 32 languages; topped the public TTS Arena (2025).
- [Qwen3-TTS Technical Report](https://arxiv.org/abs/2601.15621) — Qwen team's flagship open large-scale system: 5M+ hours, dual-track LM and dual speech tokenizers for ~97 ms first-packet streaming plus 3 s cloning (2026).
- [OmniVoice: Towards Omnilingual Zero-Shot Text-to-Speech with Diffusion Language Models](https://arxiv.org/abs/2604.00688) — Pushes zero-shot TTS to genuinely "omnilingual" coverage on a diffusion-LM backbone, doing both cloning and reference-free voice design (2026).
- [Fish Audio S2 Technical Report](https://arxiv.org/abs/2603.08823) — The 2026 successor in the Fish-Speech / OpenAudio line; a current data point on where the open dual-AR TTS recipe has scaled to (2026).
- [Fish Audio Drama 3 Technical Report](https://arxiv.org/abs/2610.18010) — The S2 successor: a 35B-total/3B-active MoE (Qwen3.5-hybrid backbone, 10-codebook MTP decoder at 44.1 kHz) that turns a script with speaker labels into multi-speaker "audio drama" (up to 16 voices) plus zero-shot cloning across ~83 languages; currently tops the open-weights Artificial Analysis voice arenas, served via SGLang-Omni/vLLM-Omni (Fish Audio Community License: free commercial use under $500K annual revenue) (2026).
- [MOSS-TTS Technical Report](https://arxiv.org/abs/2603.18090) — OpenMOSS's Apache-2.0 family covering long-form speech, multi-speaker dialogue, text-prompt voice design, and sound effects, with realtime streaming (180 ms TTFB) and a CPU-runnable Nano variant across 31 languages; unusually complete open coverage of the whole speech-generation surface (2026).
- [Breeze TTS 2](https://github.com/breezeblue-ai/breeze-tts) — 3B single checkpoint unifying cloning, text-described voice design, and voice direction with vocal events; the current top open-weights Elo on Artificial Analysis, <40 ms time-to-first-audio streaming (Apache-2.0 code, non-commercial weights) (2026).
- [Ming-3.0-tts](https://github.com/inclusionAI/Ming-3.0-tts) — Ant Group / inclusionAI's MIT open-weights family (0.5B dense and a 7.9B-total/1.3B-active MoE "tiny") with 14 inline paralinguistic tags, natural-language voice design, and reference-audio cloning across 7 languages plus Chinese dialects; the #1 open-weights model on the Artificial Analysis Controlled Voice arena and tied #1 overall for pronunciation robustness (2026).
- [Zonos-v0.1](https://github.com/Zyphra/Zonos) — Zyphra's Apache-2.0 open-weight TTS trained on 200k+ hours; ships both a pure-transformer and a Mamba2-hybrid 1.6B variant, with zero-shot cloning plus direct slider control of pitch, speaking rate, and emotion at native 44 kHz (2025).
- [Kokoro-82M](https://github.com/hexgrad/kokoro) — An 82M StyleTTS2-based model that rivals systems 10x its size, Apache-2.0; the reason "tiny local TTS" became a serious category (2025).
- [Higgs Audio v3 (Higgs TTS 3)](https://github.com/boson-ai/higgs-audio) — Boson AI's standalone 4B conversational TTS: single-digit WER/CER across 102 languages with zero-shot cloning and inline `<|emotion|>`/`<|style|>`/`<|prosody|>`/`<|sfx|>` control tokens, served streaming via SGLang-Omni/vLLM-Omni; the rare broad-coverage open-weights option for voice-chat agents (research/non-commercial license with a free creator grant) (2026).
- [VibeVoice](https://github.com/microsoft/VibeVoice) — Microsoft's open long-form TTS (up to ~90 min, 4 speakers) via next-token diffusion, MIT, ICLR 2026 Oral; the open frontier for long multi-speaker audio (2026).
- [Taming Long-form Text-to-Speech: Localized Attention-Constrained Inference (LACI)](https://arxiv.org/abs/2609.16989) — Argmax / U. Virginia / Bilkent; an inference-only fix for the long-form reliability collapse of open AR TTS models: an attention-based detector flags skips/hallucinations in near real time, rolls back to the error onset, and regenerates under a temporary alignment mask — no retraining — cutting Qwen3-TTS-0.6B's worst-of-10 WER on 1500+ word prompts from 35.2% to 3.4% and 120 s-reference cloning catastrophes from 26% to <1%; also introduces wSIM, a sliding-window speaker-similarity metric that exposes failures plain SIM misses (2026).
- [Sesame CSM](https://github.com/SesameAILabs/csm) — The viral conversational speech model (Llama backbone over Mimi codes), Apache-2.0; the open reference for natural conversational TTS (2025).
- [Voxtral TTS: Mistral's Open-Weight Text-to-Speech Model](https://arxiv.org/abs/2603.25551) — 4B hybrid AR (Ministral-3B) semantic tokens + flow-matching acoustics over a custom hybrid VQ/FSQ codec; 68% preference win over ElevenLabs Flash v2.5 with ~90 ms time-to-first-audio in 9 languages (CC BY-NC) (2026).
- [Qwen3-Omni](https://github.com/QwenLM/Qwen3-Omni) — Leading open omni LLM with real-time speech output across many languages, Apache-2.0 (2025).
- [GLM-4-Voice](https://github.com/zai-org/GLM-4-Voice) — A 9B end-to-end open speech LLM (speech-in / speech-out), Apache-2.0 (2024).
- [Kimi-Audio](https://github.com/MoonshotAI/Kimi-Audio) — Open universal audio foundation model that understands, generates, and converses in one stack (2025).
- [MiMo-Audio](https://github.com/XiaomiMiMo/MiMo-Audio) — Xiaomi's 7B speech LM with few-shot speech generation and instruct-TTS (2025).
- [VoxCPM](https://huggingface.co/openbmb/VoxCPM1.5) — Tokenizer-free continuous TTS on MiniCPM-4, Apache-2.0; argues against discrete codecs for naturalness (2025).
- [VoxCPM2 Technical Report](https://arxiv.org/abs/2606.06928) — OpenBMB's 2B tokenizer-free successor, going fully codec-free over continuous AudioVAE latents; adds natural-language voice design and controllable cloning across 30 languages at 48 kHz, Apache-2.0 with llama.cpp/vLLM-Omni deployment (2026).
- [Raon-OpenTTS: Open Models and Data for Robust Text-to-Speech](https://arxiv.org/abs/2605.20830) — Krafton AI / UW; 0.3B–1B DiT models trained *exclusively* on public speech yet rivaling Qwen3-TTS / CosyVoice 3 on Seed-TTS-Eval, plus the 510K-hour Raon-OpenTTS-Core pool and a robustness benchmark; the strongest argument yet that open data closes the proprietary-data gap (2026).
- [TADA: Fast, Reliable Speech Generation Through Text-Acoustic Synchronization](https://arxiv.org/abs/2602.23068) — Hume AI's 1B/3B speech LM replaces fixed-rate codec tokens with 1:1 text-acoustic alignment, claiming zero content hallucinations on 1,000+ LibriTTS-R samples and ~700 s of drift-free long-form audio in a single pass; a rare direct attack on the word-skipping failure mode of codec-LM TTS (MIT code, Llama-3.2 Community License weights) (2026).
- [Audio8-TTS: Training a Compact, Strong, and Realistic Text-to-Speech Model](https://arxiv.org/abs/2610.14776) — A 0.6B dual-AR cloner whose realism-critic GRPO — a learned naturalness reward with an identity-erasure objective, on top of WER/speaker-similarity RL — claims to beat 4.6B+ systems on intelligibility and naturalness across 11 languages; Apache-2.0 weights run at 0.116 RTF on GPU and via ONNX INT4 on CPU (2026).
- [AuK: An Open-Source Foundational Model for Speech Generation and Editing](https://arxiv.org/abs/2609.08936) — Tencent Hunyuan's MIT-licensed unified speech model covering zero-shot TTS, cloning, and instruction-driven content, paralinguistic, and acoustic editing behind one natural-language interface; a jointly trained VAE plus a hybrid rectified-flow MMDiT/DiT backbone, post-trained with preference optimization and reward RL, with a 4-step AuK-Flash variant at a 4.5x wall-clock speedup (2026).
- [Tenlai-TTS 2.0: Continuous-Representation LLM-Based TTS System with End-to-End Training](https://arxiv.org/abs/2611.29226) — Tencent Yuanbao's codec-free cloner trains its Gaussian-bottleneck speech latent *end-to-end* with the LLM + AR-DiT stack instead of freezing a separately learned tokenizer, then sharpens it with differentiable decoder/recognition feedback and RL; trained on 1.6M hours, it posts among the strongest reported Seed-TTS-Eval numbers (CER 0.74% zh, WER 1.08% en, hard-set CER 6.29%, speaker sim up to 0.811) with Chinese dialect coverage (demo page only, no weights) (2026).

## 🧬 Voice Cloning & Speaker Adaptation

- [VoiceCraft: Zero-Shot Speech Editing and Text-to-Speech in the Wild](https://arxiv.org/abs/2403.16973) — Causal-masking + delayed-stacking token rearrangement enables in-place *editing* of real recordings (insert/replace), not just synthesis (2024).
- [EditVoice: Variable-Length Non-Autoregressive Zero-Shot TTS and Speech Editing with Edit Flows](https://arxiv.org/abs/2609.29889) — The first NAR zero-shot cloner that jointly generates speech content *and* output length via insert/delete/substitute Edit Flows — no duration model or up-front length specification; speech-infilling training unifies cloning with text-based speech editing under prefix or suffix prompts, and Complementary Prompt Sampling exploits both placements (Apache-2.0 code) (2026).
- [Seed-TTS: A Family of High-Quality Versatile Speech Generation Models](https://arxiv.org/abs/2406.02430) — ByteDance large AR TTS matching ground-truth human speech, with speech factorization via self-distillation and RL preference biasing (2024).
- [MaskGCT: Zero-Shot Text-to-Speech with Masked Generative Codec Transformer](https://arxiv.org/abs/2409.00750) — Brings the masked-generative (parallel mask-and-predict) paradigm to TTS with no text-speech alignment and no duration prediction (2024).
- [ARCHI-TTS: A Flow-Matching-based Text-to-Speech Model with Self-supervised Semantic Aligner and Accelerated Inference](https://arxiv.org/abs/2602.05207) — CUHK (ICASSP 2026); a 289M non-AR flow-matching cloner whose self-supervised aligner decouples output duration from text length and whose training-free condition-feature sharing cuts RTF 0.21→0.09, beating F5-TTS, E2-TTS and MaskGCT on LibriSpeech-PC WER after just 4 days on 8 GPUs (2026).
- [LongCat-AudioDiT: High-Fidelity Diffusion Text-to-Speech in the Waveform Latent Space](https://github.com/meituan-longcat/LongCat-AudioDiT) — Meituan's MIT-licensed non-AR diffusion cloner that skips both codec and mel stages, operating directly in Wav-VAE waveform latents with adaptive projection guidance replacing classifier-free guidance; the 3.5B variant tops Seed-TTS-Eval speaker similarity (0.818 ZH, 0.797 ZH-Hard) after training on 1M hours of Chinese and English, with fully open code and 1B/3.5B weights (2026).
- [WaveGen: Truly End-to-End Waveform Generation via Internal Spectral Trajectory Learning](https://arxiv.org/abs/2611.12527) — NeurIPS 2026; a diffusion TTS that learns an internal spectral trajectory and generates raw waveforms directly — no codec, vocoder, VAE, duration model, or SSL text features — yet posts 1.39% WER / 0.743 SIM on Seed-TTS-Eval EN; MIT code with 0.1B–0.6B checkpoints (CC BY-NC weights), a distilled 4-step Flash variant, and even a native Windows app (2026).
- [VoxMel: Wavelet-Factorized Autoregressive Mel-Spectrogram Modeling for Zero-Shot Speech Synthesis](https://arxiv.org/abs/2611.20254) — VoxDance-Lab's tokenizer-free continuous-AR cloner models mel-spectrograms directly through an exactly invertible two-axis Haar transform: a flow-matching LM generates coarse mel autoregressively while non-AR residual tiers restore time/frequency detail outside the AR history; Apache-2.0 code + 0.3B/0.6B weights trained on 100K Emilia hours, with frozen-head GRPO reaching 1.15% WER / 0.753 SIM on Seed-TTS-Eval test-en (2026).
- [Autoregressive Speech Synthesis without Vector Quantization (MELLE)](https://arxiv.org/abs/2407.08551) — Drops VQ entirely to autoregress continuous mel frames via regression + spectrogram-flux loss, sidestepping codec-LM robustness flaws in one stage (2024).
- [Spark-TTS: An Efficient LLM-Based Text-to-Speech Model with Single-Stream Decoupled Speech Tokens](https://arxiv.org/abs/2503.01710) — Its BiCodec packs semantic + fixed-length speaker tokens into one stream, so a single 1B model does both cloning and reference-free voice creation (2025).
- [Vevo: Controllable Zero-Shot Voice Imitation with Self-Supervised Disentanglement](https://arxiv.org/abs/2502.07243) — Progressive self-supervised decoupling of content/style/timbre lets you drive style and timbre from *separate* reference clips (2025).
- [Vevo2: A Unified and Controllable Framework for Speech and Singing Voice Generation](https://arxiv.org/abs/2508.16332) — Extends Vevo's disentanglement to unify spoken and singing voice generation under one controllable tokenizer stack (2025).
- [IndexTTS2: A Breakthrough in Emotionally Expressive and Duration-Controlled Auto-Regressive Zero-Shot TTS](https://arxiv.org/abs/2506.21619) — Bilibili; the first AR TTS with explicit token-count/duration control while disentangling timbre from emotion (2025).
- [IndexTTS 2.5 Technical Report](https://arxiv.org/abs/2601.03888) — The 2026 iteration of IndexTTS, adding semantic-codec compression and broader multilingual coverage (2026).
- [VoiceStar: Robust Zero-Shot Autoregressive TTS with Duration Control and Extrapolation](https://arxiv.org/abs/2505.19462) — UT Austin (ACL 2026 Findings); an AR encoder-decoder codec LM whose Progress-Monitoring RoPE gives explicit text-speech alignment, exact output-duration control, and — a first among zero-shot cloners — reliable length extrapolation far beyond the 30 s training context (MIT code) (2025).
- [Chatterbox](https://github.com/resemble-ai/chatterbox) — Resemble AI's MIT-licensed open SoTA model: first to ship built-in exaggeration control plus a Perth neural watermark on every output, at just 0.5B (2025).
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — 5 s zero-shot / 1-min few-shot cloning with a huge community ecosystem; the practical go-to for hobbyist voice cloning (2024).
- [GLM-TTS: Controllable & Emotion-Expressive Zero-shot TTS with Multi-Reward Reinforcement Learning](https://arxiv.org/abs/2512.14291) — Zhipu's two-stage AR-LLM + flow-matching cloner post-trained with GRPO over pronunciation, speaker-similarity, and prosody rewards; MIT weights plus Apache-2.0 code make it one of the few fully commercial-open flagships, and the strongest open Chinese cloner (2025).
- [FireRedTTS3: Unified Speech Generation and Editing with Semantically Enriched Speech Representations](https://arxiv.org/abs/2608.17492) — Xiaohongshu; generates over *continuous* speech features regularized by a frozen audio encoder as a "semantic teacher", sidestepping the error accumulation of AR decoding over discrete tokens; the Base variant tops Seed-TTS-Eval intelligibility/speaker-similarity while Instruct unifies cloning, natural-language voice design, and speech editing in one open stack (2026).
- [ZipVoice: Fast and High-Quality Zero-Shot Text-to-Speech with Flow Matching](https://arxiv.org/abs/2506.13053) — Xiaomi / k2-fsa's Zipformer-backed flow-matching cloner (ASRU 2025): 123M parameters, ~3x smaller and up to 30x faster than DiT baselines with distilled few-step sampling, Apache-2.0, deployable on CPU via sherpa-onnx/ONNX or GPU via TensorRT/Triton; the efficiency-first reference in the flow-matching cloning line that F5-TTS opened (2025).
- [Kani-TTS-2](https://github.com/nineninesix-ai/kani-tts-2) — nineninesix.ai's 400M Apache-2.0 zero-shot cloner (LiquidAI LFM2 backbone over NanoCodec tokens, WavLM speaker embeddings) that runs in ~3 GB VRAM at ~0.2 RTF; proof that the open cloning recipe now trains on 10k hours in 6 hours on 8 GPUs and fits on a laptop GPU (2026).

## 🎭 Expressive, Controllable & Emotional TTS

- [Parler-TTS: Natural language guidance of high-fidelity TTS with synthetic annotations](https://arxiv.org/abs/2402.01912) — Fully open reproduction with prompt-controllable style (pitch, reverb, background noise) driven by a text *description* rather than reference audio (2024).
- [Step-Audio: Unified Understanding and Generation in Intelligent Speech Interaction](https://arxiv.org/abs/2502.11946) — StepFun's 130B unified model distills a deployable 3B TTS with instruction control over dialect, emotion, singing, and rap (2025).
- [Marco-Voice Technical Report](https://arxiv.org/abs/2508.02038) — Speaker–emotion disentanglement via in-batch contrastive learning plus rotational emotion embeddings for smooth control; ships the CSEMOTIONS dataset (2025).
- [CoCoEmo: Composable and Controllable Human-Like Emotional TTS via Activation Steering](https://arxiv.org/abs/2602.03420) — First systematic use of activation steering for emotion control, enabling *composable mixed-emotion* synthesis rather than single-label tags (2026).
- [Toward Natural Emotional Text-To-Speech System with Fine-Grained Non-Verbal Expression Control](https://arxiv.org/abs/2605.25504) — Targets the non-verbal vocalizations (sighs, laughs) that prosody-only emotional TTS routinely ignores (2026).
- [Sparse Autoencoders for Interpretable Emotion Control in Text-to-Speech](https://arxiv.org/abs/2606.01479) — Applies SAEs to make emotion directions in LLM-based TTS interpretable and individually steerable (2026).
- [Step-Audio-EditX: A Technical Report for Expressive and Controllable Speech Editing Model](https://arxiv.org/abs/2511.03601) — StepFun's 3B RL-trained LLM unifying zero-shot cloning (6 languages) with *iterative* editing of dozens of emotions, speaking styles, and 20+ paralinguistic tags; also boosts the emotion accuracy of ElevenLabs/GPT-4o-TTS outputs post-hoc (Apache-2.0) (2025).
- [Maya1](https://huggingface.co/maya-research/maya1) — A 3B expressive open TTS with inline emotion tags and natural-language voice design (2025).
- [LLaDA-TTS: Unifying Speech Synthesis and Zero-Shot Editing via Masked Diffusion Modeling](https://arxiv.org/abs/2603.26364) — Converts an AR LLM-TTS into a masked-diffusion model, unifying synthesis and editing with a ~2x speedup on the LLM stage (2026).
- [Dia-1.6B](https://github.com/nari-labs/dia) — Nari Labs; generates whole multi-speaker dialogue in one pass with nonverbals, an unusually conversational-first open model (2025).
- [Orpheus-TTS](https://github.com/canopyai/Orpheus-TTS) — Canopy; a Llama-3B backbone with tag-guided emotion and ~100-200 ms streaming, Apache-licensed LLM-as-TTS (2025).
- [EmotiVoice](https://github.com/netease-youdao/EmotiVoice) — NetEase; 2000+ voices with prompt-based emotion tags, an early and still-popular controllable open engine (2023).
- [MAGIC-TTS: Fine-Grained Controllable Speech Synthesis with Explicit Local Duration and Pause Control](https://arxiv.org/abs/2604.21164) — The first TTS with explicit *local* timing control: per-token duration conditioning and pauses inserted at arbitrary positions, rather than global speaking-rate sliders — while still synthesizing naturally when no controls are given; MIT code + pretrained models, demonstrated on navigation guidance, read-along, and accessibility timing scenarios (2026).
- [MisoTTS (Miso One)](https://github.com/MisoLabsAI/MisoTTS) — Miso Labs' 8B CSM-style RVQ Transformer (Llama backbone over Mimi codes) whose real differentiator is conditioning on prior audio as well as text, so it reacts to the speaker's tone mid-conversation; the most prominent open-weights bet on emotive, low-latency conversational speech (modified MIT, English-only) (2026).

## ⚡ Streaming, Real-time & Efficient TTS

- [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037) — True full-duplex (parallel user/model streams, ~200 ms latency) with an "inner monologue" text stream anchoring quality; also home of the Mimi codec (2024).
- [LLaMA-Omni: Seamless Speech Interaction with Large Language Models](https://arxiv.org/abs/2409.06666) — Speech-in/speech-out on Llama-3.1 with a streaming decoder at ~226 ms and no transcription step; an influential cheap-to-train open baseline (2024).
- [LLaMA-Omni2: LLM-based Real-time Spoken Chatbot with Autoregressive Streaming Speech Synthesis](https://arxiv.org/abs/2505.02625) — Moves to a fully autoregressive streaming decoder over Qwen2.5 (0.5B-14B) with strong spoken-QA from just 200K dialogues (2025).
- [Mini-Omni: Language Models Can Hear, Talk While Thinking in Streaming](https://arxiv.org/abs/2408.16725) — First fully end-to-end open real-time speech-interaction model; its "Any Model Can Talk" recipe made small speech LLMs reproducible (2024).
- [SyncSpeech: Efficient and Low-Latency TTS based on Temporal Masked Transformer](https://arxiv.org/abs/2502.11094) — Consumes streaming text from an LLM and decodes all tokens per text token in one step for ~5.8x lower first-packet latency; a clean AR/NAR hybrid (2025).
- [VoiceChat-TTS: A Low-Latency Continuous Speech Synthesis Model for Interactive Agents](https://arxiv.org/abs/2608.13831) — NVIDIA's streamable TTS decoder that consumes LLM text-token streams directly; control-token barge-in interrupts mid-utterance *without resetting the KV cache*, at ~9.6 ms next-frame latency for its 977M (778M Gemma-3-based + 199M codec) stack; code in NeMo Speech (2026).
- [FlashSpeech: Efficient Zero-Shot Speech Synthesis](https://arxiv.org/abs/2404.14700) — Adversarial consistency training cuts zero-shot synthesis to ~one or two sampling steps (~20x faster), a key reference for the "kill the sampling steps" line (2024).
- [VoXtream: Full-Stream Text-to-Speech with Extremely Low Latency](https://arxiv.org/abs/2509.15969) — ICASSP 2026; fully autoregressive zero-shot streaming that starts speaking from the first word, with the lowest reported public initial delay (102 ms on GPU) (2025).
- [FlashTTS: Fast Streaming TTS with MTP Acceleration and X-pred Mean Flow Distillation](https://arxiv.org/abs/2606.09141) — Interspeech 2026; pairs multi-token prediction with mean-flow distillation to synthesize in two function evaluations at ~325 ms first-packet latency (2026).
- [dots.tts Technical Report](https://arxiv.org/abs/2606.07080) — A 2B continuous-autoregressive TTS foundation model claiming SoTA multilingual quality with efficient inference; a fresh large open AR-TTS report (2026).
- [Chatterbox-Flash: Prior-Calibrated Block Diffusion for Streaming Zero-Shot TTS](https://arxiv.org/abs/2605.30748) — Resemble AI's follow-up to Chatterbox that converts the pretrained AR decoder into a block-diffusion decoder for parallel in-block generation; prior-calibrated scoring plus an adaptive early-decoding schedule repair the long-tail quality loss, giving streaming zero-shot synthesis at a fraction of the real-time factor (2026).
- [Dia2](https://github.com/nari-labs/dia2) — Nari Labs' successor to Dia: a 1B/2B Apache-2.0 dialogue TTS that streams from the first few words with audio-prefix conditioning, built for real-time multi-speaker conversation with nonverbals (2026).
- [Kyutai TTS / Delayed Streams Modeling](https://github.com/kyutai-labs/delayed-streams-modeling) — Kyutai's open low-latency streaming TTS (and STT) built on delayed-streams modeling; production-grade real-time open weights (2025).
- [NemotronLabs VoiceChat: An Open Full-duplex Speech-to-Speech Model with Tool Calling Capabilities](https://arxiv.org/abs/2609.21967) — NVIDIA's 11B hybrid Mamba/Transformer unifies speech-in/speech-out with natural turn-taking, barge-in, and backchanneling at ~450 ms turn-taking latency — and is the first open full-duplex model to call tools mid-conversation, with spoken on-hold filler while they run; open weights with code in NeMo Speech (2026).
- [Pocket TTS (Kyutai)](https://github.com/kyutai-labs/pocket-tts) — Kyutai's codec-free Continuous Audio Language Model (CALM, ICLR 2026) shrinks zero-shot cloning to ~100M parameters running ~6x realtime on two CPU cores; v4.0 cuts it further to 18.2M/6.9M/1.9M variants, with an active Rust/iOS port ecosystem (MIT code, CC-BY-4.0 weights) (2026).
- [Kitten-TTS 2](https://github.com/KittenML/KittenTTS) — KittenML's 1.7B-parameter 1-bit speech LM with in-context cloning from 5–30 s, 115 built-in voices, and `[emotion]`/`<event>`/emphasis control across 20 languages; quantized to 492 MB it runs realtime on a plain CPU (optimized llama.cpp C++ port included) with 7M–82M nano/pico/mini siblings, claiming open-weights SoTA quality (Apache-2.0) (2026).
- [M5-TTS: A Mini-Scale Multilingual and Multi-Dialect Text-to-Speech Language Model with Multi-Token Prediction](https://arxiv.org/abs/2611.10162) — ASLP-lab's 50M LM (multi-token prediction over 16 codebooks) with GRPO post-training that halves MOSS-TTS-Nano's parameters while cutting Seed-ZH/EN content errors by 62%/35%; adds Cantonese/Sichuanese dialects, zero-shot cloning across 6 languages, and 4-core CPU streaming at RTF 0.65 (code + Apache-2.0 weights) (2026).
- [ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini) — Zyphra's radical miniaturization of the Zonos line: a 100M-active-param MoE that still does zero-shot cloning, character voice design (age/accent/texture), and word-level emotion/pace steering across 43 languages at 44.1 kHz; Apache-2.0 weights run realtime on phones, laptops, and in-browser via WebGPU, and serve behind OpenAI-compatible endpoints via SGLang-Omni (2026).
- [FlexiSLM: A Spoken Language Model with Dynamic and Controllable Frame Rates](https://github.com/AmphionTeam/FlexiSLM) — Amphion team (EMNLP 2026); the first speech LM whose output frame rate is dynamic and directly steerable at inference (4–12.5 Hz) via a pretrained FlexiCodec tokenizer, matching or beating fixed-rate 7B systems (Qwen2.5-Omni, Kimi-Audio) at 6.25 Hz while roughly halving inference time; reframes the quality–latency tradeoff as a runtime dial instead of an architecture decision (MIT) (2026).
- [Hertz-dev](https://github.com/Standard-Intelligence/hertz-dev) — The first open base full-duplex audio model (~120 ms theoretical latency); a foundation for two-way conversational speech (2024).
- [NeuTTS Air](https://huggingface.co/neuphonic/neutts-air) — On-device, CPU-real-time TTS paired with NeuCodec; the practical edge-deployment option (2025).
- [Phonon 31M (xn-ptts)](https://github.com/gradium-ai/xn-ptts) — Gradium's (Kyutai alumni) 31M-parameter, 64 MB Apache-2.0 English TTS that starts speaking in ~7 ms on a laptop CPU and runs 3.7x realtime on a Raspberry Pi 5, while ranking top-5 on the Artificial Analysis open-weights leaderboard; a Rust-first runtime with WASM/WebGPU, mobile and NPU ports plus Ollama/LM Studio/Pipecat integrations makes it the current default for on-device voice agents (2026).
- [Ito](https://github.com/lokutor-ai/ito) — A 3.3M-parameter streaming English TTS that runs on an ESP32-S3 microcontroller (no cloud, no accelerator): the first 125 ms chunk is ready about 180 ms after phoneme ids on one measured board, with phonemization on the host; GPL-3.0 code, gated non-commercial CC BY-NC-SA 4.0 weights (2026).
- [tiny-voca](https://github.com/n4ze3m/tiny-voca) — A 4.5M-parameter (18 MB) two-voice English TTS trained from scratch in 7.7 hours on a single RTX 4090, running ~70x realtime on four CPU threads and in the browser via ONNX or dependency-free JS; the full code + weights + dataset + training recipe are Apache-2.0, and the open recipe has already spawned community retrains for German, Dutch, Italian, Turkish, Korean and more — a Kokoro-style "train your own tiny TTS" moment (2026).
- [LeanTTS: Efficient Full-Stack Bilingual TTS for Zero-Shot Cloning and Voice Customization](https://arxiv.org/abs/2610.34408) — Compresses the ZipVoice recipe to an 18.9M-parameter Mandarin/English cloner (polyphone frontend + compressed flow matching + 4-step MeanFlow Vocos decoder) at CPU RTF ~0.05, while keeping zero-shot cloning and adding token-conditioned custom voices; checkpoints and demos are open, establishing a sub-20M operating point for on-device bilingual TTS (ICASSP 2027 submission) (2026).

## 🌍 Multilingual & Low-resource TTS

- [XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model](https://arxiv.org/abs/2406.04904) — The paper behind Coqui's XTTS-v2: a Tortoise-derived GPT cloning across 16 languages from 6 seconds; still the default open multilingual cloner long after Coqui closed (2024).
- [Scaling Speech Technology to 1,000+ Languages (Meta MMS)](https://arxiv.org/abs/2305.13516) — Scaled ASR/TTS/LID to 1,000+ languages using readings of religious texts, shipping VITS TTS for ~1,100 languages — the broadest language coverage in any open release (2023).
- [ZMM-TTS: Zero-shot Multilingual and Multispeaker Speech Synthesis Conditioned on Self-supervised Discrete Speech Representations](https://github.com/nii-yamagishilab/ZMM-TTS) — Generalizes zero-shot to unseen speakers *and* unseen languages via SSL discrete units; a clean NII/Yamagishi academic baseline (2023).
- [Spirit LM: Interleaved Spoken and Written Language Model](https://github.com/facebookresearch/spiritlm) — Meta interleaves speech and text tokens, picking up TTS/ASR/classification few-shot; the LM-native alternative to dedicated pipelines (2024).
- [Habibi: Laying the Open-Source Foundation of Unified-Dialectal Arabic Speech Synthesis](https://arxiv.org/abs/2601.13802) — Open system covering 30+ Arabic spoken varieties; rare dialect-level coverage for a major but heavily fragmented language family (2026).
- [OpenBibleTTS: Large-Scale Speech Resources and TTS Models for Low-Resource Languages](https://arxiv.org/abs/2606.09553) — Releases datasets, alignments, and trained TTS across 37 underrepresented languages (strong on African languages); the most substantial low-resource drop of 2026 so far (2026).
- [UR-BERT: Scaling Text Encoders for Massively Multilingual TTS Through Universal Romanization and Speech Token Prediction](https://arxiv.org/abs/2606.11681) — Interspeech 2026; scales a text encoder to 495 languages by unifying all writing systems into shared Romanization — a fresh attack on the multilingual front-end bottleneck (2026).
- [Phir Hera Fairy / IndicF5: An English Fairytaler is a Strong Faker of Fluent Speech in Low-Resource Indian Languages](https://arxiv.org/abs/2505.20693) — AI4Bharat / IIT-Madras; fine-tunes F5-TTS on ~1,400 hours across 11 Indic languages by expanding its vocab with 685 native-script tokens (no G2P), enabling voice cloning, code-mixed synthesis, and zero-resource generation for unseen languages like Bhojpuri and Tulu (MIT) (2025).
- [Maya 2 Native](https://huggingface.co/maya-research/maya2-native) — Maya Research's Apache-2.0 streaming TTS covering 11 Indic languages plus English: 24 kHz output in 80 ms frames, 20 built-in voices, and zero-shot cross-lingual cloning from short references on a 2.5B Qwen3-based stack; ranked #2 for Hindi among real-time models on VoiceArena within weeks of release — the strongest fully-permissive Indic option since IndicF5 (2026).
- [Svara TTS v1](https://huggingface.co/kenpath/svara-tts-v1) — Kenpath's Apache-2.0 Indic TTS covering 18 Indian languages plus Indian English — broader fully-permissive Indic coverage than Maya 2 or IndicF5 — with zero-shot cloning, streaming, code-switching, and 12 inline emotion tags on an Orpheus-style Llama-3B + LoRA stack over SNAC tokens; ships with a Docker/vLLM inference toolkit (2025).
- [Magpie TTS Multilingual 357M](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) — NVIDIA's compact open-weights multilingual TTS covering 12 languages in ~364M parameters with a frame-stacked streaming decoder over NanoCodec tokens: ~32 ms time-to-first-audio on a B200 and >300x realtime throughput, commercial-permissive under the NVIDIA Open Model License; the practical option when you need low-latency polyglot speech you can self-host, and the only sub-1B model in the Artificial Analysis open-weights top tier (2026).
- [PAWP-TTS: Phoneme-Aware Weight Programming for Compact Bilingual English-Nepali Speech Synthesis](https://arxiv.org/abs/2611.29455) — A 1.5M-parameter (6 MB) non-autoregressive TTS for English, Nepali, and code-mixed speech, with a rule/lexicon bilingual frontend handling pronunciation so the tiny net only models acoustics — intelligible even at 281K parameters (1.1 MB). Fully open (Apache-2.0 code, CC BY 4.0 weights, demo, streaming ONNX) and a rare modern option for an underserved low-resource language (2026).

## 🔊 Neural Audio Codecs

- [SoundStream: An End-to-End Neural Audio Codec](https://arxiv.org/abs/2107.03312) — Kicked off the modern RVQ era: jointly trained conv encoder/decoder + residual vector quantizer, streamable on a phone CPU; the template every later codec reacts to (2021).
- [EnCodec: High Fidelity Neural Audio Compression](https://github.com/facebookresearch/encodec) — Meta's EnCodec is the de-facto baseline tokenizer for audio LMs (MusicGen, VALL-E descendants), with clean open 24k/48k models (2022).
- [Descript Audio Codec (DAC): High-Fidelity Audio Compression with Improved RVQGAN](https://github.com/descriptinc/descript-audio-codec) — ~90x compression at 8 kbps across speech/music/ambient; the universal-domain quality bar and a common drop-in EnCodec replacement (2023).
- [SpeechTokenizer: Unified Speech Tokenizer for Speech Large Language Models](https://github.com/ZhangXInFD/SpeechTokenizer) — Distills semantics into RVQ layer 1 so the first token is "semantic" and the rest acoustic; the canonical disentangled tokenizer for speech LMs (2023).
- [WavTokenizer: an Efficient Acoustic Discrete Codec Tokenizer for Audio Language Modeling](https://github.com/jishengpeng/WavTokenizer) — Pushes to a single quantizer at 40/75 tokens/sec with SoTA UTMOS; the extreme-compression single-codebook option for LM-friendly audio (2024).
- [SNAC: Multi-Scale Neural Audio Codec](https://github.com/hubertsiuzdak/snac) — Runs RVQ quantizers at different temporal resolutions (coarse-to-fine) for cheaper low-bitrate coding; the codec behind several open TTS stacks like Orpheus (2024).
- [X-Codec: Codec Does Matter — Exploring the Semantic Shortcoming of Codec for Audio Language Model](https://github.com/zhenye234/xcodec) — Fuses semantic + acoustic features in one RVQ to directly lift downstream audio-LM quality; the original X-Codec (2024).
- [X-Codec 2.0](https://github.com/zhenye234/X-Codec-2.0) — A single-VQ 1D semantic+acoustic tokenizer built to slot straight into a LLaMA-style AR TTS (it powers Llasa); the most LLM-native of the X-Codec line (2025).
- [Stable Codec: Scaling Transformers for Low-Bitrate High-Quality Speech Coding](https://github.com/Stability-AI/stable-codec) — Stability AI's transformer codec with an FSQ bottleneck hitting clean speech at 400-700 bps; pushes the bitrate floor well below RVQ baselines (2024).
- [TS3-Codec: Transformer-Based Simple Streaming Single Codec](https://arxiv.org/abs/2411.18803) — First convolution-free, transformer-only streaming codec; matches/beats BigCodec at ~12% of the compute and 77% of the bitrate (2024).
- [SemantiCodec: An Ultra Low Bitrate Semantic Audio Codec for General Sound](https://arxiv.org/abs/2405.00233) — Dual encoder (AudioMAE semantic + acoustic) with a diffusion decoder at 0.31-1.40 kbps; unusually semantic-rich for *general* audio, not just speech (2024).
- [NormToken: Speaker- and Duration-Normalized Semantic Speech Tokens via Iterative S2U–T2U Refinement](https://arxiv.org/abs/2608.16235) — Alternates Speech-to-Unit and Text-to-Unit training so semantic tokens shed speaker and duration information and become genuinely text-predictable, without speaker labels or parallel utterances; improves speaker similarity in cloning/TTS at comparable WER/CER (2026).
- [NeuCodec](https://huggingface.co/neuphonic/neucodec) — Neuphonic's 0.8 kbps FSQ codec whose baked-in redundancy stays robust over noisy channels; a practical FSQ-over-RVQ argument for real-world pipelines (2025).
- [UniSRCodec: Unified and Low-Bitrate Single Codebook Codec with Sub-Band Reconstruction](https://arxiv.org/abs/2601.02776) — A high-sample-rate single-codebook codec using mel + sub-band reconstruction, closing the "single codebook yet high fidelity at high sample rate" gap (2026).
- [Scaling Speech Tokenizers with Diffusion Autoencoders](https://arxiv.org/abs/2602.06602) — ICLR 2026; replaces the usual GAN/RVQ recipe with a scaled diffusion-autoencoder tokenizer, arguing the diffusion decoder is what unlocks quality at scale (2026).
- [Mimi (Kyutai)](https://huggingface.co/kyutai/mimi) — The 12.5 Hz / ~1.1 kbps streaming semantic+acoustic codec behind Moshi; a foundational low-latency tokenizer for speech LMs (2024).
- [FocalCodec: Low-Bitrate Speech Coding via Focal Modulation](https://arxiv.org/abs/2502.04465) — A single binary-codebook ultra-low-bitrate codec (NeurIPS 2025) that pushes the single-codebook frontier (2025).

## 🎤 Singing Voice Synthesis

- [DiffSinger: Singing Voice Synthesis via Shallow Diffusion Mechanism](https://github.com/openvpi/DiffSinger) — The canonical open singing-voice synthesis system (shallow-diffusion acoustic model); the de-facto base for the open SVS ecosystem (2022).
- [SoulX-Singer: Towards High-Quality Zero-Shot Singing Voice Synthesis](https://github.com/Soul-AILab/SoulX-Singer) — Zero-shot singing for unseen singers with both F0-contour and MIDI-score conditioning, trained on 42k+ hours across Mandarin, English, and Cantonese, plus lyric editing and cross-lingual timbre cloning; the finetuned SoulX-Singer-SVC variant does transcription-free singing voice conversion, and an open eval dataset ships alongside (Apache-2.0) (2026).
- [SemBridge: Semantic Token Anchoring for Continuous-Latent Autoregressive Speech Generation](https://arxiv.org/abs/2608.07462) — ASLP-lab's 0.8B model supervises a continuous-latent AR speech LM with discrete semantic tokens *only during training* — inference stays fully continuous — fixing the content-fidelity weakness of codec-free generation; one Apache-2.0 checkpoint covers zero-shot TTS, score-conditioned singing, and mixed speech↔singing sequences in Chinese and English (2026).

## 📊 Benchmarks & Datasets

### Datasets

- [LibriSpeech](https://www.openslr.org/12) — 1000-hour read-English corpus from LibriVox; the universal speech baseline (2015).
- [LibriTTS](https://www.openslr.org/60/) — Google's 24 kHz sentence-segmented multi-speaker LibriSpeech derivative; a near-universal TTS training set (2019).
- [LibriTTS-R](https://www.openslr.org/141/) — LibriTTS cleaned with Miipher restoration: same transcripts, higher audio quality, the preferred drop-in today (2023).
- [Emilia: An Extensive, Multilingual, and Diverse Speech Dataset for Large-Scale Speech Generation](https://arxiv.org/abs/2407.05361) — 101k+ hours of *in-the-wild* speech across six languages plus the open Emilia-Pipe stack; pushed TTS toward spontaneous, expressive speech (2024).
- [GigaSpeech: 10,000 Hours of Transcribed Audio](https://arxiv.org/abs/2106.06909) — 10k labeled hours of audiobooks/podcasts/YouTube; a varied natural-speech source (2021).
- [Multilingual LibriSpeech (MLS)](https://arxiv.org/abs/2012.03411) — ~50k hours across 8 languages; the standard open multilingual training corpus (2020).
- [CSTR VCTK Corpus](https://datashare.ed.ac.uk/handle/10283/3443) — 110 English speakers, diverse accents, studio quality; the canonical small multi-speaker set for cloning/adaptation (2019).
- [The LJ Speech Dataset](https://keithito.com/LJ-Speech-Dataset/) — ~24 hours of a single public-domain voice; the "hello world" of single-speaker TTS (2017).
- [Common Voice (Mozilla)](https://commonvoice.mozilla.org/en/datasets) — The largest crowdsourced openly-licensed multilingual corpus, 100+ languages (2017–ongoing).

### Benchmarks & Metrics

- [RVCBench](https://github.com/Nanboy-Ronan/RVCBench) — Combines conventional voice-cloning utility evaluation with tests of reference noise, compression, anti-cloning protection, long-form generation and multilingual/cross-lingual robustness. Provides evaluation datasets and a pip-installable toolkit with seven automatic metrics for scoring model outputs (2026).
- [VIPBench: A Human-Aligned Benchmark for Voice Identity Perception in the Age of Voice Cloning](https://arxiv.org/abs/2611.05638) — 124,876 same-or-different judgments from 1,290 listeners over 9,800 pairs spanning real, TTS-cloned, and morphed voices of 100 public figures; finds clones are heard as different people 41% of the time and that no speaker-embedding model matches human perception — the first benchmark scoring voice identity the way listeners actually hear it (dataset + code on HuggingFace) (2026).
- [Seed-TTS-eval](https://github.com/BytedanceSpeech/seed-tts-eval) — ByteDance's 3,000-sample objective test set (EN Common Voice + ZH DiDiSpeech-2) with WER + speaker-SIM scripts; the de-facto standard for zero-shot WER/SIM reporting (2024).
- [TTSDS — Text-to-Speech Distribution Score](https://arxiv.org/abs/2407.12707) — A reference-free metric scoring distributional closeness to real speech; benchmarked 35 systems with strong human correlation (2024).
- [TTSDS2: Resources and Benchmark for Evaluating Human-Quality TTS Systems](https://arxiv.org/abs/2506.19441) — Robust multilingual successor across 14 languages with 11k+ MOS ratings; the only one of 16 metrics it tested to correlate >0.50 in every domain (2025).
- [EmergentTTS-Eval: Evaluating TTS Models on Complex Prosodic, Expressiveness, and Linguistic Challenges Using Model-as-a-Judge](https://arxiv.org/abs/2505.23009) — 1,645 LLM-expanded hard cases judged by an audio LLM; targets the expressiveness gaps that plain MOS misses (2025).
- [Codec-SUPERB: An In-Depth Analysis of Sound Codec Models](https://arxiv.org/abs/2402.13071) — Community benchmark and leaderboard for neural audio codecs; essential now that codec tokens underpin modern TTS (2024).
- [DNSMOS P.835](https://arxiv.org/abs/2110.01763) — Microsoft's reference-free SIG/BAK/OVRL predictor, widely repurposed as a quick TTS quality proxy (2021).
- [UTMOS: UTokyo-SaruLab System for VoiceMOS Challenge 2022](https://arxiv.org/abs/2204.02152) — The VoiceMOS-2022-winning ensemble MOS predictor; the most-cited automatic naturalness estimator for TTS (2022).

## 🛠️ Open-source Toolkits & Implementations

- [coqui-ai/TTS](https://github.com/coqui-ai/TTS) — The de-facto open TTS library (Tacotron2, VITS, XTTS); upstream is now in maintenance mode after Coqui shut down but still heavily used (ongoing).
- [espnet/espnet](https://github.com/espnet/espnet) — End-to-end speech toolkit (ASR/TTS/ST) with hundreds of reproducible recipes; the academic reference implementation (ongoing).
- [NVIDIA-NeMo/NeMo](https://github.com/NVIDIA-NeMo/NeMo) — NVIDIA's scalable generative-AI framework with production-grade ASR/TTS; the canonical path is now `NVIDIA-NeMo/NeMo` (old `NVIDIA/NeMo` redirects) (ongoing).
- [speechbrain/speechbrain](https://github.com/speechbrain/speechbrain) — A clean, modular PyTorch all-in-one toolkit with 200+ recipes and 100+ pretrained models (ongoing).
- [open-mmlab/Amphion](https://github.com/open-mmlab/Amphion) — Audio/music/speech generation toolkit for reproducible research; consolidates many modern TTS/VC systems (MaskGCT, Vevo) in one place (ongoing).
- [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) — Reference implementation of F5-TTS; the leading 2024-era open flow-matching cloner (weights CC-BY-NC) (2024).
- [FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice) — Alibaba's multilingual large voice-generation model with a full train/infer/deploy stack and active v3 releases (ongoing).
- [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) — Multilingual dual-autoregressive TTS trained on 10M+ hours; strong quality under a restrictive research license (ongoing).
- [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) — Resemble AI's MIT-licensed SoTA TTS: 23+ languages plus low-latency turbo variants and built-in watermarking (ongoing).
- [hexgrad/kokoro](https://github.com/hexgrad/kokoro) — Inference library for Kokoro-82M, a tiny Apache-licensed model punching far above its weight; a favorite for edge/local TTS (2025).
- [neonbjb/tortoise-tts](https://github.com/neonbjb/tortoise-tts) — Quality-first autoregressive multi-voice TTS; slow but historically influential for expressive cloning (2022).
- [suno-ai/bark](https://github.com/suno-ai/bark) — Transformer text-to-audio generating speech plus nonverbal sounds/music; MIT-licensed and widely forked (2023).
- [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) — Actively-maintained successor to Piper, a fast fully-local neural TTS engine (the legacy `rhasspy/piper` is archived) (ongoing).
- [SuperClonica](https://superclonica.com/en/superclonica) — Apache-2.0 offline engine for the open-weight Supertonic 3 model (31 languages, ONNX Runtime on CPU or CUDA); same voice files, measured 1.6–1.7x faster than the stock runtime, pip and Docker (2026).
- [AudioSmith](https://github.com/hehehai/AudioSmith) — AGPL-3.0 macOS app (Go/Swift, no Python) running Qwen3-TTS, Kokoro, Chatterbox Turbo, VoxCPM2 and open dialogue models natively on Apple silicon via MLX; adds voice cloning, an OpenAI-compatible local speech API and an MCP server (2026).

## 💼 Commercial & Closed Systems

Closed but field-defining — listed for completeness; no weights, API-only.

- [ElevenLabs Eleven v3](https://elevenlabs.io/blog/eleven-v3) — The most expressive commercial TTS of the cycle: inline audio tags for emotion/delivery and 70+ languages (2025).
- [OpenAI gpt-realtime / next-gen audio](https://openai.com/index/introducing-our-next-generation-audio-models/) — OpenAI's steerable speech-to-speech and `gpt-4o-mini-tts` models powering real-time voice agents (2025).
- [Cartesia Sonic 3](https://www.cartesia.ai/sonic) — State-space-model TTS with sub-100 ms streaming; the latency leader for voice agents (2025).
- [SpeechifyAI Simba 3.2](https://speechify.ai/models) — Streaming-native English TTS with SSML prosody and emotion control, with Simba 3.0 covering six languages; Coval's independent benchmark measured a 106 ms median time to first audio, the range real-time voice agents need (2026).
- [StepAudio 3 (StepFun)](https://arxiv.org/abs/2609.12945) — StepFun's 2026 flagship family (Realtime / ASR / TTS / Gen / Music): the Gen model is a discrete autoregressive generator over a shared 12.5 Hz RVQ token space unifying expressive zero-shot TTS, voice design, and general audio, posting the top human-likeness Elo (1755) in arena evals with an 82% aggregate win rate over five commercial systems; API-only, no weights (2026).
- [Gradium](https://docs.gradium.ai/guides/text-to-speech) — Bidirectional streaming TTS lets a voice agent send LLM-generated text and receive audio concurrently, so playback can begin before the reply is complete; supports English, French, German, Spanish and Portuguese (2026).

## 📑 Related Awesome Lists

- [ishandutta2007/Awesome-Text-to-Speech](https://github.com/ishandutta2007/Awesome-Text-to-Speech) — Product-oriented list of TTS tools, APIs, and open models; maintained into 2025/2026.
- [wenet-e2e/speech-synthesis-paper](https://github.com/wenet-e2e/speech-synthesis-paper) — The most comprehensive academic TTS paper list on GitHub (frontend, acoustic models, vocoders, VC, singing).
- [ga642381/speech-trident](https://github.com/ga642381/speech-trident) — Up-to-date survey of speech/audio LLMs, representation models, and neural codecs; the best fit for the codec/spoken-LLM angle.
- [dreamtheater123/Awesome-SpeechLM-Survey](https://github.com/dreamtheater123/Awesome-SpeechLM-Survey) — Companion to an ACL 2025 SpeechLM survey, cataloging SpeechLMs, tokenizers, codecs, datasets, and benchmarks.
- [liusongxiang/Large-Audio-Models](https://github.com/liusongxiang/Large-Audio-Models) — Tracker for large audio models (spoken LMs, prompt-based synthesis, audio SSL); last major update ~late 2024.
- [JeffC0628/awesome-voice-conversion](https://github.com/JeffC0628/awesome-voice-conversion) — Dedicated voice-conversion list (parallel/non-parallel, singing VC, VCC datasets); maintained into 2025.
- [wildminder/awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) — Practitioner list of open TTS/voice-cloning/music models with comparison tables and HF links; very current, with entries into early 2026.

---

## 🤝 Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md). In short: add your entry to the right section using `- [Title](URL) — note (year).`, verify the link resolves, and open a PR.

## 📄 License

[MIT](LICENSE) for the curation itself. Linked resources remain under their own licenses.

---

**Star ⭐ this repo if it helps you keep up with text-to-speech.**
