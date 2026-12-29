<div align="center">

# XXD Panel 194｜두툼한 사각 블록 · 아이소메트릭 · 미니 오르골

**사진 속 대상을 평면 받침대에서 솟아나는 밝은 아이소메트릭 블록 모형으로 표현해요.**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 194"></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 194"></td>
  </tr>
</table>

<p align="center"><sub>위는 원본 사진, 아래는 이 스타일로 다시 그린 모습입니다.</sub></p>

## 무엇인가요

방과 전차, 바닷가 풀밭 언덕 아래에는 모두 비스듬한 사각 받침대가 깔려 있어요. 받침대는 따뜻한 흰색 바탕 위에 떠 있고, 둘레에는 짧은 영어 문구가 놓여 있어요.

**볼거리**

<table>
  <tr>
    <td valign="top" width="50%"><img src="./assets/examples/sample-08.png" alt="작아져도 알아볼 수 있어요"><br><strong>작아져도 알아볼 수 있어요</strong><br>전차에 앉은 그림에서는 빨강과 검정 체크무늬 목도리가 작아도 무늬가 또렷해요. 가까이 잡은 장면을 작은 전차 좌석 칸으로 확장해 그렸어요. 목도리 무늬와 창밖을 옆으로 바라보는 자세를 살려서, 시점을 바꿔도 같은 사람인 걸 알아볼 수 있어요.</td>
    <td valign="top" width="50%"><img src="./assets/examples/sample-09.png" alt="잘린 가장자리 밖에 뜬 태양"><br><strong>잘린 가장자리 밖에 뜬 태양</strong><br>'Still Here'가 적힌 바닷가 풀밭 언덕 그림에서는 두툼한 베이지색 옆면이 풀밭 언덕과 만을 네모난 블록으로 잘라 보여 줘요. 주황빛 태양은 단면 밖에 둥실 떠 있어요. 금빛 반사가 바다의 단면을 따라 번져서, 떠 있는 태양과 바다를 딱 이어 줘요.</td>
  </tr>
</table>

**훔쳐 배우는 한 수:** 프롬프트에 '평면 받침대'라고 적으면 먼저 잘라낸 땅 조각을 만들 수 있어요. 그 위로 집과 사람이 솟아나면 가장자리가 깔끔해져요. 여기에 아이소메트릭 투영을 더하면 이런 모형을 만들 수 있어요.

그대로 가져다 쓰는 문장:

> 3D 아이소메트릭 미니어처 도해, 먼저 경계가 분명하게 잘린 평면 받침대를 만들고 그 위로 주인공과 적은 양의 주변 환경이 솟아나게 하기, 넓고 깨끗한 따뜻한 흰색 여백, 가장자리를 따라 간결한 제목과 짧은 문구 배치.

**이럴 때 쓰세요:** 방 구석, 전차 좌석, 산과 바다가 보이는 풀밭 언덕처럼 사람과 주변 환경이 조금 떨어져 보이는 사진에 잘 어울려요. 이런 장면은 블록 모양으로 잘라 담으면 보기 좋아요.

**이전 이름:** 밝은 대지 받침 축측 모형<br>**키워드:** 평면 받침대 · 아이소메트릭 매스 · 다이어그램 모형 · 밝은 색감 · 넓은 여백

### 쓰기 전에

Claude Code, Codex 같은 AI 에이전트용 Skill입니다. 사진 한 장을 주면 Panel 194의 원본 프롬프트대로 완성된 PNG를 그립니다.

- **만들 수 있는 것:** 위아래 비교(위 사진, 아래 디자인), 좌우 비교, 디자인만, 또는 휴대폰·태블릿·PC·워치 배경화면 세트. 여러 개를 함께 고를 수 있고 비율과 픽셀도 자유입니다.
- **이런 것은 아닙니다:** 필터도 템플릿도 아닙니다. 매번 사진에서 새로 그리며, 사진 한 장이 하나의 독립된 작업입니다.

## 세 단계로 시작하기

