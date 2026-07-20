# 인수인계서 — bookpagehtml

> 이 문서는 이 저장소를 처음 맡는 사람이 배경 설명 없이 바로 이어받을 수 있도록 작성되었습니다.

---

## 1. 이 저장소는 무엇을 하는 곳인가

**홈페이지에 `<iframe>`으로 끼워 넣는 인터랙티브 HTML 위젯을 호스팅하는 저장소**입니다.

- 각 HTML 파일은 외부 라이브러리·서버 없이 **혼자 돌아가는 정적(self-contained) 페이지**입니다.
- **GitHub Pages**로 무료 호스팅되며, 만들어진 URL을 홈페이지(책/블로그/문서)에 iframe으로 임베드해서 씁니다.
- 즉 이 저장소의 업무 = **"인터랙티브 데모 HTML을 만들어 → 여기 올려 → URL을 iframe으로 홈페이지에 붙인다."**

| 항목 | 값 |
|------|-----|
| 저장소 | https://github.com/gongdolle/bookpagehtml |
| 공개 페이지(Pages) | https://gongdolle.github.io/bookpagehtml/ |
| 호스팅 방식 | GitHub Pages (Deploy from branch: `main` / 폴더 `/root`) |
| 공개 여부 | **Public** (무료 계정은 Public이어야 Pages 사용 가능) |

---

## 2. 현재 구성

```
bookpagehtml/
├── index.html          ← 루트 URL(.../bookpagehtml/)로 열리는 페이지
├── msd_simulator.html  ← 스프링-질량-댐퍼(2차계) 시뮬레이터 본체
├── README.md
└── HANDOVER.md         ← (이 문서)
```

