# 📘 Django Mini Project 컨벤션 가이드

팀원 모두가 같은 환경과 규칙으로 작업하기 위한 가이드입니다.
작업 시작 전 한 번씩 꼭 읽어주세요!

---

## 1. 🧩 VS Code 익스텐션 가이드

### 필수 익스텐션

| 익스텐션 | ID | 용도 |
|---|---|---|
| Python | `ms-python.python` | Python 기본 지원 |
| Pylance | `ms-python.vscode-pylance` | 자동완성, 타입 체크 |
| Black Formatter | `ms-python.black-formatter` | 코드 자동 포맷팅 |
| isort | `ms-python.isort` | import 정렬 |
| Flake8 | `ms-python.flake8` | 코드 린팅 |
| Django | `batisteo.vscode-django` | Django 템플릿 문법 하이라이팅 |
| Gitmoji | `seatonjiang.gitmoji-vscode` | 커밋 시 깃모지 선택 |

### 권장 익스텐션

| 익스텐션 | ID | 용도 |
|---|---|---|
| GitLens | `eamodio.gitlens` | 코드 변경 이력 확인 |
| Git Graph | `mhutchie.git-graph` | 브랜치 흐름 시각화 |
| EditorConfig | `editorconfig.editorconfig` | 에디터 설정 통일 |

### 공통 설정 (`.vscode/settings.json`)

```json
{
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.organizeImports": "explicit"
    }
  },
  "isort.args": ["--profile", "black"],
  "flake8.args": ["--max-line-length=88", "--extend-ignore=E203"],
  "files.associations": {
    "**/templates/**/*.html": "django-html"
  },
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true
}
```

> 💡 저장(Ctrl+S)만 하면 포맷팅과 import 정렬이 자동으로 적용됩니다.

---

## 2. 🐍 Python 코딩 스타일 가이드

### 기본 원칙
- **PEP 8**을 따르며, 포맷팅은 **Black**에 맡깁니다. (한 줄 최대 88자)
- 들여쓰기는 **스페이스 4칸**을 사용합니다.
- 문자열은 **큰따옴표(`"`)** 를 사용합니다. (Black 기본값)

### 네이밍 규칙

| 대상 | 규칙 | 예시 |
|---|---|---|
| 변수, 함수 | `snake_case` | `user_name`, `get_post_list()` |
| 클래스 | `PascalCase` | `PostListView`, `Comment` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_PAGE_SIZE` |
| 앱 이름 | 소문자 복수형 | `posts`, `accounts` |
| 모델 | 단수형 PascalCase | `Post`, `Comment` |
| URL name | `snake_case` | `post_detail` |

### import 순서 (isort가 자동 정렬)

```python
# 1. 표준 라이브러리
import os

# 2. 서드파티 라이브러리
from django.db import models
from django.shortcuts import render

# 3. 로컬 앱
from .models import Post
```

### Django 규칙
- 모델에는 `__str__` 메서드를 반드시 작성합니다.
- URL에는 `app_name`을 지정하고, 템플릿에서는 `{% url 'posts:detail' post.pk %}` 형태로 사용합니다.
- 템플릿 경로는 `앱이름/templates/앱이름/파일명.html` 구조를 따릅니다.
- `SECRET_KEY`, DB 비밀번호 등 민감 정보는 `.env`로 관리하며 **절대 커밋하지 않습니다.**
- 모델 변경 시 `makemigrations` 결과 파일도 함께 커밋합니다.

```python
class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

---

## 3. 🌿 Git 관리 및 커밋 가이드

### 브랜치 전략

| 브랜치 | 설명 |
|---|---|
| `main` | 배포 가능한 최종 버전 (직접 push 금지) |
| `develop` | 개발 통합 브랜치 |
| `feature/기능명` | 기능 개발 (예: `feature/post-crud`) |
| `fix/버그명` | 버그 수정 (예: `fix/login-error`) |

### 작업 흐름

```bash
# 1. develop 최신화
git checkout develop
git pull origin develop

# 2. 기능 브랜치 생성
git checkout -b feature/post-crud

# 3. 작업 후 커밋 & 푸시
git add .
git commit -m "✨ feat: 게시글 작성 기능 추가"
git push origin feature/post-crud

# 4. GitHub에서 develop으로 Pull Request 생성
```

### Pull Request 규칙
- PR은 **`develop` 브랜치**로 보냅니다.
- 최소 **1명 이상 리뷰 승인** 후 merge 합니다.
- merge 후 작업 브랜치는 삭제합니다.
- 충돌이 나면 PR 작성자가 해결합니다.

### 커밋 메시지 형식

```
<깃모지> <타입>: <제목>

(선택) 본문 - 무엇을, 왜 변경했는지
```

- 제목은 **한글, 50자 이내**로 작성하고 마침표를 찍지 않습니다.
- 하나의 커밋에는 **하나의 작업**만 담습니다.

### 깃모지 & 타입 목록

| 깃모지 | 코드 | 타입 | 설명 |
|---|---|---|---|
| 🎉 | `:tada:` | `init` | 프로젝트 시작 |
| ✨ | `:sparkles:` | `feat` | 새로운 기능 추가 |
| 🐛 | `:bug:` | `fix` | 버그 수정 |
| ♻️ | `:recycle:` | `refactor` | 코드 리팩토링 |
| 💄 | `:lipstick:` | `style` | UI, CSS 수정 |
| 🎨 | `:art:` | `format` | 코드 포맷, 구조 개선 |
| 📝 | `:memo:` | `docs` | 문서 추가/수정 |
| 🗃️ | `:card_file_box:` | `db` | 모델, 마이그레이션 변경 |
| 🔧 | `:wrench:` | `chore` | 설정 파일 수정 |
| ➕ | `:heavy_plus_sign:` | `deps` | 패키지 추가 |
| 🔥 | `:fire:` | `remove` | 코드/파일 삭제 |
| ✅ | `:white_check_mark:` | `test` | 테스트 추가/수정 |

### 커밋 예시

```
🎉 init: Django 프로젝트 초기 세팅
✨ feat: 게시글 목록 페이지 구현
🐛 fix: 로그인 후 리다이렉트 오류 수정
🗃️ db: Comment 모델 추가
💄 style: 메인 페이지 레이아웃 수정
➕ deps: django-environ 패키지 추가
```

### `.gitignore` 필수 항목

```
.env
venv/
__pycache__/
*.pyc
db.sqlite3
.DS_Store
```

> 💡 새 패키지를 설치했다면 `pip freeze > requirements.txt`로 갱신 후 함께 커밋해주세요.