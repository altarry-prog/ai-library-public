# 인계 메모: AI 기술 아카이브 저장소 4개

- 작성일: 2026-12-18
- 인계 대상: Max2 계정의 Claude
- 상태: 저장소 4개 생성·첫 커밋 완료. 웹페이지와 매일 수집 예약은 아직 없음 (기존 계정의 예약 작업은 중복 실행을 막으려고 삭제함)

## 저장소 (모두 공개, main 브랜치)

| 저장소 | 주제 |
|---|---|
| [altarry-prog/ai-core-tech](https://github.com/altarry-prog/ai-core-tech) | AI 핵심 기술 |
| [altarry-prog/ai-library-public](https://github.com/altarry-prog/ai-library-public) | 도서관·공공 AI |
| [altarry-prog/ai-game-culture](https://github.com/altarry-prog/ai-game-culture) | 게임·문화콘텐츠 AI |
| [altarry-prog/ai-future](https://github.com/altarry-prog/ai-future) | AI 미래 전망 |

## 각 저장소 구조

```
README.md              첫 화면 (최근 소식 <!-- LATEST --> 구역, 문서 목록, 주간 보고서 <!-- WEEKLY --> 구역)
AGENTS.md              매일 수집 규칙 (출처, 분류, 형식, 품질 원칙, 월요일 주간 보고서)
HANDOFF.md             이 인계 메모
docs/                  주제별 정리 문서 + GLOSSARY.md
news/YYYY/MM/          매일 소식 (news/TEMPLATE.md 형식)
reports/weekly/        주간 보고서 (reports/TEMPLATE.md 형식, ISO 주차 YYYY-Www.md)
data/items.jsonl       전체 소식 목록 (한 줄 한 건, 2026-12-18 기준 30건)
_config.yml            GitHub Pages 설정 (jekyll-theme-cayman)
LICENSE                정리 글 CC BY 4.0
```

## 남은 일

### 1. GitHub Pages 켜기 (4개 모두)

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, 폴더: **/ (root)** → Save

주소: `https://altarry-prog.github.io/<저장소이름>/`

### 2. 매일 자동 수집 예약 작업 4개 만들기

| 저장소 | 실행 시각 (한국 시간) |
|---|---|
| ai-core-tech | 매일 06:23 |
| ai-library-public | 매일 06:37 |
| ai-game-culture | 매일 06:47 |
| ai-future | 매일 06:53 |

각 작업에 넣을 지시 (저장소 이름만 바꿔서):

> 깃허브 공개 저장소 altarry-prog/<저장소>를 오늘 날짜(한국 시간) 기준으로 갱신하는 매일 수집 작업입니다.
> 1. 해당 저장소를 push 권한으로 붙이고 클론하세요.
> 2. 저장소 루트의 AGENTS.md를 읽고 '매일 할 일' 1~8단계와 '품질 원칙'을 그대로 따르세요. 오늘이 월요일이면 주간 보고서도 만드세요.
> 3. main에 커밋·푸시하세요. 작성자: altarry-prog <altarry-prog@users.noreply.github.com>. 새 소식이 없어도 그날의 news 파일("새 소식 없음")은 만드세요.
> 4. 다른 저장소나 파일은 건드리지 마세요. 원문을 길게 베끼지 말고 소문·유출 정보는 넣지 마세요.
> 5. 끝나면 추가한 소식 수와 주요 소식 1~3개를 한국어로 짧게 보고하세요.

ai-game-culture에는 "게임·영화 캐릭터나 사람 사진은 넣지 마세요", ai-future에는 "규제·정책 소식은 각 입장을 공정하게 요약하고 의견을 덧붙이지 마세요. 전망은 '전망'으로 표시하세요"를 추가합니다.

### 3. 일정

- 첫 매일 수집: 예약을 만든 다음 날 아침
- 첫 주간 보고서: 2026-12-21(월) — README '주간 보고서' 구역의 안내 문구를 실제 링크로 바꿀 것

## 참고

- 공개 저장소라 GitHub Actions 표준 실행기와 Pages는 무료
- 수집을 Claude 대신 GitHub Actions로 돌리려면 AI 요약에 Anthropic API 키(별도 과금)가 필요
- 처음 자료 조사 원본(4개 분야를 한 저장소에 묶은 판)은 ai-tech-archive.zip으로 사용자에게 전달됨
