[English](./README.md) | [한국어](./README.ko.md)

# Zero to Hero Subtitles (Checked by SJ)

Subtitles for Andrej Karpathy's *Neural Networks: Zero to Hero* lectures, checked by LLM and by me.

## Lectures

| # | Lecture | Folder | Subtitles | Status |
| :--- | :--- | :--- | :--- | :--- |
| 7 | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | [`7-lets-build-gpt-from-scratch-in-code-spelled-out/`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/) | [English (`.srt`)](<./7-lets-build-gpt-from-scratch-in-code-spelled-out/7. Let's build GPT： from scratch, in code, spelled out.srt>) | `v0.1` · [Changelog](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md) |

## Pipeline & Verification

![How Lecture Subtitles Are Built](./docs/assets/pipeline-overview-en.webp)

<details>
<summary>Real Transformations (Before → After)</summary>

![Real Transformations (Before → After)](./docs/assets/pipeline-examples-en.webp)

</details>

1. **Transcribe** : *by LLM*
   - Convert lecture audio to text.
2. **Format** : *by LLM*
   - Preserve code identifiers and numbers; wrap lines for readability.
3. **Align** : *by Script*
   - Sync subtitle timestamps to the original audio waveform.
4. **Audit** : *by LLM*
   - Check terminology, syntax, and consistency across the transcript.
5. **Review** : *by me*
   - Speed-watch the lecture with subtitles loaded before release *(pending final pass)*.

## Roadmap

- Release English subtitles across the remaining lectures in the series.
- Add translated subtitles (starting with Korean) based on the verified English scripts.

## Corrections & Contributions

If you spot a typo, identifier mismatch, or timing glitch, open an issue or pull request using the schema and error codes in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Attribution & License

Original lecture content and copyright belong to Andrej Karpathy ([`karpathy/nn-zero-to-hero`](https://github.com/karpathy/nn-zero-to-hero)).
Following [`karpathy/nn-zero-to-hero`](https://github.com/karpathy/nn-zero-to-hero), this repository is licensed under the [MIT License](./LICENSE).
