# 🛠️ Development Guide

마으미에서 **어떻게 개발하고 기여하는지** 정리한 문서입니다.

> 📍 [[Home]] › Development Guide · 이전: [[Getting Started]] · 막히면: [[Troubleshooting]]

## 1. 아키텍처

```
[Flutter 앱] ──HTTP──▶ [FastAPI 서버] ──▶ [Gemini API]
                          │
                          ├─ safety/  위기 감지 → 109·1577-0199 안내
                          └─ SQLite   감정 기록·주간 리포트
```

- API 키는 **서버에서만** 관리합니다 (GitHub Secrets / 환경 변수). 앱 코드에 넣지 않습니다.
- 메시지는 AI에 보내기 전에 `server.safety.detect_crisis()`를 먼저 거칩니다.

## 2. 브랜치 전략 — GitHub Flow

1. `main`은 항상 배포 가능한 상태
2. 기능마다 `feat/…`, `fix/…`, `docs/…` 브랜치 생성
3. PR → 리뷰 → Squash & Merge → 브랜치 삭제

```bash
git switch main && git pull
git switch -c feat/emotion-report
# 작업…
git add . && git commit -m "feat(report): 주간 감정 분포 계산 추가"
git push -u origin feat/emotion-report
```

## 3. 커밋 규칙 — Conventional Commits

| type | 언제 |
|---|---|
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `test` | 테스트 |
| `refactor` | 동작 변화 없는 구조 개선 |
| `chore` / `ci` | 설정·빌드·워크플로우 |

## 4. 코드 리뷰 태그

| 태그 | 의미 |
|---|---|
| `[MUST]` | 반드시 수정 (버그·보안·요구사항) |
| `[SHOULD]` | 권장 (가독성·테스트 보완) |
| `[NIT]` | 사소한 의견 |

자세한 내용은 [CONTRIBUTING.md](https://github.com/hwsseo/ossproject/blob/main/CONTRIBUTING.md)를 참고하세요.

## 5. 테스트 작성 규칙
- 위치: `tests/test_<모듈명>.py`
- 위기 감지 키워드를 추가하면 **감지되는 예 / 감지되면 안 되는 예**를 함께 추가합니다.
- PR 전 `python -m pytest -q`가 통과해야 합니다.
