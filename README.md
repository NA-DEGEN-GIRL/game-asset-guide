# 게임 에셋 제작 가이드

**한국어** · [English](README.en.md)

AI 에이전트와 함께 **3D 모델과 애니메이션, 시각 효과(VFX), 오디오**를 만들고 게임에 적용하는 방법을 안내합니다. 새 에셋을 만들거나 기존 파일을 수정할 수 있고, 여러 에셋을 하나의 게임 이벤트에 맞춰 재생할 수도 있습니다.

[저장소와 스킬](#저장소와-스킬) · [제작 흐름](#제작-흐름) · [Hub와 Bridge](#hub와-bridge) · [요청 예시](#요청-예시)

## 저장소와 스킬

**스킬**은 에이전트가 작업 방법을 고르고 결과를 검토할 때 따르는 지침입니다. 원하는 결과물에 맞춰 세 가지 제작 스킬 중 하나를 쓰거나 여러 스킬을 함께 쓸 수 있습니다.

| 저장소 | 제작 스킬과 결과물 |
| --- | --- |
| [**3d-asset-auto**][3d]<br>[빠른 시작][3d-start] | [`3d-assets`][model]로 소품과 캐릭터를 만들고 동작을 추가합니다. 결과물은 **GLB와 편집 원본**입니다.<br>[`game-vfx`][vfx]로 게임의 렌더러에 맞는 시각 효과를 만듭니다. **셰이더, 입자, 재생 코드** 등 필요한 소스를 제공합니다. |
| [**game-audio-auto**][sound]<br>[시작하기][audio-start] | [`game-audio`][audio]는 효과음, 환경음, 대사, 음악을 제작하고 편집합니다. **WAV와 OGG**를 제공하고 필요한 경우 반복 구간과 재생 시점을 기록합니다. |

참고 자료 제작, AI 모델 실행, 결과 검토에는 다음 **지원 도구**를 선택해 연결합니다.

| 저장소 | 역할 |
| --- | --- |
| [**ai-account-hub**][hub]<br>[빠른 시작][hub-start] | AI 계정과 도구를 연결합니다. [Hub 스킬][hub-skills]로 이미지·영상·소리를 만들고 녹음과 영상을 분석할 수 있습니다. |
| [**comfy-bridge**][bridge]<br>[GPU 없이 체험][bridge-test] (영문) | 내 GPU 서버의 [Comfy3D 게이트웨이][gateway]에 3D 생성, 리깅, 부품 분리, 동작 추출·생성 작업을 보내고 결과를 받는 클라이언트입니다. |

스킬이 설치된 대화에서 `$3d-assets 설명서`, `$game-vfx 설명서`, `$game-audio 설명서`로 사용법을 확인할 수 있습니다. 설명서만 요청하면 제작이나 유료 호출은 시작되지 않습니다.

## 제작 흐름

![에이전트가 요청에 따라 3D, 시각 효과, 오디오 스킬을 선택합니다. 필요할 때 AI Account Hub와 comfy-bridge를 이용하고, 결과를 검토한 뒤 파일로 넘기거나 게임에 적용합니다.](assets/workflow.ko.svg)

1. **목표와 사용 환경을 정합니다.** 무엇을 만들지, 어디에서 어떤 조건으로 보이거나 들려야 하는지 설명합니다. 파일만 필요하면 원하는 형식을, 게임에 적용하려면 대상 프로젝트와 실행 조건을 알려 주세요.
2. **보유한 자료에서 시작합니다.** 모델, 그림, 영상, 녹음, 기존 프로젝트를 살펴보고 그대로 쓸 부분과 바꿀 부분을 나눕니다. 필요한 자료가 부족할 때만 새로 준비합니다.
3. **필요한 스킬로 제작합니다.** 한 가지 에셋만 필요하면 해당 파일에 집중합니다. 여러 에셋을 조합할 때는 크기, 부착 위치, 재생 시점을 맞춥니다. 플레이에 따라 결과가 달라지는 경우에는 게임이 내린 판정을 기준으로 효과와 소리를 재생합니다.
4. **사용할 조건에서 검토합니다.** 모델은 여러 각도에서 형태와 동작을 보고, 시각 효과는 게임 화면 크기와 재생 속도에서 확인합니다. 소리는 직접 듣고 반복 구간과 화면 동기화를 점검합니다.
5. **파일로 전달하거나 게임에 적용합니다.** 파일로 받을 때는 결과물과 편집 원본, 재생에 필요한 정보를 정리합니다. 게임에 적용할 때는 실제 프로젝트에서 재생 조건이 충족될 때와 충족되지 않을 때를 모두 확인합니다.

## Hub와 Bridge

그림의 점선은 필요할 때만 사용하는 연결을 나타냅니다. 에이전트가 각 도구의 결과를 다음 작업에 넘깁니다. 기존 GLB를 Blender에서 수정하거나 보유한 WAV를 자르는 작업은 두 서비스 없이도 가능합니다.

- **이미지·영상 제작과 검토** — `hub-imagegen`과 `hub-videogen`으로 참고 자료를 만듭니다. 녹음 비교에는 `hub-audio-understanding`, 영상 속 동작과 소리의 타이밍 분석에는 `hub-video-understanding`을 씁니다. Hub 스킬은 현재 대화에서 요청을 처리할 수 있는 도구를 우선합니다. 연결한 Hub 계정을 쓰려면 “Hub MCP로”라고 지정하세요.
- **소리 생성과 편집** — 효과음·환경음·연주곡의 기본 도구는 `hub-soundgen`입니다. `game-vfx`는 요청받은 효과음을 이 도구로 바로 만들 수 있습니다. 편집이나 반복 재생 검토가 필요하면 `game-audio`가 WAV를 가져와 작업합니다. 대사와 가사가 있는 노래는 기본적으로 ElevenLabs를 사용합니다.
- **내 서버에서 AI 추론** — `3d-assets`는 `comfy-bridge`를 통해 참조 이미지로 3D 모델을 생성하거나 리깅과 동작 초안을 얻고, Blender에서 다듬습니다. 호환되는 Comfy3D 게이트웨이와 ComfyUI 노드, 모델은 별도로 준비해야 합니다. [로컬 대사 생성][speech]에는 `speech`를 지원하는 Bridge와 음성 워커가 필요합니다.

## 요청 예시

**원하는 결과물, 보유한 자료, 지켜야 할 조건, 확인할 기준**을 함께 적으면 작업 범위가 분명해집니다. 외부 전송 제한이나 비용 한도가 있다면 함께 알려 주세요.

### 한 가지 작업을 요청할 때

| 작업 | 요청 예시 |
| --- | --- |
| 새 3D 소품 | `$3d-assets` 첨부한 그림을 참고해 등유 램프를 만들어 줘. 손잡이까지 높이 30cm로 맞추고 GLB와 편집 원본을 줘. |
| 기존 캐릭터 수정 | `$3d-assets` 이 캐릭터 GLB에 2초짜리 인사 동작을 추가해 줘. 기존 걷기와 달리기 동작은 유지해 줘. |
| 시각 효과 | `$game-vfx` 이 프로젝트에서 회복이 성공하면 캐릭터 발밑에 초록빛 고리가 퍼지게 해 줘. 기본 카메라에서 체력 바를 가리지 않게 해 줘. |
| 환경음 편집 | `$game-audio` 이 빗소리 녹음에서 천둥이 없는 구간을 골라 20초짜리 루프로 만들어 줘. 세 번 연속 들어도 이음새가 들리지 않게 해 줘. |
| 영상 검토 | `$hub-video-understanding` 이 플레이 영상에서 발이 땅에 닿는 시점과 발소리가 어긋나는 구간을 찾아 시작과 끝 시간을 알려 줘. |

### 여러 작업을 함께 요청할 때

**기존 모델에 시각 효과와 소리 추가**

> 이 포털 모델은 그대로 두고, 열려 있는 동안 빛의 소용돌이와 낮은 울림이 반복되게 해 줘. 닫히는 도중에 다시 열어도 소리가 겹치지 않게 해 줘.

`game-vfx`로 만든 소용돌이와 `game-audio`로 편집한 반복음을 포털의 열림·닫힘 상태에 연결합니다. 닫히는 도중에 다시 열어 효과와 소리가 중복되지 않는지 확인합니다.

**모델과 동작부터 충돌 효과까지 제작**

> 양손 망치와 내려찍기 동작을 만들어 줘. 휘두를 때는 푸른 궤적과 공기를 가르는 소리가 나고, 돌바닥에 닿을 때만 파편이 튀고 타격음이 나게 해 줘.

`3d-assets`가 망치와 동작을 준비하면 `game-vfx`가 망치 머리를 따라 궤적을 그립니다. `game-audio`는 휘두르는 소리와 타격음을 별도 파일로 만듭니다. 파편과 타격음은 같은 충돌 판정에 연결하고, 빗나갔을 때 둘 다 나오지 않는지 확인합니다.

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
