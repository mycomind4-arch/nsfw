# Additional NSFW & Adult-Fiction Repositories

This is a curated discovery list, separate from the initial image/video generator leads in README.md. “NSFW-friendly” describes project intent or community use, not a guarantee that every connected model/provider permits every kind of output. Check licenses, provider terms, and current code before integrating.

## Writing, novels, and long-form fiction

| Repository | What it offers | Assessment |
|---|---|---|
| [s-JoL/Uncensia](https://github.com/s-JoL/Uncensia) | Self-hosted creative AI studio for chat, novel writing with outline/continuity notes, roleplay, illustration, image editing, and animation. README explicitly describes no app-level content filter; bring your own models/providers. | **Top candidate** — broad writing + image workflow; inspect model/provider routing and hardware requirements. |
| [Jblast94/nsfw-novel-generator](https://github.com/Jblast94/nsfw-novel-generator) | Flask web app for AI-generated adult stories; supports genre, length, creativity settings, and Hugging Face Transformers / UnfilteredAI NSFW-3B. README says mock mode is enabled by default. | **Direct match, but prototype-level** — verify real model path; mock mode means default output is not actual inference. |
| [bbj4t/nsfw-novel-generator](https://github.com/bbj4t/nsfw-novel-generator) | Appears to be a copy/variant of the Jblast94 novel generator, with the same README and feature description. | **Possible duplicate** — compare commit history and source before retaining both. |
| [KoboldAI](https://github.com/KoboldAI/KoboldAI) | Open-source fiction-oriented generation platform with novel/adventure modes and community models historically including adult-fiction fine-tunes. | **Strong writing foundation** — check current maintenance, backend compatibility, and each model's license. |
| [Open Dungeon](https://github.com/newideas99/open-dungeon) | Local interactive-fiction / roleplay app with streaming narration, long-story memory, editable passages, character continuity, and inline scene-image generation through local models or ComfyUI. README says its default narrator prompt permits consensual adult content between adults. | **Top candidate** — unusually close to a complete private story + illustration workflow. |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Local GGUF inference runtime with KoboldAI Lite UI, story-writing and adventure modes. | **Useful runtime** — not an adult-writing model itself; output depends on the model loaded. |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Flexible LLM frontend for character roleplay, character cards, lorebooks, chat history, and extensions; commonly paired with local inference backends. | **Top integration target** — frontend, not a model; content capability depends on backend/model. |

## Roleplay and character-driven writing

| Repository | What it offers | Assessment |
|---|---|---|
| [Kisahime/WaifuChat-Local-](https://github.com/Kisahime/WaifuChat-Local-) | Offline, locally hosted character roleplay app with multi-character editor, avatars, backgrounds, rerolls, message editing, persistent sessions, and context sliding. README describes uncensored roleplay and an NVIDIA GPU requirement. | **Good feature reference** — verify GPU minimum and model setup. |
| [Kyns-ai/kyns](https://github.com/Kyns-ai/kyns) | Self-hostable chat platform with roleplay characters, image generation, and memory; built on LibreChat according to its README. | **Inspect before adopting** — confirm which features are self-hostable and which depend on hosted services. |
| [tg-prplx/vellium](https://github.com/tg-prplx/vellium) | Local-first desktop workbench for roleplay, multi-character chat, long-form writing, RAG, plugins, and local or API-connected models. | **Strong writing/workbench reference** — general-purpose rather than specifically NSFW. |
| [Noineri/vibe_tavern](https://github.com/Noineri/vibe_tavern) | Local-first roleplay client with character cards, lorebooks, long-term memory, and SillyTavern compatibility. | **Unverified candidate** — check default branch, latest activity, and actual source before importing. |

## Models and writing integrations worth cataloguing

| Resource | What it offers | Assessment |
|---|---|---|
| [Literotica-Writer-26B-A4B](https://huggingface.co/Vali/Literotica-Writer-26B-A4B) | Long-form adult-fiction text-completion model; model card says it is trained for complete stories and is not a chat model. | **Model, not app/repository** — requires a compatible text-completion runner; review model card and license. |
| [KoboldAI model ecosystem](https://github.com/KoboldAI/KoboldAI) | Historical fiction model ecosystem including Erebus, Lit, Shinen and related novel/adventure fine-tunes. | **Model discovery lead** — check current availability and licensing individually. |

## Additional candidates requiring source review

- [reina-iri/erotic-story-generator](https://github.com/reina-iri/erotic-story-generator) — repository surfaced in GitHub search; inspect implementation and activity.
- [Lucas91828/erotic-story-generator](https://github.com/Lucas91828/erotic-story-generator) — repository surfaced in GitHub search; inspect implementation and activity.
- [SpicyLores/ai-smut-erotic-story-generators](https://github.com/SpicyLores/ai-smut-erotic-story-generators) — search result appears to be a directory/list rather than a generator; do not import unless it contains reusable source.
- [Kisahime/WaifuChat-Local-](https://github.com/Kisahime/WaifuChat-Local-) — also listed above as a roleplay app; do not duplicate in an import manifest.

## Hardware note

For a 2015 dual-core Intel MacBook Pro with 8 GB RAM, large local models and image/video pipelines will be constrained. Prioritize lightweight frontends, API-compatible backends, prompt/story orchestration, and remote/local-network inference rather than assuming 26B-class models or GPU-heavy generation will run locally. The Literotica-Writer model card's stated 8 GB GPU target is not the same as an 8 GB system-RAM target.

## Archive status

This file is a research index. None of these upstream repositories has been cloned, forked, or copied into this archive by adding this list. Before import, check the default branch, recent commits, license, dependencies, model terms, and whether the project actually implements the advertised features.
