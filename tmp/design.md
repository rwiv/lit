# lit 설계

## 1. 개요

lit은 게임 플롯을 설계하고 실제 게임에 사용할 원고까지 작성하는 로컬 도구다. 사람은 GUI로, 에이전트는 CLI와 파일 직접 편집으로 같은 프로젝트를 함께 편집한다.

### 1.1 전제

- 단일 사용자 도구다. 다중 사용자 협업과 실시간 공동 편집은 고려하지 않는다.
- 게임 프로젝트(주로 Unity) 디렉터리 안에서 사용한다.
- TypeScript로 구현하며 런타임·패키지 매니저는 bun, GUI는 Electron을 사용한다.

### 1.2 범위

다루는 것:

- 플롯 구조(플롯 유닛, link, 분기)와 여러 플롯을 잇는 플레이라인
- 작중 시간 순서(타임라인)
- 엔티티(캐릭터, 장소, 아이템, 세계관 개념 등)와 relationship
- 변수, 조건, effect, 커맨드
- 원고(대사, 지문, 선택지, 게임플레이 블록)와 이벤트로 시작하는 reaction(바크, NPC 대화)
- 대사가 아닌 서사 텍스트(코덱스, 읽을거리, 아이템 플레이버 텍스트 등)
- assertion(모든 경로에서 성립해야 하는 서사 조건)
- 다국어(번역, 용어집, placeholder 문법)
- 에이전트용 컨텍스트 조립, 검색, ref, audit 입력 조립
- 플레이, 시나리오 검증, 분량 지표, 제작 상태, 시뮬레이션
- 에이전트 변경의 확인(변경 비교, 확인 기준점), 진단 억제, 사람이 남기는 코멘트
- 제작 락(번역·녹음 이후 텍스트 고정)
- Unity와 kit용 데이터 내보내기, 출시 후 세이브 호환성 검사

다루지 않는 것:

- 게임 시스템 모델링(퀘스트 목표, 보상 수치, 스킬 등). 서사와의 접점은 외부 변수, 커맨드, 게임플레이 블록으로 표현한다.
- 서사 텍스트가 아닌 인게임 텍스트(메뉴, 설정, 튜토리얼, 시스템 메시지, 수치 설명, 퀘스트 목표). 게임 프로젝트의 Unity String Table에서 관리한다(17.1).
- 음성·이미지 같은 에셋 제작. 별도 앱 kit이 담당한다.
- 게임 런타임. lit은 데이터만 내보낸다.
- 순환하는 플롯 구조(허브 복귀, 반복 콘텐츠, 타임루프). 원고 안의 질문 허브(15.3)와 reaction 후보(15.4)는 예외다. 질문 허브는 반드시 끝나는 반복이고, reaction 후보는 반복해서 나올 수 있지만 state를 바꾸는 후보는 한 회차에 한 번만 나온다.
- 콘텐츠 작성 주체(사람, 에이전트, 모델) 기록. 원고와 리소스는 누가 작성했는지 구분하지 않는다.

경계 기준:

- lit이 의미를 해석·검증·실행하는 대상은 서사 데이터와 게임과의 접점 계약(외부 변수, 커맨드, 이벤트, 진입 트리거, 게임플레이 블록, reaction 선택 규칙, 세이브 계약)이다.
- 서사 작성에 참고하는 게임 기획 정보(퀘스트 brief, 보상 메모 등)는 커스텀 트레잇(10.2)의 필드나 본문에 텍스트로 담을 수 있다. lit은 해당 정보의 의미를 해석하지 않는다.

## 2. 용어

| 용어 | 정의 |
| --- | --- |
| 프로젝트 | `.lit/` 디렉터리를 포함한 로컬 디렉터리. lit이 관리하는 최상위 단위 |
| 플롯 | 플롯 유닛 그래프 하나. 프로젝트는 여러 플롯을 포함한다 |
| 미분류 플롯 | 독립 에피소드를 모으는 내장 플롯. 키는 `misc` |
| 에피소드 | 미분류 플롯의 최상위 계층 유닛 하나와 그 하위 유닛으로 이루어진 독립 서사 |
| 플롯 유닛 | 플롯을 구성하는 단위. 본문에서는 줄여서 유닛이라고 부른다 |
| 포함 트리 | 플롯 유닛의 부모-자식 관계로 이루어진 트리 |
| 말단 유닛 | 하위 유닛이 없는 유닛. 플레이라인은 말단 유닛 단위로 진행한다(7.5) |
| 계층 | 포함 트리의 한 층. 기본 템플릿은 act, sequence, scene, beat |
| 계층 스키마 | 프로젝트의 계층 정의 |
| 기본 계층 | 필수이며 cast·POV 같은 장면 정보를 담는 계층. 기본 템플릿의 scene |
| 출연 조건 | cast 중 state에 따라 등장 여부가 달라지는 캐릭터의 등장 조건 |
| 목표 분량 | 유닛에 지정하는 계획 분량. 실측 분량과 비교한다 |
| link | 같은 계층 플롯 유닛 사이의 방향 있는 간선 |
| outcome | 유닛이 끝나는 방식. 이름과 effect를 가지며, link는 outcome에 속한다 |
| 열린 link | 출발 유닛이 해당 outcome으로 끝났고, 지금 조건을 만족하며, 닫히지 않은 link. 다음 유닛 후보를 만든다 |
| proposal | 같은 outcome·조건에서 갈라지는 기획용 대안 link |
| canon | proposal이 아닌 link로 이어진 경로 |
| 플롯라인 | 한 플롯에서 state에 따라 정해지는 유닛 경로. 보여 주는 순서 |
| 타임라인 포인트(TLP) | 작중 시간 순서상의 한 지점 |
| 타임라인 | 타임라인 포인트 순서. 작중 시간 순서 |
| 플레이라인 | 여러 플롯의 유닛과 state를 바꾸는 reaction 후보를 플레이어가 진행한 순서대로 하나로 이은 선 |
| 완료 경로 | 더 이상 후보가 생길 수 없는 state까지 이어진 플레이라인(7.8) |
| 엔티티 | 캐릭터, 장소, 아이템, 세계관 개념 등 이야기 속 대상 |
| 트레잇 | 엔티티의 타입을 정하는 필드·변수 묶음. 여러 개를 함께 붙일 수 있다 |
| relationship | 두 엔티티 쌍 사이의 관계(인물 관계, 소속 등) |
| 변수 | 조건이 읽고 effect가 쓰는 이름 붙은 값 |
| 외부 변수 | lit 밖(게임 시스템)에서도 값이 바뀌는 변수 |
| 회차 | 새 게임부터 더 진행할 후보가 없을 때까지 이어지는 한 번의 플레이 |
| 영속 변수 | 새 회차를 시작해도 초기화되지 않는 변수 |
| state | 특정 시점의 모든 변수 값, 방문 기록(유닛별 outcome과 link를 따라 나갔는지 여부 포함), state를 바꾸는 reaction 후보의 실행 기록 |
| 조건 | 변수를 읽어 참·거짓을 내는 식 |
| 이름 붙은 조건 | 키로 참조해 재사용하는 선언형 조건 |
| effect | 변수를 바꾸는 문장 |
| 커맨드 | lit이 실행하지 않고 게임에 전달하는 일회성 사건 |
| 이벤트 | 게임 도중 발생하는 게임 이벤트나 플레이어 행동(말 걸기, 조사하기). reaction의 발생 조건이며 진입 트리거로도 사용한다 |
| 진입 트리거 | 게임이 플롯 유닛을 시작하는 방식. 자동 시작 또는 이벤트 |
| reaction | 이벤트가 발생하면 게임이 후보 중 조건과 우선순위로 골라 출력하는 블록 묶음. 바크(짧은 대사)와 NPC에게 말을 걸 때의 대화가 대표적이다 |
| reaction set | 원고 섹션에 속하지 않는 reaction 모음. 상시 바크, NPC 대화, 퀘스트 기간의 탐문 대화 등에 사용한다 |
| 반복 후보 | `once`가 아닌 reaction 후보. state를 바꾸지 않으며 같은 우선순위끼리 순환한다 |
| assertion | 모든 도달 경로에서 성립해야 하는 서사 조건(assumption, 복선 회수, 순서, 배타, 존재, 선행) |
| 원고 | 실제 게임에 사용하는 글 |
| 원고 섹션 | 원고 내용을 담는 단위. 플롯 유닛 하나에 대응하며 하위 섹션을 포함할 수 있다 |
| 원고 그룹 | 상위 계층 유닛 기준으로 원고 섹션을 묶은 단위 |
| 텍스트 문서 | 코덱스, 읽을거리처럼 대사가 아닌 긴 서사 텍스트를 담는 리소스 |
| 번역 대상 필드 | 게임에 노출되어 번역되는 짧은 필드 값(아이템 플레이버 텍스트, 챕터 제목 등) |
| 블록 | 원고 섹션을 구성하는 요소(대사, 지문, 선택지 등) |
| 질문 허브 | 고른 선택지가 사라지면서 반복되는 선택지 묶음. 원고 안에서 허용하는 유일한 반복 구조 |
| 지문 | 게임에 노출되는, 화자 없는 서술 텍스트. 영어 식별자는 `narration`이며 내레이터 음성을 뜻하지 않는다 |
| 연출 지시 | 게임에 노출되지 않는 장면 설명(장소, 행동, 분위기). 영어 식별자는 `direction`이다 |
| 프리셋 | 원고 섹션 안의 분기 선택을 고정한 조합 |
| 초고 | 원고 문법으로 변환하기 전에 경로별로 작성하는 자연어 글. 작업용이며 변환 후 삭제한다 |
| 지침 | 작성할 때 따르는 지침. 설명과 분리해 저장하며, 특정 리소스(`target`)나 조건(`when`)으로 대상을 정한다 |
| ref | 에이전트가 참고할 리소스를 대상에 연결한 표시 |
| exemplar | 실제 원고가 아닌 참고 전용 원고 |
| 용어집 | 고유명사·세계관 용어의 표기와 번역 |
| 시나리오 | 입력 순서와 기대 결과를 담은 검증 단위 |
| 반례 경로 | 검증 위반을 재현하는 최단 플레이라인 |
| 진단 키 | 진단마다 붙는 `<종류>@<대상>` 형식의 식별자 |
| 진단 억제 | 사유를 기록해 특정 `warning`을 보고하지 않게 하는 표시. 진단이 사라지거나 대상 블록의 텍스트가 바뀌면 풀린다 |
| 합류 유닛 | 갈래나 변수 값이 다른 여러 경로가 들어오는 유닛. 합류 audit의 대상(16.5) |
| audit | 기계적으로 검사할 수 없는 정보 정합성을 에이전트가 읽고 판단하는 점검. lit은 읽을 내용을 묶어 준다 |
| 커밋 | 편집한 파일을 검증하고 스냅샷에 반영하는 절차(`lit commit`). git의 커밋은 "git 커밋"으로 구분해 쓴다 |
| 스냅샷 | 마지막으로 커밋된 리소스 버전. `refs/lit/snapshot`에 저장한다(4.4) |
| 확인 기준점 | 리소스별로 사람이 마지막으로 확인한 버전. 변경 확인의 비교 기준 |
| 코멘트 | 사람이 리소스나 원고 블록에 남기는 요청·의견. 에이전트가 처리하고 답한다 |
| 락 | 번역·녹음 이후 재작업 비용을 막기 위해 원고 섹션의 텍스트를 고정하는 표시 |
| 제작 단계 | 원고가 기획부터 락까지 거치는 진행 단계 |
| 폴더 | 사이드바에서 항목을 묶는 표시용 경로. 서사 구조와 무관하다 |

## 3. 저장 구조

### 3.1 원칙

- 원본은 `.lit/` 안의 텍스트 파일이며 git으로 이력을 관리한다.
- SQLite는 검색 인덱스, 임베딩, 분석 결과를 담는 캐시다. `.lit/cache/`에 저장하고 gitignore하며, 언제든 파일에서 다시 만들 수 있다. 스냅샷은 커밋 이력에 해당하므로 캐시에 넣지 않고 git 객체로 저장한다(4.4).
  - 캐시 스키마가 바뀌면 마이그레이션하지 않고 다시 만든다. 이때 임베딩은 다시 생성된다.
- 에이전트는 파일을 직접 편집하고, 사람은 GUI로만 편집한다. 파일 형식은 에이전트와 lit을 기준으로 정한다.
- 무결성은 커밋 흐름(4장)이 검증한다.
- CLI는 현재 디렉터리에서 상위로 올라가며 `.lit/`을 찾아 프로젝트 루트를 정한다. 상위 탐색에서 설정 디렉터리(`~/.lit/`, `LIT_CONFIG_DIR`을 지정하면 해당 디렉터리)는 프로젝트로 보지 않는다. 게임 프로젝트 루트에는 lit 파일을 만들지 않는다.
- 파일은 임시 파일에 쓴 뒤 rename하는 원자적 쓰기로 저장한다.
- lit은 쓰기 직전에 파일이 마지막으로 읽은 내용과 같은지 해시로 확인하고, 그사이 다른 쪽(GUI, 에이전트, 다른 CLI 명령)이 파일을 바꿨으면 덮어쓰지 않고 충돌로 처리한다. GUI는 사용자가 선택하게 하고(22.4), CLI 명령은 실패한다. 원자적 쓰기는 깨진 파일만 막으므로, GUI의 디바운스 저장이 에이전트가 같은 파일에 한 편집을 덮어쓰는 문제는 이 확인으로 막는다.
- 기기별 설정(임베딩 엔드포인트 등)은 프로젝트가 아니라 사용자 설정 `~/.lit/config.yaml`에 저장한다. 환경 변수 `LIT_CONFIG_DIR`로 `~/.lit/` 대신 사용할 디렉터리를 지정할 수 있다.
- lit은 YAML 파일, 마크다운 frontmatter, 원고를 표준 서식으로 직렬화한다. 모든 텍스트는 유니코드 NFC로 정규화한다. NFD로 저장된 텍스트는 해시가 달라져 번역 낡음 판정, 용어집 검사, 대사 ID 짝 찾기가 어긋나기 때문이다. YAML 주석은 보존하지 않으며, 설명이 필요한 내용은 `description` 필드에 작성한다. 마크다운 본문은 그대로 보존한다.
- 줄바꿈은 LF로 저장하고, 읽을 때 NFC 정규화와 함께 CRLF를 LF로 정규화한다. Windows용 git의 기본 설정(`core.autocrlf=true`)은 checkout할 때 줄바꿈을 CRLF로 변환하므로, 정규화하지 않으면 그대로 보존하는 본문의 해시가 OS마다 달라지고 lit이 다시 저장한 파일이 모두 변경으로 보이기 때문이다. `lit init`은 `.lit/.gitattributes`에 `* text eol=lf`를 기록해 checkout 단계의 변환도 막는다.
- 리소스 하나는 파일 하나다. 플롯 유닛도 계층과 상관없이 유닛마다 파일 하나를 사용한다. 단, 항목이 작고 수가 많은 리소스(타임라인 포인트, ref, 용어집 항목)는 샤드 파일 하나에 여러 항목을 담는다(3.2).
- 리소스가 수천 개로 늘어날 수 있는 디렉터리는 샤드 디렉터리로 나눈다(3.2). 에이전트나 사람이 실수로 디렉터리 목록을 열어도 출력이 수천 줄로 늘어나지 않게 하기 위해서다. 샤드는 ID나 키만으로 정해지므로 ID나 키로 경로를 계산할 수 있고(유닛은 플롯 키도 필요하다), 유닛을 다른 부모로 옮겨도 파일은 움직이지 않는다.
- 마크다운 리소스는 YAML frontmatter에 메타데이터를, 본문에 body(설명)를 담는다.

### 3.2 디렉터리

```
.lit/
├─ .gitignore                 # cache/ 제외
├─ .gitattributes             # 줄바꿈 LF 고정(3.1)
├─ project.yaml               # 프로젝트 설정
├─ project.md                 # 프로젝트 개요(컨텍스트 조립에 사용)
├─ schema/
│  ├─ levels.yaml             # 계층 스키마
│  ├─ traits.yaml             # 트레잇 확장·커스텀 트레잇
│  ├─ types.yaml              # struct 타입
│  ├─ tags.yaml
│  ├─ relationship-types.yaml
│  ├─ commands.yaml
│  ├─ events.yaml
│  └─ placeholders.yaml       # 텍스트 placeholder
├─ variables.yaml             # 프로젝트 변수
├─ conditions.yaml            # 이름 붙은 조건
├─ plots/<plot_key>/
│  ├─ plot.yaml               # 플롯 설정, 플롯 변수
│  └─ units/<shard>/<unit_id>.md
├─ plots/misc/units/<shard>/<unit_id>.md # 미분류 플롯(plot.yaml 없음)
├─ entities/<shard>/<entity_key>.md
├─ relationships/<shard>/<a>~<b>.yaml # 두 키를 사전순 정렬
├─ timeline/<shard>.yaml       # 타임라인 포인트
├─ manuscripts/<shard>/<section_id>.ms
├─ drafts/<shard>/<section_id>.md # 원고 초고(작업용)
├─ reactions/<shard>/<set_id>.ms # reaction set
├─ texts/<shard>/<text_id>.ms # 텍스트 문서
├─ exemplars/<shard>/<exemplar_id>.ms
├─ guidelines/<shard>/<guideline_id>.md
├─ assertions.yaml            # assertion
├─ refs/<shard>.yaml           # ref
├─ comments.yaml              # 코멘트
├─ glossary/<shard>.yaml       # 용어집
├─ i18n/<lang>/<shard>/<resource_id>.yaml # 원고 섹션, reaction set, 텍스트 문서의 번역
├─ i18n/<lang>/fields/<shard>.yaml # 번역 대상 필드와 표시 이름 변형의 번역
├─ scripts/<name>.js          # JS 조건
├─ scenarios/<name>.json
├─ reviews/<shard>.yaml        # 리뷰 기록(audit 기록 포함)
├─ suppressions.yaml          # 진단 억제
├─ locks.yaml                 # 제작 락
├─ compat.yaml                # 출시 태그, 이름 변경·대체 기록
├─ export/kit/                # kit용 내보내기
└─ cache/                     # gitignore: index.db(전문 검색·임베딩 포함), analysis.db(분석 결과)
```

- `<shard>`는 ID 랜덤 부분(5.1)의 첫 글자다. 예: `texts/p/TX-p7w1.ms`, `plots/main/units/f/SCN-f7k2.md`.
- 키 이름 파일(엔티티, relationship)의 `<shard>`는 키의 첫 글자다. relationship은 정렬한 두 키 중 앞 키를 사용한다. 예: `entities/a/alice.md`, `relationships/a/alice~bob.yaml`.
- 여러 항목을 담는 샤드 파일(`timeline/<shard>.yaml` 등)의 `<shard>`는 항목 ID 랜덤 부분의 첫 글자다. 리뷰 기록은 대상, 번역 대상 필드는 소유자의 ID 랜덤 부분이나 키의 첫 글자를 사용한다. 예: `timeline/k.yaml`(TLP-k3q1), `i18n/en/fields/o.yaml`(`old_key.flavor`).
- 랜덤 부분과 키는 모두 소문자 알파벳으로 시작하므로 샤드 디렉터리와 샤드 파일은 `a`~`z` 중 하나다.

### 3.3 project.yaml

```yaml
format: 1                       # 포맷 버전
language:
  source: ko
  targets: [en, ja]
id:
  length: 4                     # 리소스 ID 랜덤 부분의 최소 길이
  block_length: 5               # 원고 블록 ID 랜덤 부분의 최소 길이
tones: [calm, tense, sad, comic, romantic, eerie]
speech:                         # 말투 단계(relationship 방향별 호칭·말투)
  casual: 반말
  polite: 존댓말
manuscript:
  section: { level: scene, label: 에피소드 }
  subsection: { level: beat, label: 파트 }
  groups:
    - { level: sequence, label: 챕터 }
limits:
  manuscript_paths: 1000        # 원고 섹션 하나의 경로 수
  analysis_combinations: 100000 # JS 조건을 진리표로 바꿀 때의 값 조합 수
  analysis_seconds: 10          # 도달성 분석 시간 제한(20.1)
  canvas_nodes: 300
text_length:                    # 블록 종류별 길이 제한(번역 검증)
  choice: 40
export:
  unity:
    root: Assets/Narrative
    auto: true                  # 커밋 후 자동 내보내기
integrations:
  kit_manifest: .kit/export/manifest.json
```

## 4. 커밋 흐름

### 4.1 절차

1. 에이전트는 파일을 직접 편집하고, 사람은 GUI로 편집한다. GUI의 편집 내용도 파일에 바로 저장된다.
2. `lit commit [리소스...]`를 실행한다. GUI의 커밋 버튼도 같은 기능을 호출한다. 범위를 지정하지 않으면 모든 변경이 대상이다.
3. lit이 변경된 파일을 스냅샷과 비교해 변경 내용과 영향 범위를 분석한다.
4. 원고 블록 ID를 보정하고(4.3), 변경된 파일을 표준 서식으로 정리한다(NFC 정규화 포함).
5. 검증 결과를 수준(`error`, `warning`, `review`)별로 나눠 보여 준다. 이번 변경이 새로 만든 진단과 기존 진단을 구분한다(4.2).
6. `error`가 없으면 ID 보정과 서식 정리를 파일에 반영하고 스냅샷을 갱신한다. `warning`과 `review`는 커밋을 막지 않는다.

- 커밋은 ID 삽입과 서식 정리로 파일을 수정할 수 있다. GUI는 변경을 다시 불러오고, 에이전트는 다음 편집 전에 파일을 다시 읽는다.
- 리소스 단위로 커밋할 수 있어서 GUI와 에이전트가 동시에 작업할 때 상대가 작업 중인 변경을 함께 커밋하지 않는다.
- 커밋 범위는 리소스 ID·키나 파일 경로로 지정한다. 여러 항목을 담은 파일(`variables.yaml`, `locks.yaml`, 샤드 파일 등)은 파일 전체를 한 단위로 커밋한다.
- 관리 기록 파일(리뷰 기록 `reviews/`, `suppressions.yaml`, `comments.yaml`)과 초고(15.14)는 커밋 대상이 아니다. 관리 기록 파일은 lit 명령과 GUI가 바로 기록한다.
- 커밋은 프로젝트 단위 잠금으로 한 번에 하나만 실행한다. GUI와 에이전트가 동시에 커밋해도 스냅샷 갱신이 섞이지 않는다.
- 조회 명령(`ctx`, `play`, `search` 등)은 현재 파일을 기준으로 동작하며, 커밋되지 않은 변경이 있으면 경고를 표시한다. `--committed`를 지정하면 스냅샷 기준으로 조회한다.
- `lit status`는 커밋되지 않은 변경과 남은 `review`를 보여 준다.

### 4.2 검증 수준

| 수준 | 처리 | 예시 |
| --- | --- | --- |
| `error` | 해결 전까지 커밋할 수 없다 | 파싱 실패, 스키마 위반, 깨진 참조, 리소스 ID 중복·변경, link 순환, cast에 없는 화자, 정의되지 않은 outcome·변수·커맨드, 계층 간 link 규칙 위반, 이름 붙은 조건 순환, 질문 허브 규칙 위반, 애매한 ID 짝, 락된 텍스트 변경(15.12), 대체 기록 없는 출시 계약 변경(21.3) |
| `warning` | 커밋은 되며, 원인을 고치거나 억제하면 사라진다 | 도달할 수 없는 유닛, 실행될 수 없는 reaction 후보, 반복 후보 부족, softlock, 만족할 수 없는 조건, 쓰기만 하는 변수, assertion 위반(기본), 출연 조건 위반, 이름 유출, `time`과 타임라인 포인트 순서 불일치, 대상이 사라진 코멘트, 도달성 분석 시간 초과(20.1) |
| `review` | 커밋은 되고 목록에 남는다. 확인하면 사라진다 | 유닛이 바뀌어 원고가 낡았을 수 있음, 하위 유닛이 바뀌어 상위 summary가 낡았을 수 있음, 원문이 바뀌어 번역이 낡음, 대사가 바뀌어 음성이 낡음, 승인된 원고가 바뀜, audit이 낡았을 수 있음 |

- `warning`은 현재 파일 상태에서 매번 다시 계산하며 진단 자체는 기록하지 않는다. `review`는 의존 대상이 바뀐 사실을 확인할 때까지 남는다.
- CLI와 JSON 출력은 수준을 `error`, `warning`, `review`로 표기하고, GUI는 한국어 라벨(오류, 경고, 검토 필요)로 표시한다.
- core는 진단을 종류, 대상, 인자로 구성된 데이터로 만들고 메시지 문장은 만들지 않는다. 문장은 CLI가 영어로, GUI가 한국어로 진단 종류별로 렌더링한다. 쓰기 충돌, 포맷 버전 거부처럼 GUI에 노출되는 core 오류도 같은 방식으로 다룬다.
- 모든 진단에 `<종류>@<대상>` 형식의 진단 키를 붙인다. 예: `unreachable@SCN-f7k2`, `softlock@SCN-g5h6:doubted`, `assertion@old_key_payoff`.

새 진단과 기존 진단:

