### useapi.net: REST APIs for AI services, on your own accounts

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=profile) is a third-party API for AI generation services that have no public API, or whose API costs far more than the website. You connect your own accounts, and one flat subscription covers every API below. There is no per-generation charge from us.

**New in December 2026:** the [AI Service Catalog](https://useapi.net/docs/ai-service-catalog?utm_source=github.com&utm_medium=referral&utm_campaign=profile) lists every AI model you can run through useapi.net with its inputs, limits and prices, as JSON for your code. It also tells you what a request costs before you send it. It is free and needs no API token. Your AI assistant can ask the same: connect it to the [All-in-one MCP](https://useapi.net/docs/ai-service-catalog/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=profile), `https://api.useapi.net/v1/mcp`. Models and prices are free there too. With a useapi.net subscription, it also sees what your accounts have left. It can make videos, pictures, songs, speech and podcasts, depending on the service, and delete them on most services. Apps that sign in need your permission for that. Coding tools with your API token can always do it.

#### MCP servers

14 hosted MCP servers for the Claude app, ChatGPT, Claude Code, Cursor, VS Code and other AI assistants, on your own accounts with your useapi.net API token, nothing to install: Google Flow, Muse, HappyWan, Dreamina, Google Vids, Kling, PixVerse, Mureka, Flow Music, MiniMax, Runway, ACE Music, Gemini Notebook (NotebookLM) and TemPolor. All are listed in the official MCP Registry under `net.useapi`. [The full list](https://useapi.net/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=profile).

#### Example code

| Repository | What it covers |
|---|---|
| [google-flow-api](https://github.com/useapi/google-flow-api) | Google Flow: Veo 3.1 Lite and Omni 1.2 Flash video, Nano Banana 3 images, Google Flow Agent chat (live demo app), n8n templates, a Dify plugin (Node.js, Python) |
| [comfyui-google-flow](https://github.com/useapi/comfyui-google-flow) | ComfyUI nodes for Google Flow (`useapi-google-flow` in ComfyUI-Manager): Nano Banana images, Veo 3.1 Lite and Omni 1.2 Flash video, 720p to 4K upscale, on your own Google AI plan; three example workflows |
| [muse-api](https://github.com/useapi/muse-api) | Meta Muse (muse.ai): AI images and videos of up to 30 seconds with sound and dialogue, photo compositing, old-photo restoration, person swap, agent chat; free plan works. Node.js, Python, an agent skill, an MCP server, an n8n template |
| [happywan-api](https://github.com/useapi/happywan-api) | HappyWan: HappyWan, HappyWan Prime in 4K, Wan 3.0 and Happy Horse 1.1 video from text, frames and references, video edits (Node.js, Python) |
| [dreamina-api](https://github.com/useapi/dreamina-api) | Dreamina (CapCut): Seedance 2.6 and 2.5, HappyWan and Wan 3.0 video, Seedream, Nano Banana and GPT Image images, speech and music |
| [google-vids-api](https://github.com/useapi/google-vids-api) | Google Vids: Gemini Omni 1.2 Flash video with voiced AI avatars, extend, 1080p upscale; no captcha. Node.js, Python, an agent skill, an n8n template |
| [kling-api](https://github.com/useapi/kling-api) | Kling: Kling 4.5 Preview, 4.0 and Omni video, videos up to 2 minutes, Kling Image 4.0, talking avatars, motion control, lip-sync |
| [pixverse-api](https://github.com/useapi/pixverse-api) | PixVerse: PixVerse V7 and V6, Seedance 2.6, Kling 4.5 Preview and Veo 3.1 video, Muse Image 2, Midjourney V8.2, Nano Banana 3 and GPT Image 2.6 images, music videos |
| [mureka-api](https://github.com/useapi/mureka-api) | Mureka: V9.6 songs from lyrics or a description, in your own voice, with remixes, stems and sheet music |
| [flowmusic-api](https://github.com/useapi/flowmusic-api) | Google Flow Music: full songs with Lyria 4 (the default) and Lyria 3.5, covers, remixes, a vocal remover, 18 audio effects and stems |
| [minimax-api](https://github.com/useapi/minimax-api) | MiniMax (Hailuo): Hailuo 3.0 video, Speech-2.8 text-to-speech and Music-3.0 songs |
| [runway-api](https://github.com/useapi/runway-api) | Runway: Seedance 2.6, Kling 4.5 and 4.0, Gen-4.5 and Veo 3.1 video, video edits with Aleph 2.0, Nano Banana 3 and GPT Image 2.6 images, Act-Two, lip sync, 4K upscale |
| [acemusic-api](https://github.com/useapi/acemusic-api) | ACE Music: songs with ACE Music v1, v1.1 Preview and the free ACE-Step v1.5 XL; covers, mashups, stems, MIDI and MusicXML. Node.js and Python |
| [notebooklm-api](https://github.com/useapi/notebooklm-api) | NotebookLM (Gemini Notebook): web pages, PDFs and YouTube videos into podcasts and video overviews. Colab notebook, n8n workflows, an agent skill |
| [tempolor-api](https://github.com/useapi/tempolor-api) | TemPolor: v4.9 songs with vocals in an artist's voice or built on your MIDI file, i4 instrumentals in the key and tempo you set, and stems. Node.js, an MCP server, Claude Code and Gemini CLI plugins |

Comparisons: [seedance-2-api](https://github.com/useapi/seedance-2-api) (one Seedance 2.0 job through four services, with a price dataset), [sora-2-alternatives](https://github.com/useapi/sora-2-alternatives), [ai-music-comparison](https://github.com/useapi/ai-music-comparison).

Tools: [google-account-setup](https://github.com/useapi/google-account-setup) (a clean, single-use Google sign-in for exporting session cookies, with device-bound sessions switched off; Windows, macOS, Linux).

#### Links

[Docs](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=profile) · [Tutorials](https://useapi.net/docs/articles?utm_source=github.com&utm_medium=referral&utm_campaign=profile) · [Discord](https://discord.gg/w28uK3cnmF) · [Telegram](https://t.me/use_api)

All example code is MIT-licensed. It covers the example scripts only, not the useapi.net service.
