# 🧯 Troubleshooting

자주 막히는 문제와 해결 방법입니다. 여기 없는 문제는 [Issue](https://github.com/hwsseo/ossproject/issues/new/choose)로 남겨 주세요.

> 📍 [[Home]] › Troubleshooting · 설치부터 다시: [[Getting Started]] · 규칙 확인: [[Development Guide]]

## ❓ `ModuleNotFoundError: No module named 'server'`
**원인**: 저장소 최상위가 아닌 곳에서 pytest를 실행함.
**해결**: `cd ossproject`로 최상위 폴더에 간 뒤 `python -m pytest -q`로 실행합니다. (`python -m`을 붙이면 현재 폴더가 경로에 포함됩니다.)

## ❓ `pytest: command not found`
**해결**: `python -m pip install pytest` 후 `python -m pytest`로 실행합니다.

## ❓ `git push` 시 `rejected (non-fast-forward)`
**원인**: 원격 브랜치에 내 로컬에 없는 커밋이 있음.
**해결**:
```bash
git pull --rebase origin <브랜치명>
git push
```

## ❓ `main`에 직접 커밋해 버렸어요
```bash
git switch -c feat/my-work      # 지금 상태로 새 브랜치 만들기
git switch main
git reset --hard origin/main    # main을 원격 상태로 되돌리기
```
그다음 `feat/my-work` 브랜치로 PR을 올립니다. 규칙은 [[Development Guide]] 참고.

## ❓ 커밋 메시지를 잘못 썼어요 (아직 push 전)
```bash
git commit --amend -m "fix(safety): 올바른 메시지"
```

## ❓ AI 응답이 안 오고 기본 응답만 나와요
**원인**: Gemini API 키가 없거나 무료 한도 초과 → 서버가 Fallback 응답을 보냄 (정상 동작).
**해결**: 서버 환경 변수 `GEMINI_API_KEY`가 설정되어 있는지 확인합니다. 키는 절대 커밋하지 마세요.