> ⚠️ **중요:** 현재 `index.html`은 `msd_simulator.html`의 **복사본**입니다.
> 한 개 페이지만 있을 땐 루트로 바로 열리게 하려고 복사해 둔 것입니다.
> 페이지가 여러 개가 되면 [5번](#5-페이지를-여러-개-운영할-때)을 참고해 `index.html`을 **목차(홈) 페이지**로 바꾸는 것을 권장합니다.

---

## 3. 파일 → URL 규칙

레포에 올린 파일 경로가 그대로 URL이 됩니다.

```
레포 안 경로                     →   공개 URL
──────────────────────────────────────────────────────────────
index.html                       →   https://gongdolle.github.io/bookpagehtml/
msd_simulator.html               →   .../bookpagehtml/msd_simulator.html
pid_control.html   (예시)        →   .../bookpagehtml/pid_control.html
ch2/bode_plot.html (예시)        →   .../bookpagehtml/ch2/bode_plot.html
```

**새 페이지 = HTML 파일 하나 추가 → commit → push.** 그게 전부입니다.

---

## 4. msd_simulator.html 사용법 (쿼리 파라미터 & iframe)

이 페이지는 URL 쿼리로 초기값과 표시 모드를 바꿀 수 있게 되어 있습니다.

| 파라미터 | 의미 | 범위 | 예시 |
|---------|------|------|------|
| `zeta` | 감쇠비 ζ | 0 ~ 2 | `zeta=0.3` |
| `wn` | 고유진동수 ωₙ | 0.5 ~ 3 | `wn=2.0` |
| `embed` | 헤더 숨김(임베드용) | `1` | `embed=1` |
| `controls` | 슬라이더·버튼 숨김(순수 데모) | `0` | `controls=0` |

**iframe 임베드 예시:**

```html
<!-- 인터랙티브 위젯 (헤더 숨김, 슬라이더 조작 가능) -->
<iframe
  src="https://gongdolle.github.io/bookpagehtml/?zeta=0.3&wn=1.0&embed=1"
  width="100%" height="640" style="border:0;" loading="lazy"
  title="스프링-질량-댐퍼 시뮬레이터"></iframe>

<!-- 순수 데모 (슬라이더도 숨김, 고정 프리셋) -->
<iframe
  src="https://gongdolle.github.io/bookpagehtml/?zeta=1&wn=1.5&embed=1&controls=0"
  width="100%" height="420" style="border:0;" loading="lazy"
  title="임계감쇠 데모"></iframe>
```

> 높이 기준: 헤더 포함 **740**, 위젯(embed=1) **640**, 데모(controls=0) **420** 정도면 안 잘립니다.
> 콘텐츠 최대폭은 860px이며 그보다 넓은 화면에선 가운데 정렬됩니다.

---

## 5. 페이지를 여러 개 운영할 때

저장소를 새로 만들 필요 **없습니다.** 같은 레포에 파일만 추가하세요.

권장 구조(책/문서용):

```
index.html          ← 목차(홈): 각 페이지로 가는 링크 모음
msd_simulator.html  ← 챕터 1
pid_control.html    ← 챕터 2
...
```

이렇게 하면 루트 주소가 "목차"가 되고, 거기서 각 데모로 이동합니다.
(지금은 index.html이 시뮬레이터 복사본이므로, 두 번째 페이지를 추가할 때 index.html을 목차로 교체하면 됩니다.)

---

## 6. 수정 & 배포 워크플로우

로컬 폴더: `c:\Users\youngjun.jang\Desktop\book`

HTML을 수정하거나 새 파일을 추가한 뒤:

```bash
cd "c:/Users/youngjun.jang/Desktop/book"
git add .
git commit -m "설명 메시지"
git push
```

- push 후 **1~2분** 이내 https://gongdolle.github.io/bookpagehtml/ 에 자동 반영됩니다.
- `index.html`이 특정 페이지의 복사본이라면, 원본을 수정한 뒤 **복사도 다시 해줘야** 루트에 반영됩니다:
  ```bash
  cp msd_simulator.html index.html   # index를 이 파일과 동일하게 유지할 때만
  ```

---

## 7. 최초 세팅 정보 (참고용)

이미 완료된 항목이라 다시 할 필요는 없지만, 환경 파악용으로 기록합니다.

- **git 신원(이 레포 로컬 설정):** `user.name = gongdolle`, `user.email = tyjk456789@gmail.com`
  - 전역이 아니라 이 레포에만 설정됨. 확인: `git config user.name`
- **원격:** `origin = https://github.com/gongdolle/bookpagehtml.git`
- **인증:** Windows **Git Credential Manager**(`manager`) 사용.
  push 시 최초 1회 GitHub 로그인 창(브라우저)이 뜰 수 있고, 이후 자격증명은 Windows에 저장됨.
- **Pages 활성화:** 레포 Settings → Pages → Source `Deploy from a branch` → `main` / `/root` → Save.

---

## 8. 트러블슈팅

| 증상 | 원인 / 해결 |
|------|-------------|
| push 했는데 화면이 그대로 | 배포 지연(1~2분) 또는 캐시. 브라우저 **강력 새로고침** `Ctrl+Shift+R`. |
| 루트 URL이 404 | Pages가 꺼졌거나 `index.html`이 없음. Settings → Pages 확인. |
| iframe이 안 뜸 | 임베드하는 플랫폼(티스토리/네이버블로그 등)이 iframe을 막는 경우가 있음. 해당 플랫폼의 HTML/iframe 허용 여부 확인. |
| `LF will be replaced by CRLF` 경고 | Windows 줄바꿈 관련 **무해한 경고**. 무시해도 됨. |
| 배지 등 특정 글자가 안 보임 | CSS 우선순위(specificity) 이슈일 수 있음. 예전에 감쇠유형 배지 글자가 회색으로 나온 적 있어 `.readout div span.regime { color:#fff }`로 고정함. |
| 페이지를 Private으로 바꾸고 싶음 | 무료 계정은 Public에서만 Pages 동작. Private + Pages는 GitHub Pro 이상 필요. |

---

## 9. 새 인터랙티브 HTML 만들 때 지켜야 할 원칙

- **자기완결형으로 작성**: 외부 CDN·스크립트·폰트·이미지 링크 없이 한 파일 안에 CSS/JS를 모두 포함. (Pages는 정적 호스팅이라 서버 로직이 없음)
- **쿼리 파라미터로 프리셋 지원**: 챕터마다 다른 설정으로 임베드할 수 있게 `?param=값` 형태를 지원하면 재사용성이 좋아짐. (msd_simulator.html의 `applyQuery()` 함수 참고)
- **임베드 모드 제공**: 헤더/컨트롤을 숨기는 `embed`, `controls` 같은 옵션을 두면 홈페이지에 깔끔하게 삽입 가능.