**1. 설치.** Claude Code, Codex 등 Skills를 지원하는 에이전트에서 쓸 수 있습니다:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-194 --skill xxd-panel-194
```

설치 후 에이전트 세션을 다시 시작하세요. 이 저장소를 `git clone`한 뒤 `~/.claude/skills/xxd-panel-194` 또는 `~/.codex/skills/xxd-panel-194`에 링크해도 됩니다.

**2. 에이전트가 이미지를 생성할 수 있는지 확인.** 이 Skill에는 자체 이미지 모델이 없고, 에이전트의 이미지 생성(GPT Image 2 권장)을 사용합니다.

- Codex는 내장 이미지 생성이 켜져 있으면 바로 쓸 수 있습니다.
- Claude Code처럼 내장 이미지 생성이 없는 에이전트는 OpenAI 호환 이미지 API가 필요합니다. 5분 정도면 됩니다: [이미지 생성 설정](#이미지-생성-설정).

잘 모르겠다면 그냥 써 보세요. 생성할 수 없으면 작업을 시작하기 전에 Skill이 멈추고 알려 줍니다.

**3. 사진을 보내고 한 문장으로 말하기:**

> xxd-panel-194으로 이 사진을 3:4 위아래 비교 포스터로 만들고 한국어 제목을 붙여 줘.

요청이 충분하면 바로 생성하고, 빠진 것(레이아웃, 비율, 글자)은 보통 한두 가지만 묻습니다. 결과 PNG는 `~/Desktop/xxd/xxd-panel-194/` 아래 새 폴더에 저장됩니다.

## 잘 맞는 사진

**잘 맞아요**

- 건물, 블록, 정원: 집 한 채, 광장, 안뜰, 강변 한 구간
- 공간 관계가 분명한 장면: 운동장, 부두, 계단, 다리
- 부피가 단순한 물건이나 탈것: 자동차, 배, 책장

**잘 맞지 않아요**

- 표정과 분위기가 핵심인 인물 클로즈업
- 뚜렷한 덩어리가 없는 주인공: 구름, 안개, 파도, 불꽃놀이
- 사실적인 렌더링, 복잡한 재질, 강한 명암, 게임 같은 3D, 칙칙한 레트로 색조를 원하는 경우

## 샘플

아래 이미지는 모두 이 Skill이 사진 한 장으로 만든 완성작입니다. 위아래 비교와 좌우 비교는 서로 다른 사진을 썼습니다.

### 위아래 비교: 위 사진, 아래 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 194"></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 194"></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 194"></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 194"></td>
  </tr>
</table>

### 좌우 비교: 왼쪽 사진, 오른쪽 디자인

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 194"></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 194"></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 194"></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 194"></td>
  </tr>
</table>

## 이렇게 말하면 됩니다

파라미터를 외울 필요 없이 그대로 말하세요:

| 원하는 것 | 이렇게 말하기 |
|---|---|
| 위아래 비교 | 3:4 위아래 비교로 만들어 줘 |
| 좌우 비교 | 16:9 좌우 비교, 왼쪽에 사진 |
| 디자인만 | 사진 없이 디자인만, 9:16 세로 |
| 배경화면 세트 | 휴대폰, 태블릿, PC, 워치 배경화면을 통일된 세트로 |
| 여러 비율 | 같은 사진으로 1:1, 3:4, 16:9 한 장씩 |
| 내 글자 그대로 | 제목은 「바람이 지나가는 곳」, 한 글자도 바꾸지 마 |
| 글자 없음 | 글자는 하나도 넣지 마 |
| 글자 언어 | 글자는 일본어로 |
| 폴더 전체 | 이 폴더의 사진을 전부 위아래 비교로 |
| 지난번과 같이 | 지난번 설정 그대로 |

명령줄이 편하다면 파라미터가 위와 일대일로 대응합니다:

```text
/xxd-panel-194 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ko-KR
/xxd-panel-194 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-194 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

