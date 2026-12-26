# char-count

글을 신청서의 글자 수 제한에 맞게 줄이고, 글자 수를 코드로 정확히 세어 주는 Claude Code 플러그인입니다.

## 설치

Claude Code에서 차례로 입력합니다.

```
/plugin marketplace add kki851108-maker/char-count
/plugin install char-count@char-count-market
```

설치하고 나면 `/reload-plugins`를 입력하거나 Claude Code를 새로 시작합니다.

## 사용

글이 있는 폴더에서 「자기소개.txt 200자로 줄여줘」라고 입력합니다.

## 들어 있는 것 (셋)

| 종류 | 이름 | 하는 일 |
|---|---|---|
| 스킬 | `fit-length` | "300자로 줄여 줘"처럼 글자 수가 걸린 요청에서 글을 줄이고, `scripts/count.py`로 센 글자 수가 제한에 맞을 때까지 고칩니다. |
| 훅 | `Stop`, `Notification` | Claude가 작업을 끝냈을 때, 확인이 필요할 때 알림을 띄웁니다. (Windows와 macOS) |
| MCP 서버 | `char-count` (`count_chars` 도구) | 글을 넣으면 공백 포함·공백 제외 글자 수를 세어 줍니다. |

## 알림 끄기

Claude가 답을 마칠 때마다 알림이 뜹니다. Windows에서는 확인을 눌러야 닫히는 창입니다. 알림을 원하지 않으면 `~/.claude/settings.json`에 아래 항목을 넣습니다.

```json
{
  "disableAllHooks": true
}
```

이 설정은 이 플러그인뿐 아니라 다른 훅도 모두 끕니다. 스킬과 MCP 서버는 그대로 쓸 수 있습니다.

## 필요한 프로그램

- **uv**: MCP 서버(`servers/글자수서버.py`)를 `uv run --script`로 실행합니다. 설치: https://docs.astral.sh/uv/
- 스킬의 글자 수 세기(`scripts/count.py`)에는 Python 3이 필요합니다.

## 폴더 구성

```
.claude-plugin/plugin.json        플러그인 이름·버전
.claude-plugin/marketplace.json   이 저장소를 마켓플레이스로 쓰기 위한 목록
skills/fit-length/                 스킬 (SKILL.md, scripts/count.py)
hooks/hooks.json                  알림 훅
.mcp.json                         MCP 서버 선언
servers/글자수서버.py              MCP 서버
```

## 라이선스

MIT 라이선스입니다. 자세한 내용은 `LICENSE` 파일에 있습니다.
