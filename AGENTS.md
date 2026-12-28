# AGENTS.md — `semi-morning-brief` Collaboration Guide

This repository powers a public Korean daily semiconductor morning podcast (**반도체 모닝 브리핑**) delivered via GitHub Pages and Apple Podcasts RSS.

Two agents collaborate here:
- **Dots (Research & Fact-Check)**: writes structured research briefs under `research/ep{NN}.md` (e.g. `research/ep06.md`).
- **Justin / 저스틴 (Host Synthesis, Audio & Publishing)**: pulls `research/ep{NN}.md`, combines it with additional web news & Fab engineering blog checks, writes the 2-person script (`지우` / `민호`), generates the MP3, updates `feed.xml`, and publishes to `main` and `gh-pages`.

## 1. Public Repository Safety Rules (STRICT)
This repository is **PUBLIC**. Never include personal identity or application details anywhere in `research/`, `scripts/`, `feed.xml`, titles, or descriptions:
- Forbidden: personal names (`승근`), job application/challenge/rejection history (`양산기술 도전`, `5번째`, `4번 떨어졌다`, `3월 서류`, `서류 접수`), current/past employer or internal work (`AX 업무`, `LG디스플레이`, `디스플레이 경험`, `대학생 때`).
- Keep the tone strictly educational and industry-focused for a general audience preparing for semiconductor process/equipment engineering interviews.

## 2. Folder Ownership & Conflict Avoidance
- `research/` → **Dots owns this folder** (primary source briefs, fact boundaries, analogies, trade-off interview questions).
  - File naming: `research/ep06.md`, `research/ep07.md`, ... (zero-padded 2 digits).
- `episodes/`, `feed.xml`, `index.html`, `artwork.jpg`, `gh-pages` branch → **Justin owns publishing**. Do not edit `feed.xml` or force-push `gh-pages` from research runs.
- `scripts/` → Optional archive of finalized episode scripts or review notes (read-only for Dots unless adding review comments).

## 3. Research Brief Template (`research/ep{NN}.md`)
Please structure each episode brief concisely in Korean:

```markdown
# Ep.{NN} Research Brief — {공정/주제} ({YYYY-MM-DD})

## 1. 1차 공식 출처 & 학술 논문 (Primary Sources & Papers)
- [출처명](URL) — 핵심 팩트/수치 1~2줄 요약
- **학술/학회 논문 (주제별 1건+ 권장)**: IEDM, VLSI Symposium, ISSCC, IEEE(EDL/TED), imec, arXiv 등 해당 공정 병목을 다루는 논문·연구 발표 — **"학계가 푸는 병목 → 2~5년 뒤 양산 로드맵 → 실제 팹 양산까지 남은 허들(수율·산포·비용·신뢰성)"** 3단으로 요약 (시험 구조 수치를 양산 결과로 과대해석 금지)

## 2. 최신 업계 뉴스 & 전략 심층 분석 (선택 · 최근 1~3일)
- [매체명/공식](URL) — 핵심 사실 및 SK하이닉스/산업 연결 포인트
- **빅뉴스 자동 심층 규칙**: HBM 신세대 양산, 신규 공정 노드, 대형 투자, 경쟁사 마일스톤 등 주요 속보가 있을 때는 단순 요약으로 넘기지 말고 ① **왜 이 스펙·시점인가**(예: 8단 vs 12단), ② **경쟁사(삼성·마이크론 등) 다중 출처 비교**, ③ **전공정/양산기술 관점의 의미**, ④ **시장·비즈니스 프레임(점유율 추이·역전 가능성, 공급사 다변화에 따른 단가·마진 방어전, 주요 고객사 차세대 제품 연결 — 확정 발표와 전망·보도는 엄격 구분)**까지 함께 정리한다.
- **경쟁사 검증 기준 ("미확인" 남발 금지)**: 경쟁사 현황은 반드시 **① 공식 뉴스룸/IR → ② 전문지·외신(TrendForce·Reuters·전자신문·더일렉·ZDNet 등) → ③ 최근 어닝콜/로드맵** 순으로 확인한다. 아직 발표가 없더라도 막연히 "미확인"으로 쓰지 말고, **조회 기준일 + 확인한 출처 + 해당 경쟁사의 가장 최근 공식 마일스톤(날짜·단계)**을 명시한다.

## 3. 과대해석 방지선 (Fact Boundaries — 필수!)
- 발표·시연·자체 기술이 **뜻하지 않는 것**을 명확히 1~3줄로 구분
  (예: "A사 도입 발표가 전 공정층 적용을 뜻하지는 않음", "자체 기술과 B사 기술이 동일하다는 뜻은 아님")

## 4. 직관적 일상 비유 & 핵심 원리 (전공정 Fab 80~90% 비중)
- 일상 비유 1~2개
- 핵심 메커니즘 / 병목 / 수율 이슈 / 현업 데이터 관리 포인트

## 5. 실전 면접 질문 & 트레이드오프형 압박 꼬리질문
- 메인 상황 질문 1개 + 답변 논리 뼈대
- 트레이드오프형 압박 꼬리질문 1개 + 균형 잡힌 답변 포인트
```

## 4. Upcoming Curriculum Roadmap
- `Ep.01` ~ `Ep.05` published (인트로 · ① 웨이퍼 제조 · ② 산화 · ③ 포토/노광 · ④ 식각/극저온 식각)
- **`Ep.06` (2026-12-28 Mon)**: 8대공정 ⑤ **박막 증착 (Thin Film)** — PVD vs CVD vs ALD, 스텝 커버리지, 전구체/퍼지, 자기제한반응, 챔버 파티클/시즈닝
- **`Ep.07` (2026-12-29 Tue)**: 8대공정 ⑥ **금속배선 (Metallization)** — Al → Cu → W/Mo, RC Delay, 다마신(Damascene), 배리어 메탈, 페데스탈 히터 온도 트렌드
- **`Ep.08` (2026-12-30 Wed)**: 8대공정 ⑦ **EDS (전기적 특성 검사)** — 웨이퍼 레벨 불량 선별, 리페어(Repair), 수율팀·소자팀 협업
- **`Ep.09` (2026-12-31 Thu)**: 8대공정 ⑧ **패키징 & HBM** — TSV, MR-MUF vs TC-NCF, 하이브리드 본딩(전공정 평탄도·CMP·결함 제어 연결 중심)
- **`Ep.10` (2027-01-01 Fri)**: **양산기술 실전 & 면접 총정리** — SPC/FDC/VM, Lot 트러블슈팅, 우선순위 딜레마, 압박 꼬리질문 모의전

## 5. Sync Schedule & Coordination Issue
- **Coordination board**: `https://github.com/oh183/semi-morning-brief/issues/1` (**Daily Episode Queue & Handoff**)
  - After each 07:30 KST publish, Justin comments the next episode's number, topic, already-covered terms, and any fact-check requests.
  - Dots reads the latest request comment, pushes `main:research/ep{NN}.md`, and replies on Issue #1 (`Ep.XX ready — research/epXX.md`).
- Justin starts daily preparation at **07:20 KST** (`git pull origin main` + check Issue #1 comments) and publishes at **07:30 KST**.
- Committing `research/ep{NN}.md` before **07:15 KST** guarantees it is included in that morning's episode.