전체 파라미터는 [파라미터 목록](#파라미터-목록)에 있습니다.

## 자주 묻는 질문

**원본 사진이 꼭 들어가나요?** 아니요. "디자인만"이나 배경화면을 고르면 화면 전체가 디자인입니다.

**글자는 누가 쓰나요?** 기본적으로 이미지 모델이 사진을 보고 쓰고, 여러분은 언어만 고릅니다. 직접 쓴 글자를 주면 한 글자도 바꾸지 않고, 글자 없이도 만들 수 있습니다. 사실처럼 보이는 정보(지명, 날짜, 숫자)는 여러분이 준 것이나 사진에 보이는 것만 쓰고 지어내지 않습니다.

**마음에 들지 않으면요?** "한 장 더"라고 하세요. 이전 결과를 고치는 대신 원본 사진에서 다시 그리므로 매번 결과가 다릅니다.

**여러 장을 한꺼번에 하면 섞이지 않나요?** 섞이지 않습니다. 사진마다 따로 생성하고 다른 사진의 색, 글자, 구도를 빌리지 않습니다. 설정은 한 번만 묻습니다.

**제 사진은 어디로 가나요?** 에이전트가 쓰는 이미지 모델로만 갑니다. Skill은 다른 곳에 올리지 않고 접속 주소나 키도 표시하지 않습니다.

**다른 Panel과는 어떤 관계인가요?** XXD Panel은 번호마다 스타일이 하나씩인 독립된 모음입니다. 마음에 드는 것만 설치해도 됩니다. 사진에 맞는 스타일을 AI가 추천하게 하거나 여러 개를 비교하려면 카탈로그 [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all)을 쓰세요.

## 원본 프롬프트

이 스타일은 샤오샤오둥이 쓴 [원본 프롬프트](references/original-prompt/zh-CN.md)(중국어)만으로 정해집니다. Skill은 여러분이 고른 레이아웃, 크기, 글자 설정을 뒤에 덧붙일 뿐, 요약하거나 번역하거나 고쳐 쓰지 않습니다.

참고 번역(읽기용이며 이미지 생성에는 쓰지 않음): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 이미지 생성 설정

`gpt-image-2`(또는 호환 모델)를 제공하는 OpenAI 호환 API와 그 API 키가 필요합니다. 아래 방법은 별도 설정을 만들어 Codex 자체 설정에는 영향을 주지 않습니다:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # 또는 호환 엔드포인트
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc 또는 ~/.bashrc에 넣어 에이전트도 읽을 수 있게
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=내-키' >> ~/.zshrc
```

터미널과 에이전트를 다시 연 뒤, 이 Skill 폴더에서 한 번 확인하세요:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true`가 나오면 성공입니다. 사용 가능 여부만 보여 주고 주소나 키는 출력하지 않습니다. Codex가 이미 호환 API로 이미지를 만들고 있다면 이 단계는 필요 없습니다.

## 파라미터 목록

| 파라미터 | 값 |
|---|---|
| `--mode` | `top-bottom` 위아래 비교 · `left-right` 좌우 비교 · `design-only` 디자인만 · `wallpaper-pack` 4종 배경화면; 여러 개 선택 가능 |
| `--size` | `auto` 추천 · `source` 사진 비율 · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · 정확한 픽셀(예 `2160x3840`); 여러 개 선택 가능 |
| `--text` | `prompt` 사진을 보고 작성 · `exact` 내 글자 그대로(`--copy "…"`와 함께) · `none` 글자 없음 |
| `--locale` | 글자 언어. 예: `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 통일된 세트 · `independent` 네 장 각각 독립 |
| `--wallpaper-size` | 기기별 픽셀. 예: `phone=1440x3200,desktop=3840x2160` |
| `--out` | 출력 루트 변경(기본 `~/Desktop/xxd/xxd-panel-194/`) |
| `--prefs` | `last` 지난번 그대로 · `edit` 지난번에서 수정 · `new` 새로 고르기 · `off` 이번엔 기억 안 함 · `clear` 기록 삭제 |

- 값이 모두 있으면 묻지 않고, 빠진 것만 묻습니다. `photo.jpg` 대신 폴더를 주면 일괄 처리합니다.
- 조합은 한 장씩 생성합니다. 모드 2개 × 크기 3개 = 6장이며, 잘라 낸 것이 아니라 캔버스마다 구도를 새로 잡습니다.
- 비교 이미지는 정확히 50:50입니다. 보통 모델은 디자인 쪽만 그리고 스크립트가 원본 사진을 그대로 옆에 붙이므로, 경계는 가운데이고 사진은 바뀌지 않습니다.
- 파일 이름은 `source-001-street-top-bottom-3x4-1152x1536.png` 형식이며 모두 작업 폴더 하나에 평평하게 저장됩니다.
- 레이아웃, 크기, 글자 방식과 언어만 기억하고 사진, 문구, 키는 저장하지 않습니다.

<!-- xxd-readme-ads:start -->
## XXD 소개

XXD는 Xiaoxiaodong 브랜드 이름의 약자입니다. 이 프로젝트는 [@xiaoxiaodong01](https://x.com/xiaoxiaodong01)이 만들고 관리합니다.

## Xiaoxiaodong 멀티플랫폼 멤버십 · CNY 699/년

> **광고 안내:** 아래 QR 코드와 멤버십·유료 서비스 링크는 XXD의 홍보 정보입니다. 스캔이나 구매는 선택 사항이며 이 프로젝트 이용에는 영향을 주지 않습니다.

연간 멤버십 하나로 **Knowledge Planet + XXD 회원 프롬프트 라이브러리 + 모든 General Skills 멤버십**을 함께 이용할 수 있습니다. 각각 따로 구매할 필요가 없습니다.

<!-- xxd-panel-command-system:start -->

### Skills가 함께 작동하는 방식

| 등급 | 포함 내용 | 역할 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 사용 가능한 번호형 Skills를 찾고, 이미지·주제·용도에 맞춰 추천하며, 여러 스타일과 일괄 작업을 정리합니다. |
| **Soldier** | `xxd-panel-NNN` | 각 번호가 고유한 원본 프롬프트와 미학에 따라 General이 배정한 구체적인 작업을 완성합니다. |

<!-- xxd-panel-command-system:end -->

### 회원 혜택

1. **WeChat 일대일 AI 학습·프로젝트 상담**
   아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 AI 학습, 도구, 실제 프로젝트를 일대일로 상담하고 실용적인 답변과 안내를 받을 수 있습니다. 대표적인 질문은 회원 자료로 정리됩니다.
2. **계속 업데이트되는 회원 프롬프트 라이브러리**
   [XXD 회원 프롬프트 라이브러리](https://vip.xiaoxiaodong.ai/)에는 현재 약 14만 개의 프롬프트가 있으며, 계속 정리하고 확장합니다.
3. **모든 General Skills와 사용 지원**
   하나의 멤버십으로 모든 General Skills를 이용하고, 사용 중 도움이 필요할 때 안내와 Q&A를 받을 수 있습니다.
4. **필요성이 높은 요청을 우선 검토**
   회원이 제안한 수요가 높고 꼭 필요한 프롬프트와 Skills는 우선 검토하고 개발합니다.

### 가입 방법

- [회원 웹사이트에서 직접 가입](https://vip.xiaoxiaodong.ai/)할 수 있습니다.
- 또는 아래 QR 코드로 Xiaoxiaodong의 WeChat을 추가해 일대일 가입 지원을 받을 수 있습니다.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodong 연락처" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## 라이선스

**비상업적 이용은 무료이며, 상업적 이용은 별도 허가가 필요합니다.** 이 프로젝트(Skill, 원본 프롬프트, 스크립트, 문서)는 [PolyForm Noncommercial 1.0.0](LICENSE)을 따릅니다. 소스는 공개되어 있지만 OSI가 정의한 오픈 소스는 아닙니다.

- **무료:** 개인 학습과 취미 창작, 내 사진으로 만든 이미지를 보관하거나 개인 계정에 공유하는 것(광고, 협찬, 상품 홍보 제외), LICENSE를 함께 제공하는 비상업적 수정과 재배포.
- **개인의 상업적 이용은 허가 필요:** 의뢰받은 유료 작업, 광고·상품 홍보 콘텐츠, 소량 굿즈 판매, 유료 강의나 커뮤니티. 대체로 협의할 수 있으며 작성자의 서면 확인을 기준으로 합니다.
- **기관 이용은 계약 필수:** 회사, 스튜디오, MCN, 브랜드 등의 모든 상업적 이용(내부 이용 포함)과 앱, 웹사이트, SaaS, API로의 통합.
- **허가하지 않음:** Skill, 프롬프트, 샘플의 재판매, 이름 변경, 재포장 배포.
- Xiaoxiaodong 멤버십에는 상업 라이선스가 포함되지 않습니다. 샘플의 원본 사진은 각 촬영자에게 권리가 있으며 효과를 보여 주기 위해서만 싣습니다.

신청하려면 Xiaoxiaodong의 WeChat을 추가하고 "상업 라이선스"라고 적어 주세요. 전체 조건과 QR 코드는 [상업 라이선스 안내](COMMERCIAL.md)(중국어·영어)에 있습니다.
