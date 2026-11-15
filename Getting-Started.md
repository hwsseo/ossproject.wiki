# 🚀 Getting Started

마으미 저장소를 받아 **5분 안에 테스트까지 돌려 보는** 안내입니다.

> 📍 [[Home]] › Getting Started · 다음: [[Development Guide]]

## 1. 준비물

| 도구 | 버전 | 확인 명령 |
|---|---|---|
| Git | 2.30 이상 | `git --version` |
| Python | 3.10 이상 | `python --version` |
| (앱 개발 시) Flutter | 3.x | `flutter --version` |

## 2. 저장소 받기

```bash
git clone https://github.com/hwsseo/ossproject.git
cd ossproject
```

## 3. 의존성 설치 & 테스트 실행

```bash
python -m pip install pytest
python -m pytest -q
```

`8 passed`처럼 나오면 성공입니다. 🎉

## 4. 폴더 구조 한눈에 보기

```
ossproject/
├─ server/            # FastAPI 서버 코드
│  └─ safety/         # 위기 신호 감지 (기능 3)
├─ tests/             # pytest 테스트
├─ scripts/           # DORA·애자일 지표 수집 스크립트
├─ reports/ metrics/  # 자동 생성 보고서·지표
└─ .github/           # 워크플로우, 이슈·PR 템플릿, CODEOWNERS
```

## 5. 다음 단계
- 코드를 고치고 싶다면 → [[Development Guide]]
- 실행이 안 된다면 → [[Troubleshooting]]
