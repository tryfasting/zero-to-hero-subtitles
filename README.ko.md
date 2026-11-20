[English](./README.md) | [한국어](./README.ko.md)

# Zero to Hero Subtitles (Checked by SJ)

Andrej Karpathy의 *Neural Networks: Zero to Hero* 강의에 대해 LLM과 제가 직접 검증해 만든 자막 저장소입니다.

## 강의 목록

| # | 강의 | 폴더 | 자막 | 상태 |
| :--- | :--- | :--- | :--- | :--- |
| 7 | [Let's build GPT: from scratch, in code, spelled out.](https://www.youtube.com/watch?v=kCc8FmEb1nY) | [`7-lets-build-gpt-from-scratch-in-code-spelled-out/`](./7-lets-build-gpt-from-scratch-in-code-spelled-out/) | [English (`.srt`)](<./7-lets-build-gpt-from-scratch-in-code-spelled-out/7. Let's build GPT： from scratch, in code, spelled out.srt>) | `v0.1` · [변경 이력](./7-lets-build-gpt-from-scratch-in-code-spelled-out/CHANGELOG.md) |

## 제작 및 검증

![강의 자막 제작 5단계](./docs/assets/pipeline-overview-ko.webp)

<details>
<summary>단계별 실제 변화 (Before → After)</summary>

![단계별 실제 변화 (Before → After)](./docs/assets/pipeline-examples-ko.webp)

</details>

1. **음성 인식** : *by LLM*
   - 강의 오디오를 텍스트로 변환합니다.
2. **포맷 정리** : *by LLM*
   - 코드 식별자와 숫자 표기를 유지하고 읽기 좋게 줄바꿈합니다.
3. **싱크 정렬** : *by Script*
   - 원 음성 파형에 맞춰 자막 타이밍을 정렬합니다.
4. **교차 검수** : *by LLM*
   - 용어, 구문, 표기 일관성을 점검하고 수정합니다.
5. **직접 검수** : *by me*
   - 배포 전 자막을 켠 상태로 강의를 배속 시청하며 최종 확인합니다 *(최종 확인 대기 중)*.

## 향후 일정

- 시리즈 내 나머지 강의의 영어 자막을 순차적으로 추가합니다.
- 검증된 영어 자막을 기준으로 한국어 등 다국어 자막을 배포합니다.

## 오탈자 제보 및 기여

오탈자, 코드 표기 오류, 싱크 어긋남을 발견하시면 [`CONTRIBUTING.md`](./CONTRIBUTING.md)의 오류 코드와 양식에 맞춰 Issue 또는 PR을 남겨주세요.

## 출처 및 라이선스

원본 강의 콘텐츠의 저작권은 전적으로 Andrej Karpathy([`karpathy/nn-zero-to-hero`](https://github.com/karpathy/nn-zero-to-hero))에게 있습니다.
원본 저장소와 동일하게 이 저장소도 [MIT License](./LICENSE)를 따릅니다.
