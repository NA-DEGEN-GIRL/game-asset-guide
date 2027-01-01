# 게임 에셋 제작 가이드

**한국어** · [English](README.en.md)

AI 에이전트와 함께 **게임 에셋을 만들거나 RPG 밸런스를 검토**할 때 필요한 스킬을 찾아보세요.

- **에셋 제작** — 3D 모델·애니메이션·시각 효과는 [3d-asset-auto][3d], 효과음·대사·음악은 [game-audio-auto][sound]에서 시작하세요.
- **게임 설계와 플레이테스트** — [game-dev-skills][dev]로 성장 속도와 전투 난이도를 점검하고, 보상이 플레이어의 다음 선택에 어떤 영향을 주는지 살펴보세요.
- **지원 도구** — 미디어 생성과 분석에는 [AI Account Hub][hub]를, 내 GPU 서버에서 모델을 실행할 때는 [comfy-bridge][bridge]를 연결할 수 있습니다.

[저장소와 스킬](#저장소와-스킬) · [작업 흐름](#작업-흐름) · [Hub와 Bridge](#hub와-bridge) · [요청 예시](#요청-예시)

## 저장소와 스킬

**스킬**은 에이전트가 작업에 맞는 도구를 고르고 결과를 점검할 때 따르는 지침입니다. 표에서 스킬 이름을 누르면 사용법이나 지침을 볼 수 있습니다.

| 스킬과 저장소 | 하는 일과 결과물 |
| --- | --- |
| [`3d-assets`][model]<br>[3d-asset-auto][3d] | 소품과 캐릭터를 만들고, 필요하면 뼈대를 설정해 동작을 입힙니다. **GLB와 편집 원본**을 받습니다. |
| [`game-vfx`][vfx]<br>[3d-asset-auto][3d] | 게임 화면에 마법, 궤적, 충돌 효과 등을 구현합니다. 프로젝트에서 쓰는 **셰이더, 입자 효과, 재생 코드**를 함께 제공합니다. |
| [`game-audio`][audio]<br>[game-audio-auto][sound] | 효과음, 환경음, 대사, 음악을 만들거나 편집합니다. **WAV와 OGG**를 제공하고 필요하면 반복 구간과 재생 시점도 알려 줍니다. |
| [`rpg-balance-review`][balance]<br>[game-dev-skills][dev] | 액션 RPG에서 성장 속도와 전투 난이도가 장비·기술 선택에 어떤 영향을 주는지 살핍니다. **판단 근거**를 설명하고 **다음 실험**을 제안합니다. |

**처음 시작한다면** [3D·시각 효과 빠른 시작][3d-start], [오디오 시작하기][audio-start], [게임 개발 스킬 사용 방법][dev-start] 중 필요한 안내를 따라 스킬을 설치하세요. [game-dev-skills][dev]는 현재 `rpg-balance-review` 한 가지를 제공합니다. 이 폴더만 복사하거나 연결하면 됩니다.

대화창에서 스킬 이름 앞에 `$`를 붙이면 해당 스킬을 쓸 수 있습니다. `$3d-assets 설명서`, `$game-vfx 설명서`, `$game-audio 설명서`처럼 사용법만 물어보면 제작이나 유료 호출은 시작되지 않습니다.

| 지원 도구 | 언제 연결하나요? |
| --- | --- |
| [**AI Account Hub**][hub]<br>[빠른 시작][hub-start] | 연결해 둔 AI 계정으로 이미지·영상·소리를 만들거나 녹음과 영상을 분석할 때 씁니다. [Hub 스킬 보기][hub-skills] |
| [**comfy-bridge**][bridge]<br>[GPU 없이 체험][bridge-test] (영문) | 내 GPU 서버에서 3D 모델을 만들거나 뼈대 설정, 부품 분리, 동작 추출·생성 작업을 실행할 때 씁니다. |

## 작업 흐름

에셋 제작과 밸런스 검토는 따로 요청할 수 있습니다. 게임을 구현하기 전이라도 기획안만 있으면 밸런스 검토를 시작할 수 있습니다.

![위쪽은 제작에 필요한 스킬을 골라 에셋을 만들고 검토하는 과정입니다. 아래쪽은 기획안이나 플레이 자료를 바탕으로 RPG 밸런스를 검토하고 다음 실험을 정하는 과정입니다.](assets/workflow.ko.svg)

### 에셋 제작

1. **원하는 결과를 알려 주세요.** 무엇을 만들고 어디에 쓸지 설명해 주세요. 파일로 받으려면 원하는 형식을, 게임에 적용하려면 대상 프로젝트와 언제 재생할지 알려 주세요.
2. **이미 가진 자료를 첨부하세요.** 모델, 그림, 영상, 녹음 중 그대로 쓸 부분과 바꿀 부분을 짚어 주세요. 에이전트는 이 자료를 바탕으로 부족한 부분을 준비합니다.
3. **에이전트가 에셋을 만듭니다.** 여러 에셋을 함께 쓸 때는 크기와 부착 위치, 재생 시점을 맞춥니다. 공격이 맞았을 때만 나와야 하는 효과와 소리는 게임의 명중 판정에 연결합니다.
4. **실제 사용 조건에서 점검합니다.** 에이전트는 모델과 동작을 여러 각도에서 살피고, 효과를 게임에서 보이는 크기와 속도로 재생합니다. 소리는 직접 들어 보며 반복 구간이 매끄러운지, 화면과 타이밍이 맞는지 확인합니다.
5. **파일을 받거나 게임에서 확인합니다.** 파일로 받을 때는 편집 원본과 재생 정보도 함께 받습니다. 게임에 적용할 때는 에이전트가 실제 프로젝트에서 의도한 순간에만 효과와 소리가 나오는지 확인합니다.

### RPG 밸런스 검토

1. **고민 중인 변경 사항을 알려 주세요.** 예를 들어 레벨이 오르는 속도를 늦출지, 적의 공격을 피할 시간을 더 줄지 물어볼 수 있습니다.
2. **질문에 맞는 자료를 첨부하세요.** 기획안이나 코드로는 기술을 언제 쓸 수 있는지 확인합니다. 플레이어가 실제로 언제 썼는지 보려면 플레이 영상이나 이벤트 로그가 필요합니다.
3. **근거를 보고 다음 실험을 정하세요.** 에이전트는 자료로 확인한 사실과 추정한 원인을 구분합니다. 원인이 불분명하면 무엇을 더 기록하거나 바꿔 볼지 제안합니다. 검토만 요청하면 게임 파일과 설정은 그대로 둡니다.

## Hub와 Bridge

그림의 점선은 필요할 때만 연결하는 **AI Account Hub**(Hub)와 **comfy-bridge**(Bridge)를 뜻합니다. 기존 GLB를 Blender에서 수정하거나 WAV를 자르는 작업은 두 도구 없이도 할 수 있습니다.

### 참고 자료를 만들거나 결과를 검토할 때

`hub-imagegen`과 `hub-videogen`으로 참고 이미지와 영상을 만듭니다. 녹음을 비교할 때는 `hub-audio-understanding`, 영상에서 동작과 소리의 타이밍을 확인할 때는 `hub-video-understanding`을 씁니다.

Hub 스킬은 현재 대화에서 요청을 처리할 수 있는 도구가 있으면 그 도구를 먼저 씁니다. Hub에 연결한 계정으로 작업하려면 요청에 “**Hub MCP로**”라고 적어 주세요.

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
| RPG 밸런스 검토 | `$rpg-balance-review` 이 로그를 보고 회피기를 배운 뒤 다음 전투에 들어간 인원과 그 전투에서 실제로 회피기를 쓴 인원을 따로 세어 줘. |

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

**망치 공격을 피할 시간이 충분한지 검토**

> 보스가 망치를 내려찍을 때 피하기 어렵다는 의견이 있어. 이 영상과 전투 로그로 공격 예고가 보인 순간부터 피해 판정까지 걸리는 시간을 재 줘. 예고 효과를 더 일찍 보여 주면 도움이 될지 시험하는 방법도 알려 줘.

- **검토** — `hub-video-understanding`으로 공격 예고가 처음 보이는 시점을 찾습니다. `rpg-balance-review`로 이 시점과 로그의 피해 판정 시점을 대조합니다. 두 자료의 시간을 맞출 수 없다면 어떤 기록이 더 필요한지 알려 줍니다.
- **실험 제안** — 공격 속도는 그대로 두고 예고 효과만 앞당긴 버전을 만듭니다. 기존 버전과 비교해 플레이어가 더 일찍 회피를 시작하는지, 회피 성공률이 달라지는지 확인합니다.

[3d]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto
[3d-start]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/QUICKSTART.md
[model]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/3d-assets/references/user-guide.md
[vfx]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/game-vfx/references/user-guide.md
[sound]: https://github.com/NA-DEGEN-GIRL/game-audio-auto
[audio-start]: https://github.com/NA-DEGEN-GIRL/game-audio-auto#시작하기
[audio]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/quick-manual.ko.md
[speech]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/local-voices.md
[dev]: https://github.com/NA-DEGEN-GIRL/game-dev-skills
[dev-start]: https://github.com/NA-DEGEN-GIRL/game-dev-skills#사용-방법
[balance]: https://github.com/NA-DEGEN-GIRL/game-dev-skills/blob/main/.agents/skills/rpg-balance-review/SKILL.md
[hub]: https://github.com/NA-DEGEN-GIRL/ai-account-hub
[hub-start]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#빠른-시작
[hub-skills]: https://github.com/NA-DEGEN-GIRL/ai-account-hub/blob/main/docs/skills.md
[bridge]: https://github.com/NA-DEGEN-GIRL/comfy-bridge
[bridge-test]: https://github.com/NA-DEGEN-GIRL/comfy-bridge#try-it-without-a-gpu
[gateway]: https://github.com/NA-DEGEN-GIRL/comfy-bridge/blob/main/docs/protocol.md#gateway-contract
