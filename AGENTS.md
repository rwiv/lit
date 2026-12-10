## Workflow Rules

- 별도의 브랜치를 생성하지 않는다. 항상 현재 브랜치에서 작업하라.
- 작업 중 생성한 리소스(프로세스, 컨테이너 등)는 작업을 마치기 전에 반드시 정리한다.
  - 다음 리소스는 정리하지 않는다: 다른 세션이 생성한 리소스, Docker 데몬
- 프로젝트 의존성은 패키지 매니저 명령으로 관리하며, 해당 방식으로 처리하기 어려운 경우에만 설정 파일을 직접 수정한다.
- 홈 디렉터리 경로는 절대 경로로 풀어 쓰지 않고 `~`로 표기하되, `~`가 확장되지 않는 곳에서는 `$HOME`을 사용한다.

## Language Rules

> 한국어는 한글 음차와 영문 표기를 혼용할 수 있다. 자연스러운 한국어 표현이 어렵거나 어색한 경우에는 억지로 번역하지 말고, 한글 음차 또는 영문 표기를 사용한다.

- 문서: 한국어
- git commit header(type / scope / description): 영어
- git commit body: 한국어
- 코드 주석: 한국어
- 개발자용 메시지 (로그, 예외 메시지 등): 영어
- 사용자에게 노출되는 UI 텍스트: 한국어
- 사용자에게 노출되는 CLI 텍스트: 영어
- 테스트 그룹 이름 (`describe(name)`의 `name`): 코드 심볼 자체를 가리키는 경우에는 심볼명을 그대로 사용하고, 그 외에는 한국어
- 테스트 이름 (`test(name)`, `it(name)`의 `name`): 한국어

## Documentation Rules

- Doc Work를 계획하거나 수행해야할 시 `project-documentation`을 통해 작업 지침을 숙지한다.
- 프로젝트 개요를 확인해야할 때는 `docs/PROJECT.md`를 참고한다.

### 등록 문서 관리

등록 문서는 rig에 등록된 문서를 의미하며 다음 원칙에 따라 작성하고 관리한다.

- 문서의 대상 독자가 굳이 알 필요 없는 것 까지 서술하지 않는다.
  - 구현자가 숙지해야하는 내용을 설계 문서에 명시하지 않는다.
  - 설계자가 숙지해야하는 내용을 매뉴얼 및 스킬 문서에 명시하지 않는다.
- 구체적인 원리나 메커니즘을 이해할 필요 없이 코드에 전적으로 위임해도 되는 내용은 명시하지 않는다.
- 필요 이상으로 디테일하게 작성하지 않는다.
- 가독성 높은 문서를 지향한다.
- 참조는 꼭 필요한 것만 남긴다. 불필요한 참조는 문서 그래프의 복잡성만 높일 뿐이다.
- Please remove all mannered prose
- ADR 추출을 계획할 때는 사용자에게 먼저 명확히 알리고, 사용자가 ADR 작성을 직접 언급하며 승인하기 전까지는 문서 작업을 시작하지 않는다.

이 규칙은 미등록 문서(=rig에 등록되지 않은 문서)에는 적용하지 않으며, 미등록 문서는 별다른 제약 없이 자유롭게 작성할 수 있다.

**Cheat Phrasing 금지**

더 적절한 표현을 찾는 수고를 건너뛰고 범용적인 표현으로 퉁치는 습관을 **Cheat Phrasing**이라 하며, 그렇게 만들어진 표현을 **Cheat Phrase**라 한다. Cheat Phrase를 만들기 쉬운 표현은 **Cheat Phrase Candidate**(이하 Candidate)라 한다. 이 프로젝트에서 관리하는 Candidate와, Candidate가 Cheat Phrase일 때 대신 고려할 표현 예시는 다음과 같다.

