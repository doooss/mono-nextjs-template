# nextjs-template

Next.js 16 프론트엔드 모노레포 템플릿. pnpm 12 + Turborepo + React 19 + Tailwind 4.

- `apps/web` — App Router 앱, port 3000
- `packages/{ui,config/*}` — 공유 (`@repo/*`). `@repo/ui` = JIT (TS 소스 export)

**작업 방식 = [pstack](.claude/rules/pstack.md).** 엄밀함이 필요한 작업은 `/pstack:poteto-mode`, 머지 전 `/pstack:interrogate`. 코드 + 테스트가 사양, 변경 이유는 커밋 메시지 · PR. CI 가 커밋마다 형식을 검사한다.

규칙 본문 → [.claude/rules/](.claude/rules/). 트리거에 맞는 파일만 읽는다.

## Rules

| 영역        | 파일                                         | Trigger                             |
| ----------- | -------------------------------------------- | ----------------------------------- |
| pstack      | [pstack.md](.claude/rules/pstack.md)         | 작업 시작 / 리뷰 / 완료             |
| Commit & PR | [commit-pr.md](.claude/rules/commit-pr.md)   | 커밋 / PR                           |
| Code style  | [code-style.md](.claude/rules/code-style.md) | 코드 변경                           |
| Next.js     | [nextjs.md](.claude/rules/nextjs.md)         | `apps/web` · `packages/ui` 코드     |
| Monorepo    | [monorepo.md](.claude/rules/monorepo.md)     | 패키지 간 수정 / 새 패키지 / 의존성 |
| Testing     | [testing.md](.claude/rules/testing.md)       | 테스트 작성 · 수정                  |

## Skills

| 이름                                                                    | 용도                                                                                                |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [/next-bundle-optimizer](.claude/skills/next-bundle-optimizer/SKILL.md) | 초기 로드 JS 분석 · 축소 (vercel/next.js 원본) — [nextjs.md](.claude/rules/nextjs.md#클라이언트-js) |

pstack 스킬(`/pstack:*`)은 플러그인으로 설치된다 ([.claude/settings.json](.claude/settings.json)).

## Paths

| 경로                                 | 역할                                          |
| ------------------------------------ | --------------------------------------------- |
| [docs/ci-cd.md](docs/ci-cd.md)       | CI(커밋 감사) · 릴리스 · Docker 배포 (opt-in) |
| [packages/ui/src/](packages/ui/src/) | 공유 UI — 새로 만들기 전에 재사용             |

## Commands

```bash
pnpm dev:web                      # http://localhost:3000
pnpm check-types && pnpm lint && pnpm test
pnpm build                        # 라우트 · 설정 · 의존성 변경 시
pnpm client-js                    # 경로별 초기 로드 JS (gzip, build 후) · pnpm analyze = 모듈 분석 UI
```

## Session start

1. 엄밀함이 필요한 작업 = `/pstack:poteto-mode`. 이어받는 작업 = Session pickup playbook (상태는 브랜치 · 커밋 · PR).
2. 화면 변경 = `pnpm dev:web` 실제 앱에서 확인 → PR 에 스크린샷 / 녹화.
3. 머지 전 `/pstack:interrogate`. 커밋 · 푸시는 사용자 요청 시에만.
