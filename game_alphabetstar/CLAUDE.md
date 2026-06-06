# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

만 3세 아이를 위한 알파벳 학습 게임. 밤하늘 배경에 알파벳이 적힌 별을 클릭해 정답을 맞히는 단일 파일 브라우저 게임.

- 외부 라이브러리·이미지 파일 없음 (Google Fonts CDN, Web Audio API, Web Speech API만 사용)
- `index.html` 한 파일로 완결 — 별도 빌드 없이 브라우저에서 바로 실행
- 보너스 GIF: `KakaoTalk_20260529_193028683.gif` (같은 디렉터리에 위치해야 함)

## Running the Project

```powershell
# Python
python -m http.server 8181

# Node
npx serve .
```

`http://localhost:8181/index.html` 로 접속. 또는 `index.html`을 브라우저에서 직접 열기.

## Architecture

`index.html` 단일 파일. 구조 순서:

1. **Google Fonts** — Fredoka One (별 안 알파벳용 아동 친화 폰트)
2. **CSS** — HUD, 힌트 버튼(floating 70px + pulse), flash 오버레이, 보너스 GIF 팝업, 일시정지/완주 오버레이
3. **HTML** — `<canvas>`, HUD 막대, 힌트 버튼, 각종 오버레이 div
4. **JS** — CONFIG → 상태 변수 → DOM refs → 게임 로직 → 오디오 → 드로잉 → 메인 루프

### CONFIG 객체

모든 매직 넘버는 파일 상단 `CONFIG`에 집중:

```js
CONFIG = {
  hudHeight, starRadiusOuter, starRadiusInner, hitRadius,
  margin, minDist, shakePx, shakeDuration,
  particleCount, confettiCount, fontFamily, starColor, starFill
}
```

### 게임 로직 흐름

```
shuffleQueue() → nextQuestion() → [별 4개 배치, 2초 후 TTS]
  클릭 판정 →
    정답: correctSound() + flashEffect() + spawnParticles()
          correctCount++
          % 5 == 0 → bonusEffect() (GIF + confetti + bonusSound())
          == 26    → celebrationScreen() (팡파레 + 3초 후 재시작)
    오답: wrongSound() + shakeUntil 설정 (450ms, ±15px, 3회 진동)
```

### 오디오 구조

- **TTS** (`questionSound`) — Web Speech API, `en-US`, rate 0.8
- **Web Audio** — 모든 효과음은 `ac.currentTime + 0.05` 버퍼 필수 (스케줄링 타이밍 이슈 방지)
  - `correctSound`: 523→659→784Hz 아르페지오
  - `wrongSound`: 220→180Hz 하강 사인파
  - `bonusSound`: 523→659→784→1047Hz 4음 상승
  - `fanfareSound`: C4→E4→G4→C5, sine+triangle 혼합

### Canvas 렌더링 레이어 (loop 내 순서)

1. `drawBackground` — 네이비 배경 + 흰 점 100개 twinkle
2. `drawStar` + `drawStarLetter` — 알파벳 별 (osc shakeUntil 진동 포함)
3. `particles` — 정답 폭발 파티클 (소형 5각별)
4. `confetti` — 보너스 샤워 (원형, 중력 0.3)
5. `drawCursor` — 별 모양 커서 (항상 최상단)

### 화면 크기 대응

- `W < 1280px` → 별 3개, 이상 → 별 4개 (`nextQuestion` 내부에서 동적 결정)
- `resize()` 시 bgStars 재생성, 별 배치는 현재 문제 유지

### z-index 계층

| 레이어 | z-index |
|---|---|
| canvas | 0 |
| HUD, 힌트 버튼 | 20 |
| 보너스 GIF | 25 |
| 일시정지 | 30 |
| flash 오버레이 | 35 |
| 완주 축하 | 40 |

## 디버그

콘솔에서 `skipToEnd()` 입력 → 25/26 상태로 점프. 정답 별 클릭 시 완주 화면 확인 가능.
