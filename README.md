[English](./README.md) | [한국어](./README.ko.md)

# Zero to Hero Subtitles

I'm grateful Andrej Karpathy's *Neural Networks: Zero to Hero* lectures are free, and I wanted to give something useful back — so I'm making English `.srt` subtitles for the entire series, starting with Lecture 7.

YouTube's auto-captions are too incomplete to follow a technical lecture properly. I cleaned up the full transcript, aligned the sync, and watched the entire lecture myself to review it. Actually watchable.

![Before: YouTube auto-CC vs. After: This repo](./docs/assets/before-after.webp)

## Lectures

| # | Lecture | Folder | Subtitles | Status |
| :--- | :--- | :--- | :--- | :--- |
| 7 | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | [`7-lets-build-gpt-from-scratch-in-code-spelled-out/`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/) | [EN (`.srt`)](https://github.com/tryfasting/zero-to-hero-subtitles/releases/download/subtitles/7-lets-build-gpt-from-scratch-in-code-spelled-out.en.srt) · [KO (`.srt`, in review)](https://github.com/tryfasting/zero-to-hero-subtitles/releases/download/subtitles/7-lets-build-gpt-from-scratch-in-code-spelled-out.ko.srt) | `v0.1` · [Changelog](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md) |

## How to Use

1. Download the `.srt` file from the table above.
2. **On YouTube**: load the `.srt` over the video with [Substital](https://substital.com/) or [asbplayer](https://github.com/killergerbah/asbplayer).
3. **Local player**: drop the `.srt` onto VLC, IINA, or mpv.

## Notes

Reviewed end-to-end by watching the full lecture with the subtitles loaded. Full audit log in [`CHANGELOG.md`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md).

<details>
<summary>How it was made</summary>

1. Transcribe audio *(LLM)*
2. Clean up transcript, code/terms & line wraps *(LLM)*
3. Align timestamps to waveform *(Script)*
4. Cross-audit full transcript *(LLM)*
5. Watch the entire lecture with subtitles loaded *(Human = by ME!)*

</details>

## Roadmap

- Add the remaining English lectures in the series.
- Add translations (starting with Korean) based on these English scripts.

## Corrections

Spot a mistake or timing glitch? Open an Issue or PR using [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Copyright

All copyright to the original lecture content belongs to Andrej Karpathy ([`karpathy/nn-zero-to-hero`](https://github.com/karpathy/nn-zero-to-hero)).
This repository shares subtitle files strictly as a free study aid for his public lectures.