- 커밋과 `lit check`는 스냅샷 기준의 진단과 비교해 이번 변경이 새로 만든 진단, 이미 있던 진단, 해결된 진단을 나눠 보여 준다.
- 스냅샷의 진단은 내용 해시 기준으로 캐시한 분석 결과를 사용한다.

진단 억제:

- 작업 중이라 아직 도달할 수 없는 유닛이나 의도한 예외가 계속 보고되면 다른 `warning`까지 읽지 않게 되므로, `warning`은 사유를 기록해 억제할 수 있다. `error`와 `review`는 억제할 수 없다.
- `lit suppress add <진단 키> --reason <사유>`로 억제한다. 억제 기록은 `suppressions.yaml`에 (진단 키, 사유)로 저장한다.
- 커밋 시점에 진단이 사라졌으면 억제 기록을 삭제하므로, 같은 진단이 나중에 다시 생기면 다시 보고된다. 대상 리소스의 해시로 억제를 풀지 않는 이유는, 도달할 수 없는 유닛처럼 진단이 대상 밖의 변경에 달려 있거나 작업 중인 대상이 자주 편집되면 억제가 의도와 다르게 풀리기 때문이다.
- 진단 키가 원고 블록을 가리키면(이름 유출 등) 블록 텍스트의 해시도 저장하고, 해시가 달라지면 억제가 풀린다.
- 억제한 진단은 목록에서 빼고 개수만 표시한다. `lit check --suppressed`는 억제한 진단을 사유와 함께 보여 준다.

`review`를 만드는 의존 관계:

| 대상 | 의존 대상 |
| --- | --- |
| 원고 섹션 | 대응 유닛의 summary, body, cast, outcomes |
| 유닛 summary | 자식 유닛의 summary |
| ref | 원본 블록의 텍스트 |
| 번역 항목 | 원문 텍스트 |
| 음성(kit 매니페스트) | 대사 텍스트 |
| 원고 승인(15.13) | 승인 당시의 노출 블록 텍스트 |
| 합류·진행 순서 audit(16.5) | audit 입력 |

- `review` 확인 기록은 리뷰 기록(`reviews/<shard>.yaml`)에 (대상, 의존 대상, 확인 당시 의존 대상의 해시)로 저장한다. 의존 대상의 현재 해시가 기록과 다르면 `review`가 된다. 기록이 없는 대상은 처음 커밋될 때 그 시점의 해시로 기록한다.
- `lit review ls`로 남은 `review`를 조회하고, 반영을 마친 대상은 `lit review ack <대상...>`(GUI의 확인 처리)로 확인한다. 대상을 고쳐도 확인하기 전까지는 `review`가 남는다.
- 번역 항목은 원문 해시를 자체적으로 저장하므로(17.2) 리뷰 기록을 사용하지 않는다. 다시 번역하거나 확인하면 `src`가 현재 원문 해시로 갱신된다.
- 음성은 kit 매니페스트의 텍스트 해시와 비교한다. 문장부호만 고친 경우처럼 다시 녹음하지 않고 유지하려면 확인하며, 이때 (대사 ID, 언어, 현재 텍스트 해시)를 리뷰 기록에 남긴다.

### 4.3 원고 ID 보정

- 파일에 ID가 있는 블록은 해당 ID를 그대로 사용한다. 다른 리소스의 스냅샷에 있던 ID면 블록 이동으로 보고, 번역 항목을 새 리소스의 번역 테이블로 옮긴다.
- ID가 없는 블록은 스냅샷의 블록과 짝을 찾는다. 블록 순서를 보존하는 정렬에 텍스트 유사도를 함께 사용하므로, 짧고 똑같은 대사도 앞뒤 블록으로 위치가 정해지면 짝이 확실하다.
  - 짝이 확실하면 기존 ID를 복구한다.
  - 짝이 애매하면(대사 분할·병합, 앞뒤 블록으로도 위치가 정해지지 않는 같은 대사 등) 후보를 보여 주고, 사용자가 짝을 고르거나 새 ID 부여를 선택할 때까지 커밋하지 않는다.
  - 짝이 없으면 새 ID를 부여한다.
- 같은 ID가 둘 이상이면 스냅샷 위치와 맞는 쪽이 ID를 유지하고 나머지에는 새 ID를 부여한다.
- 텍스트가 바뀐 블록은 ID를 유지하고, 번역·음성 낡음을 `review`로 올린다.
- `lit ms ids <리소스>`는 커밋하지 않고 ID 보정만 실행해 파일에 기록한다. 애매한 짝은 블록의 줄 번호와 후보 ID를 출력하며, `--pick <줄>=<ID>`나 `--new <줄>`로 정한다. 에이전트는 이 명령으로 애매한 짝을 해결한 뒤 커밋한다.

### 4.4 git 연동

- git 커밋 전에 커밋한다. `lit hook install`이 git pre-commit hook을 설치하며, hook은 스테이징된 `.lit/` 커밋 대상 파일이 스냅샷과 다르면 git 커밋을 막는다.
  - 스테이징하지 않은 작업 중 변경과 커밋 대상이 아닌 파일(4.1)은 검사하지 않는다. GUI 편집은 바로 저장되어 작업 중에는 커밋되지 않은 변경이 거의 항상 있으므로, 이를 막으면 게임 코드의 git 커밋까지 막히기 때문이다.
- 스냅샷은 확인 기준점(4.6)과 같은 방식으로 git 커밋 객체로 저장하고 `refs/lit/snapshot`이 가리킨다. 캐시를 지워도 유지되며, hook은 스테이징 영역과 스냅샷을 git으로 바로 비교한다. 기기별 상태이며 브랜치 이력에는 나타나지 않는다.
- 스냅샷이 없으면(새 clone) git HEAD의 파일로 스냅샷을 만든다.

### 4.5 포맷 마이그레이션

- `project.yaml`의 `format`이 lit이 지원하는 버전과 다르면 조회와 커밋을 거부하고 `lit migrate`를 안내한다.
- 마이그레이션은 모든 ID를 보존한다.

### 4.6 변경 확인

사람은 원본 파일을 읽지 않고 에이전트는 커밋까지 직접 실행하므로, 커밋과 별개로 사람이 에이전트의 변경을 확인하는 단계를 둔다.

- 확인 기준점은 리소스별로 사람이 마지막으로 확인한 버전이다. `lit diff`는 기본적으로 확인 기준점과 현재 파일을 비교한다.
- `--from`, `--to`로 확인 기준점(`seen`), 스냅샷(`snapshot`), git 리비전·태그, 현재 파일(`work`, `--to`의 기본값)을 비교 기준으로 지정할 수 있다. 출시 태그 이후의 변경이나 번역을 넘긴 시점 이후의 변경을 확인할 때 사용한다.
- 비교는 텍스트 diff가 아니라 양쪽을 파싱한 도메인 모델을 ID·키 기준으로 짝지어 계산한다. 블록 이동이 삭제와 추가로 보이거나 서식 정리가 변경으로 보이지 않는다.

  | 대상 | 보고하는 변경 |
  | --- | --- |
  | 리소스 | 추가, 삭제, 필드 변경 |
  | link | 추가, 삭제, 조건·outcome·canon 변경 |
  | 원고 | 블록 추가, 삭제, 이동, 텍스트·화자·청자 변경, 분기 구조 변경 |
  | 분석 결과 | 도달할 수 없게 된 유닛, 새로 생기거나 해결된 진단, 플롯 끝 outcome의 도달 여부 변화 |

- 분석 결과 비교에 필요한 양쪽의 분석 결과는 내용 해시 기준으로 캐시한다.
- `lit seen <리소스...>`(GUI의 확인 버튼)는 리소스의 현재 버전을 확인 기준점으로 기록한다. 리소스 단위로 기록하므로 일부만 확인하고 나머지는 나중에 확인할 수 있다.
- `lit diff revert <변경 키>`는 변경 하나를 비교 기준의 값으로 되돌린다. 변경 키는 `lit diff`가 변경마다 출력한다. 텍스트 패치가 아니라 도메인 연산으로 실행하며, 되돌린 결과에 생긴 불일치(삭제된 outcome에 속한 link만 되살린 경우 등)는 커밋 검증이 잡는다.
- 확인 기준점은 리소스별로 확인한 버전의 파일을 담은 git 커밋 객체로 저장하고 `refs/lit/seen`이 가리킨다. git 커밋하지 않은 버전도 저장할 수 있고, 브랜치 이력에는 나타나지 않는다. 기기별 상태이며, 기준점이 없으면 git HEAD로 만든다.

## 5. 식별자

### 5.1 랜덤 ID

| 대상 | 형식 | 예시 |
| --- | --- | --- |
| 플롯 유닛 | 계층 접두어 + `-` + 랜덤 부분 | `SCN-f7k2` |
| 타임라인 포인트 | `TLP-` + 랜덤 부분 | `TLP-k3q1` |
| 원고 섹션 | `MS-` + 랜덤 부분 | `MS-k3q9` |
| exemplar | `EX-` + 랜덤 부분 | `EX-v8r2` |
| 지침 | `GL-` + 랜덤 부분 | `GL-k4d2` |
| ref | `RF-` + 랜덤 부분 | `RF-x2qa` |
| reaction set | `RX-` + 랜덤 부분 | `RX-t6b3` |
| 텍스트 문서 | `TX-` + 랜덤 부분 | `TX-p7w1` |
| 코멘트 | `CM-` + 랜덤 부분 | `CM-r2xa` |
| 용어집 항목 | `TM-` + 랜덤 부분 | `TM-h3n8` |
| 대사 | `ln:` + 랜덤 부분 | `ln:f7k2a` |
| 지문 | `nr:` + 랜덤 부분 | `nr:h4k2p` |
| 선택지 | `ch:` + 랜덤 부분 | `ch:l2m8b` |
| 게임플레이 블록 | `gp:` + 랜덤 부분 | `gp:p9q1d` |
| reaction 후보 묶음 | `rc:` + 랜덤 부분 | `rc:w5n7k` |
| 텍스트 문서 제목 | `tt:` + 랜덤 부분 | `tt:l2m4q` |

- 랜덤 부분은 소문자 base36(`0`~`9`, `a`~`z`)이며 첫 글자는 알파벳(`a`~`z`)이다.
  - ID가 파일명으로 쓰이므로 대문자를 사용하지 않는다. 대소문자를 구분하지 않는 파일시스템(macOS, Windows의 기본 설정)에서는 대소문자만 다른 두 ID가 같은 파일이 되기 때문이다.
  - 첫 글자를 알파벳으로 제한해 짧은 ID가 `ACT-1`, `ACT-2`처럼 순서로 읽히지 않게 한다.
- 랜덤 부분의 길이는 리소스가 `id.length`(기본 4), 원고 블록이 `id.block_length`(기본 5)를 따른다. 플롯 유닛은 계층 스키마의 `id_length`(6.1)로 계층마다 다르게 지정할 수 있다.
  - 원고 블록 ID는 ref, assertion, 프리셋, 진단 키에서 직접 참조하므로 4 미만을 권하지 않는다. 블록이 많은데 ID가 짧으면 잘못 옮겨 적은 ID가 실제 블록과 일치할 가능성이 커진다.
- 길이는 최소 길이이며 발급에만 적용한다.
  - 같은 접두어에서 해당 길이로 만들 수 있는 ID의 절반 넘게 사용 중이면 1자 늘려 발급한다.
  - 읽을 때는 길이를 검사하지 않으므로 설정을 바꿔도 기존 ID는 그대로다.
- ID는 프로젝트 전체에서 고유하다. 발급할 때 기존 ID와 충돌을 검사한다.
- 리소스 ID는 lit만 발급한다. 새 리소스는 `add` 명령(`lit unit add` 등)으로 만들며, 에이전트가 ID를 직접 짓지 않는다. 직접 지은 ID는 앞서 본 ID를 흉내 내는 등 랜덤하지 않아 충돌과 샤드 쏠림이 생기고, 길이 연장 같은 발급 규칙도 적용되지 않기 때문이다.
- 원고 블록은 ID 없이 작성하며, 커밋이나 `lit ms ids`(4.3)가 ID를 부여한다.
- `check`는 ID 형식(접두어, 문자 규칙, 첫 글자)을 검사하며, 형식이 틀리면 `error`다.
- ID는 순서를 담지 않으며 바뀌지 않는다. 유닛을 다른 부모로 옮겨도 ID는 그대로다.
- `TLP`, `MS`, `EX`, `GL`, `RF`, `RX`, `TX`, `CM`, `TM`은 예약 접두어라 계층 접두어로 사용할 수 없다.
- 원고 블록 ID는 소문자 접두어와 콜론(`ln:`)을 사용해 대문자·하이픈 형식의 리소스 ID와 구분한다. 형식이 달라서 계층 접두어와 충돌하지 않으므로 예약할 필요가 없다.

### 5.2 키

- 엔티티, 플롯, 변수, struct 필드, enum 값, 태그, 트레잇, relationship 종류, 커맨드, 이벤트, placeholder, assertion, 이름 붙은 조건은 사람이 읽을 수 있는 키로 식별한다.
- 형식은 `^[a-z][a-z0-9_]*$`(snake_case)다. 하이픈은 조건식에서 뺄셈과 혼동되므로 금지한다.
- 프로젝트 변수 이름, 엔티티 키, 플롯 키, 이름 붙은 조건 키는 하나의 이름 공간을 공유하며 서로 겹칠 수 없다. `misc`는 미분류 플롯의 예약 키다.
- relationship 키는 `<a>~<b>`이며 두 엔티티 키를 사전순으로 정렬한다.
- 표시 이름은 키와 별개이며 언어별로 지정한다. 키를 바꿀 때는 `lit entity rename`, `lit var rename` 등이 모든 참조를 일괄 수정한다. 출시 태그가 있으면 이름 변경을 `compat.yaml`에 기록한다(21.3).

### 5.3 순서 확인

ID가 순서를 담지 않으므로 순서는 명령과 출력으로 제공한다.

- `lit line`: 플롯라인을 순서대로 나열한다. 기본은 canon이고, state나 플레이라인을 지정할 수 있다.
- `lit timeline`: 타임라인 순서로 나열한다.
- CLI 출력과 컨텍스트에는 위치 정보(`ACT-k > SEQ-d4ef > #5`)를 함께 표시한다.

## 6. 계층 스키마와 플롯 유닛

### 6.1 계층 스키마

```yaml
# schema/levels.yaml
levels:
  - name: act
    prefix: ACT
    id_length: 1
    description: 이야기의 큰 국면
    context: all
  - name: sequence
    prefix: SEQ
    description: 하나의 목표나 사건으로 묶인 scene 묶음
    required: false
    context: path
  - name: scene
    prefix: SCN
    description: 한 장소, 한 시간대에서 일어나는 장면
    base: true
    context: { recent: 5 }
    fields:
      tone: { type: tone, multiple: true }
  - name: beat
    prefix: BT
    description: scene 안의 감정·행동 전환 단위
    required: false
    context: none
    fields:
      tone: { type: tone, multiple: true }
```

| 속성 | 의미 |
| --- | --- |
| `name` | 계층 키 |
| `prefix` | ID 접두어 |
| `id_length` | ID 랜덤 부분의 최소 길이(5.1). 생략하면 `id.length`를 따른다 |
| `description` | 계층 설명. 에이전트 컨텍스트에 포함된다 |
| `required` | 필수 여부. 기본 true |
| `base` | 기본 계층 여부. 정확히 한 계층만 지정한다 |
| `context` | 컨텍스트 조립 정책(16.1) |
| `fields` | 계층 전용 필드. 필드 스키마(10.3)를 따른다 |

규칙:

- 최상위 계층과 기본 계층은 필수다. 중간 계층과 기본 계층 아래 계층만 선택으로 지정할 수 있다.
- 같은 부모의 자식은 모두 같은 계층이다. 선택 계층을 건너뛰면 해당 부모의 모든 자식이 함께 건너뛴다.
- 유닛은 `parent`로 부모 하나만 가리키므로 포함 관계는 트리(포함 트리)를 이룬다.
- 기본 템플릿은 act, sequence, scene, beat이며, 프로젝트를 만들 때 사용한다.
- 계층 스키마는 프로젝트 전체에 하나다. 서브 플롯은 선택 계층을 건너뛰는 방식으로 더 얕은 구조를 사용할 수 있다.

### 6.2 공통 필드

| 필드 | 의미 |
| --- | --- |
| `id`, `parent`, `title` | 식별자, 부모 유닛, 제목 |
| `summary` | 사람과 에이전트가 빠르게 파악하기 위한 요약 |
| body | 본문(마크다운) |
| `tags` | 태그 |
| `tlp` | 타임라인 포인트. 없으면 가장 가까운 조상의 것을 상속하고, 조상에도 없으면 시점 미정이다(9.2) |
| `trigger` | 진입 트리거(8.3). `auto` 또는 이벤트(예: `talk(elder)`). 바깥에서 이 유닛으로 새로 들어올 때만 적용하며 하위 유닛에 상속하지 않는다(7.5) |
| `locals` | 유닛 로컬 변수. 말단 유닛에만 정의한다(13.1) |
| `assumes` | assumption. 이 유닛에 도달하는 모든 경로에서 진입 시점에 참이어야 하는 조건(7.8) |
| `on_enter` | 진입 effect |
| `may_change` | outcome 없이 원고에서 바꿀 수 있는 변수 |
| `outcomes` | outcome 정의. 상위 유닛의 outcome은 하위 유닛의 끝 outcome으로 정해진다(7.5) |
| `next` | link |
| `target_length` | 목표 분량(원문 글자 수). 해당 유닛과 하위 유닛의 원고 전체(모든 갈래 합계)를 기준으로 실측과 비교한다(20.3) |
| 계층 전용 필드 | 계층 스키마 `fields`에 정의한 필드(tone 등) |

미분류 플롯의 최상위 계층 유닛(에피소드)은 플롯 설정 대신 다음 필드를 사용한다(8.2).

| 필드 | 의미 |
| --- | --- |
| `starts_when` | 에피소드 시작 조건. null이면 처음부터 후보가 된다 |
| `priority` | 자동 진행 시 후보 선택 우선순위 |
| `folder` | 사이드바 폴더(23.6) |

### 6.3 기본 계층 필드

| 필드 | 의미 |
| --- | --- |
| `time` | 작중 현재 기준 시간 위치. `past`, `present`, `future` |
| `cast` | 등장 캐릭터 엔티티 키 목록 |
| `presence` | 출연 조건. cast 중 state에 따라 등장 여부가 달라지는 캐릭터의 조건 |
| `pov` | 시점 인물. `cast` 중 하나 |
| `entities` | 관련 엔티티(아이템, lore 등) |
| `location` | 장소. `location` 트레잇 엔티티 |

```yaml
cast: [alice, bob, carol]
presence:
  carol: "carol.in_party && carol.alive"
```

- 동행 여부가 갈리는 동료나 죽었을 수 있는 캐릭터에 출연 조건을 지정한다. `presence`에 없는 cast는 항상 등장한다.
- 출연 조건이 있는 캐릭터가 화자·청자인 블록은 해당 위치의 도달 가능한 모든 state에서 출연 조건이 참이어야 하며, 아니면 `warning`이다(15.5).

파생 규칙:

- 기본 계층 위 유닛의 `cast`, `entities`는 하위 기본 계층 유닛 값의 합집합으로 계산하며 저장하지 않는다.
- 기본 계층 아래 유닛은 `cast` 등을 지정할 수 있고, 지정한 값은 기본 계층 유닛 값의 부분집합이어야 한다. 지정하지 않으면 기본 계층 유닛 값을 따른다. `presence`는 기본 계층 유닛 값을 그대로 상속한다.

### 6.4 유닛 파일 예시

```markdown
---
id: SCN-f7k2
parent: SEQ-d4ef
title: 항구의 재회
summary: 앨리스가 3년 만에 항구에서 밥과 재회한다.
time: past
cast: [alice, bob]
pov: alice
entities: [old_key]
location: harbor
tone: [tense]
tags: [reunion]
tlp: TLP-k3q1
assumes: "alice~bob.estranged"
on_enter: "chapter = 2"
may_change: [alice~>bob.trust]
locals:
  lied: { type: bool, default: false, label: 거짓말 여부, description: 앨리스가 이 장면에서 거짓말을 했는지 }
outcomes:
  trusted:
    label: 밥이 앨리스를 믿는다
    effects: "alice~bob.estranged = false"
  doubted:
    label: 밥이 의심을 거두지 않는다
next:
  - to: SCN-a9b1
    outcome: trusted
  - to: SCN-c3d4
    outcome: doubted
    when: "gold >= 1000"
  - to: SCN-g5h6
    outcome: doubted
    when: "gold < 1000"
  - to: SCN-r8s9
    outcome: doubted
    when: "gold < 1000"
    proposal: true
---

비 내리는 항구. 앨리스는 밥이 아직 자신을 원망한다고 생각한다. ...
```

## 7. Link와 분기

### 7.1 Link

- 모든 계층에서 같은 계층 유닛끼리 link로 잇는다. link 그래프는 DAG이며 순환을 허용하지 않는다.
- link는 출발 유닛의 `next`에 저장한다.
- 부모가 다른 유닛끼리도 link로 이을 수 있으며, 이때 계층 간 규칙(7.5)을 따른다.

| 속성 | 의미 |
| --- | --- |
| `to` | 도착 유닛 |
| `outcome` | 소속 outcome. 생략하면 `default` |
| `when` | 조건(선언형 또는 JS) |
| `proposal` | true면 기획용 대안이며 canon이 아니다 |
| `strict` | true면 이 link가 열려 있는 동안 도착 유닛만 후보가 되어 다른 플롯 유닛이 끼어들 수 없다(8.3) |

### 7.2 outcome과 진행

- outcome은 유닛이 끝나는 방식이며 이름, 표시 이름, effect로 구성된다.
- outcome을 정의하지 않은 유닛은 암묵적인 `default` outcome 하나를 가진다.
- 유닛이 끝날 때 확정하는 것은 outcome과 outcome effect뿐이며, 다음 유닛은 정하지 않는다.
  1. outcome을 결정한다. 말단 유닛은 원고가 있으면 원고의 결과 지정(`=> 이름`)이, 원고가 없으면 플레이 중 사용자가 결정한다. outcome이 하나면 자동으로 정해진다. 상위 유닛의 outcome은 하위 유닛의 끝 outcome으로 정해진다(7.5).
  2. outcome의 effect를 적용한다.
- 다음 유닛은 플레이라인 후보(8.3)를 모을 때마다 정한다. 여러 플롯이 동시에 진행되므로 유닛이 끝난 뒤 다음 유닛을 고르기 전까지 다른 플롯이 state를 바꿀 수 있기 때문이다.
  - 끝난 유닛의 outcome에 속한 canon link 중, 후보를 모으는 시점의 state에서 조건을 만족하는 link가 열린다. 열린 link의 도착 유닛이 후보가 된다.
  - link를 따라 진입하면 같은 유닛·outcome에 속한 나머지 link는 닫힌다. 이후 조건이 바뀌어도 다른 갈래는 열리지 않는다.
  - 열린 link가 없으면 조건이 바뀔 때까지 기다린다. 그동안 다른 플롯은 계속 진행된다.
- 플롯별 현재 위치는 저장하지 않으며, 필요하면 방문 기록에서 계산한다.
- 유닛이 끝나는 시점의 값으로 갈래를 고정하려면 outcome으로 나눈다. outcome은 유닛이 끝날 때 확정되고, `when`은 다음 유닛을 고를 때 평가된다.
- 플롯을 가르지 않는 변수 변화(호감도 +1 등)는 outcome으로 만들지 않고 `may_change`에 선언한 뒤 원고에서 바꾼다.
- 기획 초기에는 outcome만 정의해 두고, 원고는 각 outcome에 이르는 과정을 구현한다.

### 7.3 조건 분기와 proposal

- 조건 분기는 같은 outcome 안에서 `when`으로 갈라진다.
- `when`은 진행을 기다리게 하는 데도 사용한다. 예를 들어 서브 플롯 link에 메인 플롯의 진행 조건을 지정하면, 메인 플롯이 해당 지점에 도달할 때까지 서브 플롯이 기다린다.
- proposal은 같은 outcome·조건에서 갈라지는 대안이다. `proposal: true`인 link는 canon이 아니며, `lit link canon`으로 canon을 바꾼다.
- proposal link도 이후 canon 유닛으로 합류할 수 있다.
- canon 1줄 규칙: 각 유닛·outcome에 대해 도달 가능한 모든 state에서 동시에 열리는 canon link가 최대 하나여야 한다.
- softlock: outcome에 canon link가 있는데 어떤 도달 경로에서 그중 어느 것도 끝내 열릴 수 없으면 `warning`으로 보고한다. 외부 변수는 언제든 바뀔 수 있는 값으로 취급한다.

### 7.4 진입 effect

- `on_enter`는 어느 link로 들어오든 적용하는 effect다. 합류하는 유닛에서 같은 effect를 link마다 중복 작성하지 않기 위해 사용한다.
- 유닛 진행 순서는 진입 → `on_enter` → 원고 진행 → outcome 결정 → outcome effect다. 다음 유닛은 7.2에 따라 고른다.

