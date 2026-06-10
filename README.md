# Git & GitHub 실습

이 프로젝트는 Git과 GitHub 사용법을 익히기 위한 실습 공간입니다.

파일은 `README.md`만 사용합니다.

## 프로젝트 목표

- Git의 기본 워크플로우(add, commit, push, pull)를 직접 실습한다.
- 브랜치 전략(feature 브랜치, main/master 브랜치)을 이해하고 적용한다.
- GitHub의 Pull Request(PR) 기능을 활용한 코드 리뷰 프로세스를 경험한다.
- 커밋 메시지 컨벤션을 준수하는 습관을 형성한다.

## 실습 내용

### 1. 브랜치 관리

| 브랜치명 | 용도 |
|----------|------|
| `master` | 안정적인 메인 코드 |
| `feature/*` | 기능 개발 및 실습용 브랜치 |

### 2. 커밋 컨벤션

커밋 메시지는 다음 형식을 따릅니다:

```
<type>: <subject>
```

- `feat` — 새로운 기능 추가
- `fix` — 버그 수정
- `docs` — 문서 수정
- `refactor` — 코드 리팩토링
- `test` — 테스트 코드 추가/수정

### 3. PR 워크플로우

1. `feature/*` 브랜치를 생성한다.
2. 변경 사항을 커밋한다.
3. 원격 저장소에 push한다.
4. GitHub에서 `master` 브랜치로 Pull Request를 생성한다.
5. 코드 리뷰 후 머지한다.

## 참고 자료

- [Pro Git Book (한국어)](https://git-scm.com/book/ko/v2)
- [GitHub Docs](https://docs.github.com)