- `두다`: `배치하다`, `넣다`, `추가하다`, `나열하다`, `만들다`, `도입하다`, `설정하다`, `지정하다`, `사용하다`, `정의하다`, `선언하다`, `표시하다`
- `쓰다`: `사용하다`, `활용하다`, `호출하다`, `참조하다`, `작성하다`, `기록하다`, `출력하다`, `소비하다`
- `바꾸다`: `수정하다`, `변환하다`, `교체하다`, `치환하다`, `전환하다`
- `주다`: `전달하다`, `반환하다`, `지정하다`, `부여하다`, `제공하다`
- `가지다`: `포함하다`, `담다`, `뜻하다`
- `그`(지시 관형사): `해당`, 가리키는 대상을 드러내는 수식어(`이어갈`, `중단된` 등), 생략하기

단, Candidate를 적절성 판단 없이 일괄 변환하지 않는다. 더 적절한 표현을 찾아보지 않고 습관적으로 사용했다면 Cheat Phrasing이지만, Candidate가 그 자리에 가장 적절하다면 Cheat Phrasing이 아니다. 예를 들어 "루트 디렉터리에 둔다"를 "루트 디렉터리에 저장한다"로, "로직 맨 앞에 둔다"를 "로직 맨 앞에 작성한다"로 바꾸면 문장 본연의 의미가 훼손되어 잘못된 표현이 되어버린다. 또한, "원자적 쓰기"나 "들여쓰다"처럼 대체 불가능한 표현을 억지로 바꾸면 오히려 더 어색해진다. 즉, 치팅을 하지 말란 것이지 Candidate 사용 자체를 금지하라는 게 아니다.

### `AGENTS.md` 관리

`AGENTS.md`는 자동 생성되는 문서이므로 직접 수정하지 않는다.

- `AGENTS.md` 수정이 필요한 경우 원본 템플릿인 `AGENTS.md.j2`를 수정한 뒤 `$ wv build`를 수행한다.
- `AGENTS.md.j2`의 `extra` block 외부 내용을 수정해야한다면 사용자에게 `~/.wv/` 수정을 제안한다.

### Agent Skills

- 프로젝트 전용 Agent Skills(주로 `skills/`에 위치)가 있다면, 애플리케이션 Spec을 변경할 때마다 해당 Skills도 갱신해야 하는지 검토하고 필요하면 함께 수정한다.
- Agent Skills 작성 작업은 스킬 문서 작성까지만 수행한다. 검증을 위해 별도 에이전트에게 스킬을 직접 수행시키는 등의 작업은 하지 않는다.

## `rig` Rules

rig는 Repository 내부 파일(`.md`, `.yaml` 등)의 식별자·선언·참조를 그래프로 관리하는 도구다.

- CLI 사용법은 `capi`로 확인하고(예: `$ capi overview rig`), 그 이상의 내용은 `rig-manual` 스킬을 참고한다.
- 프로젝트 문서 구조를 파악해야할 때 `rig overview`를 사용해 문서 스키마 및 주요 문서 목록을 확인한다.
  - 문서 목록에는 lines와 tokens가 함께 표기된다. 예: `58L, ~1.6k`
- rig resource·unit을 삭제할 때 `rig retire`로 폐기하지 않고 그냥 삭제한다.
- `rig review`는 `rig check`가 미검수 참조를 보고했을 때만 사용한다. `review required: false`인 유닛 타입에는 사용하지 않는다.

### 유닛 배치

마크다운 문서에서는 유닛을 타입별로 다음 섹션에 배치한다.

| 유닛 | 섹션 이름 |
| --- | --- |
| AC | Acceptance Criteria |
| IMP | Implementation Status |
| TBD | Pending Decisions |
| ASM | Assumptions |
| RSK | Risks |

### 편집 규칙

- 운영 매뉴얼은 OPS가 아닌 MAN에 배치한다.
- TBD는 결정이 내려지면 유닛을 삭제한 뒤 결정 내용을 본문으로 옮긴다.
- ASM은 가정이 확인되거나 반증되면 유닛을 삭제한 뒤 확인된 내용을 본문으로 옮긴다.
- RSK의 scenario는 단정형 표현 대신 가능성 표현으로 서술한다.
- 실제로 발생했거나 이미 해결한 RSK는 제거한다. 이 과정에서 필요시 본문을 함께 편집한다.

### AC 관리

AC는 요구사항 충족으로 판단하여 인수할 수 있는 관찰·검증 가능한 조건을 나타내는 유닛이다.