### 7.5 계층 간 규칙

link:

- 두 유닛이 같은 계층 L에 서로 다른 조상을 가진 채 link로 이어지면, 해당 두 조상 사이에도 link가 있어야 한다. 한쪽에 계층 L이 없으면(선택 계층 생략) 그 계층은 검사하지 않는다.
- 상위 link는 양쪽 유닛에 모두 하위 유닛이 생기면 최소 하나의 하위 link로 실현되어야 한다. 한쪽에라도 하위 유닛이 없으면 상위 link가 가장 하위 link로 남는다.
- `outcome`, `when`, `proposal`은 경계를 넘는 link 중 가장 하위 계층 link에만 기록한다.
  - 하위 유닛이 아직 없으면 상위 link가 가장 하위 link이므로 top-down 기획을 그대로 지원한다.
  - 하위 link가 생겼는데 상위 link에 조건이 남아 있으면 `error`로 보고한다. `lit link push-down`이 outcome과 조건을 하위 link로 옮기며, outcome은 같은 이름의 하위 유닛 outcome이 된다.
  - GUI는 상위 link에 하위 link의 조건을 모아 보여 준다.
- 도달 가능성, canon 1줄 규칙 등 경로 분석은 가장 하위 계층 link 기준으로 계산한다.

진행:

- 플레이라인은 말단 유닛 단위로 진행한다. 후보의 도착 유닛이나 시작 유닛이 상위 유닛이면 진입 자식을 따라 말단 유닛까지 내려간 유닛이 후보가 된다.
- 하위 link를 따라 들어오면 해당 link의 도착 유닛이 진입 자식이다. 그 밖의 경우(플롯·에피소드 시작, 하위 link 없이 상위 계층 link로 들어오는 경우)에는 시작 자식이 진입 자식이다. 시작 자식은 들어오는 link가 없는 자식이며, 하위 link 없이 진입할 수 있는 상위 유닛은 시작 자식이 정확히 하나여야 한다.
- 진입은 바깥 유닛부터 처리한다. 새로 진입하는 상위 유닛의 `assumes` 검사와 `on_enter`를 진입 자식보다 먼저 처리하며, `visited()`는 진입 시점부터 참이다.
- 상위 유닛은 하위 경로가 상위 유닛 밖으로 나갈 때 끝난다.
  - 경계를 넘는 하위 link를 따라 나가면 outcome 없이 끝난다.
  - 하위 유닛이 나가는 link가 없는 outcome으로 끝나면, 상위 유닛은 같은 이름의 outcome으로 끝나고 하위 outcome effect 다음에 해당 outcome effect를 적용한다. 상위 유닛에 outcome을 정의하지 않았으면 `default`로 끝나며, 정의했는데 같은 이름이 없으면 `error`다.
  - 따라서 top-down으로 정의한 상위 outcome은 하위 유닛을 추가한 뒤에도 하위 유닛의 끝 outcome으로 실현된다.
- 진입 트리거는 새로 진입하는 유닛 중 `trigger`를 지정한 가장 바깥 유닛의 값을 사용하고, 지정한 유닛이 없으면 `auto`다. 이미 진행 중인 상위 유닛의 `trigger`는 하위 유닛 사이를 이동할 때 다시 적용하지 않는다.
- 로컬 변수는 말단 유닛에만 정의할 수 있다(13.1).

### 7.6 플롯의 시작과 끝

- 플롯 시작 유닛은 들어오는 link가 없는 최상위 계층 유닛이며 `plot.yaml`의 `start`로 지정한다. 미분류 플롯은 각 에피소드의 최상위 계층 유닛이 시작 유닛이다(8.2).
- 시작 유닛에서 도달할 수 없는 유닛은 `warning`으로 보고한다. proposal link를 거쳐야만 도달하는 유닛은 기획용 대안이므로 보고하지 않는다.
- 최상위 계층 유닛이 나가는 link가 없는 outcome으로 끝나면 플롯의 끝이다. 하위 유닛의 끝 outcome은 7.5에 따라 상위 유닛으로 이어진다. link가 있지만 열리지 않은 상태는 끝이 아니라 대기다.

### 7.7 JS 조건

선언형 조건으로 표현하기 어려운 분기는 JS로 작성할 수 있다.

```yaml
when:
  js: scripts/route_check.js
  reads: [main.route, alice.secret_known, alice~>bob.trust]
```

- 스크립트는 `vars`를 받아 boolean을 반환하는 순수 함수다.
- QuickJS(wasm) 샌드박스에서 I/O 없이 실행하며 시간 제한을 둔다.
- `reads`에 선언하지 않은 변수에 접근하면 실행 오류가 난다.
- 조건 계산에만 사용한다. effect와 커맨드는 선언형으로만 작성한다.
- Unity 내보내기 대상 분기에서 JS 조건을 사용하면 `check`가 `warning`으로 보고한다(21.2).

### 7.8 assertion

분기 조합이 많아 사람이나 에이전트가 모든 경로를 읽을 수 없으므로, 작가의 의도를 assertion으로 기록하고 도달성 분석(20.1)으로 검증한다.

assumption은 특정 지점에서 state가 만족해야 하는 조건이다.

- 유닛의 `assumes`: 유닛에 진입하는 시점에 참이어야 한다.
- 원고의 `?! 조건` 블록: 원고 흐름에서 해당 위치에 도달하는 시점에 참이어야 한다(15.2).
- assumption은 갈래를 가르지 않는다. 조건이 거짓인 도달 경로가 있으면 assertion 위반이다. 예를 들어 비밀을 언급하는 대사 앞에 `?! bob.secret_known`을 작성하면, 비밀을 듣지 않고 이 대사에 도달하는 경로를 찾아 보고한다.

path assertion은 `assertions.yaml`에 작성한다. 대상은 유닛 ID나 원고 블록 ID다.

```yaml
# assertions.yaml
old_key_payoff:
  kind: payoff
  setup: [ln:f7k4d]
  payoff: [SCN-c3d4, ln:a9q2m]
  description: 낡은 열쇠 복선은 반드시 회수한다
alice_arc:
  kind: order
  items: [SCN-n1a1, SCN-h2b2, SCN-w3c3]
  description: 앨리스의 아크는 부정, 대면, 수용 순서로 진행한다
single_ending:
  kind: exclusive
  items: [SCN-x8e1, SCN-y8e2]
  level: error
  description: 두 엔딩 장면은 한 경로에 함께 나오지 않는다
every_path_ends:
  kind: exists
  items: [SCN-x8e1, SCN-y8e2, SCN-z8e3]
  description: 모든 완료 경로는 엔딩 장면 중 하나에 도달한다
spy_reveal_first:
  kind: precede
  before: [ln:f7k9a, nr:m5p2q]
  items: [ln:h8q2b]
  description: 밥의 정체를 언급하기 전에 정체가 드러나야 한다
```

| 종류 | 의미 |
| --- | --- |
| `payoff` | `setup` 중 하나를 지난 모든 완료 경로는 그 뒤에 `payoff` 중 하나를 지나야 한다 |
| `order` | `items` 중 한 경로에 함께 나오는 항목은 나열한 순서를 지켜야 한다 |
| `exclusive` | `items` 중 둘 이상이 한 경로에 함께 나올 수 없다. 같은 설명을 한 경로에서 두 번 하지 않게 할 때도 사용한다 |
| `exists` | 모든 완료 경로는 `items` 중 하나 이상을 지나야 한다 |
| `precede` | `items` 중 하나를 지나는 모든 경로는 그 전에 `before` 중 하나를 지나야 한다 |

- 경로는 플레이라인 기준이다. 완료 경로는 더 이상 후보(유닛, state를 바꾸는 reaction 후보)가 생길 수 없는 state까지 이어진 플레이라인이다. 지금 열린 link가 없어도 다른 플롯의 진행, reaction, 외부 변수 변화로 열릴 수 있으면 완료가 아니라 대기다. 따라서 다른 플롯에서 회수하는 복선은 해당 플롯을 진행하지 않고 끝나는 플레이라인이 있으면 위반이다.
- 위반은 `warning`이다. `assertions.yaml`의 assertion에 `level: error`를 지정하면 `error`로 처리해 커밋을 막는다.
- `foreshadowing` 같은 태그는 분류용이며, 회수 여부 검증은 `payoff` assertion이 담당한다.
- 핵심 정보의 공개 순서처럼 결정적으로 검사해야 하는 내용은 `precede`나 assumption으로 기록한다. 그 밖의 정보 정합성은 audit(16.5)으로 확인한다.

## 8. 플롯과 플레이라인

### 8.1 플롯

```yaml
# plots/main/plot.yaml
key: main
title: 메인 플롯
start: ACT-f
starts_when: null          # null이면 처음부터 진행
priority: 0                # 자동 진행 시 후보 선택 우선순위
tags: [main_story]
folder: 주요 플롯           # 사이드바 폴더(23.6)
variables:
  route:
    type: enum
    values: { none: 미정, alice: 앨리스 루트, bob: 밥 루트 }
    default: none
    label: 루트
    description: 진행 중인 캐릭터 루트
```

- 서브 플롯(퀘스트 서사 등)은 `starts_when`으로 시작 조건을 지정한다.
- 조건에서 다른 플롯의 변수와 `visited()`를 참조할 수 있다. 다른 플롯 유닛을 봤는지는 link가 아니라 조건으로 표현한다.
- 메인 스토리와 세력 스토리처럼 분량 있는 플롯은 여러 개가 동시에 진행될 수 있으므로 메인 플롯을 따로 구분하지 않는다. 플롯의 성격은 태그(12.1)로, 사이드바 정리는 폴더(23.6)로 표현한다.
- 단발성 서브 플롯은 별도 플롯 대신 미분류 플롯의 에피소드로 작성한다(8.2).

### 8.2 미분류 플롯

단발성 서브 플롯마다 플롯을 만들면 플롯이 수백 개로 늘어나므로, 독립 에피소드는 내장 플롯인 미분류 플롯(`misc`)에 모은다.

- 미분류 플롯의 최상위 계층 유닛 하나와 그 하위 유닛이 에피소드 하나다. 에피소드는 유닛 ID로 식별하므로 플롯 키가 필요 없다.
- `plot.yaml`이 없으며, 에피소드마다 `starts_when`, `priority`, `folder`를 최상위 계층 유닛에 지정한다(6.2).
- 최상위 계층 유닛끼리는 link로 이을 수 없다. 에피소드 안에서는 일반 플롯과 같이 link로 잇는다.
- 진행 위치를 저장하지 않으므로(7.2) 여러 에피소드가 동시에 진행될 수 있다.
- 미분류 플롯은 플롯 변수를 갖지 않는다. 에피소드에 상태 변수가 필요하면 `lit plot promote`로 일반 플롯으로 승격한다. 유닛 ID는 그대로 유지된다.
- 컨텍스트 조립과 경로 분석은 에피소드 단위로 처리한다. 다른 에피소드의 유닛은 계층별 포함 정책(16.1)의 대상이 아니다.
- 최상위 계층이 필수이므로(6.1) scene 하나로 끝나는 에피소드도 최상위 계층 유닛이 필요하다.

### 8.3 플레이라인

- 플레이 중 다음에 진행할 수 있는 유닛 후보를 모든 플롯에서 모으고, 그중 하나를 골라 진행한다. 이렇게 이어진 진행 기록이 플레이라인이다.
- 후보:
  - 열린 link(7.2)의 도착 유닛
  - 시작 조건을 만족한, 아직 시작하지 않은 플롯의 시작 유닛과 미분류 에피소드
- 직전에 끝난 유닛의 `strict` link가 열려 있으면 그 도착 유닛만 후보가 된다.
- 사용자가 직접 고르거나, 자동 진행에서는 `priority`와 현재 플롯 우선 규칙으로 고른다.
- 게임에서는 진입 트리거(`trigger`)가 후보를 시작한다. `auto`는 후보가 되면 게임이 바로 시작하고, 이벤트 트리거는 해당 이벤트가 발생하면 시작한다. 예를 들어 장로에게 말을 걸면 시작되는 서브 스토리는 시작 유닛에 `trigger: talk(elder)`를 지정한다.
- 같은 이벤트에 진입 트리거 후보와 reaction(15.4)이 함께 걸리면 유닛 시작이 우선하며, reaction은 실행하지 않는다. 같은 이벤트로 시작하는 후보가 여럿이면 자동 진행과 같은 규칙으로 하나를 고른다.
- 유닛 사이에는 state를 바꾸는 reaction 후보(15.4)가 실행될 수 있으며, 실행 기록도 플레이라인에 포함한다.
- 플레이라인은 시나리오의 입력 순서로 저장한다(19장).

## 9. 타임라인

### 9.1 타임라인 포인트

```yaml
# timeline/p.yaml
- id: TLP-p8zr
  order: a0
  label: 환상향 성립
  body: 박리 결계가 세워져 바깥 세계와 분리된다. ...

# timeline/k.yaml
- id: TLP-k3q1
  order: a1
  label: 3년 전 겨울
```

- 포인트는 ID 기준 샤드 파일(3.2)에 나뉘어 저장되므로 작중 시간 순서는 `order`로 정한다. `order`는 fractional indexing 키라서 어떤 두 키 사이에도 새 키를 만들 수 있고, 포인트를 넣거나 옮길 때 다른 포인트를 다시 쓰지 않는다.
- `order`는 lit이 계산하며 직접 수정하지 않는다. 포인트 추가와 이동은 `lit tlp add --after|--before <TLP>`와 `lit tlp mv TLP-x --after|--before TLP-y`(GUI의 드래그 포함)로 한다. 형식이 틀렸거나 같은 키가 둘 이상이면 `check`가 `error`로 보고한다.
- 순서대로 볼 때는 `lit timeline`을 사용한다(5.3).
- `label`은 선택이며 작중 날짜나 "+3년" 같은 자유 텍스트다.
- `body`는 선택이며 플롯 유닛과 독립된 포인트(세계관 사건, 유닛 기획 전의 역사 설계)에만 사용한다. 유닛을 가리키는 용도라면 비워 둔다.
- 여러 유닛이 같은 포인트를 참조할 수 있다(동시에 일어나는 사건).

### 9.2 참조와 상속

- 유닛은 `tlp`로 포인트를 참조하며, 없으면 가장 가까운 조상의 것을 상속한다. 조상에도 없으면 시점 미정이다.
- 시점 미정은 언제든 진행할 수 있는 에피소드나 서브 플롯처럼 작중 시점이 정해지지 않은 유닛에 사용한다.
- lore 엔티티, relationship phase, temporal 필드 값(10.3)도 포인트를 참조한다.

### 9.3 조회와 검증

- 경로(canon 또는 플레이라인)의 유닛을 포인트 순서로 나열하면 작중 시간 순서가 된다. 플롯라인 순서와 비교해 회상·예지 구간을 확인할 수 있다.
- `check`는 기본 계층 유닛의 `time`이 포인트 순서와 어긋나면 `warning`으로 보고한다. 기준이 되는 현재는 경로상 직전 `present` 유닛의 포인트다.
- 시점 미정 유닛은 타임라인 순서와 `time` 검사에서 제외하며, `lit timeline`은 이를 따로 나열한다.

## 10. 엔티티

### 10.1 구조

```markdown
---
key: alice
name: 앨리스
aliases: [앨리]
traits: [character]
tags: [protagonist]
fields:
  age:
    - { from: TLP-k3q1, value: 16 }
    - { from: TLP-m2wd, value: 19 }
  expressions: [neutral, smile, angry, cry]
variables:
  secret_known: { type: bool, default: false, label: 비밀 인지, description: 앨리스가 밥의 비밀을 알게 되었는지 }
summary: 항구 마을 출신의 견습 항해사.
---

설정 본문 ...
```

| 필드 | 의미 |
| --- | --- |
| `key` | 엔티티 키 |
| `name`, `aliases` | 원문 표시 이름과 별칭. 번역은 용어집이 담당한다 |
| `display_names` | state에 따라 바뀌는 표시 이름(10.4) |
| `traits` | 트레잇 목록 |
| `fields` | 트레잇이 정의한 필드 값 |
| `variables` | 트레잇 기본 변수 외의 엔티티 고유 변수 |
| `tlp` | lore 엔티티의 타임라인 포인트 |
| `tags`, `summary`, body | 태그, 요약, 설명 |
| `folder` | 사이드바 폴더(23.6) |

### 10.2 트레잇

내장 트레잇은 lit이 특별하게 처리하는 트레잇이다.

| 트레잇 | lit의 처리 |
| --- | --- |
| `character` | 화자·청자, POV, cast 대상. 표정 목록(`expressions`) 필드 제공. kit 보이스 프로필 연결 대상 |
| `location` | 기본 계층 `location` 대상 |
| `item` | 물건 |
| `lore` | 세계관 개념. 타임라인 포인트 연결, 컨텍스트에서 세계관 설정으로 분류 |

- 트레잇이 없는 엔티티는 others로 취급한다.
- 트레잇은 여러 개를 함께 붙일 수 있다. 예를 들어 말하는 검은 `character` + `item`, 환상향은 `location` + `lore`다.

`schema/traits.yaml`에서 내장 트레잇을 확장하거나 커스텀 트레잇을 정의한다.

```yaml
character:                       # 내장 트레잇 확장
  variables: character_state     # struct 타입. 모든 캐릭터에 alive 등이 생긴다
item:                            # 내장 트레잇 확장
  fields:
    flavor: { type: text, localized: true }  # 게임에 노출되는 플레이버 텍스트
faction:                         # 커스텀 트레잇
  description: 세력, 조직
  fields:
    leader: { type: ref, trait: character }
    motto: { type: text }
  variables:
    reputation: { type: int, range: [-3, 3], default: 0, label: 평판, description: 플레이어에 대한 세력의 평판 }
quest:                           # 게임 기획 참고 정보(1.2). brief는 엔티티 본문에 작성한다
  description: 퀘스트
  fields:
    giver: { type: ref, trait: character }
    objective: { type: text }
  variables: quest_progress
```

- 트레잇은 고유 필드나 변수가 필요할 때만 만든다. 분류만 필요하면 태그를 사용한다(예: 종족).
- lore를 용어, 제도, 역사처럼 세분할 때도 트레잇 대신 lore 전용 태그를 사용한다.
- 서사 작성에 참고하는 게임 기획 정보는 `quest`처럼 커스텀 트레잇으로 담는다. 유닛이 `entities`로 연결하면 컨텍스트에 요약과 진행 변수(`related_entity`, 16.4)가 포함된다. lit은 `objective` 같은 필드의 의미를 해석하지 않는다.

### 10.3 필드 스키마

엔티티 트레잇 필드와 계층 전용 필드가 같은 형식을 사용한다. 필드는 설계 시점의 속성이며 플레이 중 바뀌는 변수와 구분한다.

| 타입 | 의미 |
| --- | --- |
| `text` | 짧은 텍스트 |
| `markdown` | 긴 텍스트 |
| `int`, `bool`, `enum` | 값 |
| `ref` | 엔티티 참조. `trait`으로 대상 트레잇을 제한할 수 있다 |
| `tone` | tone 값 |

| 수식 | 의미 |
| --- | --- |
| `multiple: true` | 목록 |
| `temporal: true` | 타임라인 포인트별로 값이 달라진다. 값은 `{ from: TLP, value }` 목록이다 |
| `required: true` | 필수 |
| `localized: true` | 번역 대상 필드. 게임에 노출되며 번역된다 |

번역 대상 필드:

- 아이템 플레이버 텍스트, 칭호, 챕터 제목처럼 한두 문장인 노출 텍스트에 사용한다. 여러 문단이거나 state에 따라 내용이 달라지는 텍스트는 텍스트 문서(15.10)로 작성한다.
- `text` 타입에만 지정할 수 있으며 `multiple`, `temporal`과 함께 사용할 수 없다.
- 번역 키는 `<소유자>.<필드>`다(예: `old_key.flavor`, `SEQ-d4ef.chapter_title`). 엔티티 키를 rename하면 번역 키도 함께 바뀐다.
- `<엔티티 키>.name`은 엔티티 표시 이름의 번역 키(21.2)이므로 필드 이름으로 `name`을 사용할 수 없다.
- 인라인 표기·placeholder 규칙(15.11)과 용어집 검사(17.4)를 원고와 같이 적용한다.
- 유닛의 `title`, `summary`는 설계용이며 게임에 노출되지 않는다. 챕터 제목처럼 노출할 텍스트는 계층 전용 번역 대상 필드로 정의한다.

### 10.4 표시 이름 변형

정체가 드러나기 전의 인물처럼 state에 따라 표시 이름이 달라지는 엔티티는 `display_names`로 변형을 정의한다.

```yaml
# entities/b/bob.md frontmatter
name: 밥
display_names:
  - { key: stranger, when: "!bob.name_known", name: 낯선 남자 }
```

- 목록 순서대로 조건을 평가해 처음 만족하는 변형을 사용하고, 만족하는 변형이 없으면 `name`을 사용한다.
- 게임이 화자 이름을 표시할 때 조건을 평가하므로 조건에는 게임에 내보내는 일반 변수를 사용한다.
- 번역 키는 `<엔티티 키>.name.<key>`이며 번역 대상 필드와 같이 `i18n/<lang>/fields/<shard>.yaml`에 저장한다.
- 이름 유출: 변형 조건이 참일 수 있는 위치의 노출 블록 텍스트에 `name`이나 `aliases`가 나오면 `warning`이다. 이름을 밝히는 블록은 그 앞에서 조건 변수를 바꾼다. 부분 문자열로 찾으므로 오탐은 진단 억제(4.2)로 처리한다.

## 11. Relationship

### 11.1 구조

```yaml
# relationships/a/alice~bob.yaml
pair: [alice, bob]
phases:
  - from: TLP-k3q1
    type: rival
    summary: 같은 배의 견습생 자리를 두고 경쟁한다.
  - from: TLP-p2lx
    type: lover
variables:
  estranged: { type: bool, default: true, label: 소원함, description: 둘 사이가 멀어진 상태인지 }
directions:
  alice~>bob:
    summary: 겉으로는 경쟁하지만 실력은 인정한다.
    address:
      - { from: TLP-k3q1, call: 밥, speech: casual }
    variables:
      trust: { type: int, range: [0, 5], default: 2, label: 신뢰, description: 앨리스가 밥을 신뢰하는 정도 }
  bob~>alice:
    summary: 앨리스를 넘어야 할 벽으로 여긴다.
    address:
      - { from: TLP-k3q1, call: 앨리스, speech: casual }
      - { from: TLP-p2lx, call: 앨리, speech: casual }
```

- relationship은 두 엔티티 쌍 하나당 리소스 하나이며, 공통 영역과 방향별 영역으로 구성된다.
- `phases`는 타임라인 포인트 이후의 relationship 종류와 요약이다. 분기에 따라 달라지는 부분은 변수로 표현한다.
- 공통 변수 주소는 `alice~bob.estranged`, 방향별 변수 주소는 `alice~>bob.trust`다.
- 방향별 `address`는 화자가 청자를 부르는 호칭(`call`)과 말투 단계(`speech`)다. 값은 타임라인 포인트(`from`) 이후로 유효하며, `speech`는 `project.yaml`의 `speech`에 정의한 값만 사용한다.
- 호칭은 원문 언어로 작성한다. 컨텍스트 조립은 cast 간 호칭·말투를 포함해 대사 작성과 번역(경어 수준 결정 등)의 기준으로 제공한다.
- 3명 이상의 관계는 쌍 relationship 여러 개로 표현한다. 파티나 조직 같은 집단은 엔티티(`faction` 등)로 만들고 소속(`member`) relationship으로 잇는다.
- 컨텍스트 조립은 현재 타임라인 포인트에서 유효한 phase만 포함한다.

### 11.2 Relationship 종류

```yaml
# schema/relationship-types.yaml
sibling: { label: 남매, symmetric: true }
rival: { label: 라이벌, symmetric: true }
lover: { label: 연인, symmetric: true }
mentor: { label: 스승, inverse: student }
student: { label: 제자, inverse: mentor }
member: { label: 소속, inverse: has_member }
has_member: { label: 구성원, inverse: member }
```

- 비대칭 종류를 phase에 사용할 때는 `subject`로 주체를 지정한다. 예: `{ type: mentor, subject: alice }`는 앨리스가 밥의 스승이라는 뜻이다.

## 12. 태그, tone, 지침

### 12.1 태그

```yaml
# schema/tags.yaml
foreshadowing: { scope: global, description: 복선 }
reunion: { scope: unit, levels: [scene], description: 재회 장면 }
protagonist: { scope: entity, traits: [character], description: 주인공 일행 }
main_story: { scope: plot, description: 메인 스토리 }
```

- `scope`는 `global`, `unit`, `entity`, `plot` 중 하나다. `unit`은 붙일 수 있는 계층을, `entity`는 붙일 수 있는 트레잇을 지정한다.
- `plot` 태그는 플롯의 성격(메인 스토리, 세력 스토리 등)을 나타낸다. 미분류 에피소드에는 최상위 계층 유닛의 `unit` 태그를 사용한다.

### 12.2 tone

