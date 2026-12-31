# Home Assistant용 Sendblue

> Home Assistant **2026.10.4** 이상이 필요합니다.

[![Built with Claude Code](https://img.shields.io/badge/Built%20with%20Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/code)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

문서: [English](https://saya6k.github.io/ha-sendblue/en/) · [한국어](https://saya6k.github.io/ha-sendblue/ko/)

[Sendblue](https://sendblue.com)를 통해 Home Assistant에서 가족에게 iMessage를 보내고, 가족이 답장 문자로 Assist에 말을 걸어 집을 제어할 수 있습니다. Mac이나 여분의 iPhone이 필요하지 않으며, Sendblue 자체 Apple 하드웨어가 메시지를 전송합니다.

- 사람마다 `notify` 엔티티가 하나씩 생성되어 어떤 자동화에서도 `notify.send_message`를 사용할 수 있습니다.
- 이미지(`media_url`)나 iMessage 효과(`send_style`)를 추가할 수 있는 `sendblue.send_message` 액션을 제공합니다.
- 수신되는 모든 메시지에 대해 `sendblue_message_received` 이벤트가 발생합니다.
- 허용된 사용자를 위한 선택적 Assist 답장 기능을 지원합니다.
- Sendblue가 해당 사람에게 메시지를 전달할 수 있는지 보여 주는 사람별 "인증됨" 센서를 제공합니다.

## 요구 사항

- Home Assistant 2026.10.4 이상.
- Nabu Casa 원격 URL이나 자체 도메인 같은 Home Assistant의 공개 HTTPS 주소. Sendblue가 수신 메시지를 이 주소로 전송합니다. 발신만 사용하는 경우에는 필요하지 않습니다.
- Sendblue 계정. 무료 플랜으로도 동작하며 이 통합 구성요소는 무료 플랜을 기준으로 설계되었습니다.

<!-- ha-marketplace:exclude-start -->
## 설치

1. HACS에서 **사용자 지정 저장소**를 열고 `https://github.com/saya6k/ha-sendblue`를 **통합구성요소**로 추가한 뒤 **Sendblue**를 설치합니다.
2. Home Assistant를 재시작합니다.
<!-- ha-marketplace:exclude-end -->

## Sendblue 설정

1. 무료 계정을 생성합니다: `npx -y @sendblue/cli@latest setup`을 실행하거나 [대시보드](https://dashboard.sendblue.com)에서 가입합니다.
2. API 키와 시크릿을 확인합니다: `npx -y @sendblue/cli@latest show-keys`.
3. Home Assistant에서 **설정 → 기기 및 서비스 → 통합 구성요소 추가 → Sendblue**로 이동해 키, 시크릿, 공개 URL을 입력합니다.

통합 구성요소는 Sendblue에 webhook을 자동으로 등록하고, 통합 구성요소를 삭제하면 함께 제거합니다. 계정의 다른 webhook은 그대로 유지됩니다.

## 가족 구성원 추가

Sendblue 통합 구성요소를 열고 **수신자 추가**를 선택합니다. 이름과 전화번호(또는 Apple ID 이메일)를 입력합니다. 문자로 집을 제어할 수 있어야 하는 사람에게만 **Assist 허용**을 켜시기 바랍니다.

그다음 각 수신자는 해당 휴대폰에서 **Sendblue 번호로 문자를 한 번 보내야 합니다**. 이 번호는 추가 화면과 모든 메시지의 발신자로 표시됩니다. 문자를 보내기 전까지는 Sendblue가 해당 수신자에게 발송을 거부하며 해당 사람의 **인증됨** 센서는 꺼진 상태로 유지됩니다.

번호는 휴대폰이 실제로 발신하는 형식과 정확히 일치해야 합니다. `010-1234-5678` 같은 국내 번호는 Home Assistant 국가 설정을 사용해 국제 형식(`+821012345678`)으로 변환됩니다. `+82010…`으로 등록된 번호는 절대 인증되지 않습니다.

### 공유 번호가 변경되었을 때

무료 플랜에서는 Sendblue 번호가 공유 번호이며 재할당될 수 있습니다. 번호가 바뀌면 Home Assistant가 새 번호를 알리는 수리 알림을 표시하며, 모든 수신자가 새 번호로 문자를 한 번씩 보내야 합니다.

## 사용 방법

```yaml
action: notify.send_message
target:
  entity_id: notify.mom
data:
  title: 현관
  message: 문이 열렸어요.
```

```yaml
action: sendblue.send_message
target:
  entity_id: notify.mom
data:
  message: 택배 도착
  media_url: https://example.com/snapshot.jpg
  send_style: celebration
```

iMessage에는 제목 줄이 없으므로 `title`은 메시지의 첫 줄로 전송됩니다.

`media_url`은 외부에서 접근 가능해야 하며 파일 확장자로 끝나야 합니다.

### 수신 메시지

모든 수신 메시지는 `from_number`, `content`, `media_url`, `service`, `message_handle`, 그리고 일치하는 `recipient_name`(알 수 없는 발신자의 경우 `null`)과 함께 `sendblue_message_received` 이벤트를 발생시킵니다:

```yaml
triggers:
  - trigger: event
    event_type: sendblue_message_received
    event_data:
      recipient_name: 엄마
```

### Assist

**Assist 허용**이 켜진 수신자가 보낸 iMessage는 Assist로 전달되며, 답변은 해당 수신자가 문자를 보낸 번호에서 다시 문자로 발송됩니다. 기본적으로 선호하는 Assist 파이프라인의 대화 에이전트와 언어가 사용되며, 통합 구성요소의 **구성** 버튼에서 다른 에이전트를 선택할 수 있습니다. Assist는 [Assist에 노출한](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) 엔티티만 제어할 수 있습니다. 각 수신자의 대화 맥락은 5분 동안 유지됩니다. 최근 1시간 동안 그 사람에게 보낸 알림(최대 10개)도 에이전트에 함께 전달되므로 초인종 알림에 "누구였어?"라고 답할 수 있습니다. 이 정보는 LLM 기반 에이전트만 사용하며 기본 내장 에이전트는 무시합니다. 기본 내장 에이전트는 문구 표현에 엄격합니다. 예를 들어 한국어에서 "지금 몇 시야"는 이해하지만 "지금 몇시야?"는 이해하지 못합니다. LLM 기반 에이전트는 표현에 더 유연합니다.

## 레퍼런스

### 엔티티

각 수신자에게는 다음 엔티티를 포함한 기기가 생성됩니다:

| 엔티티 | 설명 |
|---|---|
| `notify.<name>` | 이 사람에게 메시지를 보냅니다. |
| `binary_sensor.<name>_verified` | Sendblue가 이 사람에게 전달할 수 있을 때 켜집니다. Sendblue가 이를 보고하지 않으면 사용할 수 없음(unavailable) 상태가 됩니다(무료 플랜 연락처 목록은 비공식 엔드포인트에서 읽어옵니다). |

### 액션 `sendblue.send_message`

하나 이상의 Sendblue `notify` 엔티티를 대상으로 지정합니다.

| 필드 | 필수 여부 | 설명 |
|---|---|---|
| `message` | 예 | 보낼 텍스트입니다. |
| `title` | 아니오 | 첫 줄로 전송됩니다. |
| `media_url` | 아니오 | 파일 확장자(`.jpg`, `.png`, `.mp4`, …)로 끝나는 공개 HTTPS URL입니다. |
| `send_style` | 아니오 | iMessage 효과입니다. [메시지 효과](#메시지-효과)를 참고하세요. |

### 메시지 효과

`send_style`은 iMessage의 기본 제공 효과 중 하나를 추가합니다. 효과는 `sendblue.send_message`를 통해서만 동작하며, `notify.send_message`에는 이를 위한 필드가 없습니다.

**말풍선 효과**는 메시지 말풍선에 애니메이션을 적용합니다:

| `send_style` | 효과 |
|---|---|
| `slam` | 말풍선이 화면에 쾅 내려꽂힙니다. |
| `loud` | 소리치는 것처럼 말풍선이 커지며 흔들립니다. |
| `gentle` | 말풍선이 작고 조용하게 나타났다가 자리 잡습니다. |
| `invisible` | 보이지 않는 잉크: 받는 사람이 문질러야 텍스트가 보입니다. 현관 비밀번호에 유용합니다. |

**화면 효과**는 대화 화면 전체를 채웁니다:

| `send_style` | 효과 |
|---|---|
| `celebration` | 모서리에서 반짝이가 터집니다. |
| `fireworks` | 화면 전체에 불꽃놀이가 터집니다. |
| `shooting_star` | 별똥별이 화면을 가로지릅니다. |
| `confetti` | 위에서 색종이가 떨어집니다. |
| `balloons` | 풍선이 떠오릅니다. |
| `love` | 말풍선에서 큰 하트가 떠오릅니다. |
| `lasers` | 레이저 광선이 화면을 훑습니다. |
| `spotlight` | 화면이 어두워지고 메시지에 스포트라이트가 비칩니다. |
| `echo` | 메시지가 화면 가득 반복됩니다. |

```yaml
action: sendblue.send_message
target:
  entity_id: notify.mom
data:
  message: "손님용 현관 비밀번호: 4821"
  send_style: invisible
```

효과를 보려면 수신 기기에서 iMessage를 사용해야 합니다. 메시지가 SMS로 대체 전송되면 효과는 사라지며, iPhone에서 **동작 줄이기**를 켰거나 **메시지 효과 자동 재생**을 끈 수신자에게는 일반 메시지로 표시됩니다(**다시 재생**을 눌러 볼 수 있습니다).

### 이벤트 `sendblue_message_received`

| 키 | 설명 |
|---|---|
| `entry_id` | Sendblue 구성 항목입니다. |
| `from_number` | E.164 형식의 발신자 번호입니다. |
| `content` | 메시지 본문입니다(미디어 전용 메시지는 비어 있음). |
| `media_url` | 첨부 파일 URL이거나 빈 값입니다. Sendblue는 30일 후 만료합니다. |
| `service` | `iMessage`, `SMS` 또는 `RCS`입니다. |
| `message_handle` | Sendblue의 메시지 ID입니다. |
| `recipient_subentry_id`, `recipient_name` | 일치하는 수신자 정보 또는 `null`입니다. |

그룹 메시지와 이 통합 구성요소가 직접 보낸 메시지는 이벤트를 발생시키지 않습니다.

## 문제 해결

| 증상 | 해결 방법 |
|---|---|
| "아직 인증되지 않은 수신자입니다" | 수신자가 등록한 번호 그대로의 휴대폰에서 Sendblue 번호로 문자를 보내야 합니다. **인증됨** 센서를 확인하세요. |
| 문자를 보낸 후에도 인증됨 센서가 꺼져 있음 | Sendblue에 저장된 번호가 휴대폰에서 보내는 번호와 일치해야 합니다. 한국 번호는 `+82010…`이 아니라 `+8210…`이어야 합니다. 국내 형식(`010-…`)으로 수신자를 다시 추가하세요. |
| 답장이 Home Assistant에 도착하지 않음 | "수신 메시지를 받을 수 없습니다" 수리 알림을 확인하세요. 네트워크 외부에서 공개 URL이 열리는지 확인한 뒤 통합 구성요소를 다시 불러오세요. |
| Assist가 "이해하지 못했습니다"라고 답함 | 대화 에이전트의 응답입니다. Assist 대화 창에서 같은 문장을 시험해 보거나 **구성**에서 다른 에이전트를 선택하세요. |
| 어느 순간부터 메시지가 전송되지 않음 | 무료 공유 번호가 변경되었을 수 있습니다. 수리 알림의 안내에 따라 모든 수신자에게 새 번호로 문자를 보내 달라고 요청하세요. |

다음 설정으로 디버그 로깅을 활성화할 수 있습니다:

```yaml
logger:
  logs:
    custom_components.sendblue: debug
```

## 보안

- 들어오는 요청에는 설정 중 Home Assistant가 생성한 시크릿이 포함되어야 하며, 그렇지 않으면 거부됩니다.
- 수신자가 아니거나 Assist가 허용되지 않은 사람이 보낸 메시지는 이벤트만 발생시킵니다. Assist에는 절대 전달되지 않습니다.
- SMS 발신자 번호는 위조될 수 있으므로, Assist가 허용된 수신자가 보낸 경우라도 SMS 및 RCS 메시지는 이벤트만 발생시킵니다.
- 메시지는 Sendblue 서버를 거칩니다. 제3자에게 맡기기 어려운 내용은 전송하지 마시기 바랍니다.

## 무료 플랜 제한

- 공유 번호당 최대 10명의 인증된 연락처.
- 연락처가 먼저 문자를 보내야 합니다.
- 연락처가 답장하기 전에는 메시지 전송이 제한됩니다(약 6건, 300자). 통합 구성요소는 이러한 오류를 자동화 추적에 보고합니다.

<!-- ha-marketplace:exclude-start -->
## 개발

devcontainer(`.devcontainer/devcontainer.json`에 고정된 Home Assistant 이미지)에서 저장소를 연 뒤 다음 명령을 실행합니다:

```bash
scripts/setup     # 통합 구성요소를 로컬 config/에 연결
scripts/develop   # 8123 포트에서 Home Assistant 실행
scripts/test      # ruff + pytest
```

테스트는 `tests/vendor/`에 포함된 Home Assistant 테스트 헬퍼를 사용합니다. CI는 고정된 이미지에서 동일한 테스트 모음과 HACS 및 hassfest 검증을 실행합니다.

릴리스는 Conventional-Commit 풀 리퀘스트 제목(`feat:`, `fix:`, `chore:` …)을 기반으로 release-drafter가 초안을 작성합니다. 릴리스를 게시하면 HACS가 설치하는 `sendblue.zip`(릴리스 버전으로 설정된 `manifest.json` 포함)이 첨부됩니다.

`custom_components/sendblue/brand/`의 브랜드 이미지는 Sendblue 자체 로고에서 렌더링되었습니다. Sendblue는 해당 소유자의 상표이며, 이 프로젝트는 Sendblue와 제휴 관계가 없습니다.
<!-- ha-marketplace:exclude-end -->

## 라이선스

MIT
