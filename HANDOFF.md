# 인계 메모: AI 기술 아카이브 저장소 4개

> **2026-12-22 변경**: 매일 수집을 GitHub Actions에서 Claude 예약 작업 "AI 저장소 4개 매일 수집"(혁신가 계정, 매일 오전 06:43·오후 16:43 시작)으로 옮김. Claude 토큰 등록은 이제 필요 없음. Actions 자동 일정은 끄고 수동 실행만 남김. 아래 실행 시각·토큰 설명은 이전 방식 기록.

- 작성일: 2026-12-18
- 인계 대상: Max2 계정
- 상태: 저장소 4개 생성·첫 커밋 완료. 매일 수집은 **GitHub Actions**로 돌도록 워크플로까지 넣어 둠. Claude 예약 작업은 쓰지 않음(기존 계정 예약 4개 삭제 완료).
- **남은 일은 아래 1, 2번 두 가지**: 토큰 등록과 웹페이지 켜기

## 저장소와 실행 시각 (서로 겹치지 않게 1시간 간격)

| 저장소 | 주제 | 매일 실행 (한국 시간) | cron (UTC) |
|---|---|---|---|
| [ai-core-tech](https://github.com/altarry-prog/ai-core-tech) | AI 핵심 기술 | 04:13 | `13 19 * * *` |
| [ai-library-public](https://github.com/altarry-prog/ai-library-public) | 도서관·공공 AI | 05:13 | `13 20 * * *` |
| [ai-game-culture](https://github.com/altarry-prog/ai-game-culture) | 게임·문화콘텐츠 AI | 06:13 | `13 21 * * *` |
| [ai-future](https://github.com/altarry-prog/ai-future) | AI 미래 전망 | 07:13 | `13 22 * * *` |

- 실행 제한 시간 45분이라 1시간 간격이면 앞 저장소 실행과 겹치지 않음
- GitHub 쪽에서는 겹쳐도 문제없지만(공개 저장소 무료, 동시 실행 가능), 4개가 같은 Claude 토큰을 쓰므로 사용량 한도가 몰리지 않게 나눔
- GitHub 예약 실행은 몇 분~수십 분 늦게 시작될 수 있음

## 남은 일

### 1. Claude 토큰 등록 (4개 저장소 모두)

1. Max2 계정으로 로그인된 컴퓨터 터미널에서 Claude Code 실행 후 `claude setup-token` → 나온 토큰 복사
2. 각 저장소 → **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `CLAUDE_CODE_OAUTH_TOKEN`
   - Secret: 복사한 토큰
3. (API 키를 쓰고 싶다면) `ANTHROPIC_API_KEY`로 등록하고, 워크플로 파일의 `claude_code_oauth_token` 줄을 `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}`로 바꿈. API 키는 사용량만큼 별도 과금

### 2. GitHub Pages 켜기 (4개 모두)

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, 폴더: **/ (root)** → Save

주소: `https://altarry-prog.github.io/<저장소이름>/`

### 3. 첫 실행 확인

- 각 저장소 **Actions** 탭 → "매일 자동 수집" → **Run workflow**로 바로 한 번 돌려 보기
- 성공하면 `news/2026/12/오늘날짜.md`가 생기고 커밋 메시지가 `daily: 날짜 소식 N건`
- 실패하면 대개 토큰 미등록(1번) 문제

## 작동 방식

```
GitHub 예약(cron) → 저장소 받기 → Claude(claude-code-action@v1)가 AGENTS.md 규칙대로
웹 검색·중복 거르기·목록 추가·소식 파일·문서·README 갱신 (월요일엔 주간 보고서)
→ 워크플로가 커밋·푸시 → Pages가 웹페이지 자동 갱신
```

- 수집 규칙은 각 저장소 `AGENTS.md`. 출처나 형식을 바꾸려면 이 파일만 고치면 됨
- 워크플로: `.github/workflows/daily-collect.yml`
- Claude는 파일만 고치고, 커밋·푸시는 워크플로가 함. `.github` 폴더는 Claude가 건드리지 못하게 막아 둠

## 각 저장소 구조

```
README.md              첫 화면 (최근 소식 <!-- LATEST --> 구역, 문서 목록, 주간 보고서 <!-- WEEKLY --> 구역)
AGENTS.md              매일 수집 규칙
HANDOFF.md             이 인계 메모
.github/workflows/     매일 자동 수집 워크플로
docs/                  주제별 정리 문서 + GLOSSARY.md
news/YYYY/MM/          매일 소식 (news/TEMPLATE.md 형식)
reports/weekly/        주간 보고서 (ISO 주차 YYYY-Www.md, 첫 보고서 2026-12-21 월)
data/items.jsonl       전체 소식 목록 (한 줄 한 건)
_config.yml            GitHub Pages 설정 (jekyll-theme-cayman)
LICENSE                정리 글 CC BY 4.0
```

## 참고

- 공개 저장소라 GitHub Actions 표준 실행기와 Pages는 무료
- 저장소에 60일 동안 활동이 없으면 GitHub가 예약 실행을 멈출 수 있음. 매일 커밋이 생기므로 정상 작동 중에는 해당 없음