- tone 값은 `project.yaml`의 `tones`에 정의한 enum만 사용한다.
- 계층 스키마에서 `tone` 필드를 정의한 계층에만 붙일 수 있다.

### 12.3 지침

- 지침은 작성할 때 따르는 지침이다. 설명(유닛·엔티티 본문)과 분리해 `guidelines/`에 저장한다. 설명만 필요한 대부분의 조회에서 지침을 읽지 않게 하기 위해서다.
- 지침은 `target`(특정 리소스)이나 `when`(조건) 중 하나로 대상을 정한다.

```markdown
---
id: GL-s8qe
title: 앨리스 말투
target: [alice]
---

화가 나면 말수가 줄어든다. 존댓말은 쓰지 않는다.
```

```markdown
---
id: GL-k4d2
title: 재회 장면 지침
when:
  levels: [scene]
  tags: [reunion]
  tone: [tense]
---

재회 장면에서는 과거 사건을 대사로 직접 설명하지 않는다. ...
```

- `target`에는 유닛, 엔티티, relationship을 여러 개 지정할 수 있다.
- `when` 조건 필드:

  | 조건 필드 | 일치 기준 |
  | --- | --- |
  | `levels` | 대상 유닛의 계층 |
  | `tags` | 대상 유닛의 태그 |
  | `plot_tags` | 대상 유닛이 속한 플롯의 태그 |
  | `tone` | 대상 유닛의 tone |
  | `traits` | cast·entities에 해당 트레잇 엔티티가 있음 |
  | `cast` | cast에 해당 캐릭터가 있음 |
  | `speakers` | 원고에서 해당 캐릭터가 말함 |
  | `language` | 컨텍스트 조립 언어(`--lang`) |

- 필드끼리는 AND, 목록 안에서는 OR로 판정한다.
- 캐릭터별·언어별 말투 가이드는 `when`의 `speakers`와 `language` 조합으로 작성한다.
- 특정 리소스에 걸리는 지침은 `lit guideline ls --target alice`로 조회한다.
- 컨텍스트에 포함하는 규칙은 16.1을 따른다.

## 13. 변수

### 13.1 소유자와 주소

| 소유자 | 정의 위치 | 주소 예시 | 읽기 범위 |
| --- | --- | --- | --- |
| 프로젝트 | `variables.yaml` | `gold` | 전체 |
| 플롯 | `plot.yaml` | `main.route` | 전체 |
| 엔티티 | 엔티티 파일, 트레잇 | `alice.alive` | 전체 |
| relationship(공통) | relationship 파일 | `alice~bob.estranged` | 전체 |
| relationship(방향) | relationship 파일 | `alice~>bob.trust` | 전체 |
| 유닛 로컬 | 말단 유닛 `locals` | `lied` | 해당 유닛의 원고 |
| 방문(내장) | 없음 | `visited(SCN-f7k2)` | 전체 |

- struct 필드는 `.`으로 이어 쓴다. 예: `side_a.wolf_hunt.stage`.
- 로컬 변수는 유닛에 진입할 때 기본값으로 초기화되고 유닛이 끝나면 사라지며, 이름이 프로젝트 이름 공간과 겹칠 수 없다.
- link 조건은 유닛이 끝난 뒤 평가되므로 로컬 변수를 읽을 수 없다. 다음 유닛 선택에 영향을 줘야 하는 값은 outcome으로 나눈다.
- 세이브는 말단 유닛 경계에서 하므로(21.3) 로컬 변수는 세이브 계약에 포함되지 않는다. 같은 이유로 상위 유닛에는 로컬 변수를 정의할 수 없다.

### 13.2 타입

| 타입 | 정의 |
| --- | --- |
| `bool` | 참·거짓 |
| `enum` | `values`에 키 → 표시 이름을 지정 |
| `int` | `range` 필수 |
| `struct` | `types.yaml`의 이름 붙은 타입 또는 즉석 정의. 중첩 깊이는 2까지 |

```yaml
# schema/types.yaml
character_state:
  alive: { type: bool, default: true, label: 생존 }
quest_progress:
  accepted: { type: bool, default: false, label: 수락 }
  stage: { type: enum, values: { none: 시작 전, started: 진행 중, done: 완료, failed: 실패 }, default: none, label: 진행도 }
  reward_taken: { type: bool, default: false, label: 보상 수령 }
```

- 문자열, 배열, 맵은 지원하지 않는다. 모든 변수가 유한한 값을 가져야 도달성 분석(20.1)에서 도달 가능한 state를 정확히 계산할 수 있다.
- 조건과 effect는 struct의 말단 필드만 읽고 쓴다. struct 전체에 대한 연산은 기본값 초기화(`reset`)만 허용한다.
- 텍스트 placeholder(`{player_name}`)는 변수가 아니며 `placeholders.yaml`에 정의한다(15.11).

### 13.3 정의 속성

| 속성 | 의미 |
| --- | --- |
| `type` | 타입 |
| `default` | 기본값 |
| `label` | 표시 이름(필수) |
| `description` | 설명(필수). 사람과 에이전트의 검색에 사용한다 |
| `source` | `lit`(기본) 또는 `game`. `game`은 외부 변수다 |
| `persist` | `run`(기본) 또는 `meta`. `meta`는 영속 변수다(13.7) |

### 13.4 외부 변수

- `source: game`인 변수는 lit 밖에서도 값이 바뀐다(소지금, 레벨 등). 원고에서 보상으로 값을 바꾸는 것도 허용한다.
- lit 안에 값을 쓰는 곳이 없어도 `check`가 보고하지 않는다.
- 플레이 중 언제든 값을 직접 지정할 수 있다.
- Unity 내보내기에서 C# 상수로 생성되며 게임 코드와의 약속이 된다.

### 13.5 에이전트 지원

| 방법 | 내용 |
| --- | --- |
| 컨텍스트 범위 제한 | `lit ctx`는 대상 유닛 시점에 관련 있는 변수만 포함 이유, 이 시점의 값과 함께 보여 준다(16.4) |
| 조회 | `lit var ls --owner alice`, `lit var search "신뢰"`(설명 기반), `lit var usage alice~>bob.trust`(읽고 쓰는 위치), `lit var impact alice~>bob.trust`(영향, 20.2), `lit var at SCN-f7k2 --owner alice`(유닛 시점의 값, 16.4) |
| 중복 방지 | `lit var add`는 이름·설명이 비슷한 기존 변수를 경고로 보여 준다 |
| 로컬 변수 | 유닛 안에서만 쓰는 임시 값은 로컬 변수로 만들어 전역 목록을 늘리지 않는다 |
| 정리 | `check`가 읽기만 하거나 쓰기만 하는 변수, 사용하지 않는 변수, 이후 읽는 곳이 없는 쓰기를 보고한다 |

### 13.6 int 범위

- effect 결과가 `range`를 벗어나면 경계값으로 자르고, 플레이 기록에 경고를 남긴다.

### 13.7 영속 변수

모든 엔딩을 본 뒤 열리는 엔딩이나 2회차 전용 대사처럼 회차를 넘어 이어지는 값은 `persist: meta`로 정의한다.

```yaml
# variables.yaml
ending_a_seen: { type: bool, default: false, persist: meta, label: 엔딩 A 확인, description: 이전 회차에서 엔딩 A를 본 적이 있는지 }
```

- 새 회차를 시작하면 `run` 변수와 방문 기록은 초기화되고 영속 변수는 값을 유지한다.
- 유닛 로컬 변수에는 지정할 수 없다.
- 도달성 분석은 영속 변수가 회차 시작 시점에 정의 범위의 모든 값을 가질 수 있다고 취급하고, 회차 중에는 lit 안의 쓰기로만 바뀐다고 취급한다. 외부 변수와 달리 회차 중의 softlock과 만족할 수 없는 조건 검사에서 빠지지 않는다.
- Unity 내보내기는 회차 변수와 영속 변수를 구분해 생성한다. 게임은 새 게임을 시작할 때 회차 변수만 초기화하며, 영속 변수는 보통 회차 세이브와 분리된 시스템 세이브에 저장한다(21.3).

## 14. 조건, effect, 커맨드

### 14.1 조건식

- 리터럴: `true`, `false`, 정수, enum 값
- 변수 주소(13.1)
- 이름 붙은 조건 키(14.4)
- 비교: `==`, `!=`, `<`, `<=`, `>`, `>=`
- 논리: `&&`, `||`, `!`, 괄호
- 함수: `visited(유닛 ID)`
- enum 값은 비교 대상 변수의 enum 키로 해석한다. 예: `side_a.wolf_hunt.stage == done`.
- 비교의 양쪽에 변수를 사용할 수 있다. 두 변수는 같은 타입(int끼리, 같은 enum끼리, bool끼리)이어야 한다. 예: `alice.affection > carol.affection`.
- 산술은 지원하지 않는다. 문법은 C#으로 옮길 수 있는 크기로 유지한다.

### 14.2 effect

- `x = v`, `x += n`, `x -= n`, `reset(x)`를 세미콜론으로 구분해 나열한다.
- 커맨드 호출 `@이름(인자)`을 effect 목록에 함께 쓸 수 있다.
- 사용 위치: outcome, `on_enter`, 원고 블록. reaction 후보에서는 `once` 후보에만 사용할 수 있다(15.4).

### 14.3 커맨드

```yaml
# schema/commands.yaml
start_battle:
  description: 전투를 시작한다
  params:
    group: { type: enum, values: [wolves, bandits] }
play_cutscene:
  description: 컷신을 재생한다
  params:
    id: { type: text }
```

- 매개변수 타입은 `bool`, `int`, `enum`, `text`, `ref`, `text_doc`이다. 커맨드는 정적 분석 대상이 아니므로 `text`를 허용한다. `text_doc`은 텍스트 문서 ID(15.10)를 받는다.
- lit은 커맨드를 실행하지 않는다. 플레이 기록에 표시하고, Unity 내보내기에 포함하며, 시나리오 검증 대상이 된다.
- `check`가 이름과 인자를 검증한다.

### 14.4 이름 붙은 조건

같은 조건식이 link, 원고, reaction에 반복되면 수정할 때 일부를 빠뜨리기 쉬우므로, 조건에 이름을 붙여 재사용한다.

```yaml
# conditions.yaml
alice_route_ready:
  expr: "alice~>bob.trust >= 3 && main.route == alice"
  description: 앨리스 루트에 진입할 수 있는 상태
```

- 조건식에서 키로 참조한다. 예: `alice_route_ready && gold >= 100`.
- `description`은 필수다. 사람과 에이전트의 검색에 사용한다.
- 선언형 조건만 정의할 수 있다. 다른 이름 붙은 조건을 참조할 수 있지만 순환하면 `error`다.
- 유닛 로컬 변수는 참조할 수 없다.
- 도달성 분석과 관련 변수 선별(16.4)은 이름 붙은 조건을 펼친 식으로 판정한다.
- Unity 구조 JSON과 식 테스트 벡터에 정의를 포함한다(21.2).
- `lit cond usage <키>`는 이름 붙은 조건을 사용하는 위치를 보여 준다.

## 15. 원고

### 15.1 원고 섹션

```
---
id: MS-k3q9
unit: SCN-f7k2
number: 12
status: editing                # 제작 단계(15.13)
presets:
  honest_rich:
    choices: [ch:l2m8b]
    values: { gold: 1200 }
    gameplay: { gp:p9q1d: success }
---
(블록들)
```

- 원고 섹션은 플롯 유닛 하나에 대응한다. `manuscript.section.level`(기본은 기본 계층) 유닛에 대응하는 섹션이 최상위 섹션이고, 하위 섹션은 `manuscript.subsection.level` 유닛에 대응하며 `parent`로 상위 섹션을 가리킨다.
- 섹션 하나는 파일 하나(`manuscripts/x/MS-xxxx.ms`)다.
- 원고 섹션을 인자로 받는 명령(`lit ms`, `lit draft`, `lit lock` 등)은 대응 유닛 ID도 받아 해당 섹션을 찾는다. `lit unit show`는 대응 원고 섹션의 ID와 파일 경로를 함께 출력한다. 에이전트는 대개 유닛 ID를 알고 작업하므로, 섹션 ID를 따로 조회하지 않고 바로 원고를 다룰 수 있게 하기 위해서다.
- 표시 이름(에피소드, 파트 등)은 `project.yaml`에서 지정한다.
- 원고 그룹은 `manuscript.groups`에 지정한 계층의 유닛 기준으로 묶이며 별도 리소스가 없다(예: sequence = 챕터).
- 섹션 순서는 대응 유닛의 link 순서를 따른다. 분기 때문에 순서가 정해지지 않는 섹션은 순서를 지정하지 않는다. 화면 표시용 번호가 필요하면 `number`를 지정한다.
- 하위 섹션이 있는 섹션은 자기 블록을 가지지 않는다.
- 인라인 분기는 섹션 경계를 넘지 않는다. 하위 섹션 사이 이동은 대응 유닛의 link를 따른다.
- 원고가 없는 유닛도 플레이할 수 있다(18.2).

### 15.2 블록 문법(초안)

- 원고 문법은 에이전트와 lit이 사용하는 저장 형식이며 사람에게는 노출되지 않는다. 사람은 GUI의 원고 편집기(23.4)로 편집한다.
- lit은 원고를 파싱한 블록 구조로 검증, 인덱싱, 내보내기를 처리한다. 구조가 필요한 도구나 에이전트는 `lit ms parse`로 블록 구조를 JSON으로 받을 수 있다.
- 문법은 운영하면서 바뀔 수 있으며 `format` 버전과 `lit migrate`로 관리한다.

| 블록 | 문법 | ID |
| --- | --- | --- |
| 연출 지시 | `(텍스트)` | 없음 |
| 지문 | `\| 텍스트` | `#nr:` |
| 대사 | `화자 > 청자1, 청자2: 텍스트` / `화자: 텍스트` | `#ln:` |
| 표정·연기 지시 | `화자(표정) [연기 지시] > 청자: 텍스트` | |
| 선택지 | `* 텍스트` + 들여쓴 내용. 조건부 선택지는 `* 텍스트 ? 조건`, 잠금 표시는 `* 텍스트 ? 조건 (locked)` | `#ch:` |
| 허브 선택지 | `** 텍스트` + 들여쓴 내용(15.3). 조건과 `locked`는 선택지와 같다 | `#ch:` |
| 조건 분기 | `? 조건` / `? else` + 들여쓴 내용 | |
| 합류 | `-` | |
| 게임플레이 | `[gameplay] 설명` + `on 이벤트:` + `-> 결과` | `#gp:` |
| reaction 후보 묶음 | `+ ? 조건 (속성, …)` + 들여쓴 내용(15.4) | `#rc:` |
| effect | `{식; 식}` | |
| 커맨드 | `@이름(인자)` | |
| 결과 지정 | `=> outcome` | |
| assumption | `?! 조건`(7.8) | |
| 제목 | `# 텍스트`. 텍스트 문서에서만 사용한다(15.10) | `#tt:` |
| 주석 | `// 텍스트` | |

- 노출 블록의 텍스트에는 인라인 표기와 placeholder를 사용할 수 있다(15.11).

```
(비 내리는 항구. 앨리스가 우산 없이 서 있다.)
| 빗소리가 점점 거세진다.  #nr:h4k2p
alice > bob: 오랜만이네.  #ln:f7k2a
?! alice~bob.estranged
bob(angry) [낮게] > alice: …왜 돌아왔어?  #ln:f7k3c

* 사실대로 말한다  #ch:l2m8b
  {alice~>bob.trust += 1}
  alice > bob: <em>너를</em> 찾으러 왔어.  #ln:f7k4d
* 얼버무린다  #ch:l2m9e
  {lied = true}
  alice > bob: 그냥, 지나가다가.  #ln:f7k5f
-

? alice~>bob.trust >= 3
  bob > alice: …들어와. 비 맞지 말고.  #ln:f7k6g
  => trusted
? else
  bob: 마음대로 해.  #ln:f7k7h
  => doubted
```

```
alice > bob: 뒤를 맡아 줘.  #ln:a3f1q
@start_battle(wolves)
[gameplay] 늑대 10마리 처치  #gp:p9q1d
  on wolves_left_3:
    bob > alice: 세 마리 남았어!  #ln:a3f2r
  on hp_low:
    + ? alice~>bob.trust >= 3 (once, priority=1)  #rc:w5n7k
      alice > bob: 밥, 잠깐만 맡아 줘!  #ln:a3f7w
      bob > alice: 맡겨!  #ln:a3f8x
    alice: 조금만 더…  #ln:a3f3s
    alice: 아직 안 끝났어.  #ln:a3f4t
  -> success
    alice > bob: 끝났네.  #ln:a3f5u
    => won
  -> failed
    bob > alice: 일단 물러나자!  #ln:a3f6v
    => lost
```

### 15.3 분기 구조

- 원고의 분기는 결정하는 주체에 따라 세 종류다.

  | 분기 | 결정 주체 |
  | --- | --- |
  | 선택지 | 플레이어 |
  | 조건 분기 | 변수 값 |
  | 게임플레이 결과 | 게임 |

- 분기는 `-`로 합류한다. 합류 없이 섹션이 끝나면 각 갈래의 끝이 섹션의 끝이다.
- 섹션의 각 끝은 `=> outcome`으로 대응 유닛의 outcome을 지정한다. 대응 유닛의 outcome이 하나면 생략한다.
- 질문 허브를 제외한 인라인 분기 그래프는 DAG다.
- 조건을 만족하지 않는 선택지는 표시하지 않는다. `locked`를 지정하면 고를 수 없는 상태로 표시하며, 잠금 사유 같은 표시 방식은 게임이 조건에서 정한다.

질문 허브:

"질문 목록에서 아무 순서로 묻고, 다 물으면 넘어가는" 대화를 DAG로 펼치면 질문 n개가 n!개 경로가 된다. 질문 허브는 고른 선택지가 사라지면서 반복되는 선택지 묶음으로 이 패턴을 표현한다.

```
bob > alice: 뭘 알고 싶은데?  #ln:a1a1a
** 등대에 대해 묻는다  #ch:a1a2b
  {asked_lighthouse = true}
  bob > alice: 거긴 아무도 안 가.  #ln:a1a3c
** 열쇠의 출처를 묻는다 ? asked_lighthouse  #ch:a1a4d
  bob > alice: …등대 지하실 거야.  #ln:a1a5e
** 3년 전 일을 묻는다  #ch:a1a6f
  bob > alice: 그 얘기는 하지 말자.  #ln:a1a7g
* 그만 묻는다  #ch:a1a8h
-
```

- `**` 선택지를 하나 이상 포함한 선택지 묶음이 허브다. 허브는 `-`로 끝난다.
- `**` 선택지는 내용을 마친 뒤 같은 허브의 선택지 목록으로 돌아오며, 한 번 고르면 다시 나오지 않는다.
- `*` 선택지는 내용을 마친 뒤 허브를 나간다.
- 고를 수 있는 선택지가 없으면(남은 `**` 선택지가 모두 조건을 만족하지 않는 경우 포함) 허브를 나간다.
- 결과 지정(`=>`)이 있는 갈래는 돌아오지 않고 섹션을 끝낸다.
- `**` 선택지의 내용에는 일반 선택지와 조건 분기를 넣을 수 있지만 다른 허브는 넣을 수 없다.
- 반복할 때마다 `**` 선택지를 하나씩 소모하므로 반복 횟수는 `**` 선택지 수를 넘지 않는다. 도달성 분석은 state에 "소모한 `**` 선택지 집합"을 추가해 정확하게 계산한다.
- 경로 수(`limits.manuscript_paths`)를 셀 때 허브는 고른 선택지의 집합 기준으로 세며 순서를 구분하지 않는다.
- 소모 기록은 섹션 진행 중에만 유지한다. 세이브 계약(21.3)은 섹션 중간을 저장하지 않으므로 세이브에 포함되지 않는다.

### 15.4 게임플레이 블록과 reaction

- 게임플레이 블록은 설명, reaction, 결과 갈래로 구성된다.
- 결과 갈래는 선택지처럼 경로를 나눈다.
- 설명은 설계용 텍스트이며 번역·내보내기 대상이 아니다.

이벤트:

```yaml
# schema/events.yaml
player_near: { mode: bark, cooldown: 20, description: 플레이어가 가까이 왔다 }
hp_low: { mode: bark, variety: 2, description: 플레이어 체력이 낮아졌다 }
talk:
  mode: dialogue
  description: 플레이어가 말을 걸었다
  params:
    target: { type: ref, trait: character }
```

- 이벤트는 `schema/events.yaml`에 등록한 게임 이벤트나 플레이어 행동이다. lit은 이벤트를 평가하지 않는다.
- `mode`는 게임이 이벤트에 반응하는 방식이다. `bark`는 진행을 멈추지 않고 출력하며, `dialogue`는 진행을 멈추고 대화창을 띄우므로 선택지를 사용할 수 있다.
- `cooldown`(초)은 이벤트에 반응한 뒤 지정한 시간 동안 같은 이벤트에 반응하지 않게 한다. 자주 발생하는 바크 이벤트가 후보를 바꿔 가며 쉬지 않고 출력되는 것을 막는다. 매개변수가 있는 이벤트는 인자 조합별로 적용한다. `dialogue` 이벤트는 플레이어가 직접 시작하므로 반응을 거르면 안 된다. 그래서 `bark` 이벤트에만 지정할 수 있으며, 진입 트리거(8.3)에는 적용하지 않는다.
- `variety`는 이벤트에 기대하는 반복 후보의 최소 개수다. 지정하면 `check`가 후보가 부족한 위치를 보고한다(20.1). 설계 전용 값이며 내보내지 않는다.
- 매개변수 타입은 커맨드와 같다(14.3). 매개변수가 있는 이벤트는 `on talk(merchant):`, `trigger: talk(elder)`처럼 인자를 지정한다.
- 이벤트는 reaction의 발생 조건과 플롯 유닛의 진입 트리거(8.3)에 사용한다.

reaction:

- `on 이벤트:` 아래의 각 블록이 reaction 후보다. 여러 블록을 한 후보로 묶거나 조건·속성을 지정할 때는 `+`로 후보 묶음을 만든다.
- 후보에 넣을 수 있는 블록은 이벤트의 `mode`에 따라 다르다. 결과 지정은 어느 쪽에도 넣을 수 없으며, 유닛의 outcome은 원고의 일반 흐름이 정한다.

  | `mode` | 허용 블록 |
  | --- | --- |
  | `bark` | 대사, 지문, 커맨드, 연출 지시, effect |
  | `dialogue` | 결과 지정을 제외한 원고 블록 전부(선택지, 질문 허브, 조건 분기 포함) |

- effect는 `once` 후보에만 넣을 수 있다. state를 바꾸는 후보는 한 회차에 한 번만 실행되므로, 도달성 분석은 실행한 후보의 집합을 state에 추가해 정확히 계산한다(20.1). 질문 허브(15.3)와 같은 원리다. 반복 후보는 state를 바꾸지 않으므로 state 계산에서 제외한다.
- effect가 쓸 수 있는 변수는 게임플레이 블록 안의 reaction이면 대응 유닛의 `may_change`와 로컬 변수(15.5), reaction set이면 `writes`에 선언한 변수(15.9)다.
- 후보 속성:

  | 속성 | 의미 |
  | --- | --- |
  | `? 조건` | 조건을 만족할 때만 후보가 된다 |
  | `priority=N` | 우선순위. 기본값은 0 |
  | `once` | 한 회차에 한 번만 나온다 |
  | `cooldown=초` | 나온 뒤 지정한 시간 동안 다시 나오지 않는다 |

- 이벤트가 발생하면 게임은 다음 순서로 후보를 고른다. 같은 이벤트로 시작하는 유닛 후보가 있으면 reaction 대신 유닛을 시작한다(8.3).
  1. 조건을 만족하고 `once`·`cooldown`에 막히지 않은 후보 중 `priority`가 가장 높은 후보를 모은다.
  2. 모은 후보 중 이번 순환에서 아직 나오지 않은 후보만 남긴다. 모두 나왔으면 모은 후보의 순환 기록을 지우고 새 순환을 시작한다. 이때 모은 후보가 둘 이상이면 같은 이벤트(인자 포함)에서 직전에 나온 후보를 뺀다.
  3. 남은 후보 중 조건이 더 구체적인 후보를, 그래도 같으면 무작위로 고른다. 구체성은 이름 붙은 조건을 펼친 식의 최상위 `&&` 항 수로 판정하며, `during`(15.9)은 세지 않는다.
- 구체성과 무작위만으로 고르면 조건이 구체적인 후보가 매번 이기고, 무작위 선택도 같은 후보를 연달아 뽑을 수 있어 같은 대사가 반복된다. 그래서 같은 우선순위의 후보는 모두 한 번씩 나올 때까지 순환한다. 구체성은 순환 안에서 먼저 나올 후보만 정하므로, 조건을 만족할 때마다 항상 나와야 하는 후보는 `priority`를 높인다.
- 화자별 출력 간격, 동시에 출력하는 바크 수 같은 출력량 조절은 선택 규칙에 포함하지 않으며 게임의 바크 출력기가 담당한다.
- effect가 없는 후보의 `once`·`cooldown` 기록, 순환 기록, 이벤트 `cooldown` 기록은 게임이 관리하며 세이브 계약(21.3)에 포함되지 않는다. 후보별 기록은 후보 묶음의 `rc:` ID나 단일 블록의 ID를 키로 사용한다. effect가 있는 후보의 실행 기록은 서사 state이며 세이브 계약에 포함된다.
- reaction 블록도 일반 대사와 같이 ID, 화자 검증, 번역, 음성 대상이다.
- 원고의 일반 흐름에는 reaction 선택 규칙을 적용하지 않는다. 섹션은 한 번만 진행되므로 `once`·`cooldown`이 의미가 없고, state에 따른 변형은 조건 분기가 처리한다.

