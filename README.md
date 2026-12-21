# G-TELP Level 2 집중 스터디 (Grill-me 모드)

지텔프(G-TELP Level 2)를 **대충 감으로 풀지 않고, 모르는 개념을 끝까지 파고들어(Grill-me) 실전 문제로 검증**하기 위한 학습 프로젝트입니다.

---

## 파일 구성

| 파일 | 용도 |
|---|---|
| `AGENTS.md` | 로컬 AI 에이전트(Antigravity, Claude Code 등)로 이 폴더를 열었을 때 자동 적용되는 튜터 규칙 |
| `prompt-grill-me.md` | Gemini 웹/앱(Gem)에서 바로 복사해 쓰는 프롬프트 모음 |
| `curriculum.md` | 6일 초단기 커리큘럼, 하루 시간 배분표 & 통과 체크리스트 |
| `exam-patterns.md` | 출제 비중, 단골 함정 시그널, 독해·청해 실전 전략 리서치 |
| `grammar-cheatsheet.md` | 지텔프 문법 6대 핵심 공식 요약 (AI 튜터 기준서 겸용) |
| `vocab-daily.md` | 6일 지텔프 최빈출 동의어 단어장 (하루 15쌍, 총 90쌍) |
| `weakness-log.md` | 틀린 유형·약점 누적 오답노트 |

---

## 시작하는 법 (둘 중 편한 방식 선택)

### 방법 A: Gemini 웹/앱 (Gem)으로 공부하기 (가장 쉬움)
1. Gemini에서 **새 Gem 만들기**를 누릅니다.
2. **지침(Instructions)**에 `prompt-grill-me.md`의 **2번 프롬프트**를 그대로 붙여넣습니다.
3. **지식(Knowledge)**에 `curriculum.md`, `exam-patterns.md`, `grammar-cheatsheet.md`, `vocab-daily.md` 파일을 업로드합니다.
4. 매일 Gem에 들어가서 아래처럼 말하며 시작합니다:
   - `"오늘 Day 1 시작하자"`
   - `"어제 틀린 가정법부터 복습 퀴즈 내줘"`
   - (기출문제집 틀린 문제 사진을 올리며) `"정답 바로 알려주지 말고 Grill-me로 내가 왜 틀렸는지 찾아줘"`
5. 공부가 끝나면 `"오늘 끝"`이라고 말하고, Gemini가 정리해 준 오답 요약을 `weakness-log.md`에 기록합니다.

### 방법 B: 로컬 AI 에이전트로 공부하기 (오답노트 자동 관리)
1. 이 폴더(`gtelp-study`)를 AI 에이전트에서 엽니다.
2. `"내 수준 맞춰서 커리큘럼 조정해줘"` 또는 `"오늘 Day 1 시작"`이라고 입력합니다.
3. 세션이 끝나고 `"오늘 끝"`이라고 하면 AI가 `curriculum.md` 체크박스와 `weakness-log.md` 오답노트를 직접 업데이트합니다.
