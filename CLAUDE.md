# CLAUDE.md

Follow AGENTS.md. It has the full setup flow and the rules.

@AGENTS.md

**Cannot run commands?** If you are a chat app without a terminal (for example ChatGPT, Claude or Gemini on a phone), do not try to run fck. Follow [PHONE.md](PHONE.md) instead: it gives the exact phone model file and the PocketPal AI steps.

Summary:
1. Run `python3 fck.py detect --json` (Windows: `py -3 fck.py` or `python fck.py`), show the specs in ONE short block, then offer exactly 2 choices: A) "Pick for me" (`fck pick --json`) or B) "I'll choose myself" (link https://github.com/4realinsane300/fck-refusals/blob/main/MODELS.md , then `fck fit "<pasted>" --json`; if it does not fit, say so and offer the closest that fits).
2. After the person says yes: `fck install <id-or-ref> --yes --json`, then report the speed test and the final card.
3. Never guess hardware or sizes, download only from huggingface.co and ollama.com, ask before anything over 20 GB, never touch antivirus or the person's other models or files, keep Ollama on 127.0.0.1, use plain short language.
