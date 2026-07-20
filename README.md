# bookpagehtml

홈페이지에 `<iframe>`으로 임베드하는 **인터랙티브 HTML 위젯**을 GitHub Pages로 호스팅하는 저장소입니다.

- 공개 페이지: https://gongdolle.github.io/bookpagehtml/
- 각 HTML은 외부 의존성 없는 자기완결형 정적 페이지 → 파일 하나 = URL 하나.

> 📄 **저장소 운영 방법·배포 워크플로우·트러블슈팅은 [HANDOVER.md](HANDOVER.md)(인수인계서)를 참고하세요.**

## 현재 페이지

| 파일 | 설명 | URL |
|------|------|-----|
| `index.html` | 루트 페이지 (현재 `msd_simulator.html` 복사본) | https://gongdolle.github.io/bookpagehtml/ |
| `msd_simulator.html` | 스프링-질량-댐퍼 시뮬레이터 (세로형, ζ·ωn 직접 조절) | `.../msd_simulator.html` |
| `msd_horizontal.html` | 스프링-질량-댐퍼 시뮬레이터 (가로형, m·b·k 조절) | `.../msd_horizontal.html` |

### msd_horizontal.html 쿼리 파라미터

- `m`(0.3~4), `b`(0~6), `k`(0.3~8) : 질량/감쇠/스프링 계수
- `mode=free|step` : 당겼다 놓기 / 계단 입력
- `embed=1`, `controls=0` : 헤더/컨트롤 숨김

예: `msd_horizontal.html?m=1&b=0.6&k=4&mode=step&embed=1`

## msd_simulator.html 쿼리 파라미터

- `zeta` : 감쇠비 (0~2)
- `wn`   : 고유진동수 (0.5~3)
- `embed=1`     : 헤더 숨김(임베드용)
- `controls=0`  : 슬라이더/버튼 숨김

예: `?zeta=0.3&wn=2.0&embed=1`

## 수정 & 배포

```bash
git add .
git commit -m "메시지"
git push
# 1~2분 뒤 Pages에 자동 반영
```
