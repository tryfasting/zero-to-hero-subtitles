# Changelog — Lecture 7 (`7-lets-build-gpt-from-scratch-in-code-spelled-out`)

- **Lecture**: Andrej Karpathy — *Let's build GPT: from scratch, in code, spelled out.* ([YouTube](https://www.youtube.com/watch?v=kCc8FmEb1nY))
- **Files**:
  - English: [`7. Let's build GPT： from scratch, in code, spelled out.srt`](<./7. Let's build GPT： from scratch, in code, spelled out.srt>) (`v0.1`, full watch-through reviewed)
  - Korean: [`7. Let's build GPT： from scratch, in code, spelled out.ko.srt`](<./7. Let's build GPT： from scratch, in code, spelled out.ko.srt>) (`2,149` cues · `0` overlaps · `in review`)
- **Stats**: `2,149` cues · `00:00:00,120` – `01:56:20,063` · `3,614` text lines (`99.3%` at `<= 42` chars, max `48` chars)

## Verification Checklist (`v0.1`)

- [x] Clean-verbatim normalization and code/hyperparameter formatting (`n_embd`, `torch.tril`, `FeedForward(n_embd)`, `3e-4`, `175 billion`)
- [x] Forced phoneme alignment across the full lecture audio
- [x] Cross-audit pass completed and all `6` findings applied (see table below)
- [x] Maintainer speed-watch playback review (full-lecture sync, line splits, and script-assisted QC polish)

## Manual Review & QC Pass (`v0.1`)

- **Full-lecture playback review**: Adjusted cue timings against the original waveform, split overly long lines/cues, formatted the opening haikus (`#11`, `#17`), and resolved timing overlaps and ultra-short cues (`0` overlaps, `0` parse/index errors).
- **Clean-verbatim & punctuation polish**: Standardized mid-utterance dashes (`--` → `—`), trimmed redundant filler phrases in high-density cues while preserving speaker nuance, and cleaned trailing whitespace.

## Audit Edits (`v0.1`)

| Cue | Timestamp | Before | After | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `#49` | `00:02:28` | `Generatively Pre-trained Transformer.` | `Generative Pre-trained Transformer.` | Acronym expansion for GPT |
| `#373` | `00:21:44` | `packed in to a single batch` | `packed into a single batch` | Compound preposition spacing |
| `#1569` | `01:25:50` | `FeedForward and embed.` | `FeedForward(n_embd).` | Spoken PyTorch module call |
| `#2026` | `01:50:14` | `look at the transformers` | `look at the Transformers` | Consistent proper noun capitalization |
| `#2027` | `01:50:20` | `number of transformers of different sizes.` | `number of Transformers of different sizes.` | Consistent proper noun capitalization |
| `#2028` | `01:50:24` | `biggest transformer here` | `biggest Transformer here` | Consistent proper noun capitalization |
