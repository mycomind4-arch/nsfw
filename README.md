# NSFW Creation Repository Archive

This repository is an index of open-source projects relevant to adult-oriented creative generation and integrations.

## Inclusion policy

- Include generation, creator tooling, prompt tooling, model runners, and API integrations.
- Exclude repositories whose primary purpose is censorship, NSFW filtering, moderation, blocking, nudity detection, or content classification.
- Exclude projects that only list commercial services, affiliate links, or generator directories rather than provide source code.
- Do not assume a project is uncensored merely because its name or description says so. Inspect code, dependencies, model terms, and runtime behavior before adopting it.
- Use only with consenting adults and fictional/adult subjects. Never use real people’s likenesses for sexual imagery without explicit consent.

## Initial candidate index

These are leads discovered through GitHub search, not yet imported or fully validated. Each entry is linked to its upstream source; no upstream source code has been copied into this archive yet.

| Project | Focus | Initial assessment |
|---|---|---|
| [afrozthalam/Perchance-API](https://github.com/afrozthalam/Perchance-API) | Perchance image-generator API integration; project description claims NSFW support | High-priority inspection candidate. Verify current API behavior, reliability, licensing, and whether it is a wrapper or independent implementation. |
| [local-uncensored-ai/darknode-local-uncensored-ai](https://github.com/local-uncensored-ai/darknode-local-uncensored-ai) | Local/offline text, image, and video generation | High-priority inspection candidate. Verify supported hardware, models, licenses, and platform support. |
| [YellowGregs/WaifuGenerator](https://github.com/YellowGregs/WaifuGenerator) | Client for a waifu-image API; description says some API results are NSFW | Secondary candidate. Verify API source, endpoint availability, and whether generation is actually provided by this repository. |
| [DevD-bot/NSFW-Image-Video-Generator](https://github.com/DevD-bot/NSFW-Image-Video-Generator) | Described as an image/video generator | Unverified. Inspect source and project history before inclusion. |
| [PolyluxMZ/nsfw-ai-image-generator](https://github.com/PolyluxMZ/nsfw-ai-image-generator) | Described by repository name as an image generator | Unverified. Inspect source and project history before inclusion. |

## Excluded from this archive

- NSFW detection/classification projects
- Content moderation, filtering, censoring, or blocking tools
- Safety scanners whose purpose is to suppress otherwise permitted adult-generation output
- Affiliate/SEO lists that do not contain usable source code
- Projects with unclear provenance or no meaningful implementation, pending review

## Repository layout

- `image-generation/` — local and hosted image generation projects
- `video-generation/` — video generation projects
- `anime-and-character-generation/` — anime, character, and illustration tools
- `perchance-integrations/` — Perchance API clients and generator integrations
- `comfyui-and-workflows/` — ComfyUI nodes, workflows, and compatible tooling
- `models-and-runtimes/` — model runners and generation runtimes
- `prompt-tools/` — prompt builders and creative workflow tools
- `reviews/` — source, license, compatibility, and execution notes

## Import status

This is an initial research index only. The connected GitHub workflow can create text files and repository metadata, but it does not provide a binary repository-clone/download operation. Upstream repositories have therefore **not** been downloaded or forked into this archive. Each project must be reviewed before any code is copied or integrated.
