# 게임 에셋 제작 가이드

**한국어** · [English](README.en.md)

게임에 쓸 **3D 모델과 애니메이션, 시각 효과, 오디오**를 AI 에이전트와 함께 만드는 방법을 소개합니다. 새 에셋을 만들거나 기존 파일을 수정하고, 여러 에셋을 한 장면에 맞춰 재생할 수 있습니다.

처음에는 **무엇을 만들지**에 따라 제작 저장소를 고르세요. 모델과 시각 효과는 [3d-asset-auto][3d], 소리는 [game-audio-auto][sound]에서 시작합니다. 참고 자료를 만들거나 내 GPU 서버에서 모델을 실행할 때는 [AI Account Hub][hub]와 [comfy-bridge][bridge] 중 필요한 도구를 연결합니다.

[저장소와 스킬](#저장소와-스킬) · [제작 흐름](#제작-흐름) · [Hub와 Bridge](#hub와-bridge) · [요청 예시](#요청-예시)

## 저장소와 스킬

**스킬**은 에이전트가 작업에 맞는 도구를 고르고 결과를 점검할 때 따르는 지침입니다. 아래에서 만들고 싶은 에셋을 고르면 해당 스킬의 설명서와 저장소로 이동할 수 있습니다.

| 제작 스킬 | 하는 일과 결과물 |
| --- | --- |
| [`3d-assets`][model]<br>[3d-asset-auto][3d] | 소품과 캐릭터를 만들고, 필요하면 뼈대를 설정해 동작을 입힙니다. **GLB와 편집 원본**을 받습니다. |
| [`game-vfx`][vfx]<br>[3d-asset-auto][3d] | 게임 화면에 마법, 궤적, 충돌 효과 등을 구현합니다. 프로젝트에서 쓰는 **셰이더, 입자 효과, 재생 코드**를 함께 제공합니다. |
| [`game-audio`][audio]<br>[game-audio-auto][sound] | 효과음, 환경음, 대사, 음악을 만들거나 편집합니다. **WAV와 OGG**를 제공하고 필요하면 반복 구간과 재생 시점도 알려 줍니다. |

**처음 시작한다면** [3D·시각 효과 빠른 시작][3d-start] 또는 [오디오 시작하기][audio-start]를 열어 필요한 스킬을 설정하세요. 설치한 뒤 대화창에서 스킬 이름 앞에 `$`를 붙여 부릅니다. `$3d-assets 설명서`, `$game-vfx 설명서`, `$game-audio 설명서`처럼 사용법만 물어보면 제작이나 유료 호출은 시작되지 않습니다.

| 지원 도구 | 언제 연결하나요? |
| --- | --- |
| [**AI Account Hub**][hub]<br>[빠른 시작][hub-start] | 연결해 둔 AI 계정으로 이미지·영상·소리를 만들거나 녹음과 영상을 분석할 때 씁니다. [Hub 스킬 보기][hub-skills] |
| [**comfy-bridge**][bridge]<br>[GPU 없이 체험][bridge-test] (영문) | 내 GPU 서버에서 3D 모델을 만들거나 뼈대 설정, 부품 분리, 동작 추출·생성 작업을 실행할 때 씁니다. |

## 제작 흐름

![에이전트가 요청에 따라 제작 스킬을 고르고, 필요할 때만 Hub와 Bridge를 연결합니다. 결과를 검토한 뒤 파일로 전달하거나 게임에 적용합니다.](assets/workflow.ko.svg)

1. **원하는 결과를 알려 주세요.** 무엇을 만들고 어디에 쓸지 설명해 주세요. 파일로 받으려면 원하는 형식을, 게임에 적용하려면 대상 프로젝트와 언제 재생할지 알려 주세요.
2. **이미 가진 자료를 첨부하세요.** 모델, 그림, 영상, 녹음 중 그대로 쓸 부분과 바꿀 부분을 짚어 주세요. 에이전트는 이 자료를 바탕으로 부족한 부분을 준비합니다.
3. **에이전트가 에셋을 만듭니다.** 여러 에셋을 함께 쓸 때는 크기와 부착 위치, 재생 시점을 맞춥니다. 공격이 맞았을 때만 나와야 하는 효과와 소리는 게임의 명중 판정에 연결합니다.
4. **실제 사용 조건에서 점검합니다.** 에이전트는 모델과 동작을 여러 각도에서 살피고, 효과를 게임에서 보이는 크기와 속도로 재생합니다. 소리는 직접 들어 보며 반복 구간이 매끄러운지, 화면과 타이밍이 맞는지 확인합니다.
5. **파일을 받거나 게임에서 확인합니다.** 파일로 받을 때는 편집 원본과 재생 정보도 함께 받습니다. 게임에 적용할 때는 에이전트가 실제 프로젝트에서 의도한 순간에만 효과와 소리가 나오는지 확인합니다.

## Hub와 Bridge

그림의 점선은 필요할 때만 연결하는 **AI Account Hub(Hub)**와 **comfy-bridge(Bridge)**를 뜻합니다. 기존 GLB를 Blender에서 수정하거나 WAV를 자르는 작업은 두 도구 없이도 할 수 있습니다.

### 참고 자료를 만들거나 결과를 검토할 때

`hub-imagegen`과 `hub-videogen`으로 참고 이미지와 영상을 만듭니다. 녹음을 비교할 때는 `hub-audio-understanding`, 영상에서 동작과 소리의 타이밍을 확인할 때는 `hub-video-understanding`을 씁니다.

Hub 스킬은 현재 대화에서 요청을 처리할 수 있는 도구가 있으면 그 도구를 먼저 씁니다. Hub에 연결한 계정으로 작업하려면 요청에 **“Hub MCP로”**라고 적어 주세요.

### 소리를 만들고 편집할 때

효과음, 환경음, 연주곡은 기본적으로 `hub-soundgen`으로 만듭니다. 시각 효과와 함께 효과음을 요청하면 `game-vfx`가 이 도구를 바로 쓸 수 있습니다. 소리를 다듬거나 반복 재생을 확인할 때는 `game-audio`가 완성된 WAV를 가져와 작업합니다. 대사와 가사가 있는 노래에는 기본적으로 ElevenLabs를 씁니다.

### 내 GPU 서버에서 모델을 실행할 때

`3d-assets`는 Bridge를 통해 내 서버에 작업을 보냅니다. 참조 이미지로 만든 3D 모델이나 리깅·동작 초안을 받아 Blender에서 다듬습니다.

Bridge는 작업을 보내고 결과를 받는 클라이언트입니다. 호환되는 [Comfy3D 게이트웨이][gateway]와 ComfyUI 노드, 모델은 별도로 준비해야 합니다. [로컬 대사 생성][speech]에는 `speech` 명령을 지원하는 Bridge와 음성 워커가 필요합니다.

## 요청 예시

외부로 보낼 수 없는 파일이 있거나 비용 한도가 있다면 요청에 함께 적어 주세요.

### 한 가지 작업을 요청할 때

특정 스킬을 바로 쓰려면 요청 앞에 `$스킬명`을 붙이세요.

| 작업 | 요청 예시 |
| --- | --- |
| 새 3D 소품 | `$3d-assets` 첨부한 그림을 참고해 등유 램프를 만들어 줘. 손잡이까지 높이 30cm로 맞추고 GLB와 편집 원본을 줘. |
| 기존 캐릭터 수정 | `$3d-assets` 이 캐릭터 GLB에 2초짜리 인사 동작을 추가해 줘. 기존 걷기와 달리기 동작은 유지해 줘. |
| 시각 효과 | `$game-vfx` 이 프로젝트에서 회복이 성공하면 캐릭터 발밑에 초록빛 고리가 퍼지게 해 줘. 기본 카메라에서 체력 바를 가리지 않게 해 줘. |
| 환경음 편집 | `$game-audio` 이 빗소리 녹음에서 천둥이 없는 구간을 골라 20초짜리 루프로 만들어 줘. 세 번 연속 들어도 이음새가 들리지 않게 해 줘. |
| 영상 검토 | `$hub-video-understanding` 이 플레이 영상에서 발이 땅에 닿는 시점과 발소리가 어긋나는 구간을 찾아 시작과 끝 시간을 알려 줘. |

### 여러 작업을 함께 요청할 때

스킬 이름을 하나씩 나열하지 않아도 됩니다. 원하는 장면을 설명하면 에이전트가 필요한 스킬을 골라 함께 씁니다.

**기존 모델에 시각 효과와 소리 추가**

> 이 포털 모델은 그대로 두고, 열려 있는 동안 빛의 소용돌이와 낮은 울림이 반복되게 해 줘. 닫히는 도중에 다시 열어도 소리가 겹치지 않게 해 줘.

- **제작** — `game-vfx`로 만든 소용돌이와 `game-audio`로 편집한 반복음을 포털의 열림·닫힘 상태에 연결합니다.
- **확인** — 포털이 닫히는 도중에 다시 열어도 소용돌이가 두 겹으로 보이거나 울림이 겹치지 않아야 합니다.

**모델과 동작부터 충돌 효과까지 제작**

> 양손 망치와 내려찍기 동작을 만들어 줘. 휘두를 때는 푸른 궤적과 공기를 가르는 소리가 나고, 돌바닥에 닿을 때만 파편이 튀고 타격음이 나게 해 줘.

- **제작** — `3d-assets`가 망치와 동작을 만들고, `game-vfx`가 망치 머리를 따라 궤적을 그립니다. `game-audio`는 휘두르는 소리와 타격음을 별도 파일로 만듭니다. 파편과 타격음은 같은 충돌 판정에 연결합니다.
- **확인** — 빗나갔을 때는 궤적과 휘두르는 소리만 나와야 합니다.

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