### 15.5 블록 규칙

- 게임에 노출되는 블록(대사, 지문, 선택지 텍스트, reaction 블록)은 ID를 가지며, 커밋할 때 lit이 부여한다(4.3).
- 연출 지시는 ID가 없고 번역·내보내기 대상이 아니다.
- 대사의 화자·청자는 대응 기본 계층 유닛의 `cast`에 있어야 한다. 청자를 생략하면 혼잣말이나 불특정 다수에게 하는 말이다.
- 화자·청자에 출연 조건(6.3)이 있으면, 해당 블록의 도달 가능한 모든 state에서 출연 조건이 참이어야 한다. 게임플레이 블록 안의 reaction 후보는 후보 조건과 게임플레이 블록 위치의 도달 가능 state를 함께 사용해 판정한다. 위반은 `warning`이다.
- 표정 `(…)`은 kit 스프라이트 키다. 캐릭터에 `expressions`를 정의했다면 `check`가 검증한다.
- 연기 지시 `[…]`는 음성 제작용 자유 텍스트이며 특정 TTS에 종속되지 않는다.
- 원고 effect는 `may_change`에 선언한 변수와 로컬 변수만 쓸 수 있다. outcome effect는 결과 지정으로만 적용된다.
- `locked`는 조건부 선택지에만 지정할 수 있다.
- 노출 블록 바로 위의 주석(`//`)은 해당 블록의 메모로 취급한다. `lit ctx --lang`은 이를 번역 메모로 포함한다(17.5). 말장난, 의도적인 비문처럼 번역에 필요한 정보를 기록한다.

### 15.6 원고 검증

- 문법, ID 중복·누락
- 화자·청자의 cast 소속, 표정 키, 출연 조건
- 변수 쓰기 범위, 조건식, 커맨드·이벤트 정의
- 결과 지정 누락, 정의되지 않은 outcome, 사용되지 않는 outcome
- reaction 후보의 허용 블록(이벤트 `mode`별), `once`가 아닌 후보의 effect, 쓰기 범위 밖 변수
- 질문 허브 규칙(허브 중첩 금지, `-`로 끝남)
- 인라인 표기와 placeholder 문법(15.11)
- 락된 텍스트 변경(15.12)
- 섹션 경로 수가 `limits.manuscript_paths`를 넘으면 섹션 분할을 권하는 `warning`

### 15.7 프리셋

- 섹션 frontmatter의 `presets`에 선택지 ID, 조건 분기에 사용할 변수 값, 게임플레이 결과를 지정한다.
- 질문 허브의 선택지는 `choices`에 고른 순서대로 나열한다.
- `lit ms render MS-xxxx --preset 이름`은 분기를 고정해 한 줄로 펼친 텍스트를 출력한다.
- `lit ms diff MS-xxxx 프리셋A 프리셋B`는 프리셋 간 차이를 출력한다.
- 펼친 결과에서 reaction은 본문 흐름과 분리해 따로 모아 보여 준다.
- 프리셋이 존재하지 않는 선택지를 참조하면 `error`다.

### 15.8 exemplar

- `exemplars/x/EX-xxxx.ms`에 원고 문법으로 작성하며 유닛에 대응하지 않는다. 아직 존재하지 않는 비트, 대사, 묘사를 참고용으로 작성해 초기에 ref로 연결할 원고가 부족한 문제를 해결한다.
- 플레이, 내보내기, 번역 대상이 아니다. 컨텍스트에서는 exemplar라고 표시한다.
- 실제 원고가 생기면 `lit ref mv`로 ref를 실제 원고로 옮기고 exemplar를 삭제한다.

### 15.9 reaction set

원고 섹션에 속하지 않는 reaction(마을 NPC의 상시 바크, NPC에게 말을 걸 때의 대화, 퀘스트 기간의 탐문 대화, 전투 중 동료 대사 등)은 reaction set으로 작성한다.

```
---
id: RX-t6b3
title: 항구 상인 상시 대사
cast: [merchant, alice]
folder: 항구
---
on player_near:
  + ? main.route == alice (once)  #rc:h2d8s
    merchant > alice: 앨리스 아가씨, 소식 들었어요!  #ln:p6q1a
  merchant: 싱싱한 생선 있어요!  #ln:p6q2b
on trade_done:
  merchant: 또 오세요.  #ln:p6q3c
```

```
---
id: RX-e3n8
title: 등대 퀘스트 탐문
cast: [merchant, fisher, alice]
during: { after: SCN-q4m7, until: SCN-v2c9 }
writes: [lighthouse.clues, lighthouse.heard_merchant, lighthouse.heard_fisher]
folder: 항구/등대 퀘스트
---
on talk(merchant):
  + ? !lighthouse.heard_merchant (once, priority=10)  #rc:t4q2m
    merchant > alice: 등대요? 요즘 밤마다 불빛이 보여요.  #ln:e5h1a
    * 언제부터요?  #ch:e5h2b
      merchant > alice: 한 달쯤 됐나….  #ln:e5h3c
    * 고마워요  #ch:e5h4d
    -
    {lighthouse.heard_merchant = true; lighthouse.clues += 1}
  + ? lighthouse.heard_merchant (priority=10)  #rc:t4q3n
    merchant > alice: 등대 얘기는 아까 다 했잖아요.  #ln:e5h5e
on talk(fisher):
  ...
```

- reaction set 하나는 파일 하나(`reactions/x/RX-xxxx.ms`)다. 본문은 `on 이벤트:` 목록만 포함하며, 후보 규칙은 15.4를 따른다.
- 바크 이벤트와 대화 이벤트를 한 세트에 섞을 수 있다. NPC 단위로 묶을지 퀘스트 단위로 묶을지는 작성자가 정한다.
- 같은 이벤트에 여러 세트가 반응하면 모든 세트의 후보를 모아 15.4의 규칙으로 고른다. 예를 들어 상인의 기본 대화를 다른 세트에 작성해도, 탐문 기간에는 `priority`가 높은 퀘스트 후보가 먼저 선택된다.
- 화자·청자는 frontmatter의 `cast`에 있어야 한다.
- `writes`는 effect가 쓰는 변수 선언이다. effect는 여기에 선언한 변수만 쓸 수 있다.
- `during`은 세트가 활성인 구간이다. `after` 유닛을 지난 뒤부터 `until` 유닛에 진입하기 전까지 세트의 후보가 후보 자격을 얻으며, 둘 중 하나만 지정할 수도 있다. 조건식 `visited(after) && !visited(until)`과 같지만, 컨텍스트 조립(16.1)과 캔버스(23.3)가 이 정보로 세트를 플롯에 연결한다.
- frontmatter에 `presence`(6.3)를 지정할 수 있다. 출연 조건이 있는 캐릭터가 화자·청자인 후보는 후보 조건(`during` 포함)이 출연 조건을 함의해야 하며, 아니면 `warning`이다.
- 유닛에 대응하지 않으므로 결과 지정을 사용할 수 없다. 플롯 진행에 영향을 주려면 변수를 바꾸고 플롯의 link 조건이 이를 읽는다. 위 예시에서 퀘스트 수락 유닛(`SCN-q4m7`)에서 컷씬(`SCN-v2c9`)으로 가는 link에 `when: "lighthouse.clues >= 3"`을 지정하면, 탐문으로 조건을 만족할 때까지 기다린다(7.3).
- effect가 있는 후보의 실행은 플레이라인에 기록하고 시나리오 입력(`event`)으로 재현한다(19.1). effect가 없는 후보는 플레이라인과 시나리오의 대상이 아니다. 플레이 뷰에서 이벤트를 직접 발생시켜 현재 state에서 고를 후보를 확인한다(18.2).
- 번역, 음성, Unity 내보내기 대상이다.
- 이벤트 한 번으로 시작해 한자리에서 끝나는 대화는 reaction set으로, 여러 장면에 걸치거나 outcome으로 갈라지는 이야기는 플롯이나 미분류 에피소드로 작성한다. 말을 걸면 시작되는 서브 스토리는 시작 유닛에 진입 트리거를 지정한다(8.3).

### 15.10 텍스트 문서

코덱스, 편지·책 같은 읽을거리, 지난 이야기처럼 대사가 아닌 긴 서사 텍스트는 텍스트 문서로 작성한다. 한두 문장인 텍스트는 번역 대상 필드(10.3)를 사용한다.

```
---
id: TX-k4q2
title: 밥의 편지 묶음
entity: bob_letters
folder: 항구
---
# 제국 인장이 찍힌 편지  #tt:a9b2c
| 항구의 경비 교대 시간은 자정과 정오다.  #nr:h3k2m
| 다음 달 보급선은 동쪽 부두로 들어온다.  #nr:h3k3n
```

```
---
id: TX-p7w1
title: 코덱스 - 밥
entity: bob
folder: 인물
---
# 밥  #tt:l2m4q
| 앨리스와 같은 배에서 자란 견습 항해사.  #nr:k8q1a
? bob.identity_revealed
  | 3년 전부터 제국에 항구 정보를 넘겨 왔다.  #nr:k8q2b
```

- 텍스트 문서 하나는 파일 하나(`texts/x/TX-xxxx.ms`)다. frontmatter의 `title`은 설계용 이름이며, 게임에 노출되는 제목은 제목 블록(`# 텍스트`)으로 작성한다.
- `entity` 또는 `unit`으로 연결 대상을 지정할 수 있다. 연결은 GUI 표시와 컨텍스트 조립에 사용하며 진행에는 영향을 주지 않는다. 한 엔티티에 여러 문서를 연결할 수 있다.
- 사용할 수 있는 블록은 제목, 지문, 조건 분기, 연출 지시, 주석이다. 대사, 선택지, effect, 커맨드, 결과 지정은 넣을 수 없다. 문서는 언제든 몇 번이든 열람되므로, state를 바꾸는 블록을 허용하면 정적 분석이 실행 시점과 횟수를 알 수 없기 때문이다.
- 조건 분기는 게임이 문서를 표시하는 시점의 state로 평가한다. 플레이 뷰도 현재 state 기준으로 문서를 보여 준다.
- 문서를 언제 열지는 게임이 정한다. 서사 흐름에서 문서를 여는 시점을 지정하려면 `text_doc` 매개변수를 받는 커맨드를 사용한다(14.3). 예: `@unlock_text(TX-k4q2)`.
- ID 부여, 번역, 락, 인라인 표기·placeholder, 용어집 검사는 원고와 같다. Unity 내보내기 대상이며, 플레이라인과 시나리오의 대상은 아니다.

### 15.11 인라인 표기와 placeholder

노출 블록의 텍스트에는 다음 인라인 표기만 사용할 수 있으며, 원문과 번역문에 같은 규칙을 적용한다.

| 표기 | 의미 |
| --- | --- |
| `<em>텍스트</em>` | 강조 |
| `<wait=초>` | 일시정지 |
| `<speed=배율>텍스트</speed>` | 텍스트 출력 속도 |
| `<ruby=읽기>텍스트</ruby>` | 루비(후리가나 등) |
| `{이름…}` | placeholder |

placeholder는 게임이 값을 채우는 텍스트 조각이며 `schema/placeholders.yaml`에 정의한다.

```yaml
# schema/placeholders.yaml
player_name: { type: text, description: 플레이어 이름 }
item_count: { type: int, description: 획득한 아이템 수 }
player_gender: { type: enum, values: [male, female], description: 플레이어 성별 }
```

placeholder 문법은 Unity Localization Smart Strings 문법의 부분집합에 `josa` 포매터를 더한 것이며, 변환 없이 내보낸다.

| 문법 | 대상 타입 | 의미 | 예시 |
| --- | --- | --- | --- |
| `{이름}` | 전부 | 값 삽입 | `{player_name}` |
| `{이름:josa:조사}` | `text` | 값의 받침에 맞는 조사 선택. 조사는 받침이 있을 때의 형태로 작성한다 | `{player_name:josa:이} 왔다` |
| `{이름:plural:단수\|복수}` | `int` | 수량에 따른 형태 선택 | `{item_count:plural:an item\|{} items}` |
| `{이름:choose(값\|값):형태\|형태}` | `enum` | 값에 따른 형태 선택 | `{player_gender:choose(male\|female):he\|she}` |

- `josa`는 한국어 텍스트에서만 사용하며, 지원하는 조사(은/는, 이/가, 을/를, 과/와, 으로/로 등)는 lit이 정의한다. Smart Strings에 없는 포매터이므로 게임에 같은 이름의 커스텀 포매터를 구현한다(21.2).
- 블록마다 원문과 번역문이 사용하는 placeholder 이름 집합이 같아야 한다. 포매터는 언어마다 다를 수 있다(원문은 `josa`, 영어 번역은 `plural` 등).
- 인라인 표기는 열고 닫는 짝이 맞아야 한다. `em`, `wait`, `speed`는 원문과 번역문의 개수가 같아야 하며, `ruby`는 언어마다 자유롭게 사용한다.

### 15.12 락

번역·녹음이 끝난 텍스트가 바뀌면 재번역·재녹음 비용이 생기므로, 원고 섹션 단위로 텍스트를 고정한다.

```yaml
# locks.yaml
MS-k3q9: [source, en]
MS-a7w2: [source]
```

- 락 범위는 `source`(원문)와 대상 언어다.
  - `source`: 노출 블록의 추가·삭제와 텍스트·화자·청자·연기 지시 변경을 금지한다. 연출 지시, 주석, 게임플레이 설명 같은 비노출 요소는 수정할 수 있다.
  - 대상 언어: 해당 언어 번역 테이블의 수정을 금지한다.
- reaction set과 텍스트 문서도 같은 방식으로 락을 지정할 수 있다.
- 커밋은 스냅샷의 락을 기준으로 검사하며, 락된 텍스트가 바뀌면 `error`다. 수정하려면 `lit lock rm`으로 락을 해제하고 해제를 먼저 커밋한다. 해제와 수정이 한 커밋에 섞이지 않으므로 락 해제는 항상 의도적인 단계가 된다.
- 픽업 목록(`lit lock pickups`)은 락된 섹션에서 번역이나 음성이 낡은 블록을 모아 재번역·재녹음 대상으로 보여 준다. 낡음 판정은 기존 해시 비교(17.2, 21.1)를 그대로 사용한다.
- 일반적인 순서는 원문 락 → 번역 → 언어 락 → 녹음이다.

### 15.13 제작 상태

원고 문법으로 작성하는 리소스(원고 섹션, reaction set, 텍스트 문서)는 다음 제작 단계를 거친다.

| 단계 | 판정 |
| --- | --- |
| 기획 | 대응하는 원고 섹션이 없다(원고 섹션만 해당) |
| 초고 | 초고 파일(15.14)이 있다 |
| 작성 | `status: writing`(기본) |
| 교정 | `status: editing` |
| 승인 | `status: approved` |
| 락 | `locks.yaml`에 원문 락이 있다 |

- `status`는 frontmatter에 기록한다. 여러 판정에 해당하면 락, 초고, `status` 순으로 우선한다.
- `status`를 `approved`로 바꿔 커밋하면 당시 노출 블록 텍스트의 해시를 리뷰 기록에 남긴다. 이후 노출 텍스트가 바뀌면 `review`(승인된 원고가 바뀜)가 된다.
- `lit stats`와 GUI 통계 화면은 단계별 리소스 수와 분량, 목표 분량(6.2) 대비 실측을 보여 준다(20.3).

### 15.14 초고

에이전트가 원고 문법으로 바로 작성하면 문법, 들여쓰기, effect, 분기를 동시에 다뤄야 해서 글 품질이 떨어진다. 그래서 원고 작성은 자연어 초고를 먼저 쓰고 원고 문법으로 변환하는 두 단계로 진행한다.

```markdown
## honest

(비 내리는 항구. 앨리스가 우산 없이 서 있다.)

빗소리가 점점 거세진다.

앨리스: 오랜만이네.
밥: …왜 돌아왔어?

* 사실대로 말한다
{alice~>bob.trust += 1}
앨리스: 너를 찾으러 왔어.
밥: …들어와. 비 맞지 말고.
=> trusted

## evasive

...
```

- 초고 파일은 원고 섹션마다 하나(`drafts/x/MS-xxxx.md`)다. 섹션의 갈래를 경로별로 처음부터 끝까지 이어지는 글로 나눠 작성하며, 경로마다 `## 경로 이름` 제목을 붙인다. 경로 이름은 변환 후 같은 이름의 프리셋(15.7)이 된다.
- 변환에 필요한 최소한의 표시만 사용한다.

  | 표시 | 의미 |
  | --- | --- |
  | `화자: 텍스트` | 대사. 화자는 표시 이름이나 별칭(`name`, `aliases`)으로 쓸 수 있다 |
  | `화자 > 청자: 텍스트` | 청자를 명시한 대사. 여럿 중 특정 인물에게 하는 말이 중요하거나 헷갈릴 때만 사용한다 |
  | 표시 없는 문단 | 지문 |
  | `(텍스트)` | 연출 지시 |
  | `* 텍스트` | 이 경로에서 플레이어가 고른 선택지 |
  | `{식}` | 상태 변화 의도(effect). 줄 전체가 `{…}`일 때만 해당하므로 placeholder로 시작하는 지문과 구분된다 |
  | `=> outcome` | 경로가 도달하는 outcome |

- ID, 들여쓰기, 표정 키, 조건 분기 구조는 쓰지 않는다. 경로 간 공통 부분을 합치고 갈래를 선택지·조건 분기로 나누는 일은 변환 단계에서 한다.
- 질문 허브는 경로마다 고른 순서대로 `* 텍스트`를 나열해 작성하고, 변환 단계에서 허브로 합친다.
- 변환할 때 대사의 청자는 다음 순서로 정한다. 원고에서 청자는 번역(경어 수준)과 호칭·말투 컨텍스트에 사용되므로 초고에서 생략해도 원고에는 채운다.
  1. 초고에 청자가 표시되어 있으면 그대로 사용한다.
  2. 경로에서 말하는 인물이 둘뿐이면 상대 인물을 청자로 지정한다.
  3. 그 밖에는 변환하는 에이전트가 문맥으로 추론한다. 혼잣말이나 불특정 다수에게 하는 말이면 청자를 비운다.
- 변환한 원고에는 블록 ID가 없으므로, 변환하는 에이전트는 `lit ms ids`(4.3)로 ID를 먼저 확정한 뒤 블록 ID를 참조해 프리셋을 작성한다.
- 초고는 작업용이며 커밋 검증 대상이 아니다. 변환을 마치면 삭제하고, 이력은 git에 남는다.

| 명령 | 동작 |
| --- | --- |
| `lit draft init MS-xxxx` | 초고 파일을 만든다. 원고가 이미 있으면 모든 갈래(선택지, 허브 선택지, 조건 분기, 게임플레이 결과)를 한 번 이상 지나도록 원고의 프리셋을 보충한 뒤, 프리셋별로 펼친 텍스트(`lit ms render`)로 경로를 채운다 |
| `lit draft diff MS-xxxx` | 경로마다 같은 이름의 프리셋으로 원고를 펼쳐 초고와 문장 단위로 비교한다. 빠진 문장, 추가된 문장, 크게 바뀐 문장, 화자 불일치, 청자 불일치(초고에 표시했거나 두 인물 규칙으로 정해지는 경우), effect·outcome 불일치, 프리셋이 없는 경로를 보고한다 |

- 기존 원고를 고칠 때도 `lit draft init`으로 펼친 초고를 고친 뒤 다시 변환한다. 초고의 어느 경로에도 없는 갈래는 다시 변환할 때 빠지므로, `draft init`은 모든 갈래를 경로로 펼친다. 텍스트가 바뀐 블록은 ID 보정(4.3)이 기존 ID를 이어받으므로 번역·음성 연결이 유지되고, 낡은 항목은 `review`로 올라온다.
- 초고에 화자, 경로, effect, outcome을 표시하므로 변환은 판단이 거의 필요 없는 작업이 되고, 결과는 `lit check`와 `lit draft diff`로 검증된다. 따라서 초고 작성과 변환을 서로 다른 에이전트가 나눠 맡을 수 있다. 예를 들어 고성능 모델이 초고를 쓰고, 상대적으로 저성능인 모델이 두 검사를 통과할 때까지 변환한 뒤, 고성능 모델은 `draft diff` 보고, 분기 구조(공통 부분을 합친 위치, 선택지·조건 분기 구분, 프리셋 정의), 여럿이 등장하는 장면에서 추론한 청자만 검토한다.

## 16. 에이전트 지원

### 16.1 컨텍스트 조립

```
lit ctx <유닛|섹션|reaction set|텍스트 문서> [--playline <시나리오>] [--state <파일>] [--lang <언어>] [--max-tokens <토큰>] [--no-guidelines] [--draft]
```

- 경로는 기본적으로 해당 플롯의 canon이다. 플레이라인이나 state를 지정하면 해당 경로를 따른다.
- `--draft`는 초고 작성용(15.14)이다. 원고 문법 관련 정보 대신 tone, 지침, ref, exemplar, 호칭·말투처럼 글쓰기에 필요한 정보를 우선 포함한다.
- 미분류 플롯에서는 같은 에피소드의 유닛만 계층별 포함 정책의 대상이다.
- 계층별 포함 정책(계층 스키마 `context`):

  | 정책 | 포함 내용 |
  | --- | --- |
  | `all` | 플롯에 있는 해당 계층 유닛 전체의 summary |
  | `path` | 경로상 지금까지의 해당 계층 유닛 summary |
  | `{ recent: N }` | 경로상 직전 N개 유닛의 summary |
  | `none` | 포함하지 않음 |

- `all` 정책으로 포함하는 유닛 중 경로상 현재 유닛보다 앞에 있지 않은 유닛은 "이후 전개"로 구분해 표시한다. 복선 설계에는 이후 전개가 필요하지만, 캐릭터가 아직 모르는 정보를 아는 것처럼 쓰는 실수를 막아야 하기 때문이다.
- 항상 포함: 프로젝트 개요(`project.md`), 계층 설명, 현재 유닛 전문, 조상 summary, 자식 summary, 대상과 그 블록에 달린 `open` 코멘트(16.6)
- 관련 정보:
  - cast, entities, location 엔티티 요약
  - 해당 엔티티에 연결된 텍스트 문서 목록(제목만). 내용은 필요할 때 조회한다
  - 현재 타임라인 포인트에서 유효한 relationship phase와 방향별 summary, cast 간 호칭·말투
  - 다른 플롯의 진행 범위: 도달성 분석(20.1)으로 계산한, 이 유닛 시점에 다른 플롯이 진행했을 수 있는 범위(예: main은 ACT-k, ACT-p, ACT-w 중 하나)
  - 관련 변수(16.4)
  - 대상이 일치하는 ref(cast 엔티티, cast 간 relationship, tone, 태그)
  - 원고에 등장하는 용어집 용어
  - `--lang` 지정 시 번역 상태와 블록별 번역 메모(15.5)
- 지침은 기본적으로 다음만 포함한다. `--no-guidelines`를 지정하면 모두 제외한다.
  - 작성 대상 유닛·섹션을 `target`으로 하는 지침
  - 작성 대상과 `when` 조건이 일치하는 지침
  - cast 캐릭터를 `target`으로 하는 지침(대사 작성에 필요한 말투 지침)
  - 그 밖의 엔티티와 relationship은 설명 요약만 포함하고 지침은 포함하지 않는다.
- 시점 미정 유닛은 타임라인 포인트별로 달라지는 값(relationship phase, 호칭·말투, temporal 필드)을 모두 포함한다.
- reaction set은 frontmatter `cast` 기준으로 엔티티, relationship, 지침을 조립한다. `during`이 있으면 `after` 유닛까지의 경로를 대상 유닛처럼 포함하고 `until` 유닛은 이후 전개로 표시한다. 같은 세트에서 이미 실행했을 수도 있는 후보가 쓰는 변수는 `varies`(16.4)로 표시한다.
- 텍스트 문서는 연결 대상(`entity` 또는 `unit`) 기준으로 조립한다. 문서의 조건 분기가 읽는 변수는 관련 변수로 포함한다.
- 토큰 예산을 넘으면 멀리 떨어진 summary, `possible` 등급 변수(16.4), ref 순으로 줄인다.
- 선별이나 토큰 예산 때문에 뺀 항목은 결과 끝에 종류별 개수와 이어서 조회할 명령(`lit var at`, `lit unit show`, `lit ref ls` 등)을 안내한다. 에이전트는 필요하다고 판단할 때만 더 찾아본다.

### 16.2 ref

```yaml
# refs/x.yaml
- id: RF-x2qa
  source: ln:f7k3c
  targets: [alice~bob, tone:tense]
  description: 둘의 어색한 거리감이 잘 드러나는 대사
```

