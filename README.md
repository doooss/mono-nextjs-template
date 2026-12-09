# nextjs-template

Next.js 16 프론트엔드 모노레포 템플릿 — pnpm 12 · Turborepo · React 19 · Tailwind 4 · 커밋 단위 CI · [pstack](https://github.com/cursor/plugins/tree/main/pstack) 작업 방식.

## 시작

요구: Node ≥22 (CI 24), pnpm 12 — `corepack enable` (Node 25+ 는 corepack 미동봉 → `npm i -g corepack` 먼저, 또는 `npm i -g pnpm@12`).

```bash
pnpm install
pnpm dev:web                     # http://localhost:3000
```

## 구조

```
apps/web/                    Next.js 앱 — src/app/ (App Router)
packages/ui/                 @repo/ui — 공유 컴포넌트 (JIT, 빌드 없음)
packages/config/             @repo/{typescript,eslint,prettier}-config
docker/web.Dockerfile        (선택) 배포 이미지 — turbo prune + standalone
docs/ci-cd.md                CI · 릴리스 · 배포
.github/                     CI · PR 자동화 · 릴리스 · 배포
.claude/                     에이전트 규칙 · 스킬 · pstack 플러그인 설정 (AGENTS.md 가 인덱스, CLAUDE.md 는 가져오기만)
```

## 명령

| 명령                                            | 역할                                                                                      |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `pnpm dev:web`                                  | 개발 서버                                                                                 |
| `pnpm build` · `pnpm start`                     | 빌드 · 실행                                                                               |
| `pnpm check-types` · `pnpm lint` · `pnpm test`  | 검사 (CI 동일)                                                                            |
| `pnpm lint:fix` · `pnpm format`                 | 자동 수정 (format 은 md 포함)                                                             |
| `pnpm client-js` (`--route /x` · `--json`)      | 경로별 초기 로드 JS (gzip) — `pnpm build` 뒤                                              |
| `pnpm analyze` · `pnpm analyze:snapshot <name>` | Turbopack 모듈 분석 UI (:4000) · 전후 비교용 스냅샷. 축소는 `/next-bundle-optimizer` 스킬 |
| `pnpm docker:build`                             | 로컬 이미지 (`web:local`)                                                                 |

## 작업 방식 — pstack

```
/pstack:poteto-mode → playbook (Bug fix · Feature · Refactoring …) → 검증 → /pstack:interrogate → 커밋 · PR
```

- 작업 추적 파일 · 사양 문서 · ADR 은 두지 않는다. 코드 + 테스트가 사양, 변경 이유는 커밋 본문 · PR.
- 화면 변경은 실행 중 앱(`pnpm dev:web`)에서 확인하고 PR 에 스크린샷 / 녹화를 첨부한다.
- 설치 · 상세: [pstack 규칙](.claude/rules/pstack.md). Claude Code 는 저장소를 열면 [`.claude/settings.json`](.claude/settings.json) 이 플러그인 설치를 제안, Cursor 는 `/add-plugin pstack`.

## 커밋 / CI

Conventional Commits, 본문 = 왜 ([Commit & PR](.claude/rules/commit-pr.md)).
CI 가 커밋마다 형식 · `docs` / `ci` 커밋의 배포 산출물 변경을 감사하고 Actions Summary 에 표로 남긴다.
릴리스 태깅 · Docker 배포는 저장소 변수로 켜는 선택 기능 → [docs/ci-cd.md](docs/ci-cd.md).

## 메모

- `output: 'standalone'` 은 `BUILD_STANDALONE=true` 일 때만 켜진다 (Dockerfile 이 설정). 평소 `next start` 는 일반 빌드.
- 새 workspace UI 패키지 = `apps/web/package.json` 의존 (`"@repo/<name>": "workspace:*"`) + `next.config.ts` `transpilePackages` + `globals.css` `@source` 셋 다 등록.