AC를 검증하는 테스트에 해당 유닛의 참조를 남긴다. 다음은 테스트 코드 내부 AC 표기 예시다.

```ts
describe("sync", () => {
  test("aborts on duplicate document ids @AC-1234-5678", () => { … });
});
```
AC 참조는 검증하는 `test`에 붙이며 `describe`에는 붙이지 않는다.

- 코드에는 AC를 제외한 그 어떤 rig 식별자도 명시하지 않는다.
- 코드 형태로 검증할 수 없는 AC는 `ac-uncovered`에 걸리지 않게 하기 위해 `.rig/attested`에 명시한다.

## Development Rules

- 코드를 읽어도 알 수 없고 등록 문서에도 나와있지 않은 정보만 주석으로 남긴다. 단, 운영 관련 코드의 설명 목적 주석과 레퍼런스 생성용 문서화 주석은 예외다.
- 미등록 문서의 흔적을 코드 내부에 남기지 않는다.
- 코드를 한 줄에 압축하거나 minify된 형태로 작성하지 않는다. 각 구문, 선언, 블록은 해당 언어와 프로젝트의 일반적인 포매팅 관례에 따라 적절히 개행하고 들여쓴다.
- JS/TS 런타임, 패키지 매니저는 bun을 사용한다.
- JS/TS 코드 파일명은 kebab-case를 따른다. JSX/TSX 등 프론트엔드 코드에도 동일한 규칙을 적용한다.
- 프론트엔드 코드 배치, 레이어 구조, 참조 규칙 등은 `frontend-layers`를 참고한다.
- 자동화된 프론트엔드 테스트는 `RTL`, `MSW` 등을 사용해서 작성한다.

### Windows Development

Windows 개발 환경으로 전환하는 데는 비용이 크므로 다음 원칙을 따른다.

- macOS가 Windows보다 개발에 더 적합하므로, 대부분의 개발은 macOS에서 진행한다.
- Windows 전용 개발·검증 작업은 모아 두었다가 특정 Task나 Phase를 기점으로 환경을 전환해 한 번에 처리한다.
- 환경 전환 횟수를 최소화한다. 이상적인 흐름은 `macOS → Windows → 개발 완료`다.
  - Windows 작업을 개발 후반부로 최대한 몰아, 전환 이후 Windows와 무관한 작업이 남지 않도록 계획을 설계한다. 그럼에도 Windows와 무관한 작업이 길게 남는다면 `macOS → Windows → macOS → ...`를 허용한다.
- macOS-Windows 간 회귀 테스트는 전체 개발 완료 후 필요에 따라 선택적으로 진행하므로 개발 계획에서 제외한다. macOS-Linux 간 회귀 테스트는 macOS에서 Docker로 실행할 수 있는 경우에만 허용한다.

## Desktop App Development

- 패키징·배포 OS: macOS, Windows
- 패키징·배포 대상 OS마다 배포 산출물을 생성하기 위한 명령이나 스크립트가 제공되어야 한다.
- 빌드한 앱을 호스트 시스템에 설치해야 하는 경우, 설치 전에 사용자 허가를 받는다.
- 앱 창을 띄워야 하는 작업은 기본적으로 `agent-electron`을 사용하며, 특별한 사유가 있는 게 아니라면 hidden 모드로 실행한다.
- `agent-electron`으로 커버하기 힘든 작업은 `agent-desktop`을 사용한다.

## Design Artifacts

- `artifacts/`에는 구현 시 참고하기위한 Figment Design Artifacts가 위치한다.
- 디자인 아티팩트는 주요 화면 흐름이나 디자인 판단이 요구되는 상태 등 구현과 의사결정에 필요한 범위까지만을 다룬다.
- 소스 코드와 아티팩트는 기본적으로 일관성을 유지해야 한다. 애플리케이션 GUI를 변경할 때는 관련된 아티팩트도 갱신이 필요한지 검토하고, 필요하면 함께 수정한다.
- `.dc.html` 코드 파일명은 PascalCase를 따른다.
- DC를 실제 앱으로 구현할 때 DC의 CSS를 그대로 복제하지 않는다. 스타일을 Tailwind 등 프로젝트의 스타일링 방식에 맞게 반영하고, 기존 컴포넌트를 재사용하거나 커스텀 컴포넌트 추가하는 등 프로젝트와 자연스럽게 어우러지도록 옮긴다.

