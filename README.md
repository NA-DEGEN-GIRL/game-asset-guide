# 게임 에셋 제작 가이드

**한국어** · [English](README.en.md)

망치 모델과 내려찍기 동작은 [`3d-assets`][model], 망치 끝에 남는 궤적은 [`game-vfx`][vfx], 돌이 깨지는 소리는 [`game-audio`][audio]가 맡습니다. 필요한 작업 하나만 요청해도 되고, 한 장면을 설명해 세 스킬을 함께 써도 됩니다.

![에이전트가 요청에 따라 3D, 시각 효과, 오디오 스킬을 선택합니다. 필요할 때 AI Account Hub와 comfy-bridge를 이용하고, 결과를 검토한 뒤 파일로 넘기거나 게임에 적용합니다.](assets/workflow.ko.svg)

점선으로 연결된 **AI Account Hub**와 **comfy-bridge**는 필요한 작업에만 사용합니다. 에이전트가 도구 사이에서 파일을 전달하므로 두 서비스를 각각 따로 쓸 수 있습니다.

## 저장소 바로 가기

| 저장소와 시작 문서 | 작업별 설명서 |
| --- | --- |
| [**3d-asset-auto**][3d]<br>[빠른 시작][3d-start] | [`3d-assets`][model]로 모델과 애니메이션을 만들고, [`game-vfx`][vfx]로 게임 엔진에 시각 효과를 구현합니다. |
| [**game-audio-auto**][sound]<br>[시작하기][audio-start] | [`game-audio`][audio]로 효과음, 환경음, 대사, 음악을 제작하거나 기존 음원을 편집하고 검수합니다. |
| [**ai-account-hub**][hub]<br>[빠른 시작][hub-start] | [Hub 스킬][hub-skills]로 이미지·영상·소리를 생성하고, 녹음이나 게임 플레이 영상을 분석합니다. |
| [**comfy-bridge**][bridge]<br>[GPU 없이 체험][bridge-test] (영문) | [내 서버의 게이트웨이][gateway]에 3D 생성, 리깅, 부품 분리, 동작 추출·생성 작업을 보내고 결과를 받습니다. |

스킬이 설치된 대화에서 `$3d-assets 설명서`, `$game-vfx 설명서`, `$game-audio 설명서`로 사용법부터 확인할 수 있습니다. 설명서만 요청하면 제작이나 유료 호출은 시작되지 않습니다.

## 한 장면을 함께 만드는 예

> 캐릭터가 들 양손 망치와 내려찍기 동작을 만들어 줘. 휘두를 때는 푸른 궤적이 남고 공기를 가르는 소리가 나게 해 줘. 돌바닥에 닿을 때만 파편이 튀고 둔탁한 타격음이 나야 해.

1. **모델과 동작을 준비합니다.** 새 망치가 필요하면 `game-vfx`가 `3d-assets`에 모델을 요청합니다. 이미 모델과 동작이 있다면 그대로 쓰고, 손잡이가 양손에 맞는지 확인합니다.
2. **휘두르는 동작에 맞춥니다.** `game-vfx`가 망치 머리를 따라 궤적을 그립니다. `game-audio`는 휘두르는 소리와 타격음을 별도 파일로 만들어 각각 재생할 수 있게 합니다.
3. **충돌 판정에 맞춰 재생합니다.** 게임에서 돌바닥과의 충돌을 감지한 순간, 그 위치에 파편과 타격음을 함께 냅니다. 실제 속도로 빗나가는 동작도 재생해 궤적과 휘두르는 소리만 나오는지 확인합니다.

## Hub와 Bridge의 역할

- **참고 자료와 검토** — `hub-imagegen`과 `hub-videogen`은 이미지와 영상을 만듭니다. 녹음을 비교할 때는 `hub-audio-understanding`, 화면과 소리가 맞는지 확인할 때는 `hub-video-understanding`을 씁니다. Hub 스킬은 현재 대화에서 작업을 처리할 수 있는 도구를 우선합니다. 연결한 Hub 계정을 쓰려면 “Hub MCP로”라고 지정하세요.
- **소리 생성** — 효과음·환경음·연주곡은 기본적으로 `hub-soundgen`을 씁니다. VFX에 효과음만 추가할 때는 이 스킬을 바로 쓸 수 있습니다. 편집이나 반복 재생 검토가 필요하면 `game-audio`가 생성된 WAV를 가져와 작업합니다. 대사와 가사가 있는 노래의 기본 도구는 ElevenLabs입니다.
- **내 서버에서 추론** — 예를 들어 `3d-assets`는 참조 이미지를 `comfy-bridge`로 보내 TRELLIS.2로 모델을 생성한 뒤 Blender에서 다듬습니다. Bridge는 클라이언트이므로 호환되는 Comfy3D 게이트웨이와 ComfyUI 노드, 모델을 별도로 준비해야 합니다. [로컬 대사 생성][speech]에는 `speech`를 지원하는 Bridge와 음성 워커가 필요합니다.

기존 GLB를 Blender에서 수정하거나 보유한 WAV를 자르는 작업은 두 서비스 없이도 가능합니다. 외부 서비스에 보낼 수 없는 자료나 비용 한도가 있다면 요청에 함께 적어 주세요.

[3d]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto
[3d-start]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/QUICKSTART.md
[model]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/3d-assets/references/user-guide.md
[vfx]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/game-vfx/references/user-guide.md
[sound]: https://github.com/NA-DEGEN-GIRL/game-audio-auto
[audio-start]: https://github.com/NA-DEGEN-GIRL/game-audio-auto#시작하기
[audio]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/quick-manual.ko.md
[speech]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/local-voices.md
[hub]: https://github.com/NA-DEGEN-GIRL/ai-account-hub
[hub-start]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#빠른-시작
[hub-skills]: https://github.com/NA-DEGEN-GIRL/ai-account-hub/blob/main/docs/skills.md
[bridge]: https://github.com/NA-DEGEN-GIRL/comfy-bridge
[bridge-test]: https://github.com/NA-DEGEN-GIRL/comfy-bridge#try-it-without-a-gpu
[gateway]: https://github.com/NA-DEGEN-GIRL/comfy-bridge/blob/main/docs/protocol.md#gateway-contract
