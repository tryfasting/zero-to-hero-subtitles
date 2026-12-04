[English](./README.md) | [한국어](./README.ko.md)

# Zero to Hero Subtitles

Andrej Karpathy의 *Neural Networks: Zero to Hero* 강의가 무료로 공개되어 있다는 게 감사해서, 저도 세상에 작게나마 도움이 되고 싶어 시리즈 전편의 영어 자막을 만들고 있습니다. 07강부터 시작합니다.

YouTube 자동 자막은 내용 자체가 불완전해서 강의를 제대로 따라가기 어렵습니다. 전체 내용을 정리하고 싱크를 맞춘 뒤, 마지막에 제가 전편을 직접 보며 검수했습니다. 꽤 볼만한 `.srt` 자막입니다.

![Before: YouTube auto-CC vs. After: This repo](./docs/assets/before-after.webp)

## 강의 목록

| # | 강의 | 폴더 | 자막 | 상태 |
| :--- | :--- | :--- | :--- | :--- |
| 7 | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | [`7-lets-build-gpt-from-scratch-in-code-spelled-out/`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/) | [영어 (`.srt`)](https://github.com/tryfasting/zero-to-hero-subtitles/releases/download/subtitles/7-lets-build-gpt-from-scratch-in-code-spelled-out.en.srt) · [한국어 (`.srt`, 검수 중)](https://github.com/tryfasting/zero-to-hero-subtitles/releases/download/subtitles/7-lets-build-gpt-from-scratch-in-code-spelled-out.ko.srt) | `v0.1` · [변경 이력](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md) |

## 사용 방법

1. 위 표에서 `.srt` 파일을 바로 다운로드합니다.
2. **YouTube에서 바로 보기**: [Substital](https://substital.com/)이나 [asbplayer](https://github.com/killergerbah/asbplayer) 확장 프로그램으로 영상 위에 불러옵니다.
3. **로컬 플레이어**: VLC, IINA, mpv 창에 `.srt` 파일을 끌어다 놓습니다.

## 참고

자막을 켠 상태로 강의 전편을 직접 보며 최종 검수했습니다. 상세 수정 이력은 [`CHANGELOG.md`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md)에 있습니다.

<details>
<summary>제작 과정</summary>

1. 음성 인식 *(LLM)*
2. 전체 내용·코드 표기·줄바꿈 정리 *(LLM)*
3. 음성 파형 기준 싱크 정렬 *(Script)*
4. 전체 스크립트 교차 검수 *(LLM)*
5. 자막을 켠 상태로 전편 직접 시청 검수 *(Human)*

</details>

## 향후 일정

- 시리즈의 나머지 강의 영어 자막을 순차적으로 추가합니다.
- 이 영어 자막을 기준으로 한국어 등 번역 자막을 추가합니다.

## 오탈자 제보

오류나 싱크 어긋남을 발견하시면 [`CONTRIBUTING.md`](./CONTRIBUTING.md) 양식에 맞춰 Issue나 PR로 남겨주세요.

## 저작권

원본 강의 콘텐츠의 저작권은 전적으로 Andrej Karpathy([`karpathy/nn-zero-to-hero`](https://github.com/karpathy/nn-zero-to-hero))에게 있습니다.
이 저장소는 무료 공개 강의를 학습하는 데 도움을 주기 위한 자막 파일만 공유합니다.