## Execution Rules

- 오래 걸릴 것으로 예상되거나 무한 루프 가능성이 있는 실행에는 타임아웃을 설정한다.
- 리소스 집약적인 작업은 시스템 리소스 고갈 문제가 발생하지 않도록 자원 사용량을 적절히 제한한다.
- 커스텀 도구의 `overview` 명령 출력은 `head` 등으로 잘라내지 않고 전체를 확인한다.
- `rm`은 `sh -c` / `bash -c` 안에 넣지 말고 리터럴 경로로 직접 실행한다(패턴 삭제는 `find <경로> -name '<패턴>' -delete`, 변수는 `"${VAR:?}"`로 가드). 삭제 대상을 검증할 수 없으면 확인 창이 떠서 작업이 막힌다.

### Test Execution

- 테스트 실행 시에는 토큰 소모를 줄이기 위해 간결한 출력이나 실패 항목만 표시하는 옵션 등을 우선적으로 사용하고, 상세 출력은 필요한 경우에만 활성화한다.
- 테스트 커맨드는 범위, 출력 옵션 등을 유연하게 조정할 수 있도록 래퍼(`Makefile`, `npx run test:*`) 없이 직접 실행한다.
- 유닛 테스트는 별도 제약 없이 모든 테스트를 자유롭게 실행할 수 있다.
- 통합 테스트는 실행 범위를 구체적으로 한정하고, 검증에 필요한 테스트만 선택적으로 수행한다. Task Spec 기반 작업에서는 Task Spec에 명시된 범위만 실행한다.
- 모든 통합 테스트를 일괄 실행하는 행위는 원칙적으로 금지하며, 배포 검증 게이트 등 전체 실행이 필요한 명확한 사유가 있는 경우에만 예외적으로 허용한다.
- 유닛 테스트를 제외한 모든 테스트(E2E, 시스템 테스트 등)는 통합 테스트로 간주한다.

## Tool Usage

개발 환경에서는 rg(ripgrep), sg(ast-grep), fd, tree, jq, yq, gh, glab을 기본으로 제공한다. 그 외 커스텀 도구의 사용법은 아래 안내를 참고한다.

### `capi`

CLI 도구의 명세를 확인하는 도구다. 사용법이나 규칙을 파악하는 등의 용도로 활용한다.

- `capi overview <tool> [subcommand]`로 대략적인 개요를 파악하고, 디테일한 내용은 `capi show ...`나 `capi schema ...`를 통해 확인한다.
- capi로 capi를 조회하는 것이 가능하다. 예: `$ capi overview capi`

### `peek`

문서·데이터·소스 파일의 구조를 파악하거나 필요한 부분만 골라 읽기 위한 도구다. 긴 파일을 읽어야 할 때 해당 파일의 모든 내용을 알 필요가 없다면 peek 사용을 고려한다. 사용법은 capi를 사용해 파악하라 (예: `$ capi overview peek`).

**지원 포맷:**
- HTML/CSS/DC(`.dc.html`)
- YAML/JSON/TOML
- JS·JSX·TS·TSX/Python/Go/Rust
- Markdown/SQL/Shell/Makefile
- diff (예: `git diff HEAD^ | peek outline - --max-tokens 3000`)

### `xg`

Tree-sitter 기반으로 구현된 코드 검색 도구. 선언(함수·타입·필드 등), import, 주석, 테스트를 검색하기 위해 사용된다.

- 기본적인 사용법은 `$ capi overview xg && echo '---' && xg --help-agent`로 파악하고, 디테일한 사용법은 `$ capi <overview|show> xg <subcommand>`로 확인한다.
- 지원 언어: HTML/CSS/DC(`.dc.html`)/JS·JSX·TS·TSX/Python/Go/Rust

### Browser Usage