- 원본: 원고 블록, 원고 섹션, 유닛, exemplar
- 대상: 엔티티, relationship, tone, 태그, 지침
- 원본이 사라지면 `error`, 원본 텍스트가 바뀌면 `review`가 된다.

### 16.3 검색

```
lit search <질의> [--mode hybrid|text|semantic] [--kind <종류>]
```

- 대상: 유닛 summary·body, 엔티티, relationship, 원고 블록, 지침, exemplar
- 인덱스는 파일 해시를 기준으로 커밋·조회 시점에 증분 갱신한다.
- 기본 모드(`hybrid`)는 전문 검색과 시맨틱 검색 결과를 하나의 질의로 결합해 순위를 매긴다. 전문 검색은 이름, 용어, 대사 구절을 정확히 찾고, 시맨틱 검색은 의미가 비슷한 내용을 찾는다.

전문 검색:

- SQLite FTS5의 trigram 토크나이저로 부분 문자열을 검색한다. 한국어는 조사가 붙은 어절(`앨리스가`)이 공백 단위로 분리되므로, 부분 문자열 검색이 작가가 기대하는 동작이다.
- trigram은 3글자 미만 질의를 처리하지 못하므로, 2글자 이하 질의는 LIKE로 전체를 검색한다. lit 규모에서는 전체 검색도 충분히 빠르다.
- 색인과 질의 모두 NFC로 정규화한다.
- 활용형 차이(`돌아오다`와 `돌아왔어`)는 시맨틱 검색이 보완한다.

시맨틱 검색:

- 임베딩은 같은 캐시 DB(`index.db`)의 일반 테이블에 BLOB(Float32 배열)으로 저장하고, 검색할 때 JS에서 코사인 유사도로 전수 비교한다. lit 규모(수천~수만 개)에서는 전수 비교로 충분하다.
- SQLite 벡터 확장(sqlite-vec 등)은 사용하지 않는다. 확장을 사용하면 두 런타임(bun:sqlite, better-sqlite3)과 두 OS에서 확장 바이너리를 배포하고 macOS용 SQLite를 따로 동봉해야 하는데, 이 규모에서는 확장의 속도 이득이 크지 않기 때문이다. 벡터 저장소는 인터페이스로 분리하므로(22.1) 규모가 커지면 교체할 수 있다.
- 임베딩은 OpenAI 호환 `/embeddings` 엔드포인트로 생성한다. OpenRouter, 제공사 직접 연결, 로컬 서버(Ollama 등)를 설정만 바꿔 사용한다.
- 설정은 사용자 설정에 저장한다. 임베딩은 git으로 공유하지 않는 기기별 캐시라서 기기마다 다른 모델을 사용해도 충돌하지 않는다. API 키는 환경 변수로만 받고 파일에 저장하지 않는다.

  ```yaml
  # ~/.lit/config.yaml
  embedding:
    base_url: https://openrouter.ai/api/v1
    model: <임베딩 모델 ID>
    api_key_env: OPENROUTER_API_KEY
  ```

- 인덱스에 사용한 모델 ID를 기록하고, 설정의 모델과 다르면 전체를 다시 임베딩한다. 서로 다른 모델의 벡터는 비교할 수 없기 때문이다.
- 임베딩 설정이 없거나 엔드포인트에 연결할 수 없으면 시맨틱 검색만 비활성화되고 전문 검색은 그대로 동작한다.

### 16.4 관련 변수

`lit ctx`는 변수 정의를 모두 넘기지 않고, 대상 유닛 시점에 관련 있는 변수만 골라 포함 이유와 이 시점의 값을 함께 보여 준다. 값은 도달성 분석(20.1)으로 계산한 가능한 값의 범위이며, `--playline`이나 `--state`를 지정하면 정확한 값이다.

| 등급 | 포함 이유 | 기준 |
| --- | --- | --- |
| `direct` | `used` | 이 유닛의 link `when`, 원고 조건, outcome effect, `on_enter`, `may_change`, `assumes`에 나오는 변수. 쓰기가 닿는 이후 읽기(20.2)를 함께 표시한다 |
| `direct` | `varies` | 도달 경로에 따라 이 시점의 값이 둘 이상인 변수 |
| `direct` | `settled` | 모든 도달 경로에서 값이 같고, 그 값이 기본값과 다른 변수 |
| `possible` | `changed_before` | 들어오는 link의 출발 유닛에서 쓰는 변수. `--playline`을 지정하면 플레이라인상의 직전 유닛(다른 플롯 유닛 포함)이 기준이다 |
| `possible` | `read_after` | 나가는 link의 도착 유닛 조건이 읽는 변수 중 이 유닛의 `may_change`에 없는 변수. 이 유닛에서 바꿔야 할 값을 놓쳤을 가능성을 알린다 |
| `possible` | `related_entity` | `entities` 필드에 있는 엔티티의 변수 |

```
alice~>bob.trust  int 0..5  at entry: 2..4
  - used (may_change), reaches: SCN-h4w1 condition
gold  int 0..9999  at entry: any (external)
  - used (link condition)
alice.secret_known  bool  at entry: always true
  - settled (set in SCN-a1b2)
old_key.found  bool  at entry: true | false
  - related_entity
  - changed_before (SCN-g5h6)

omitted: alice 6 vars, main plot 3 vars
  → lit var at SCN-f7k2 --owner alice
```

- 출력 라벨은 CLI 텍스트이므로 영어로 표기한다.
- `varies`와 `settled`는 cast 엔티티, cast 간 relationship, 현재 플롯의 변수로 한정한다. 다른 플롯의 진행 상태까지 섞이면 목록이 커지기 때문이다.
- 모든 도달 경로에서 기본값 그대로인 변수는 `used`에 해당하지 않으면 포함하지 않는다. 과거부터 이어져 왔지만 대상 유닛과 상관없는 변수 대부분이 이 조건으로 빠진다.
- 한 변수에 이유가 여럿이면 모두 표시한다. struct는 필드 목록과 함께 묶어 보여 준다.
- 외부 변수, 영속 변수이거나 다른 플롯이 바꿀 수 있어 값의 범위가 넓어진 변수는 그 이유(`any (external)`, `any at run start (meta)`, `may be changed by main` 등)를 함께 표시한다.

선별에서 빠진 변수는 `lit var at`으로 조회한다.

```
lit var at <유닛> [변수...] [--owner <소유자>] [--playline <시나리오> | --state <파일>] [--explain]
```

- 임의의 변수에 대해 유닛 진입 시점에 가능한 값을 보여 준다. 값의 범위가 넓어진 이유는 ctx와 같은 방식으로 표시한다.
- `--explain`을 지정하면 값마다 마지막으로 쓴 위치를 보여 준다. 변수 영향(20.2)과 같은 쓰기-읽기 추적을 사용한다.

### 16.5 audit

누가 무엇을 아는지, 작중 사실이 맞는지 같은 정보 정합성은 모든 경로를 기계적으로 검사할 수 없으므로 에이전트가 읽고 판단한다. lit은 오류가 생기기 쉬운 지점을 골라 읽을 내용을 묶어 준다.

| 명령 | 기준 | 확인할 오류 |
| --- | --- | --- |
| `lit audit merge <유닛>` | 경로 | 이 경로에서는 모르는 정보를 언급함, 다른 갈래에서 이미 한 설명을 반복함, 갈래나 변수 값마다 다른 상태(관계, 소지품 등)와 맞지 않는 서술 |
| `lit audit cross <유닛\|reaction set\|텍스트 문서>` | 다른 플롯의 진행 범위 | 아직 일어나지 않았을 수 있는 다른 플롯의 사건을 전제함, 이미 지나갔을 수 있는 상황을 현재처럼 서술함 |
| `lit audit timeline [--from <TLP>] [--to <TLP>] [--ms]` | 타임라인 | 나이, "3년 전" 같은 시간 언급, 사건 순서 |
| `lit audit entity <엔티티\|relationship> [--plot <키>]` | 엔티티·relationship | 설정과 모순되는 서술, relationship에 정한 것과 다른 호칭·말투 |

- 사건이 언제 일어났는지는 타임라인이 정하지만, 누가 그 사실을 언제 알게 되는지는 플레이어가 지나온 경로에 따라 달라진다. 그래서 사실관계는 타임라인과 엔티티 기준으로, 누가 무엇을 아는지는 경로와 다른 플롯의 진행 범위 기준으로 확인한다.
- 캐릭터다운 말투나 톤 같은 글 품질은 audit 대상이 아니다. 지침(12.3)을 기준으로 리뷰한다.

합류 audit:

대상은 합류 유닛, 즉 다음 중 하나 이상에 해당하는 유닛이다. `lit audit merge`는 해당하는 입력을 모두 묶는다.

| 해당 조건 | 입력 |
| --- | --- |
| 들어오는 canon link(가장 하위 계층 기준)가 둘 이상이다 | 갈라진 지점부터 합류 직전까지의 갈래별 경로와 원고. 갈라진 지점은 모든 도달 경로가 공통으로 지나는 가장 가까운 유닛이다 |
| 들어오는 link의 출발 유닛 원고에 갈래(선택지, 조건 분기, 게임플레이 결과)가 있다 | 출발 유닛 원고의 갈래별 경로. 갈래가 섹션 안에서 `-`로 합쳐졌더라도 갈래마다 한 말이 다르므로 대상이 된다 |
| 진입 시점에 `varies` 변수(16.4)가 있다 | `varies` 변수의 설명, 가능한 값, 값을 쓴 위치. 구조상 합류는 끝났지만 변수로 이어지는 차이를 확인한다 |

- 모든 경우에 합류 유닛의 원고와 다른 플롯의 진행 범위(16.1)를 함께 포함한다.
- 갈래가 많거나 길면 갈래별 summary만 포함하고, 원고는 `--route <번호>`로 나눠 조회한다.
- 갈래의 차이를 여러 유닛 뒤까지 이어 가야 하면 변수로 기록한다. 변수로 남은 차이는 `varies`로 대상이 되지만, 변수 없이 텍스트로만 남은 차이는 직전 유닛까지만 확인한다.
- 섹션 안에서 합류 이후의 흐름은 프리셋 비교(15.7)로 확인한다.

```
$ lit audit merge SCN-mc1x
target: SCN-mc1x
merge: diverged at SCN-ma1x
  route 1: SCN-ma1x (trusted) > SCN-mb1x
  route 2: SCN-ma1x (doubted) > SCN-mb2x
branches in previous sections: SCN-mb1x (2 paths)
varies at entry: alice~>bob.trust 2..4 (set in SCN-ma1x, SCN-mb1x)
(route별 원고, 이어서 SCN-mc1x 원고)
```

진행 순서 audit:

- 다른 플롯과의 진행 순서가 고정되지 않은 콘텐츠를 대상으로 한다. 예를 들어 언제든 진행할 수 있는 에피소드에서 메인 플롯 ACT-p의 사건을 언급하면, ACT-p 전에 진행한 플레이어에게는 틀린 서술이 된다. 플롯 사이에는 link가 없으므로 합류 audit으로는 찾을 수 없다.
- 대상은 다른 플롯의 진행 범위(16.1)가 둘 이상의 유닛에 걸친 유닛(미분류 에피소드, 서브 플롯 등), reaction set, 텍스트 문서다. reaction set은 활성 구간(`during`)과 후보 조건을, 텍스트 문서는 조건 분기와 해금 커맨드(15.10) 위치를 기준으로 진행 범위를 계산한다.
- 입력은 대상의 원고, 다른 플롯별 진행 범위, 범위에 걸친 다른 플롯 유닛의 summary다.

엔티티 audit:

- 엔티티 기준: summary, body, 필드(temporal 필드 포함), 연결된 텍스트 문서, 이름·별칭이 나오는 블록과 해당 캐릭터의 대사를 묶는다. 시간과 무관한 설정(출신, 외모 등)의 모순을 확인한다.
- relationship 기준: phase, 방향별 summary, 타임라인 포인트별 호칭·말투(11.1), 두 인물이 화자와 청자인 대사를 묶는다. 반말·존댓말과 호칭이 relationship과 어긋나는 대사를 확인한다.
- 주요 캐릭터처럼 분량이 크면 `--plot`으로 범위를 나눈다.

기록과 재실행:

- 합류 audit과 진행 순서 audit은 대상이 정해져 있다. `lit audit done <대상>`은 audit 입력의 해시를 리뷰 기록에 남기고, 이후 입력이 바뀌면 `review`(audit이 낡았을 수 있음)가 된다. 주기적으로 다시 돌리지 않고, 입력이 바뀐 대상만 다시 확인한다.
- `lit audit ls`는 합류 audit과 진행 순서 audit 중 기록이 없거나 낡은 대상을 보여 준다.
- 타임라인 audit과 엔티티 audit은 입력 범위가 넓어 거의 모든 편집에 입력이 바뀌므로 기록하지 않고 필요할 때 실행한다. 타임라인 audit은 포인트 순서대로 포인트 설명, 해당 포인트를 참조하는 유닛의 summary, temporal 필드 값과 relationship phase의 변화를 묶으며, `--ms`를 지정하면 원고도 포함한다.
- 판단과 수정은 에이전트가 한다. 결정적으로 검사해야 하는 핵심 정보는 `precede` assertion이나 assumption(7.8)으로 기록한다.

### 16.6 코멘트

사람은 원고와 리소스를 GUI에서 읽으므로, 피드백도 읽은 위치에 코멘트로 남기고 에이전트가 가져가 처리한다.

```yaml
# comments.yaml
- id: CM-r2xa
  target: ln:f7k3c
  text: 너무 직접적이다. 원망을 돌려 말하게 해 줘.
  status: open
- id: CM-t8kd
  target: SCN-f7k2
  text: 재회 전에 앨리스가 망설이는 장면이 있으면 좋겠다.
  status: answered
  answer: SCN-p3w8을 추가하고 link를 연결했다.
```

- 대상은 유닛, 원고 섹션·블록, reaction set, 텍스트 문서, 엔티티, relationship이다.
- 사람이 코멘트를 작성하면 `open`이다. 에이전트는 `lit comment ls --open`으로 처리할 코멘트를 찾고, 처리한 뒤 `lit comment answer <ID> <답변>`으로 답해 `answered`로 바꾼다.
- 사람은 답변을 확인하고 해결되었으면 코멘트를 삭제하고, 다시 요청하려면 `open`으로 되돌린다. 삭제한 코멘트의 이력은 git에 남는다.
- 대상이 사라진 코멘트는 `warning`이다.
- 블록 메모(15.5)는 번역 메모처럼 블록에 계속 남는 설명이고, 코멘트는 처리하면 사라지는 요청이다.

## 17. 다국어

### 17.1 언어와 번역 대상

- 원문 언어 하나와 대상 언어 여러 개를 `project.yaml`에 지정한다.
- 번역 대상: 원고, reaction set, 텍스트 문서의 노출 블록(대사, 지문, 선택지, reaction 블록, 제목), 번역 대상 필드(10.3), 엔티티 표시 이름(용어집), 표시 이름 변형(10.4)
- 번역하지 않는 것: 연출 지시, 게임플레이 설명, 유닛 summary·body, 엔티티 body, 지침
- lit이 다루는 인게임 텍스트는 서사 텍스트뿐이다. 서사 리소스(엔티티, 유닛)에 속하거나 서사 state에 따라 달라지고, 이야기와 함께 쓰는 텍스트가 서사 텍스트다. 메뉴, 설정, 튜토리얼, 시스템 메시지, 수치 설명("공격력 +5"), 퀘스트 목표는 게임 프로젝트의 Unity String Table에서 관리한다. 같은 아이템이라도 플레이버 텍스트는 lit에서, 수치 설명은 게임에서 관리한다.
- UI 텍스트가 서사 고유명사(지도 위 지명, 퀘스트 목표 속 인물 이름 등)를 표시할 때는 lit이 내보낸 엔티티 표시 이름 항목(`<엔티티 키>.name`, 21.2)을 Smart String 중첩 참조로 사용한다. UI 테이블에서 이름을 다시 입력하지 않으므로 용어집과 표기가 어긋나지 않는다.

### 17.2 번역 테이블

```yaml
# i18n/en/k/MS-k3q9.yaml
ln:f7k2a: { text: "Long time no see.", src: 9f3a1c, status: reviewed }
ch:l2m8b: { text: "Tell the truth", src: 4be210, status: translated }
```

- 구조는 원문 원고에만 있고, 번역은 텍스트 ID를 키로 하는 언어별 테이블에 저장한다.
- 원고 섹션, reaction set, 텍스트 문서는 리소스마다 테이블 하나(`i18n/<lang>/<shard>/<리소스 ID>.yaml`)를 사용한다. 번역 대상 필드와 표시 이름 변형은 소유자 기준 샤드 파일(`i18n/<lang>/fields/<shard>.yaml`, 3.2)에 `<소유자>.<필드>`, `<엔티티 키>.name.<key>`를 키로 저장한다.
- `src`는 번역할 때의 원문 해시다.
- 번역 상태: 항목이 없으면 미번역, `src`가 현재 원문 해시와 다르면 낡음, 그 외에는 `status`(`translated`, `reviewed`)를 따른다.

### 17.3 용어집

```yaml
# glossary/h.yaml
- id: TM-h3n8
  term: 환상향
  entity: gensokyo
  translations: { en: Gensokyo, ja: 幻想郷 }
  forbidden: [환상 향]
  description: 고유명사. 의미를 풀어 번역하지 않는다.
```

- 엔티티와 연결한 항목(`entity`)의 `term`은 해당 엔티티의 `name`이나 `aliases` 중 하나여야 하며, 아니면 `error`다. 한 엔티티에 여러 항목을 연결할 수 있고, `name`에 대응하는 항목의 번역이 엔티티 표시 이름의 번역(`<엔티티 키>.name`, 21.2)이 된다. 항목이 없는 엔티티 이름은 번역이 없는 항목으로 취급한다.
- `forbidden`은 원문과 번역문 모두에서 검사한다.
- 항목은 ID로 식별하고 ID 기준 샤드 파일(3.2)에 저장한다. 조회 명령은 용어로도 찾는다(`lit glossary show 환상향`).

### 17.4 검증

- 원문에 용어가 있으면 번역문에 지정 번역어가 있는지
- placeholder와 인라인 표기가 15.11의 규칙에 맞는지
- 블록 종류별 길이 제한(`text_length`)
- 언어별 미번역·낡음 집계(`lit i18n status`)

### 17.5 작업 흐름

- 에이전트는 `lit ctx --lang en`으로 앞뒤 대사, 화자·청자, relationship, 호칭·말투, 용어, 말투 가이드, 블록별 번역 메모를 받아 번역 테이블을 작성한다.
- 플레이와 시나리오 실행에서 `--lang`으로 언어를 전환한다.

## 18. 플레이

### 18.1 플레이 state

- 변수 값(영속 변수 포함), 방문 기록(유닛, 결정된 outcome, link를 따라 나갔는지 여부), state를 바꾸는 reaction 후보의 실행 기록, 반복 후보의 순환 기록(15.4), 원고 진행 위치, 선택 기록으로 구성된다.
- 플롯별 현재 위치는 저장하지 않는다. 열린 link와 후보는 방문 기록과 현재 변수 값으로 계산한다(7.2).
- state는 JSON 파일로 저장하고 불러올 수 있다.
- 새 회차를 시작하면 영속 변수(13.7)만 남기고 나머지 변수와 방문 기록을 초기화한다.

### 18.2 진행

1. 플레이라인 후보(8.3) 중 하나를 고른다. 후보는 진입 트리거와 함께 표시한다.
2. `on_enter`를 적용한다.
3. 원고가 있으면 블록을 순서대로 진행한다.
   - 선택지는 사용자가 고른다.
   - 조건 분기는 변수 값으로 정해진다.
   - 게임플레이 블록에서는 설명과 함께 결과를 사용자가 고른다. reaction은 이벤트별 후보 목록으로 보여 주고, 원하면 재생한다.
4. 원고가 없으면 summary와 body를 보여 주고 outcome을 고르게 한다.
5. outcome effect를 적용한다. 다음 유닛은 1단계에서 다시 고른다.

- 외부 변수는 언제든 직접 지정할 수 있다.
- assumption, 출연 조건이 거짓인 위치에 도달하면 기록에 위반을 표시한다. 완료 경로에 도달하면 path assertion 위반도 표시한다.
- 이벤트를 직접 발생시키면 게임플레이 블록과 reaction set에서 현재 state 기준으로 15.4의 규칙대로 후보를 골라 실행하고, 같은 이벤트의 다른 후보 목록도 함께 보여 준다. `dialogue` 이벤트의 후보는 원고처럼 선택지를 진행하며, effect가 있는 후보는 effect를 적용하고 플레이라인에 기록한다.
- 텍스트 문서는 현재 state 기준으로 조건 분기를 평가해 보여 준다.
- 커맨드는 `▶ start_battle(wolves)` 형태로 기록에 표시한다.
- 화자 이름은 현재 state 기준으로 표시 이름 변형(10.4)을 적용해 보여 준다.
- kit 매니페스트가 있으면 대사 음성을 재생하고 표정 스프라이트를 표시한다. 매니페스트의 텍스트 해시가 현재 대사와 다르면 음성이 낡았다고 표시한다. 매니페스트가 없거나 항목이 없으면 텍스트만 보여 준다.
- `--lang`으로 언어를 전환한다.

### 18.3 스텝 모드

- `lit play step --state <파일> [--choose <ID>] [--pick <유닛>] [--event <이벤트> [--candidate <후보 ID>]] [--outcome <이름>] [--set <변수=값>] [--new-run] --json`은 한 스텝을 진행하고 다음 입력 후보와 새 state를 반환한다. 에이전트가 플레이를 진행할 때 사용한다.
- `--candidate`를 지정하면 선택 규칙 대신 지정한 reaction 후보를 실행한다(19.1).
- `--new-run`은 현재 state의 영속 변수를 유지한 채 새 회차를 시작한다.

### 18.4 중간 시작

작가는 특정 장면을 확인할 때마다 처음부터 플레이하지 않고, 원하는 유닛에서 바로 시작할 수 있다.

- `lit play step --from <유닛> [--where <조건>] --json`과 GUI 플레이 뷰의 "여기서 시작"은 해당 유닛에 도달하는 최단 플레이라인을 찾아 자동으로 진행한 뒤, 해당 유닛 진입 시점부터 플레이를 시작한다.
- `--where`를 지정하면 진입 시점에 조건을 만족하는 플레이라인 중 최단 경로를 찾는다. 예: `--from SCN-mc1x --where "alice~>bob.trust >= 3"`.
- 방문 기록까지 실제 진행으로 만들어지므로 `visited()`와 닫힌 link도 정확하다.
- 도달할 수 없거나 조건을 만족하는 경로가 없으면 오류를 낸다.
- 자동 진행한 플레이라인은 기록에 표시되며 시나리오로 저장할 수 있다.

## 19. 시나리오

### 19.1 형식

```json
{
  "lang": "ko",
  "inputs": [
    { "pick": "SCN-f7k2" },
    { "choose": "ch:l2m8b" },
    { "event": "talk(merchant)", "candidate": "rc:t4q2m" },
    { "gameplay": "gp:p9q1d", "result": "success" },
    { "set": { "gold": 1200 } }
  ],
  "expect": {
    "units": ["SCN-f7k2", "SCN-a9b1", "SCN-h4w1"],
    "state": { "alice~>bob.trust": 3, "side_a.wolf_hunt.stage": "done" },
    "commands": ["start_battle(wolves)"],
    "lines": null,
    "violations": []
  }
}
```

- `inputs`: 플레이라인 후보 선택, 이벤트 발생(state를 바꾸는 reaction 후보 실행), 선택지, 게임플레이 결과, 외부 변수 지정, 새 회차 시작(`{ "new_run": true }`)
- 이벤트 입력에는 실행한 후보 ID(`candidate`)를 함께 기록하며, 엔진은 선택 규칙 대신 지정한 후보를 실행한다. 같은 우선순위 후보 사이의 무작위 선택과 순환 기록(15.4)이 시나리오에 남지 않아, 이벤트만으로는 어떤 후보가 실행될지 재현되지 않기 때문이다. 해당 시점에 선택 규칙상 고를 수 없는 후보(조건 불만족, 우선순위가 더 높은 후보 존재 등)면 적용할 수 없는 입력으로 보고한다(19.2).
- `expect`: 통과한 유닛 순서, 끝 state의 변수 값, 실행된 커맨드, 대사 순서(선택), 진행 중 발생한 assumption·assertion·출연 조건 위반 목록(선택. 빈 배열이면 위반이 없어야 한다)

### 19.2 명령

| 명령 | 동작 |
| --- | --- |
| `lit scenario add <이름> --witness <진단 키>` | 검증 위반의 반례 경로(20.1)를 `violations: []` 기대값과 함께 시나리오로 저장한다. 수정 전에는 실패하고 수정 후 통과하므로 회귀 테스트가 된다 |
| `lit scenario gen` | 모든 link(가장 하위 계층 기준), 원고 분기, state를 바꾸는 reaction 후보를 한 번 이상 지나는 시나리오 집합을 생성한다. 여러 플롯을 끼워 넣는 순서는 읽고 쓰는 변수가 겹치는 플롯끼리만 조합한다(20.1) |
| `lit scenario run` | lit 플레이 엔진으로 실행하고 기대값과 비교한다 |
| `lit scenario verify` | 게임이 남긴 기록 파일을 기대값과 비교한다 |

