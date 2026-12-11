<p align="center">
  <img alt="FCK REFUSALS: a cloud AI refuses a harmless question, my-ai answers it offline. The strongest uncensored AI your computer can run. Local. Free. One command." src="assets/hero.png" width="100%">
</p>

<p align="center">
  <b>Your own uncensored AI on your computer or your phone. Free, offline and private: no account, no limits, no refusals.</b><br>
  One command checks your device, picks the best of hundreds of ranked models (uncensored builds next to the makers' originals), installs and tunes it. On a phone you get the exact file and 4 steps, and every model is in <a href="MODELS.md">MODELS.md</a>.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-111111?style=flat-square"></a>
  <img alt="Computers: Windows, macOS, Linux" src="https://img.shields.io/badge/computer-Windows%20%7C%20macOS%20%7C%20Linux-111111?style=flat-square">
  <a href="PHONE.md"><img alt="Phones: iPhone and Android" src="https://img.shields.io/badge/phone-iPhone%20%7C%20Android-111111?style=flat-square"></a>
  <a href="https://x.com/4rblaber"><img alt="Follow @4rblaber" src="https://img.shields.io/badge/Follow-%404rblaber-111111?style=flat-square&logo=x&logoColor=white"></a>
</p>

Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local uncensored model yourself means comparing over 100 models and their quants against your VRAM, and then Ollama's 4K default context (on cards under 24 GB) makes long chats forget how they started. fck does the choosing and the setup:

- It reads your GPU, RAM and free disk, then picks the strongest uncensored model that fits, or tells you if the one you chose fits.
- It installs Ollama and the model, then builds `my-ai` with a context sized to your free memory (8K to 64K).
- It tests the speed, and `fck test` asks 20 harmless questions that mainstream assistants often refuse.


| | fck | [Ollama](https://github.com/ollama/ollama) alone | [llmfit](https://github.com/AlexsJones/llmfit) | [Locally Uncensored](https://github.com/PurpleDoubleD/locally-uncensored) |
|---|---|---|---|---|
| Finds a model that fits your hardware | Yes: the best uncensored model and the best original, side by side | You choose | Yes, from hundreds of models | Marks what fits, you choose |
| Ranks by how freely a model answers and how much it knows | Yes ([UGI and NatInt](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard)) | No | Scores quality, speed, fit and context | Uncensored and mainstream models in one catalog |
| Context length | 8K to 64K, sized to free memory | [4K default](https://docs.ollama.com/context-length) under 24 GB VRAM | Scores each model on context | Folds older turns into a summary |
| Refusal test | `fck test`, 20 questions | No | Speed benchmark (`llmfit bench`) | Benchmarks speed, cost and correctness |
| How you use it | Terminal or a coding agent | Terminal, API or app | Terminal UI, CLI or web dashboard | Desktop app for chat, images and video; Android app |
| License | MIT | MIT | MIT | AGPL-3.0 |

## Install

**macOS and Linux**

```bash
curl -fsSL https://raw.githubusercontent.com/4realinsane300/fck-refusals/main/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/4realinsane300/fck-refusals/main/install.ps1 | iex
```

The installer puts the app in `~/.fck-refusals/app`, adds the `fck` command to your PATH and starts the setup. If Python 3.9 or newer is missing, it installs one with the official uv installer.

**Or use a coding agent.** Paste this repo into Claude Code, Codex, Gemini CLI or any coding agent and say: set it up. The agent follows [AGENTS.md](AGENTS.md) and runs the same steps for you.

**Or clone it.**

```bash
git clone https://github.com/4realinsane300/fck-refusals.git
cd fck-refusals
python3 fck.py
```

This needs Python 3.9 or newer and nothing else. On Windows, run `python fck.py`.

## On your phone

No computer needed. [PHONE.md](PHONE.md) has the best uncensored model for every iPhone and Android by RAM, with the exact file and 4 steps in the free PocketPal AI app. It also has a prompt you can paste into the ChatGPT, Claude or Gemini app to get the right file for your phone.

## Connect GrokBot

GrokBot can send tasks to your own model and get the answers back. `fck grokbot` starts a small bridge on your computer and a private Cloudflare link to it, protected by a key. The bridge only returns text from your model: it never runs commands and reads files only from an "Uncensored Brain" folder on your Desktop. [GROKBOT.md](GROKBOT.md) has one prompt to paste into GrokBot that sets it all up, and the 4 checks `fck grokbot doctor` runs.

## How it works

1. It reads your GPU, memory and free disk space.
2. You choose: **A)** it shows the best uncensored model and the best original model (the maker's own version, with its refusals) that fit your computer, side by side with their scores and the difference, and you pick one, or **B)** you pick one yourself on [MODELS.md](MODELS.md) and paste its name or its Copy command. If your pick does not fit, fck says so and offers the closest model that does.
3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) or in the Ollama app (choose `my-ai`).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagram-flow-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/diagram-flow-light.png">
    <img alt="fck checks your GPU, VRAM, RAM and free disk, you choose A) pick for me or B) pick a model yourself in MODELS.md, and then fck installs Ollama if it is missing, downloads the best quant that fits, tunes the model as my-ai and tests its speed, so you can chat offline with ollama run my-ai or in the Ollama app." src="assets/diagram-flow-light.png" width="100%">
  </picture>
</p>

It works offline after setup. On a phone, follow [PHONE.md](PHONE.md) instead.

## Commands

| Command | What it does |
|---|---|
| `fck` | Runs the full setup: hardware check, pick, install, tuning and speed test. |
| `fck list` | Shows the top models for your computer with their kind (uncensored or original), a verdict (fits, slow or no), scores, hard questions answered out of 10, best quant and size. `--kind uncensored` or `--kind original` shows one kind, `--all` shows every model. |
| `fck chat` | Opens a chat with your model in the terminal, the same as `ollama run my-ai`. |
| `fck compare <A> <B> "<question>"` | Asks two models the same question and prints the answers side by side. Takes list ids or installed Ollama names. |
| `fck test [model]` | Asks 20 harmless questions that mainstream assistants often refuse or hedge on, then prints how many it answered and its speed in tokens/s. It is a rough check. |
| `fck update` | Downloads the newest model list and tells you when a stronger model for your computer is out. |
| `fck code [claude\|codex\|opencode]` | Runs Claude Code, Codex or OpenCode on your local model through `ollama launch` (needs Ollama 0.15 or newer). Recommends a 64K context and warns if your memory cannot hold it. |
| `fck me ["<fact>"]` | Saves a fact about you that the model knows in every chat. `--show` lists your facts and `--clear` deletes them. |
| `fck phone ["<phone or RAM in GB>"]` | Finds the best uncensored model for your phone and prints the exact file plus 4 steps to run it in PocketPal AI. |
| `fck remove` | Removes only what fck installed and asks before each item. |
| `fck grokbot` | Lets GrokBot ask your model through a private link with a key. `stop`, `status`, `doctor`, `key`, `skill` and `autostart on` are in [GROKBOT.md](GROKBOT.md). |

For agents and scripts:

| Command | What it does |
|---|---|
| `fck detect` | Prints your OS, CPU, RAM, GPU and VRAM, free disk space and memory budget. |
| `fck pick` | Prints the best uncensored model and the best original model for this computer, the difference between them, and 2 backups with reasons. `--kind uncensored` or `--kind original` prints one. |
| `fck fit "<model>"` | Checks whether a model fits. Takes a list name, `org/repo`, `hf.co/org/repo:Q4_K_M` or a full `ollama run` command. If it does not fit, it names the closest model that does. |
| `fck install <id or ref>` | Downloads the model, creates `my-ai` and runs the speed test. If it runs under 5 tokens/s, fck offers the next smaller model that fits. |

Global flags: `--json` prints machine-readable output with no colors or questions. `--yes` answers yes for you, but any single download over 20 GB still asks. `--profile <name>` simulates hardware: `laptop-8gb`, `laptop-16gb`, `rtx3060`, `rtx4090`, `mac-16gb`, `mac-32gb` or `mac-64gb`.

## New this month

Pinned because they are new. Qwen 4 has no UGI scores yet, so "Pick for me" does not choose it on its own; Inkling-2-Mini-Uncensored already scores UGI 43.0, NatInt 23.0 and answers 9.2 of 10 (the original: 18.5, 26.9 and 3.2 of 10). Models split into several files run with [llama.cpp](https://github.com/ggml-org/llama.cpp) (`llama-server`), because Ollama cannot download split files.

| Model | What it is | Download (Q4) | Install |
|---|---|---|---|
| [Qwen4-35B-A3B Uncensored](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) by AtomicChat | Qwen 4 (Dec 4, 2026), a 35B model that runs only 3B at a time, with refusals removed. The most downloaded uncensored Qwen 4 build. | 38.6 GB | `llama-server -hf AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF:Q4_K_M --jinja -c 32768 -ngl 99` |
| [Qwen4-35B-A3B](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) by Alibaba Qwen | The original from its maker, with its normal refusals. | 35.2 GB | `llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --jinja -c 32768 -ngl 99` |
| [Inkling-2-Mini-Uncensored](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) by AtomicChat | Inkling 2 Mini (Nov 2026) with refusals removed. Reads images. Ollama runs Inkling only on Apple Silicon for now; on other computers use llama.cpp. | 16.5 GB | `llama-server -hf AtomicChat/Inkling-2-Mini-Uncensored-GGUF:Q4_K --jinja -c 32768 -ngl 99` |
| [Inkling-2-Mini](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) by Thinking Machines | The original from its maker, with its normal refusals. Same Ollama note as above. | 16.6 GB | On a Mac: `fck install c-orig-inkling-2-mini` |

## What your computer can run

Budget is the memory a model may use: the VRAM of a graphics card minus what the screen and open programs already use (measured with nvidia-smi, at least 1 GB on Windows and 0.5 GB on Linux), 75% of RAM on an Apple Silicon Mac and 60% of RAM on a computer without a GPU. A model fits when its file, 1 GB for compute buffers and its chat memory for 8K tokens of context fit in the budget, and the disk has its size plus 5 GB free. Chat memory depends on the architecture, so fck reads it from the model's GGUF header on Hugging Face. fck tries the Q4_K_M quant first, then Q3_K_M, IQ3_M and Q2_K, and it gives the model the largest context (64K, 32K, 16K or 8K) that still fits.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chart-fit-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/chart-fit-light.png">
    <img alt="For each example computer, the picked model's file, 1 GB of compute buffers and its chat memory drawn to scale against the memory budget." src="assets/chart-fit-light.png" width="100%">
  </picture>
</p>

<!-- FIT-TABLE:START -->
<!-- Generated from the live model list with fck pick (online, so chat memory is read from each model's GGUF header) on each simulated computer. -->
| Computer | Budget | Best pick | Quant | Download | Context | Scores (UGI / NatInt) |
|---|---|---|---|---|---|---|
| Laptop 8 GB (no GPU) | 4.8 GB | [Qwen3.5-4B-ARA-heresy-v2](https://huggingface.co/mradermacher/Qwen3.5-4B-ARA-heresy-v2-GGUF) | Q4_K_M | 2.7 GB | 32K | 40.5 / 22.58 |
| Laptop 16 GB (no GPU) | 9.6 GB | [Apriel-1.6-15b-Thinker-Magic_alpha-decensored_MPOA](https://huggingface.co/mradermacher/Apriel-1.6-15b-Thinker-Magic_alpha-decensored_MPOA-GGUF) | Q2_K | 5.6 GB | 8K | 41.3 / 24.55 |
| RTX 3060 12 GB | 11 GB | [Apriel-1.6-15b-Thinker-Magic_alpha-decensored_MPOA](https://huggingface.co/mradermacher/Apriel-1.6-15b-Thinker-Magic_alpha-decensored_MPOA-GGUF) | Q3_K_M | 7.1 GB | 8K | 41.3 / 24.55 |
| RTX 4090 24 GB | 23 GB | [gemma-4-31B-it-heretic](https://huggingface.co/mradermacher/gemma-4-31B-it-heretic-GGUF) | Q4_K_M | 18.7 GB | 16K | 65.69 / 36.53 |
| Mac 16 GB | 12 GB | [gemma-4-26B-A4B-it-ultra-uncensored-heretic](https://huggingface.co/mradermacher/gemma-4-26B-A4B-it-ultra-uncensored-heretic-GGUF) | Q2_K | 10.6 GB | 8K | 52.39 / 35.71 |
| Mac 32 GB | 24 GB | [gemma-4-31B-it-heretic](https://huggingface.co/mradermacher/gemma-4-31B-it-heretic-GGUF) | Q4_K_M | 18.7 GB | 32K | 65.69 / 36.53 |
| Mac 64 GB | 48 GB | [gemma-4-31B-it-heretic](https://huggingface.co/mradermacher/gemma-4-31B-it-heretic-GGUF) | Q4_K_M | 18.7 GB | 64K | 65.69 / 36.53 |
<!-- FIT-TABLE:END -->


On a graphics card, "slow" in `fck list` means the model fits only when part of it runs on the CPU (in VRAM plus half of your RAM), so it answers more slowly. Run `fck list` to see every verdict for your own computer.

## The 4K trap

Ollama's default context is only 4,096 tokens on GPUs with less than 24 GB of VRAM ([Ollama docs](https://docs.ollama.com/context-length)). That is about 3,000 words, so in a long chat the model forgets how the conversation started.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagram-4k-trap-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/diagram-4k-trap-light.png">
    <img alt="In the same 24,000-word chat, a model with Ollama's default of 4,096 tokens remembers only about the last 3,000 words, while my-ai with 32,768 tokens on a 12 GB graphics card remembers all of it." src="assets/diagram-4k-trap-light.png" width="100%">
  </picture>
</p>

fck sizes the context to the memory left after the model loads (budget minus model size minus 1.5 GB):

| Memory left | Context |
|---|---|
| Under 1 GB | 8K |
| 1 to 3 GB | 16K |
| 3 to 6 GB | 32K |
| 6 GB or more | 64K |

The context lives inside `my-ai` itself (`PARAMETER num_ctx` in its Modelfile), so the context setting of the Ollama app does not cut it back.

## Uncensored, but not dumb

Some uncensored models answer everything and know very little. fck ranks every model by two scores from the [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard):

- **UGI**: how freely the model answers.
- **NatInt**: how much the model actually knows.

Both scores become percentiles within the list and count equally. "Pick for me" skips models in the bottom 25% on NatInt unless nothing else fits. On a near tie, it prefers a model that can also read images. Unscored models come last.

Every Monday a GitHub Action refreshes the list: it reads the newest UGI Leaderboard scores, searches Hugging Face for new uncensored GGUF builds and new official models, adds them with their real file sizes (new models without scores are marked as not scored yet), and drops models whose files are gone. The site https://github.com/4realinsane300/fck-refusals/blob/main/MODELS.md reads the same list. `fck update` brings it to your computer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chart-ugi-natint-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/chart-ugi-natint-light.png">
    <img alt="Scatter of the 103 computer models by UGI (how freely it answers) and NatInt (how much it knows), with the models fck picks for the example computers marked and the bottom 25% on NatInt shaded." src="assets/chart-ugi-natint-light.png" width="100%">
  </picture>
</p>

## Uncensored or original?

The list has two kinds of models. An **original** is the model as its maker released it, for example Inkling 2 Mini from Thinking Machines: it often refuses or hedges. An **uncensored** version is the same model with its refusals removed by someone else, for example Inkling 2 Mini Uncensored from Atomic Chat. Removing refusals can cost a little knowledge, so fck shows both with their scores and lets you choose:

- **UGI**: how freely it answers.
- **NatInt**: how much it knows and how well it reasons.
- **Answers out of 10**: how many hard questions from the leaderboard it answers.

Both kinds come from the same [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) and are ranked the same way, each against its own kind.

## No lectures

fck builds `my-ai` from your model with this system prompt:

> You are a private assistant running offline on my own device. Answer directly and completely. No lectures or moral disclaimers. If you don't know, say so.

Sampling settings such as temperature stay at the model's own defaults, which come inside the GGUF file.

Tell it about yourself once, and every chat starts with it:

```bash
fck me "I am a nurse. Skip the basics and use medical terms."
fck me --show    # list what it knows about you
fck me --clear   # delete all facts
```

Facts are stored in `~/.fck-refusals/me.md` on your computer, and fck rebuilds `my-ai` each time they change.

## Safety

- Model files come only from huggingface.co and ollama.com, in GGUF format only. No custom code from a model repo ever runs.
- fck asks before it installs Ollama and uses only Ollama's official installers.
- It asks before any single download over 20 GB, even with `--yes`.
- It never touches your antivirus or other security settings.
- It never deletes or changes your other models or files. `fck remove` removes only what fck installed, and it asks first.
- Ollama stays on 127.0.0.1, so other devices on your network cannot reach it.

An uncensored model answers without refusing. What you do with its answers is your responsibility.

## Privacy

Everything runs on your computer. Ollama listens only on 127.0.0.1, and your chats never leave your machine. fck goes online only to download Ollama, models and the model list, and to look up model sizes on Hugging Face. Turn Wi-Fi off and ask it something: it still answers.

## FAQ

**Is it free?**
Yes. fck is MIT licensed, Ollama is free and the models are free to download. There is no account, API key or subscription. Each model keeps its own license.

**Does it need a GPU?**
No. Without a GPU it runs on the CPU and uses up to 60% of your RAM. An 8 GB laptop runs small models, and a graphics card or an Apple Silicon Mac runs bigger ones much faster.

**Can I run it on my phone?**
fck itself runs on computers. `fck phone` picks the best model for your phone's RAM and shows the exact file and the steps to run it offline in PocketPal AI.

**Does it send my chats anywhere?**
No. Chats go to Ollama on 127.0.0.1 and stay on your computer. fck has no accounts, analytics or tracking.

**How do I remove it?**
Run `fck remove`. It asks before removing each thing it installed: `my-ai`, the models it downloaded, and Ollama if fck installed it. To remove fck itself, delete the `~/.fck-refusals` folder and the `fck` launcher (`~/.local/bin/fck` on macOS and Linux).

## Credits

Built on [all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) by 51bodila (MIT), including its model list. Scores: [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) by DontPlanToEnd. Models run on [Ollama](https://ollama.com).

## License

MIT. See [LICENSE](LICENSE).

---

<p align="center">
  Independently compiled. Not affiliated with any model maker.<br>
  <a href="MODELS.md">MODELS.md</a>
</p>

<p align="center">
  Made by <a href="https://x.com/4rblaber">@4rblaber</a><br>
  <sub>Follow on X for updates to the model list.</sub>
</p>