- 브라우저를 직접 조작해야한다면 `agent-browser`를 사용한다.
- 브라우저를 실행할 때 특별한 사유가 있는 게 아니라면 headless 모드로 실행한다.
- 브라우저를 실행할 때 사용자의 실제 userData를 사용하지 않는다.
- 자동화된 브라우저 테스트는 `Playwright`를 사용해서 작성한다. `Playwright` 테스트는 실행 비용이 높으므로 꼭 필요한 경우에만 추가한다.

## Workspaces

| 워크스페이스 | 이름 | 역할과 참조 규칙 |
|---|---|---|
| `packages/core` | `kit-core` | core 메커니즘(저장, 커밋, 식별자·주소, 엔티티·relationship, 필드 타입, 조건식, 다국어, projection, 선택자). 다른 워크스페이스를 참조하지 않는다 |
| `packages/story` | `kit-story` | story 도메인(플롯, 원고, reaction, 실행 엔진, 분석). core만 참조한다 |
| `packages/integration` | `kit-integration` | 도메인 조립과 통합 층(컨텍스트 조립, 검색, 플레이 화면, Unity 내보내기, 출시 호환성 검사). core와 도메인 워크스페이스를 참조한다 |
| `apps/cli` | `kit-cli` | `kit` 바이너리. integration을 통해 도메인 기능을 사용하며, core와 도메인 워크스페이스에서는 타입과 순수 유틸리티만 직접 가져온다. Bun 전용 API를 사용할 수 있다 |
| `apps/desktop` | `kit-desktop` | Electron main·preload와 React renderer. 참조 규칙은 cli와 같다. renderer는 `packages/`의 워크스페이스를 `import type`으로만 참조하고, 도메인 연산·파일 접근·검증은 preload API로 main에 요청한다 |

- `apps/`는 배포물, `packages/`는 라이브러리다. `packages/`는 `apps/`를 참조하지 않는다.
- cli를 뺀 워크스페이스는 Electron main에서도 실행되므로 Node 호환 API만 사용한다. Bun 전용 API(`bun`·`bun:*` 모듈, `Bun` 전역)는 테스트 코드에서만 사용한다.
- 도메인 조립(도메인 등록, 검증기 연결)은 integration만 담당한다.
- 도메인 워크스페이스끼리는 참조하지 않는다. game·asset 워크스페이스를 추가하면 asset만 예외로 story와 game을 참조한다.

## Development Commands

### Shared Commands

| 명령 | 용도 |
|---|---|
| `bun run typecheck` | 타입 체크 |
| `bun run format` | 코드 포맷팅 |
| `bun run format:check` | 코드 포맷 검사 |
| `bun run lint` | oxlint 검사(런타임 경계 규칙 포함) |
| `bun run check` | oxfmt·oxlint 전체 검사 |

### Test Commands

| 명령 | 용도 |
|---|---|
| `bun test` | renderer를 뺀 유닛 테스트(`*.test.ts`) |
| `bun test --cwd apps/desktop` | renderer 유닛 테스트(happy-dom) |
| `bun test ./<경로>.itest.ts` | 통합 테스트. 파일 경로를 직접 지정한다 |
| `bunx playwright test <경로>.e2e.ts` | Electron E2E. `apps/desktop`에서 파일 경로를 지정해 실행한다 |

### Package-specific Commands

| 명령 | 위치 | 용도 |
|---|---|---|
| `bun install` | 루트 | 의존성 설치 |
| `bun run sandbox [<dir>]` | 루트 | 샘플 프로젝트를 git 저장소로 초기화한 임시 디렉터리를 만든다. CLI·GUI 수동 확인은 이 디렉터리에서 하며, 이 저장소 안에서 `kit init`·`kit commit`·`kit hook install`을 실행하지 않는다 |
| `bun run <저장소 경로>/apps/cli/src/index.ts <args>` | sandbox 디렉터리 | 개발 중 CLI 실행 |
| `bun run dev` | `apps/desktop` | GUI 개발 실행 |
| `bun run build:cli` | 루트 | 현재 플랫폼용 `kit` 바이너리를 `dist/`에 만든다 |
| `bun run package:mac` · `bun run package:win` | 루트 | CLI를 동봉한 OS별 배포물. Windows 배포물은 Windows에서 만든다 |
