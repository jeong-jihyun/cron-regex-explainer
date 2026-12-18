# 설계 요약 · 크론·정규식 한글 해설기 (PRJ-0471)

- 한 줄: 크론 표현식과 정규식을 한국어 문장으로 풀어 주고, 다음 실행 시각과 일치 결과를 바로 보여주는 개발 도구
- 사용자: 개발자, 운영 담당, 입문자
- 화면 흐름: 크론 해설 → 크론 만들기 → 정규식 → 예시 모음
- 범위 밖: Quartz 6~7칸 크론(초·연도) — 2차 범위, 다른 언어 정규식 방언 차이 전부, AI 자동 생성
- 강조색: `#7C3AED` (나머지는 회색 계열)

## 핵심 모듈
- `parseCron(expr)` → {fields[], errors[]} (범위·목록·간격(*/n) 파싱)
- `describeCron(fields)` → 한국어 문장 (요일·월 이름, '평일' 등 묶음 표현)
- `nextRuns(fields, from, tz, n)` → 시각 배열 (분 단위 탐색, 최대 1년)
- `tokenizeRegex(src)` → 조각 배열 (이스케이프·문자 집합·그룹 구분)
- `testRegex(src, flags, text)` → 일치 위치·그룹 (Worker + 500ms 제한)

## 데이터
- **History**: id, kind(cron|regex), expr, flags?, savedAt
- **Example**: kind, expr, title, note

## 위험
- 해설 문장이 어색하거나 틀림 → 규칙 기반 문장 생성 + 예시 100개 단위 시험
- 정규식 과부하(무한 되돌림)로 화면 멈춤 → Web Worker에서 실행하고 시간 제한
- 시간대 계산 오류 → Intl API로 KST 고정 계산, 경계 시각 시험

작성: 2026-12-18, 이미지 없이 문서·HTML만 포함.