- `run`과 `verify`는 결과 끝에 실행한 시나리오가 한 번도 지나지 않은 link, 선택지, 조건 분기, 대사를 요약한다. 직접 작성한 명세 시나리오가 의도를 검증하지 못한 분기나 게임 QA에서 실행되지 않은 범위를 확인하는 데 사용한다.
- 수정으로 반례 경로 자체가 사라져 입력을 적용할 수 없으면 `run`은 적용할 수 없는 입력 위치를 보고한다. 이때는 시나리오를 삭제하거나 다시 저장한다.

### 19.3 기대값 종류

- 회귀 시나리오: lit 플레이 결과를 기대값으로 저장한다. 변경 전후 동작이 같은지 확인한다.
- 명세 시나리오: 사람이나 에이전트가 의도를 기대값으로 직접 작성한다. lit 설계가 의도와 맞는지도 확인한다.
- 반례 시나리오: 검증 위반의 반례 경로로 만든다. 위반이 다시 생기지 않는지 확인한다.
- 시나리오 검증은 구조와 동작을 확인한다. 서사의 모순, 톤, 흐름은 에이전트나 사람이 읽고 판단한다(16.5).

### 19.4 게임 기록 형식

- 게임은 기록 항목을 순서대로 남긴다: `line`(대사 ID), `choose`(선택지 ID), `gameplay`(블록 ID, 결과), `event`(이벤트, 실행한 후보 ID), `set`(변수, 값), `command`(이름, 인자).
- lit은 대사 ID로 통과한 유닛을 역산하므로 게임은 유닛 ID를 몰라도 된다.
- 비교 기준:
  - 기본은 유닛 순서와 유닛 경계의 state(체크포인트)를 비교한다.
  - 대사 순서 비교는 선택이다. 게임에는 lit에 없는 텍스트가 섞일 수 있다.
  - state를 바꾸지 않는 reaction 후보는 비교에서 제외한다. state를 바꾸는 후보는 실행 순서를 비교한다.
  - 게임플레이 결과와 외부 변수는 게임의 디버그 훅으로 강제 지정한다.

## 20. 분석

### 20.1 정적 분석

`lit check`는 커밋 시에도 실행되며 다음을 검사한다.

| 분류 | 항목 |
| --- | --- |
| 파일·스키마 | 문법, 필드 타입, ID·키 형식, 예약 접두어, 타임라인 포인트 `order` 형식·중복, 포맷 버전 |
| 참조 | 유닛, 엔티티, relationship, 타임라인 포인트, 변수, 이름 붙은 조건, 커맨드, 이벤트, 태그 적용 범위, 지침, ref, assertion 대상, 텍스트 문서 연결 대상, 진입 트리거, 코멘트 대상, 용어집 엔티티 연결 |
| 구조 | 포함 트리, 형제 계층 일치, 필수 계층, link 순환, 계층 간 규칙, 조건 기록 위치, 시작 자식, 상위 유닛 outcome 대응, 상위 유닛의 로컬 변수, 미분류 에피소드 간 link |
| 분기 | canon 1줄 규칙, softlock, 만족할 수 없는 조건, 도달할 수 없는 유닛, 실행될 수 없는 reaction 후보, 반복 후보 부족, 사용되지 않는 outcome |
| 변수 | 읽기만 하는 변수(외부 변수 제외), 쓰기만 하는 변수, 미사용 변수, 이후 읽는 곳이 없는 쓰기(20.2), 이름 공간 충돌, 기본값 범위, 변수 간 비교의 타입, 이름 붙은 조건 순환 |
| assertion | assumption, path assertion(7.8) |
| 출연 조건 | 출연 조건이 있는 캐릭터의 블록(6.3, 15.5) |
| 원고 | 15.6의 항목 |
| reaction set | 허용 블록, effect 규칙, `writes`, `during` 대상(15.4, 15.9) |
| 표시 이름 | 이름 유출(10.4) |
| 텍스트 문서 | 허용 블록, 조건식(15.10) |
| 타임라인 | `time`과 포인트 순서 |
| 다국어 | 17.4의 항목 |
| 내보내기 | Unity 내보내기 대상 분기의 JS 조건, C# 이름 충돌(21.2) |
| 호환성 | 출시 계약 변경(21.3) |

도달성 분석:

- 분기와 assertion은 유닛마다 도달 가능한 state 집합을 계산해 판정한다. 도달할 수 없는 값 조합까지 대입하면 오탐이 생기기 때문이다. 예를 들어 루트가 정해진 뒤에만 오는 유닛을 `route == alice`와 `route == bob`으로 나눠도, 그 시점에 불가능한 `route == none` 때문에 softlock `warning`이 나지 않는다.
- 시작 유닛부터 `on_enter`, 원고 effect, outcome effect를 따라 state 집합을 전파한다. link 그래프가 DAG이고 모든 변수가 유한한 값을 가지므로(13.2) 샘플링 없이 정확히 계산할 수 있다. 원고 안의 질문 허브는 반드시 끝나는 반복이며 소모한 선택지 집합을 state에 추가해 계산한다(15.3). state 집합은 기호 표현으로 다룬다(표현 방식은 미결).
- 분석이 `limits.analysis_seconds`를 넘으면 중단하고 `warning`으로 알린다. 이때 도달성 분석에 의존하는 진단(`level: error` assertion 포함)과 ctx의 값 범위 등은 판정 불가로 표시하며, 커밋을 막지 않는다. state에 방문 기록과 실행 기록이 포함되어 정확한 계산이라도 비용이 클 수 있으므로, 분석 때문에 커밋이 멈추지 않게 한다.
- 외부 변수는 언제든 모든 값을 가질 수 있는 것으로 취급한다.
- reaction set의 effect 후보는 활성 구간과 후보 조건을 만족하는 동안 유닛 사이 어느 시점에든 실행될 수 있는 스텝으로 취급하고, 실행한 후보를 state에 기록한다. 각 후보는 한 번만 실행되므로 state 그래프는 DAG로 유지된다. 게임플레이 블록 안의 effect 후보는 해당 블록 위치에서 실행될 수 있는 스텝으로 취급한다.
- 이벤트별 후보 선택 규칙(15.4)을 적용해, 조건을 만족하는 state가 없거나, 우선순위가 더 높은 후보나 같은 이벤트로 시작하는 유닛 후보(8.3)에 항상 가려지는 후보를 실행될 수 없는 reaction 후보로 보고한다. 같은 우선순위의 후보는 순환하므로(15.4) 서로 가리지 않는다.
- 반복 후보 부족: `variety`를 지정한 이벤트(15.4)는 이벤트가 반응할 수 있는 위치(유닛 사이, 해당 이벤트에 반응하는 게임플레이 블록)의 도달 가능한 state마다, 조건을 만족하는 반복 후보 중 우선순위가 가장 높은 후보의 수를 센다. 하나 이상이면서 `variety`보다 적은 state가 있으면 `warning`이다. 반복 후보가 없는 위치는 의도한 침묵으로 보고 제외하며, `cooldown`은 무시하고 센다. 매개변수가 있는 이벤트는 후보가 있는 인자 조합별로 센다. 진단은 이벤트(인자 조합)마다 하나로 묶고 부족한 위치와 위치별 후보 수를 함께 보여 준다. 예: `variety@talk(merchant)`.
- 영속 변수는 회차 시작 시점에 모든 값을 가질 수 있고, 회차 중에는 lit 안의 쓰기로만 바뀌는 것으로 취급한다(13.7).
- 유닛이 끝난 뒤 다음 유닛을 고르기 전까지 다른 플롯의 유닛이 끼어들 수 있으므로(7.2), 다른 플롯의 진행도 유닛 사이에 실행될 수 있는 스텝으로 계산한다. `strict` link가 열려 있는 구간은 예외다.
- 읽고 쓰는 변수가 겹치지 않는 플롯은 진행 순서가 서로의 결과에 영향을 주지 않으므로 따로 분석한다. 미분류 플롯은 에피소드 단위로, reaction set은 `writes`와 후보 조건이 읽는 변수로 판정한다. 시나리오 생성(19.2)도 같은 기준을 사용한다.
- JS 조건은 `reads`에 선언한 변수의 값 조합을 전부 실행해 진리표로 변환한다. 조합 수가 `limits.analysis_combinations`를 넘으면 해당 조건을 참·거짓 모두 가능한 것으로 취급하고 `warning`으로 보고한다.

반례 경로:

- 도달성 분석이 보고하는 위반(softlock, assumption, path assertion, 출연 조건)에는 위반을 재현하는 최단 플레이라인을 시나리오 입력 형식으로 함께 출력한다. JSON 출력에도 포함한다.
- 반례는 진단 키(4.2)로 가리킨다(예: `assumption@ln:f7k3c`, `presence@ln:a3f2r`). `lit scenario add <이름> --witness <진단 키>`로 반례를 시나리오로 저장한다(19.2).

### 20.2 변수 영향

`lit var impact <변수>`는 변수 값이 이후 서사에 주는 영향을 경로 기준으로 보여 준다.

- 쓰기마다 실제로 닿을 수 있는 읽기를 연결한다. 모든 경로에서 읽기가 쓰기보다 먼저 일어나면 연결하지 않는다.
- 연결된 읽기마다 값에 따라 달라지는 콘텐츠(link, 조건 분기, 조건부 선택지, reaction 후보)를 나열한다.
- `--writer <ID>`를 지정하면 특정 선택지·outcome·유닛·reaction 후보가 쓰는 변수의 영향만 모아 보여 준다. 선택지가 실제로 결과에 차이를 만드는지 확인하는 데 사용한다.
- 이후 읽는 곳이 없는 쓰기(마지막 장면의 `trust += 1` 등)는 `check`가 `warning`으로 보고한다. 변수가 다른 곳에서 읽히면 변수 단위의 "쓰기만 하는 변수" 검사로는 찾을 수 없는 경우다.

### 20.3 분량 지표

`lit stats`는 원고 분량 지표를 출력한다.

- 경로별 최소·최대 분량(글자 수, 대사 수). 플롯 단위와 원고 섹션 단위로 계산하며 섹션 안의 인라인 분기도 반영한다.
- 캐릭터별 대사 수와 글자 수(언어별). 음성 녹음 예산과 일정의 기준이 된다.
- 한 회차에서 볼 수 있는 콘텐츠 비율(최대 경로 분량 / 전체 분량)
- 목표 분량(6.2) 대비 실측. 유닛별로 하위 유닛을 포함한 원고 전체 분량과 비교하며, 상위 유닛은 자기 목표와 하위 유닛 목표의 합계도 함께 보여 준다.
- 제작 단계(15.13)별 리소스 수와 분량

### 20.4 시뮬레이션

`lit sim --runs <N> [--policy <파일>]`은 플레이 엔진으로 자동 플레이를 반복해 도달 분포를 추정한다.

- 선택 정책은 무작위가 기본이다. 정책 파일로 선택지·게임플레이 결과별 가중치, 플레이라인 후보 선택 방식, 이벤트 발생 방식, 외부 변수 값 분포를 지정할 수 있다.
- 결과로 플롯 끝(outcome)별 도달 비율, 유닛·원고 섹션별 도달 비율, 도달 비율이 낮은 콘텐츠 목록을 출력한다.
- 소수의 플레이어만 보는 콘텐츠에 비용을 많이 들이고 있는지 판단하는 근거로 사용한다.

## 21. 외부 연동

### 21.1 kit

kit은 캐릭터 시트, 스프라이트, 음성 같은 에셋을 제작하는 별도 앱이며 별도 저장소에서 관리한다. 같은 게임 프로젝트 안에서 `.kit/`을 사용한다.

| 방향 | 내용 |
| --- | --- |
| lit → kit | 대사 export(`.lit/export/kit/lines.json`): 대사 ID, 화자 키, 언어별 텍스트, 텍스트 해시, 연기 지시, 표정, 섹션·유닛·reaction set ID |
| kit → lit | 매니페스트(`.kit/export/manifest.json`): (대사 ID, 언어) → 음성 파일 경로·텍스트 해시, (엔티티 키, 표정) → 스프라이트 경로 |

- 형식은 만드는 쪽이 JSON Schema로 소유한다. lit은 대사 export와 시나리오 형식을, kit은 매니페스트 형식을 소유한다. 스키마에는 버전 필드를 포함하고, 읽는 쪽은 버전을 검증해 지원하지 않는 메이저 버전이면 명확한 오류를 낸다.
- 서로의 원본 파일을 직접 읽지 않고 export만 읽는다.
- 상대 데이터는 읽기만 한다. 각 도구는 자기 디렉터리와 지정된 `Assets/` 경로에만 쓴다.
- 상대가 없어도 동작한다. kit이 없으면 lit은 음성 없이 플레이한다.
- 서사 ID(엔티티 키, 대사 ID)는 lit이 소유한다. kit의 에셋과 보이스 프로필은 lit ID에 선택적으로 연결한다.
- 대사 export는 커밋 후 스냅샷 기준으로 자동 갱신하며 git으로 관리한다. kit은 lit 없이도 이 파일을 읽을 수 있다.

### 21.2 Unity

`lit export unity`(또는 커밋 후 자동)가 스냅샷 기준으로 `export.unity.root` 아래에 다음을 생성한다. 커밋되지 않은 변경은 내보내지 않는다.

| 산출물 | 내용 |
| --- | --- |
| 텍스트 테이블 | Unity Localization CSV. 언어별 열. 키는 노출 블록 ID(원고, reaction set, 텍스트 문서), `<소유자>.<필드>`(번역 대상 필드), `<엔티티 키>.name`(엔티티 표시 이름), `<엔티티 키>.name.<key>`(표시 이름 변형) |
| 변수 상수 | C# 파일. snake_case는 PascalCase로, struct는 중첩 타입으로, relationship 주소는 `AliceBob`, `AliceToBob`으로 변환한다. 회차 변수와 영속 변수를 구분한다(13.7) |
| 커맨드·이벤트 정의 | C# 상수와 매개변수 정보. 이벤트는 `mode`와 `cooldown`을 포함한다 |
| 구조 JSON | 선택. 유닛(진입 트리거 포함), link, 조건, 이름 붙은 조건 정의, 원고 구조(질문 허브, 선택지 `locked` 포함) |
| reaction 데이터 | JSON. 이벤트별 후보, 조건, 활성 구간, `priority`, `once`, `cooldown`, 후보 블록 구조(선택지, 조건 분기, effect 포함) |
| 텍스트 문서 데이터 | JSON. 문서별 연결 대상, 블록, 조건 분기 |
| 표시 이름 변형 | JSON. 엔티티별 변형 키와 조건(10.4) |
| 언어별 문자 집합 | 언어마다 노출 텍스트에 사용된 문자 목록. TextMeshPro 정적 폰트 아틀라스 생성에 사용한다 |
| 식 테스트 벡터 | 선택. JSON. (식, 입력 state, 결과) 목록 |
| 세이브 마이그레이션 표 | JSON. 출시 이후 이름 변경과 대체 기록(21.3) |

- lit은 게임 런타임을 제공하지 않는다. 조건 문법은 C#으로 옮길 수 있는 크기로 유지하고, JS 조건은 설계 전용으로 취급한다.
- C# 이름으로 변환한 결과가 겹치면(`alice_bob` 엔티티와 `alice~bob` relationship, `item_2`와 `item2` 등) `check`가 `error`로 보고한다.
- 구조 JSON으로 진행을 구현하는 게임은 다음 유닛 선택 규칙(7.2), 진입 트리거(8.3), 질문 허브와 선택지 표시 규칙(15.3)을 그대로 따라야 한다. reaction은 15.4의 후보 선택 규칙을 따른다.
- 인라인 표기 중 `em`은 TextMeshPro 스타일 태그로 변환하고, `wait`, `speed`, `ruby`는 그대로 내보내 게임의 텍스트 출력기가 해석한다. placeholder는 Smart Strings 문법 그대로 내보내며, 게임은 `josa` 커스텀 포매터를 구현한다(15.11).
- 식 테스트 벡터는 게임 쪽 조건식·effect 구현이 lit 평가기와 같은 결과를 내는지 검증한다.
  - 언어 명세 벡터: 연산자 우선순위, enum 해석, int 범위 자르기, `visited`처럼 문법 자체의 동작을 담은 고정 벡터
  - 프로젝트 벡터: 프로젝트에 실제로 사용된 조건·effect에 경계값 state(int 최솟값·최댓값·범위 밖)를 넣은 벡터
  - 게임이 구조 JSON의 조건 문자열을 인터프리터로 실행할 때 효과가 크다. 조건을 C# 코드로 직접 옮겨 작성하는 방식에서는 식 단위 벡터를 적용할 수 없으므로 시나리오 검증에 의존한다.
- 시나리오 기반 게임 QA는 Unity Test Framework의 PlayMode 테스트로 구성한다. 테스트가 시나리오를 읽어 드라이버로 입력하고, 로거가 19.4 형식의 기록을 남긴다. batchmode로 실행한 뒤 `lit scenario verify`로 비교한다.

### 21.3 출시 후 호환성

출시 후 패치나 DLC에서 서사 데이터를 바꾸면 기존 세이브가 가리키는 대상이 사라질 수 있다. 마이그레이션 실행은 게임이 담당하고, lit은 계약 변경 감지와 마이그레이션 표 생성을 담당한다.

- 기본 세이브 계약은 말단 유닛과 reaction 후보의 경계에서 저장하는 것이며, 서사 state는 변수 값, 방문 기록(유닛 ID, outcome, link를 따라 나갔는지 여부), state를 바꾸는 reaction 후보의 실행 기록(`rc:` ID)이다.
- link는 ID가 없으므로 세이브에는 어느 link로 나갔는지 대신 나갔는지 여부만 기록한다. 같은 유닛·outcome의 나머지 link를 닫는 데는(7.2) 이것으로 충분하며, link를 수정해도 세이브 계약은 바뀌지 않는다. 섹션이나 대화 중간 저장을 허용하면 원고 진행 위치(블록 ID)까지 계약에 포함되어 원고 수정 대부분이 호환성 문제가 된다.
- 영속 변수(13.7)는 회차 세이브와 분리해 저장하지만 같은 계약 검사 대상이다.
- 변수 주소는 사람이 읽는 키라서 rename될 수 있다. 세이브가 이름으로 값을 저장하면 rename만으로 세이브가 깨지므로 이름 변경도 기록 대상이다.

```yaml
# compat.yaml
releases: [v1.0, v1.1]          # 출시 git 태그
renames:
  - { kind: variable, from: alice.trust, to: alice~>bob.trust, after: v1.0 }
replacements:
  - { kind: enum_value, var: main.route, from: none, to: undecided, after: v1.1 }
  - { kind: unit, from: SCN-f7k2, to: SCN-a9b1, after: v1.1 }
```

- `lit compat release <태그>`로 출시 태그를 등록한다. 출시 태그가 있으면 rename 명령이 이름 변경을 `renames`에 자동으로 기록한다.
- `check`는 마지막 출시 태그의 파일을 파싱해 현재와 비교한다.
  - 변수 삭제·타입 변경, enum 값 제거, 유닛·outcome 삭제, state를 바꾸는 reaction 후보 삭제, 키 변경에 대응하는 기록이 없으면 `error`다. 삭제에 대한 대체 기록은 `replacements`에 작성한다.
  - int 범위 축소는 게임이 경계값으로 자르므로 `warning`으로 보고한다.
- Unity 내보내기는 이름 변경과 대체 기록을 세이브 마이그레이션 표로 내보내고, 게임은 세이브를 불러올 때 이를 적용한다.

## 22. 애플리케이션 구조

### 22.1 패키지

```
packages/
├─ core      # lit-core: 도메인 모델, 저장, 커밋, 검증, 인덱스, 조건식, 플레이 엔진, 컨텍스트, 다국어, 내보내기
├─ cli       # lit-cli: lit 바이너리(bun build --compile)
└─ desktop   # lit-desktop: Electron main·preload + React renderer
skills/      # lit을 사용하는 에이전트용 스킬 문서 원본(24장)
fixtures/
└─ sample/   # 개발·테스트용 샘플 프로젝트(22.6)
```

- 워크스페이스 이름에는 npm 스코프를 붙이지 않는다. `@lit/` 스코프는 웹 컴포넌트 라이브러리 Lit이 사용한다.
- core는 다른 워크스페이스를 참조하지 않고, cli와 desktop은 core만 참조한다.

core 주요 모듈:

| 모듈 | 역할 |
| --- | --- |
| schema | 계층 스키마, 트레잇, 타입, 태그 등 스키마 로드와 검증 |
| store | 파일 파싱, 표준 서식 직렬화, 원자적 쓰기, 쓰기 충돌 감지 |
| index | SQLite 인덱스, 전문·시맨틱 검색. 임베딩 생성기와 벡터 저장소는 인터페이스로 분리해 교체할 수 있게 한다 |
| commit | 스냅샷, 커밋 잠금, 변경 분석, ID 보정, 리뷰 기록, 락 검사 |
| diff | 도메인 모델 비교, 확인 기준점, 변경 되돌리기 |
| check | 정적 분석, assertion 검사, 새 진단 구분, 진단 억제 |
| analysis | 도달성 분석, 반례 경로, 변수 영향, 분량 지표, 제작 상태 집계 |
| expr | 조건식·effect 파서와 평가기, 이름 붙은 조건, QuickJS 실행 |
| manuscript | 원고 파서, 인라인 분기 그래프(질문 허브 포함), 프리셋, reaction, 텍스트 문서, 인라인 표기·placeholder, 초고 비교 |
| engine | 플레이 엔진, 플레이라인, 중간 시작, 시나리오 실행, 시뮬레이션 |
| ctx | 컨텍스트 조립, audit 입력 조립 |
| i18n | 번역 테이블, 용어집, 번역 검증 |
| export | Unity·kit 내보내기 |
| compat | 출시 계약 비교, 마이그레이션 표 |

### 22.2 기술 스택

| 영역 | 기술 | 용도 |
| --- | --- | --- |
| 공통 | TypeScript, bun workspaces | 언어, 모노레포 |
| | Zod | 스키마 검증, lit이 소유한 형식의 JSON Schema 생성, kit 매니페스트 검증 |
| core | yaml | YAML·frontmatter 파싱과 표준 서식 직렬화 |
| | drizzle-orm | 캐시 DB 접근 |
| | SQLite FTS5 | 전문 검색 |
| | quickjs-emscripten | JS 조건 샌드박스 |
| | diff | `lit ms diff` 등 사람이 읽는 텍스트 diff 출력 |
| | fractional-indexing | 타임라인 포인트 `order` 키 |
| cli | commander | 명령·옵션 파싱 |
| | bun:sqlite | SQLite 드라이버 |
| desktop main | Electron | 앱 런타임 |
| | better-sqlite3 | SQLite 드라이버 |
| | chokidar | 파일 변경 감시 |
| desktop renderer | React, Tailwind CSS, shadcn/ui | UI, 스타일, 기본 컴포넌트 |
| | TanStack Query | IPC 데이터 조회, 파일 변경 시 캐시 무효화 |
| | TanStack Router | 화면 전환과 이동 이력 |
| | Zustand | UI 상태 |
| | React Flow(`@xyflow/react`), ELK.js | 캔버스, 자동 배치 |
| | TipTap | 원고 편집기 |
| | `@tiptap/markdown` | 마크다운 본문 편집(미결) |
| | CodeMirror 6 | 조건식·effect 입력 |
| | headless-tree | 사이드바 트리 |
| | dnd-kit | 블록 이동, 타임라인 포인트 순서 변경 |
| | TanStack Table, TanStack Virtual | 표, 목록 가상화 |
| 빌드·배포 | electron-vite, electron-builder | Electron 빌드, macOS·Windows 패키징 |
| 개발 도구 | tsc, oxlint, oxfmt | 타입 검사, 린트, 포맷 |
| 테스트 | bun test | 유닛 테스트 |
| | happy-dom, React Testing Library | 프론트엔드 테스트. renderer는 IPC로 통신하므로 preload API를 목으로 교체한다 |
| | MSW | 임베딩 엔드포인트 모킹 |
| | fast-check | 직렬화 왕복, 파서, ID 보정의 불변식 검증 |
| | Playwright | Electron E2E |

라이브러리 없이 직접 구현하는 것:

