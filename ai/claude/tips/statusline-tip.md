# Claude Code 스테이터스 라인 커스터마이징

Claude Code의 하단 스테이터스 라인은 Python 스크립트로 완전히 커스터마이징할 수 있다.

## Claude에게 만들어 달라고 하기

직접 코드를 짜지 않아도 된다. Claude Code에서 `/statusline` 커맨드로 요청하면 스크립트 작성부터 `settings.json` 등록까지 한 번에 처리해준다.

```
/statusline 이모지를 사용해서 스테이터스 라인을 구현해줘. 파이썬으로 구현하고
각 항목마다 |을 사용해서 구분해줘. 표시할 내용은 현재시각, 사용모델, 프로젝트,
브랜치, 토큰 정보, 컨텍스트 정보
```

원하는 항목이나 스타일을 자연어로 설명하면 된다. 예를 들어:

```
/statusline 심플하게 모델명이랑 컨텍스트 사용률만 보여줘
```

```
/statusline 현재 시각을 12시간제로 바꿔줘
```

이미 스테이터스 라인이 설정되어 있어도 `/statusline`으로 수정 요청이 가능하다.

## 완성 예시

```
🕐 14:23:07 | 🤖 Claude Sonnet 4.6 | 📁 tech-notes | 🌿 master | 🔢 in:12.4K out:1.2K cache↑8.1K ↓4.2K | 📊 ████░░░░ 42% used / 58% left
```

## 설정 방법

### 1. Python 스크립트 작성

`~/.claude/statusline-command.py` 파일을 만든다.

스크립트는 **stdin으로 JSON 데이터를 받아서** stdout으로 한 줄을 출력하는 방식으로 동작한다.

```python
#!/usr/bin/env python3
import sys
import json
import subprocess
from datetime import datetime

def get_git_branch(cwd):
    try:
        result = subprocess.run(
            ["git", "-C", cwd, "branch", "--show-current", "--no-optional-locks"],
            capture_output=True, text=True, timeout=3
        )
        branch = result.stdout.strip()
        return branch if branch else None
    except Exception:
        return None

def format_number(n):
    if n >= 1_000_000:
        return f"{n/1_000_000:.1f}M"
    if n >= 1_000:
        return f"{n/1_000:.1f}K"
    return str(n)

def bar(pct, width=8):
    filled = round((pct / 100) * width)
    return "█" * filled + "░" * (width - filled)

def main():
    data = json.loads(sys.stdin.read())
    parts = []

    # 🕐 현재시각
    parts.append(f"🕐 {datetime.now().strftime('%H:%M:%S')}")

    # 🤖 사용 모델
    model_name = data.get("model", {}).get("display_name", "Unknown")
    parts.append(f"🤖 {model_name}")

    # 📁 프로젝트
    project_dir = data.get("workspace", {}).get("project_dir") or data.get("cwd", "")
    project_name = project_dir.rstrip("/").split("/")[-1] if project_dir else "?"
    parts.append(f"📁 {project_name}")

    # 🌿 브랜치
    cwd = data.get("cwd") or data.get("workspace", {}).get("current_dir", "")
    branch = data.get("worktree", {}).get("branch") or get_git_branch(cwd)
    if branch:
        parts.append(f"🌿 {branch}")

    # 🔢 토큰 정보
    ctx = data.get("context_window", {})
    current = ctx.get("current_usage")
    if current:
        input_tok = current.get("input_tokens", 0)
        output_tok = current.get("output_tokens", 0)
        cache_read = current.get("cache_read_input_tokens", 0)
        cache_write = current.get("cache_creation_input_tokens", 0)
        token_str = f"in:{format_number(input_tok)} out:{format_number(output_tok)}"
        if cache_read or cache_write:
            token_str += f" cache↑{format_number(cache_write)} ↓{format_number(cache_read)}"
        parts.append(f"🔢 {token_str}")

    # 📊 컨텍스트 사용률
    used_pct = ctx.get("used_percentage")
    if used_pct is not None:
        remaining_pct = ctx.get("remaining_percentage")
        b = bar(used_pct)
        ctx_str = f"{b} {used_pct:.0f}% used"
        if remaining_pct is not None:
            ctx_str += f" / {remaining_pct:.0f}% left"
        parts.append(f"📊 {ctx_str}")

    print(" | ".join(parts))

if __name__ == "__main__":
    main()
```

### 2. settings.json 등록

`~/.claude/settings.json`에 아래 내용을 추가한다.

```json
{
  "statusLine": {
    "type": "command",
    "command": "python3 /home/<username>/.claude/statusline-command.py"
  }
}
```

## 표시 항목

| 이모지 | 항목 | 설명 |
|--------|------|------|
| 🕐 | 현재시각 | `HH:MM:SS` |
| 🤖 | 사용 모델 | `Claude Sonnet 4.6` 등 |
| 📁 | 프로젝트 | 현재 작업 디렉토리 이름 |
| 🌿 | 브랜치 | git 브랜치 (없으면 숨김) |
| 🔢 | 토큰 | input/output 토큰, 캐시 토큰 |
| 📊 | 컨텍스트 사용률 | 진행 바 + 퍼센트 |

## 입력 데이터 구조

스크립트가 stdin으로 받는 JSON의 주요 필드:

```json
{
  "model": { "display_name": "Claude Sonnet 4.6" },
  "cwd": "/path/to/project",
  "workspace": { "project_dir": "/path/to/project" },
  "worktree": { "branch": "feature/foo" },
  "context_window": {
    "used_percentage": 42.3,
    "remaining_percentage": 57.7,
    "current_usage": {
      "input_tokens": 12400,
      "output_tokens": 1200,
      "cache_read_input_tokens": 4200,
      "cache_creation_input_tokens": 8100
    }
  },
  "rate_limits": {
    "five_hour": { "used_percentage": 30 },
    "seven_day": { "used_percentage": 15 }
  }
}
```

## 팁

- 스크립트가 오류를 내면 스테이터스 라인이 빈칸이 되므로, `try/except`로 감싸두는 게 좋다.
- `format_number()` 같은 헬퍼를 만들어두면 토큰 숫자가 길어져도 깔끔하게 표시된다.
- 항목이 없을 때(브랜치가 없는 디렉토리 등)는 해당 항목을 `parts`에 추가하지 않으면 자동으로 숨겨진다.
