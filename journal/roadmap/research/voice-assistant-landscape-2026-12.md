# Voice assistant landscape

Research date: 2026-12-19. Web survey by a research agent; several sources are under a week old
and vendor-reported. Evidence for [[roadmap/items/R016-ana-assistant]],
[[roadmap/items/R017-ana-voice]] and [[roadmap/research/product-definition-2026-12-18]].

## Architectures

- Frontier: native full-duplex voice model that delegates work to a backend. OpenAI GPT-Live
  (`gpt-live-1` GA 2026-09-10 at $0.05/min; 1.2 on 2026-12-18) is default voice in ChatGPT and
  Codex since 2026-12-11. https://developers.openai.com/api/docs/guides/live
- Single-model speech-to-speech: `gpt-realtime-2.1`, xAI `grok-voice-3.0`, Gemini 4 Live.
- Cascade (STT → LLM → TTS, the "sandwich") is still the production default: ~0.6–1.2 s to first
  audio; wins on control, tool reliability, swappable parts, readable transcripts.
- Barge-in is best in full duplex; in GPT-Live interrupting speech leaves backend work running.

## Vendor voice

- Claude apps: voice mode on all plans, same models as chat (Opus/Sonnet since 2026-07-23),
  turn-based, uses connectors, counts against plan limits.
  https://support.claude.com/en/articles/11101966-use-voice-mode
- Claude Code voice calls: public beta since 2026-12-15 on Desktop and claude.ai/code; "Claude
  answers out loud and passes your requests to the session"; not in the terminal yet (terminal
  `/voice` is dictation). https://code.claude.com/docs/en/desktop#talk-to-claude-in-a-voice-call
- No Anthropic realtime/audio API found.
- **Subscription policy**: Claude consumer credentials in third-party apps are banned; signing in
  to the unmodified Claude Code binary is permitted; Agent SDK builds are told to use API keys.
  https://code.claude.com/docs/en/legal-and-compliance — relevant to any ACP adapter built on the
  Agent SDK; check how the owner's work reference authenticates.
- OpenAI: "Sign in with ChatGPT" lets local personal apps spend a ChatGPT plan on Responses
  requests; Codex app-server accepts a plan OAuth token. Whether plans cover GPT-Live: unknown.
- Google: no sanctioned programmatic use of Pro/Ultra subscriptions.
- Claude Code **Channels** pushes events into a running, unmodified CLI session (research
  preview). https://code.claude.com/docs/en/channels-reference

## Local / open source (Apple Silicon)

- Full-duplex S2S (Moshi, PersonaPlex 7B MLX, Haru-4B, MiniCPM-o 4.5): research grade, weak tool
  use; not a brain for Ana.
- TTS: Kokoro (also FluidAudio CoreML), Kyutai Pocket TTS (100M, CPU real time, MIT), Qwen3-TTS via
  mlx-audio (~400 ms first audio on M2), Kitten TTS 2.
- STT / VAD / end of turn: FluidAudio bundles Parakeet, streaming Parakeet EOU-120M and Silero VAD
  on the ANE; Smart Turn v3.2; LiveKit Turn Detector.
- Wake word: openWakeWord, livekit-wakeword; Porcupine paid.

## Fast talker + slow thinker

- GPT-Live client delegation: `session.delegation.created` hands off; `session.commentary.append`
  results are paraphrased aloud; `session.thinking.append` adds quiet context; work survives
  interruptions.
- Pipecat multi-worker examples (voice agent over a code agent, steerable background agent, async
  task cards); LiveKit Agents 1.6 async tools with progress and cancellation; Gemini Live
  NON_BLOCKING functions with "speak now / when idle / silently" scheduling.

## Memory and topics

- ChatGPT: saved memories + continually updated chat-history summary, retrieved when likely to
  help. Claude: memory saved as individual topics during the chat, per-project spaces. Gemini
  agent (2026-12-14): one continuous thread plus separate focused threads; topics muted by telling
  it.
- llmovoice (SOSP 2026): builds a bounded voice context per turn from relevant history plus
  paralinguistic and environmental state. https://arxiv.org/abs/2609.04288
- No vendor publishes how it routes an utterance to a thread.

## Proactive

- Gemini agent morning briefing and nudges, "stays quiet unless something is worth the nudge".
  OpenAI Dots scheduled self-wake. OpenClaw 30-minute heartbeat replying `NO_REPLY` by default.
  Hermes Agent `[SILENT]` token and a monitor mode that skips the LLM while a cheap check is
  unchanged. Practice: LLM-judged checklist, silence by default, approval gates; no calibrated
  interruptibility model published.

## Viable architectures for Ana (agent's recommendation)

- A. Local cascade front end (ReSpeaker → openWakeWord → VAD + end of turn → Parakeet/Qwen3-ASR →
  small local LLM for turn-taking → Kokoro/Pocket TTS), heavy work to Claude Code via Channels and
  Codex via app-server. Risk: the local front feels slower and dumber than GPT-Live; Channels is a
  preview.
- B. Cloud full-duplex front (GPT-Live client delegation or Gemini 4 Live) + the same subscription
  backend. Risk: metered per minute, room audio to the cloud, monthly API churn.
- C. Vendor surfaces directly (Claude Code voice calls, ChatGPT voice). Risk: no wake word, room
  mic or programmatic hook; vendor-tied.
