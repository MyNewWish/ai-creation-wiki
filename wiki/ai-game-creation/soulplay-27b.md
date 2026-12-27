# SoulPlay-27B: an open bilingual chat model tuned for natural, empathetic conversation (for AI characters and companions)

> Sources: LLM AI Agent (WeChat), "SoulPlay-27B开源，把「好好说话」写进规格", 2026-12-26; AATensorPlay/SoulPlay-27B Hugging Face model card, collected 2026-12-26
> Raw: [2026-12-26-soulplay-27b](../../raw/ai-game-creation/2026-12-26-soulplay-27b.md)
> Updated: 2026-12-27

## Overview

**SoulPlay-27B** (TensorPlay, **Apache-2.0**) is a 27B Chinese and English chat model fine-tuned from Qwen3.8-27B, trained on domestic MetaX C550 GPUs. It keeps image understanding. Its selling point is **how it talks**. The team wrote the conversational style into a spec:
- short, human, first-person replies;
- no multi-paragraph lectures, stock templates, bracketed role-play actions or unprompted Markdown;
- warm empathy with clear boundaries, and supportive referrals when someone is in acute distress.

On EQ-Bench, a 50-item emotional-intelligence test, it scores **74.30**, slightly ahead of OmniDimen-e at 73.60.

## Why it's here

For game and content creators, a model that **sounds like a person rather than an assistant** is a candidate for **NPC dialogue, companion characters and interactive fiction**. The usual complaint about LLM NPCs is that they lecture, list and add stage directions in brackets. This model's spec targets exactly that.

## Running it

| Edition | Size | Use |
|---|---|---|
| BF16 | 51.75 GiB | full weights |
| W4A16 | 18.12 GiB | a single 24 GB GPU (MegaInfer) |
| GGUF Q4–Q8 + vision | — | Ollama, llama.cpp, LM Studio, PocketPal AI, ChatterUI |

```bash
ollama run hf.co/AATensorPlay/SoulPlay-27B-GGUF:Q4_K_M
```

It also serves through vLLM or transformers behind an OpenAI-compatible API.

## Limits

- **Built for everyday conversation.** It isn't meant for coding, maths proofs or autonomous tool use.
- **Not a therapist.** It is not a substitute for medical or mental-health professionals. If you build a companion on it, keep the referral behaviour and don't market it as care.
- **Running costs.** A 27B model per player is expensive to host. See the AI Dungeon cost story in [26 genres for solo AI game devs](../game-design-cases/ai-game-genre-matrix.md), and the inference-cost warning in [清智创游](qingzhi-chuangyou-taoni-workshop.md).

## See Also

- [清智创游 and 陶泥工坊](qingzhi-chuangyou-taoni-workshop.md)
- [26 genres for solo AI game devs](../game-design-cases/ai-game-genre-matrix.md)
- [Voicebox](../speech-and-voice/voicebox.md)
- [Gamma Data 2027 China game trends](../ai-industry/gamma-data-2027-china-game-trends.md): players want AI companions with memory (72.59%) and a stable persona (62.47%); only 30.07% rate AI characters good overall
