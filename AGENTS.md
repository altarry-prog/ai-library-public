# 수집 규칙 (AGENTS.md)

이 파일은 이 저장소를 매일 갱신하는 AI 수집기가 읽는 작업 규칙입니다. 사람이 고쳐도 됩니다.

## 저장소 주제

**도서관·공공 AI 아카이브** — 국내외 도서관과 공공기관의 AI 정책·도입 사례·연구를 매일 모아 정리합니다.

수집 범위: 국내외 도서관 AI 서비스·실험, 공공부문 AI 정책과 사업 공모, 도서관 데이터 개방(API·MCP), 문헌정보학 연구, AI 리터러시 교육

## 매일 할 일 (한국 시간 기준 날짜)

1. **수집**: 아래 '확인할 출처'와 웹 검색으로 지난 24~48시간의 새 소식을 찾는다. 오늘 날짜를 넣어 검색한다.
2. **중복 거르기**: `data/items.jsonl`의 url과 제목을 보고 이미 있는 소식은 뺀다. 같은 사건의 다른 기사는 출처를 합친다.
3. **목록 추가**: 새 소식마다 `data/items.jsonl`에 한 줄씩 추가한다.
   - 형식: `{"date":"YYYY-MM-DD","title":"한국어 제목","category":"분류","url":"원문 링크","source":"출처 이름","summary":"한국어 1~2문장","added":"수집한 날"}`
   - date는 원문 발표일, added는 수집한 날
   - 분류는 다음 중 하나: 국내도서관, 해외도서관, 공공정책, 공모사업, 데이터개방, 연구, 교육
4. **오늘의 소식 작성**: `news/YYYY/MM/YYYY-MM-DD.md`를 만든다. 형식은 `news/TEMPLATE.md`를 따른다. 새 소식이 없으면 "새 소식 없음"이라고 짧게 쓴다.
5. **정리 문서 갱신**: 중요한 소식(새 모델·정책·사례 등)은 `docs/` 안 맞는 문서의 표나 목록에 반영하고, 그 문서 맨 아래 '업데이트 기록'에 날짜를 적는다.
6. **README 갱신**: README의 '최근 소식' 구역(`<!-- LATEST:START -->`와 `<!-- LATEST:END -->` 사이)을 최근 7일 소식 최대 10개로 바꾼다. '마지막 갱신' 날짜도 바꾼다.
7. **월요일이면 주간 보고서**: `reports/weekly/YYYY-Www.md`(ISO 주차)를 `reports/TEMPLATE.md` 형식으로 만들고, README의 '주간 보고서' 목록에 링크를 추가한다.
8. **커밋·푸시**: 매일 수집은 Claude 예약 작업 "AI 저장소 4개 매일 수집"이 한다(2026-12-22부터). 수집기가 직접 `git pull --rebase origin main` 뒤 `daily: YYYY-MM-DD 소식 N건`(주간 보고서가 있으면 뒤에 ` + weekly YYYY-Www`)으로 커밋해 main에 push한다. 강제 푸시 금지. 깃허브 Actions로 수동 실행할 때는 워크플로가 커밋하므로 직접 하지 않는다.

### 하루 두 번 수집 (2026-12-22부터: 오전·오후)

- 오늘 `news/YYYY/MM/YYYY-MM-DD.md`가 이미 있으면 새로 쓰지 말고, 있던 소식은 그대로 둔 채 새 소식만 이어 붙인다(번호를 잇고 맨 위 건수를 합계로 고친다). "새 소식 없음"만 있던 파일이면 그 문구를 새 소식으로 바꾼다.
- 두 번째 수집에서 새 소식이 없으면 아무것도 바꾸지 않고 커밋도 하지 않는다.
- 월요일 주간 보고서는 오전에 만든다. 오후에는 오전에 못 만들었을 때만 만든다.
- 커밋 메시지의 N은 이번 회차에 새로 넣은 건수다.

## 품질 원칙

- 공식 발표(기업·기관 보도자료, 학술지)를 우선한다. 언론 보도는 출처를 밝힌다.
- 소문·유출·추측은 넣지 않는다. 전망은 "전망"이라고 표시한다.
- 원문 문장을 길게 베끼지 않는다. 요약은 자기 말로 1~2문장. 직접 인용은 15단어 미만, 출처당 한 번까지.
- 모든 항목에 날짜와 원문 링크를 붙인다.
- 숫자(점수·가격)는 원문 그대로, 기준 날짜와 함께 쓴다.
- 개인정보, 사람 사진은 넣지 않는다.

## 확인할 출처

- [국립중앙도서관 보도자료](https://www.nl.go.kr/NL/contents/N50603000000.do)
- [도서관 정보나루 공지](https://www.data4library.kr/)
- [국회도서관](https://www.nanet.go.kr/)
- [행정안전부 보도자료](https://www.mois.go.kr/)
- [과학기술정보통신부 보도자료](https://www.msit.go.kr/)
- [한국지능정보사회진흥원(NIA)](https://www.nia.or.kr/)
- [문화체육관광부 보도자료](https://www.mcst.go.kr/kor/s_notice/press/pressList.jsp)
- [정책브리핑](https://www.korea.kr/)
- [일본 NDL Current Awareness (해외 도서관 소식)](https://current.ndl.go.jp/)
- [OCLC 뉴스](https://www.oclc.org/en/news.html)
- [IFLA](https://www.ifla.org/news/)
- [Library of Congress The Signal](https://blogs.loc.gov/thesignal/)
- [KCI 문헌정보학 학술지](https://www.kci.go.kr/)

## 폴더 구조

```
README.md              첫 화면 (최근 소식, 문서 목록, 주간 보고서 목록)
AGENTS.md              이 수집 규칙
docs/                  주제별 정리 문서 (계속 다듬음)
news/YYYY/MM/          매일 소식
reports/weekly/        주간 보고서 (월요일)
data/items.jsonl       전체 소식 목록 (한 줄에 한 건)
_config.yml            웹페이지(GitHub Pages) 설정
```