- 조건식·effect 파서, 원고 파서: 조건식은 C#으로 옮길 수 있어야 하고, 원고 문법은 들여쓰기 기반이다.
- frontmatter 분리: 마크다운 본문을 그대로 보존해야 한다.
- 랜덤 ID: 접두어, 문자 규칙, 최소 길이와 자동 연장, 충돌 시 재발급은 lit 규칙이다. 문자 편향이 없도록 첫 글자(알파벳 26자)는 234 이상, 나머지 글자(base36)는 252 이상인 바이트를 버리고 다시 뽑는다.
- 원자적 쓰기: Windows에서 rename이 EPERM·EBUSY·EACCES로 실패하면 재시도한다. GUI의 자기 쓰기 이벤트 무시와 `lit batch` 롤백도 같은 저장 모듈(store)에서 처리한다.
- 원고 ID 보정 매칭(4.3): 텍스트가 바뀐 블록을 짝지어야 하므로 유사도 점수 기반 정렬과 애매한 짝 판정이 필요하다.
- link 그래프 알고리즘: 순환 검사, 위상 정렬, 도달 가능성
- 도달성 분석(20.1): 유닛별 도달 가능 state 집합 계산. 기호 표현 방식은 미결이다.
- 벡터 검색: BLOB으로 저장한 임베딩을 읽어 코사인 유사도로 전수 비교한다(16.3).
- 하이브리드 검색 순위 결합: RRF(Reciprocal Rank Fusion)
- 임베딩 호출: `fetch`로 OpenAI 호환 `/embeddings`를 호출한다.
- 토큰 추정(`lit ctx --max-tokens`): 대상 모델의 토크나이저를 알 수 없으므로 문자 종류별 계수로 추정하고 여유분을 더한다.
- 스키마 기반 폼: GUI 편집은 바로 저장되어 제출 단계가 없으므로 필드 타입별 컴포넌트 매핑과 디바운스 저장으로 구성한다. 검증은 저장 요청을 받은 main이 Zod로 실행하고 결과를 renderer에 반환한다(22.3).
- Unity 내보내기(CSV, C#): CSV 인용 규칙과 Unity Localization 헤더 형식만 맞추면 된다.
- git 연동: 시스템 git을 `child_process`로 호출한다. 확인 기준점(4.6)과 스냅샷(4.4)은 git 저수준 명령(`hash-object`, `mktree`, `commit-tree`, `update-ref`)으로 저장한다.

### 22.3 런타임 경계

- Electron main은 Node.js에서 실행되므로 core와 desktop은 Node 호환 API만 사용한다. Bun 전용 API(`bun`·`bun:*` 모듈, `Bun` 전역)는 cli 패키지와 테스트 코드에서만 사용한다. 테스트도 Bun에서 실행되어 위반이 Electron에서 실행하기 전까지 드러나지 않으므로, lint가 core와 desktop의 테스트 외 코드에서 Bun 전용 API를 금지한다.
- renderer는 core를 타입으로만 참조하고(`import type`), 도메인 연산·파일 접근·검증은 preload API로 main에 요청한다. core에는 파일 시스템, SQLite, 자식 프로세스에 의존하는 모듈이 섞여 있어 renderer 번들에 포함할 수 없기 때문이다. renderer에서 바로 실행해야 하는 순수 로직이 생기면 core에 브라우저 호환 진입점을 따로 만든다.
- SQLite 드라이버처럼 런타임마다 다른 부분은 어댑터로 분리한다. 드라이버는 cli에서 bun:sqlite, desktop에서 better-sqlite3를 사용하며, core는 drizzle로 접근해 드라이버 차이를 감춘다.
- core 테스트는 캐시 DB에 bun:sqlite를 사용한다. better-sqlite3는 Electron ABI로 빌드되어 Bun에서 로드할 수 없으므로 desktop 어댑터는 통합 테스트(22.5)로 확인한다.
- drizzle 스키마로 정의할 수 없는 FTS5 가상 테이블과 해당 질의는 SQL로 직접 작성한다.
- SQLite 확장을 로드하지 않으므로 각 드라이버의 기본 SQLite를 그대로 사용한다. 다만 전문 검색의 FTS5 trigram 토크나이저는 SQLite 3.34 이상이 필요하므로, 두 드라이버가 사용하는 SQLite가 이를 지원하는지 통합 테스트로 확인한다.
- QuickJS(wasm)는 Bun과 Electron에서 같게 동작한다.

### 22.4 CLI와 GUI

- 둘은 직접 통신하지 않고 파일을 공유한다. GUI는 파일 변경을 감시해 반영한다.
- GUI에서 편집 중인 파일이 외부에서 바뀌면 충돌을 알리고 사용자가 선택하게 한다.
- GUI가 꺼져 있어도 에이전트는 CLI만으로 모든 작업을 할 수 있다.
- GUI의 모든 편집은 core의 도메인 연산을 거쳐 store로 저장한다. 화면 코드가 파일을 직접 쓰지 않으므로 실행 취소(26장)를 나중에 연산 단위로 추가할 수 있다.

### 22.5 테스트

| 구분 | 파일 | 대상 |
| --- | --- | --- |
| 유닛 | `*.test.ts` | 한 프로세스 안에서 끝나는 테스트. 임시 디렉터리의 파일 입출력, 시스템 git 호출, bun:sqlite, MSW 모킹을 포함한다 |
| 통합 | `*.itest.ts` | 빌드 산출물(컴파일한 `lit` 바이너리, Electron 빌드)이 필요한 테스트, Electron 런타임에서만 확인할 수 있는 동작(better-sqlite3 어댑터, FTS5 trigram 지원), 실제 규모 데이터의 분석 비용 검증 |
| E2E | `*.e2e.ts` | Playwright로 실행하는 Electron GUI 흐름 |

- 시스템 git 호출을 유닛 테스트에 포함한다. 커밋, 스냅샷, 확인 기준점이 모두 git에 의존하므로, 통합 테스트로 분류하면 핵심 흐름 대부분을 자유롭게 실행할 수 없게 된다.
- 유닛 테스트는 루트에서 `bun test`로 실행한다. renderer 테스트는 happy-dom이 전역 환경을 브라우저처럼 바꾸므로 다른 유닛 테스트와 분리해 `bun test --cwd packages/desktop`으로 실행한다.
- 통합 테스트와 E2E는 파일 경로를 지정해 실행한다. `bun test`는 `*.itest.ts`를 수집하지 않는다.
- Playwright 기본 파일명인 `*.spec.ts`는 사용하지 않는다. `bun test`가 `*.spec.*`도 테스트 파일로 수집하기 때문이다.
- 테스트 preload는 `LIT_CONFIG_DIR`을 임시 디렉터리로 지정해, 개발자의 사용자 설정과 실제 임베딩 엔드포인트를 사용하지 않게 한다.

### 22.6 개발용 프로젝트

- CLI는 상위 디렉터리로 올라가며 `.lit/`을 찾고, 스냅샷과 확인 기준점을 프로젝트가 속한 git 저장소의 `refs/lit/*`에 기록하며, `lit hook install`은 해당 저장소의 hook을 수정한다. 따라서 lit 저장소 안의 디렉터리에서 CLI를 실행하면 lit 저장소의 git이 바뀐다. 개발 중 CLI·GUI 확인은 저장소 밖의 임시 프로젝트에서 한다.
- `fixtures/sample/`은 플롯, 원고, reaction set, 텍스트 문서, 번역을 포함한 샘플 프로젝트다. `bun run sandbox [<dir>]`은 샘플을 임시 디렉터리에 복사하고 git 저장소로 초기화해 첫 git 커밋까지 만든다. 통합 테스트와 E2E도 샘플을 임시 디렉터리에 복사해 사용한다.
- 개발 중 CLI는 임시 프로젝트 디렉터리에서 `bun run <저장소 경로>/packages/cli/src/index.ts <args>`로 실행한다.
- GUI는 실행 인자로 받은 프로젝트를 바로 연다(23.5). 개발 실행에서도 열기 대화상자를 거치지 않고 임시 프로젝트를 열 수 있다.

### 22.7 빌드와 배포

- 루트 `package.json`의 `version`을 앱과 CLI가 공유한다.
- 배포물은 OS별 데스크톱 앱(macOS, Windows)이며, 앱 리소스에 같은 버전의 `lit` 바이너리를 동봉한다. 앱은 동봉한 CLI를 PATH에 등록하는 기능을 제공한다. GUI와 CLI가 같은 파일을 표준 서식으로 다시 저장하므로, 버전이 어긋나면 `format`이 같아도 직렬화 차이로 파일이 계속 바뀔 수 있기 때문이다.
- Windows 배포물은 Windows에서 만든다. 네이티브 모듈(better-sqlite3)을 대상 OS에서 빌드하고 검증하기 위해서다.

| 명령 | 산출물 |
| --- | --- |
| `bun run build:cli` | 현재 플랫폼용 `lit` 바이너리(`dist/`) |
| `bun run package:mac` | CLI를 동봉한 macOS 배포물 |
| `bun run package:win` | CLI를 동봉한 Windows 설치 파일 |

## 23. GUI

이 장은 화면 목록, 각 화면의 역할, 동작 규칙을 정의한다. 화면 배치와 시각 디자인은 `artifacts/`의 디자인 아티팩트에서 다룬다.

### 23.1 원칙

- 사람은 원본 파일과 원고 문법을 보지 않으며, 모든 편집을 GUI 화면으로 한다.
- GUI에서 편집한 내용은 파일에 바로 저장되고, 커밋 버튼으로 커밋한다.
- 입력 폼은 스키마(계층 전용 필드, 트레잇 필드, 변수 정의 등)에서 생성한다.
- 원고 블록 ID와 해시 같은 내부 값은 화면에 노출하지 않는다. 플롯 유닛 ID는 에이전트와 소통할 때 사용하므로 표시한다.

### 23.2 화면 구성

| 영역 | 내용 |
| --- | --- |
| 사이드바 | 폴더(23.6)로 묶은 플롯·미분류 에피소드·reaction set·텍스트 문서와 포함 트리(플롯 > 계층별 유닛), 엔티티·relationship·변수·이름 붙은 조건 목록 |
| 캔버스 | link DAG |
| 상세 패널 | 선택한 리소스의 필드 편집, 이전·다음 유닛 목록, 해당 리소스에 걸리는 지침, 연결된 텍스트 문서 |
| 커밋 패널 | 변경 목록, `error`·`warning` 목록(새 진단과 기존 진단 구분), 진단 억제와 사유 입력, `review` 확인 처리, 애매한 ID 짝 선택 |

### 23.3 캔버스

- 캔버스는 표시할 유닛 집합과 그 사이 link를 보여 준다. 표시 집합을 고르는 방식은 다음과 같다.
  - drill-down: 컨테이너 하나를 더블클릭해 자식을 표시
  - 다중 선택: 여러 컨테이너를 선택해 자식을 함께 표시
  - 제자리 펼치기: 일부 유닛만 그 자리에서 자식으로 펼침
- 보이는 두 유닛은 각자의 하위 유닛끼리 하나라도 link로 이어져 있으면 선으로 잇는다.
- 표시 집합 밖과의 link는 가장자리에 흐린 노드로 표시하고, 클릭하면 해당 위치로 이동한다.
- 여러 컨테이너의 자식을 표시할 때는 부모를 상자로 묶는다. 배치는 ELK.js 계층형 배치를 사용한다.
- canon은 굵은 선, proposal은 흐린 점선으로 표시하고, 조건과 outcome은 선 라벨로 표시한다.
- state를 지정하면 해당 플롯라인을 강조한다. "canon만 보기"를 켜면 canon 경로만 남는다.
- 상단에 현재 위치 경로(`main > ACT-k > SEQ-d4ef`)를 표시한다.
- 다른 플롯을 참조하는 조건은 노드 배지로 표시한다.
- `during`이 있는 reaction set은 `after` 유닛에서 `until` 유닛으로 가는 구간에 배지로 표시한다. 탐문처럼 link 조건이 열리길 기다리는 동안 진행하는 대화를 플롯 흐름과 함께 볼 수 있다.
- 자동 배치는 기존 노드 순서를 최대한 유지한다.
- 표시 노드 수가 `limits.canvas_nodes`를 넘으면 경고한다.

### 23.4 원고 편집기

원고를 대본처럼 렌더링하고 블록 단위로 편집하는 구조화된 편집기다.

- 대사는 화자 표시 이름, 표정, 연기 지시, 청자, 텍스트로 나눠 보여 준다. 지문과 연출 지시는 대사와 구분되는 형태로 표시한다.
- 블록을 추가, 삭제, 이동하고 블록 종류를 바꿀 수 있다.
- 선택지, 조건 분기, 게임플레이 결과는 갈래 트리로 보여 주며, 갈래별로 접고 펼 수 있다. 합류 지점을 표시한다.
- 질문 허브는 반복 표시와 함께 묶고, 선택지마다 돌아오는 선택지(`**`)인지 나가는 선택지(`*`)인지 표시한다. `locked` 선택지는 잠금 상태로 표시한다.
- reaction은 이벤트별 후보 목록으로 보여 주고, 후보 묶음의 조건과 속성을 편집한다. `dialogue` 이벤트의 후보는 원고처럼 선택지와 조건 분기를 갈래 트리로 편집한다.
- 인라인 표기는 서식으로 렌더링하고, placeholder는 원문 텍스트와 구분되는 칩으로 표시한다.
- assumption(`?!`)은 블록 사이에 조건 표시로 보여 주고, 위반 경로가 있으면 함께 표시한다.
- 출연 조건 위반은 해당 블록에 위반 경로와 함께 표시한다.
- 락된 섹션은 읽기 전용으로 표시한다.
- 제작 단계(15.13)를 표시하고 `status`를 바꿀 수 있다.
- 블록 메모(번역 메모)를 블록에 붙여 편집한다.
- 코멘트(16.6)를 블록에 표시하고, 블록을 골라 코멘트를 작성한다.
- 갈래 끝의 결과 지정은 대응 유닛의 outcome 목록에서 고른다.
- 화자·청자는 대응 유닛의 cast에서, 변수·outcome·커맨드·이벤트는 정의에서 자동완성한다.
- 커밋 검증 결과를 해당 블록에 표시한다.
- 프리셋을 고르면 분기를 고정해 한 줄로 펼친 미리보기를 보여 주고, 프리셋 간 차이를 비교한다.
- kit 매니페스트가 있으면 대사 옆에서 음성을 재생하고, 음성이 낡았는지 표시한다.
- 블록을 선택해 ref로 지정할 수 있다.
- exemplar, reaction set, 텍스트 문서 편집에도 같은 편집기를 사용한다. 텍스트 문서에서는 허용 블록(15.10)만 추가할 수 있다.

### 23.5 그 밖의 화면

| 화면 | 내용 |
| --- | --- |
| 프로젝트 열기 | 게임 프로젝트 디렉터리 선택, 최근 프로젝트 목록. `.lit/`이 없으면 계층 기본 템플릿을 골라 초기화. 실행 인자로 프로젝트 경로를 받으면 이 화면을 건너뛰고 바로 연다 |
| 라인 뷰 | 플롯라인·플레이라인을 순서대로 나열 |
| 타임라인 뷰 | 타임라인 포인트 순서와 플롯라인 순서 비교. 드래그로 포인트 순서 변경, 독립 포인트 추가·편집, 시점 미정 유닛 목록 |
| 엔티티·relationship·변수 편집 | 스키마에서 생성한 입력 폼. 엔티티는 표시 이름 변형(10.4)을 편집하고, relationship은 phase, 방향별 영역, 호칭·말투를 편집하고, 변수는 사용처와 영향(20.2)을 함께 보여 준다 |
| 이름 붙은 조건 | 조건 목록과 편집, 사용처 표시 |
| assertion | assertion 목록과 편집, 위반 경로 표시, 반례 경로를 시나리오로 저장 |
| 스키마 편집 | 계층 스키마, 트레잇, struct 타입, 태그, relationship 종류, 커맨드, 이벤트, placeholder 편집 |
| 지침 편집 | `target`과 `when`을 편집하고, 조건에 걸리는 유닛을 미리 보여 준다 |
| ref | ref 목록과 대상별 보기 |
| 용어집 | 용어, 언어별 번역, 금지 표기, 엔티티 연결 편집 |
| 번역 뷰 | 언어별 번역 상태 표, 원문과 번역을 나란히 보며 편집, 낡은 번역 필터 |
| 플레이 뷰 | 플레이라인 후보 선택(폴더별 묶음과 필터, 진입 트리거 표시), 대사, 선택지, 게임플레이 결과 선택, state 확인, 외부 변수 지정, 이벤트 발생과 reaction 후보 실행, 텍스트 문서 열람, 음성·스프라이트, 위반 표시. 유닛을 골라 중간 시작(18.4), 새 회차 시작 |
| 시나리오 화면 | 시나리오 목록과 실행, 기대값과 어긋난 유닛·변수·위반 표시, 지나지 않은 분기 요약, 플레이 기록을 시나리오로 저장 |
| 통계 | 분량 지표(20.3), 목표 분량 대비 실측, 제작 단계별 현황, 시뮬레이션 결과(20.4) |
| 락 | 섹션별 락 상태, 락 지정·해제, 픽업 목록 |
| 검색 | 전문·시맨틱 검색과 리소스 종류 필터 |
| 컨텍스트 미리보기 | 유닛, 섹션, reaction set, 텍스트 문서를 고르면 에이전트가 받게 될 `lit ctx` 결과를 보여 준다. 경로, 언어, 토큰 예산을 지정할 수 있다 |
| 변경 확인 | 확인 기준점(4.6) 이후 바뀐 리소스 목록, 리소스별 비교(원고는 블록 단위, 캔버스는 추가·삭제된 link와 바뀐 조건 강조), 분석 결과 변화, 리소스별 확인 처리, 변경 하나 되돌리기 |
| 코멘트 | 코멘트 목록(`open`, `answered`)과 에이전트 답변, 대상으로 이동, 해결(삭제)과 재요청 |

### 23.6 폴더

- 폴더는 사이드바에서 항목을 묶는 표시용 도구이며 서사 구조, 컨텍스트 조립, 지침 매칭 등 어떤 동작에도 영향을 주지 않는다. 동작이 필요한 분류는 태그를 사용한다.
- 대상은 사이드바 최상위 항목인 플롯, 미분류 에피소드, reaction set, 텍스트 문서, 엔티티다. 일반 플롯 안의 유닛은 포함 트리로 정리하므로 폴더를 사용하지 않는다.
- 각 항목의 `folder` 필드에 `항구/길드 의뢰`처럼 `/`로 구분한 경로를 기록하며, git으로 공유한다. 폴더는 항목의 경로로만 존재하므로 빈 폴더는 저장하지 않는다.
- 폴더의 펼침·접힘 상태는 기기별 UI 상태로 저장한다. 미분류 플롯은 기본으로 접힌 상태로 표시한다.

## 24. CLI

```
lit init
lit status | commit | check | migrate | diff | seen
lit diff      revert
lit review    ls | ack
lit suppress  add | rm | ls
lit hook install
lit plot      add | ls | show | promote | rename
lit unit      add | mv | rm | ls | show
lit link      add | rm | canon | push-down
lit var       add | ls | search | usage | impact | at | rename
lit cond      add | ls | usage | rename
lit entity    add | rename | ls | show
lit rel       add | ls | show
lit tlp       add | mv | ls
lit ms        add | ls | parse | render | diff | ids
lit draft     init | diff
lit reaction  add | ls
lit text      add | ls
lit exemplar  add | ls
lit guideline add | ls
lit ref       add | mv | ls
lit comment   add | answer | rm | ls
lit glossary  add | ls | show
lit i18n      status
lit lock      add | rm | ls | pickups
lit line
lit timeline
lit ctx
lit audit     merge | cross | timeline | entity | done | ls
lit search
lit stats
lit sim
lit play      step
lit scenario  add | gen | run | verify
lit compat    release | check
lit export    unity | kit
lit batch     -f <파일>
```

- 단일 CLI로 제공한다. 모든 기능이 같은 프로젝트, 커밋 흐름, ID 체계를 공유하고 여러 영역에 걸친 명령(`ctx`, `check`, `commit`, `play`)이 많기 때문이다.
- 모든 명령은 `--json`을 지원하며, 기본 출력은 토큰을 아끼도록 간결하게 만든다.
- 목록 명령(`ls`)은 범위를 지정하지 않으면 상위 단위별 개수와 하위 목록을 조회할 명령만 보여 준다(예: `main: 412 units → lit unit ls --plot main`). 범위를 지정하면 항목을 나열하며 `--limit`으로 개수를 제한한다. 리소스가 수천 개여도 출력이 커지지 않게 하기 위해서다.
- `show`와 `ls`는 리소스 파일 경로를 함께 출력한다.
- CLI 메시지는 영어로 출력한다.
- `lit batch`는 구조 변경 여러 개를 한 번에 실행하고, 하나라도 실패하면 전부 되돌린다.
- capi 스펙을 제공해 `capi overview lit`부터 하위 명령까지 차례로 확인할 수 있게 한다.
- 에이전트용 스킬 문서는 명령 단위가 아니라 작업 단위(플롯 기획, 원고 작성, 번역, 검증, audit, 코멘트 처리)로 구성한다. 원고 작성 스킬은 초고 작성과 변환의 두 단계(15.14)로 정의한다.
- lit은 스킬 문서를 설치하거나 배포하지 않는다. 사용자가 직접 설치한다.
- 스킬 문서에는 다음 규칙을 포함한다.
  - `.lit/`을 디렉터리 목록이나 grep으로 탐색하지 않고 lit 명령(`ls`, `search`, `ctx`)으로 찾으며, 파일은 ID나 키로 경로(3.2)를 계산해 연다.
  - 사람의 판단을 기록하는 작업은 사람이 요청한 경우에만 실행한다. `lit seen`, 원고 `status`를 `approved`로 바꾸기, 락 지정·해제, "승인된 원고가 바뀜" `review`의 확인이 해당한다.
  - 새 리소스는 `add` 명령으로 만들고 ID를 직접 짓지 않는다. 원고 블록은 ID 없이 작성한다(5.1).
  - 타임라인 포인트의 `order`는 직접 수정하지 않고 `lit tlp add`·`lit tlp mv`를 사용한다(9.1).
- 나중에 분리가 필요하면 `lit-xxx` 실행 파일을 `lit xxx`로 호출하는 확장 방식을 사용해 진입점을 하나로 유지한다.

## 25. 미결 사항

- 원고 문법 결정(15.2는 초안)
- 대사의 독백(속마음) 표시 문법. 지금은 청자를 생략한 혼잣말과 구분되지 않는다
- 임베딩 모델 선택(실제 원고로 한국어 검색 품질을 비교해 결정)
- 한국어 형태소 분석기(Kiwi wasm 등) 도입 여부
- 번역문 검색 지원 여부
- 플레이라인 후보 자동 선택 정책의 세부 규칙
- 도달 가능 state의 기호 표현 방식(BDD, SAT 등). 분석에 의존하는 기능이 많으므로 구현 초기에 실제 규모의 데이터로 비용을 검증한다
- 플롯별로 다른 계층 스키마가 필요한지
- 캔버스 수동 위치 고정과 저장 방식
- 마크다운 본문 편집 방식: TipTap WYSIWYG 또는 CodeMirror 마크다운 편집. WYSIWYG은 직렬화할 때 마크다운 서식을 정규화하므로 본문 보존 원칙(3.1)과 충돌할 수 있다
- 순환 구조(루프 link) 지원 여부
- Unity 런타임 제공 여부. 제공하면 식 테스트 벡터(21.2)가 런타임의 필수 테스트가 된다
- 타임라인 포인트 `label`을 자유 텍스트로 둘지 작중 달력으로 구조화할지
- 앱에 동봉한 CLI의 PATH 등록 방식(OS별 설치 위치, 권한)

## 26. 보류한 기능

지금은 필요하지 않아 일부러 미룬 기능이다. 다시 검토할 조건이 생기면 설계에 추가한다.

| 기능 | 다시 검토할 조건 |
| --- | --- |
| XLIFF 내보내기·가져오기, 번역 메모리 연동 | 사람 번역가나 LQA가 참여할 때. 블록 ID가 바뀌지 않고 번역 테이블이 ID와 원문 해시를 저장하므로 매핑만 추가하면 된다 |
| 언어별 CLDR 복수 범주 수 검증 | en, ja 외 언어를 추가할 때. ja는 1형태, en은 2형태라 지금의 `plural` 문법으로 충분하다 |
| 의사 로케일(pseudo-localization) 내보내기 | 실제 번역문보다 먼저 게임 UI의 텍스트 넘침과 하드코딩 문자열을 확인해야 할 때. 지금은 에이전트 번역으로 실제 번역문이 빨리 나온다 |
| 용어집 발음 정보 | kit 음성에서 고유명사를 잘못 읽는 문제가 생길 때 |
| 효과음 자막 블록 | 접근성(청각 장애인용 자막)을 지원할 때 |
| 블록별 음성 등급 | 일부 대사만 녹음하는 부분 음성으로 제작할 때 |
| GUI 실행 취소(폼, 캔버스) | 사용하면서 실행 취소가 필요한 지점을 발견할 때. 원고 편집기는 편집 세션 안에서 TipTap의 실행 취소를 사용하고, 큰 실수는 변경 되돌리기(4.6), git, 스냅샷으로 복구한다. 편집이 도메인 연산을 거치므로(22.4) 연산 단위로 추가할 수 있다 |
| ID 문자 규칙 옵션 | 프로젝트마다 ID 랜덤 부분의 문자 규칙(5.1)을 다르게 해야 할 때. 문자 규칙은 발급에만 적용하므로 나중에 추가해도 기존 ID와 호환된다 |
