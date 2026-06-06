# 머신러닝 기말 퀴즈 — Claude Code 프로젝트 키트

대학 강의 **"머신러닝의 이해"(9~14주차)** 기말 대비 **객관식 퀴즈 웹앱**을 Claude Code로 완성하기 위한 시작 키트입니다.
이미 **작동하는 프로토타입(`index.html`, 120문항)** 이 들어있고, Claude Code가 이걸 **수백 문제로 확장 + "다시 풀 때마다 새 문제" 기능**을 붙여 GitHub Pages로 배포할 수 있게 구성돼 있어요.

---

## 🚀 Claude Code로 시작하는 법

1. **Claude Code 설치** (이미 있으면 건너뛰기)
   - 공식 안내: <https://docs.claude.com/en/docs/claude-code> (설치 명령은 보통 `npm install -g @anthropic-ai/claude-code`)
2. 이 폴더(압축을 푼 `ml-quiz-builder/`)에서 **터미널을 열고** 아래를 실행:
   ```bash
   claude
   ```
3. 아래 **"시작 프롬프트"를 그대로 붙여넣기** 하세요. (Claude Code는 `CLAUDE.md`를 자동으로 읽습니다.)

### ✂️ 시작 프롬프트 (복붙용)

> 이 프로젝트의 `CLAUDE.md`를 먼저 끝까지 읽어줘.
> 그다음 `references/course_text/`의 강의 내용을 근거로 `data/questions.json`을 **주차별 40문제 이상**으로 새로 확장해줘(개념형·코드빈칸형·문법기능형을 섞고, 함정 보기와 한 줄 해설 포함, 중복 금지).
> 이어서 `index.html`을 명세대로 개선해줘: **`data/questions.json`을 fetch로 로드**, **회차마다 안 본 문제 우선 출제(로테이션)**, 보기 셔플, 클릭 즉시 채점·해설, 결과 화면(다시 풀기/틀린 문제만 다시).
> 끝나면 **로컬 미리보기 방법**과 **GitHub Pages 배포 방법**을 알려줘.

(원하면 "주차별 60문제로", "전범위 랜덤 모드도 추가" 처럼 더 요청해도 됩니다.)

---

## 📁 폴더 구조

```
ml-quiz-builder/
├── CLAUDE.md          ← Claude Code가 자동으로 읽는 작업 지시서 (핵심)
├── README.md          ← (이 파일)
├── .gitignore         ← references/ 를 공개 저장소에서 제외
├── index.html         ← 작동하는 퀴즈 프로토타입 (더블클릭으로 바로 실행)
├── data/
│   └── questions.json ← 문제 데이터 (주차별 50문제, 총 300)
└── references/        ← (비공개) 문제 생성용 원천. 공개 저장소에 올리지 마세요.
    ├── course_text/   ← 강의 슬라이드 추출 텍스트(주차별 .md) — 새 문제의 출처
    └── original_pdfs/ ← 원본 강의 파일
```

> **현재 상태**: 총 **300문항**(주차별 50문항), `data/questions.json`을 `fetch`로 불러옵니다.
> 회차마다 **안 풀어본 문제부터** 20문항을 출제하고(로테이션), **전범위 랜덤 모드**도 있습니다.
>
> ⚠️ 이제는 데이터를 `fetch`로 읽으므로 **더블클릭(file://)으로 열면 동작하지 않습니다**(CORS).
> 아래처럼 **로컬 서버**로 열어 주세요:
>
> ```bash
> # 프로젝트 폴더(ml-quiz-builder)에서
> python -m http.server 8000
> # 브라우저: http://localhost:8000/
> ```
>
> 출제 기록은 브라우저 `localStorage`에 저장됩니다. 홈 화면의 **"출제 기록 초기화"** 버튼으로 처음부터 다시 돌릴 수 있어요.

---

## 🌐 GitHub Pages 배포 (요약)

1. 새 저장소 만들고 이 프로젝트를 push (`references/`는 자동 제외됨).
2. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** 저장.
3. `https://<사용자명>.github.io/<저장소명>/` 에서 접속.

---

## ⚠️ 저작권 안내 (중요)

- `references/` 안의 **원본 강의 PDF와 추출 텍스트는 교수자의 자료**입니다. **공개 저장소에 올리지 마세요**(이미 `.gitignore` 처리됨).
- 공개·공유·판매하는 것은 **새로 만든 퀴즈 앱(코드 + questions.json)** 으로 한정하고, 문제는 슬라이드를 그대로 베끼지 말고 **개념 기반 original 문장**으로 작성하세요.

---

## 🔁 나중에 문제 더 늘리기

Claude Code에서:
> `references/course_text/`를 다시 참고해서 12~14주차 코드 빈칸 문제를 주차별 15개씩 추가해줘. 스키마와 디자인은 그대로 유지.

이런 식으로 언제든 같은 스키마로 `data/questions.json`에 문제를 덧붙일 수 있어요.
