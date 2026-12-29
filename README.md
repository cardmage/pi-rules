# pi-rules

> 이 레포의 코드는 AI로 생성했으며, 사람이 코드를 검토하지 않았습니다.

![AI generated, not reviewed by a human](https://img.shields.io/badge/AI%20generated-not%20reviewed%20by%20a%20human-orange)

[Pi](https://github.com/earendil-works/pi)에서 Claude Code의 룰 폴더를 함께 쓰기 위한 확장입니다.

Pi 공식 예제 [`claude-rules.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/claude-rules.ts)에 전역 룰 폴더(`~/.claude/rules/`) 지원을 추가했습니다.

## 동작

세션을 시작할 때 아래 폴더에서 `.md` 파일을 하위 폴더까지 찾아, **파일 목록**을 시스템 프롬프트에 넣습니다. 룰 본문은 모델이 관련 작업을 할 때 `read` 도구로 읽습니다.

| 폴더 | 범위 | 목록에 표시되는 경로 |
| --- | --- | --- |
| `~/.claude/rules/` | 전역 | 절대 경로 |
| `<Pi를 실행한 폴더>/.claude/rules/` | 프로젝트 | `.claude/rules/...` |

## 설치

```bash
gh repo clone cardmage/pi-rules
cd pi-rules

# 설치하지 않고 시험
pi -e ./claude-rules.ts

# 전역 설치
mkdir -p ~/.pi/agent/extensions
cp claude-rules.ts ~/.pi/agent/extensions/
```

한 프로젝트에서만 쓰려면 그 프로젝트의 `.pi/extensions/`에 복사합니다.

룰이 하나라도 있으면 세션을 시작할 때 `Found N rule(s) in ~/.claude/rules/ and .claude/rules/` 알림이 나옵니다.

## 룰 작성

모델은 파일 경로만 보고 읽을지 판단하므로, `jira-issue-format.md`처럼 내용을 알 수 있는 이름을 씁니다.

항상 지켜야 하는 규칙은 룰 대신 `AGENTS.md`에 적습니다.

## 제한 사항

- 모델이 룰을 반드시 읽는다는 보장은 없습니다.
- `paths` frontmatter를 해석하지 않습니다. 모든 룰이 목록에 나옵니다.
- 룰 폴더 안의 심볼릭 링크는 건너뜁니다.
- 세션 도중 추가한 룰 파일은 `/reload`하거나 새 세션을 열어야 목록에 나옵니다.
- 홈 폴더에서 Pi를 실행하면 전역 룰이 목록에 두 번 나옵니다.

## 라이선스

[MIT](LICENSE). 원본 예제의 저작권은 Earendil Inc.에 있습니다.
