# kit story 도메인 설계

이 문서는 story 도메인을 정의한다. 저장, 커밋, 식별자와 주소, 엔티티·relationship 메커니즘, 변수·조건식, 다국어, 통합 층은 `design.md`를 따른다.

## 1. 개요

story 도메인은 게임 플롯을 설계하고 실제 게임에 사용할 원고까지 작성하는 기능을 다룬다.

### 1.1 범위

다루는 것:

- 플롯 구조(플롯 유닛, transition, 분기)와 여러 플롯을 잇는 플레이라인
- 작중 시간 순서(타임라인)
- 스토리 엔티티(캐릭터, 장소, 물건, 세계관 개념 등)와 스토리 relationship
- 원고(대사, 지문, 선택지, 게임플레이 블록, cue)와 이벤트로 시작하는 reaction(바크, NPC 대화)
- 대사가 아닌 서사 텍스트(코덱스, 읽을거리 등)
- assertion(모든 경로에서 성립해야 하는 서사 조건)
- 커맨드와 이벤트 정의(게임과의 접점 계약)
- 에이전트 지원: 지침, exemplar, sketch, 초고, 관련 변수, audit
- 실행 엔진, 시나리오 검증, 분량 지표, 제작 상태, 시뮬레이션
- 제작 락(번역·녹음 이후 텍스트 고정)

다루지 않는 것:

- 게임 기획 데이터(퀘스트 목표, 보상 수치, 몬스터 스탯 등). game 도메인이 담당하며, story는 `game:wolf_hunt`처럼 도메인 이름을 붙인 주소로 참조한다.
- 에셋. story는 에셋이 필요한 지점(화자와 표정, cue)만 표시하고, 에셋 연결은 asset 도메인이 담당한다.
- 순환하는 플롯 구조(허브 복귀, 반복 콘텐츠, 타임루프). 원고 안의 질문 허브(11.3)와 reaction 후보(11.4)는 예외다. 질문 허브는 반드시 끝나는 반복이고, reaction 후보는 반복해서 나올 수 있지만 state를 바꾸는 후보는 한 회차에 한 번만 나온다.

### 1.2 다른 도메인과의 관계

- story 리소스 안의 주소는 도메인 이름을 생략하면 story나 shared를 가리킨다(`design.md` 5.3).
- game 데이터는 도메인 이름을 붙여 참조한다. 예: 유닛 `entities: [game:wolf_hunt]`, 조건 `game:wolf_hunt.progress.stage == done`.
- story는 asset을 참조하지 않는다(`design.md` 1.3).
- 이 문서의 경로는 `design.md`와 같이 `.kit/` 기준이다.

## 2. 용어

| 용어 | 정의 |
| --- | --- |
| 플롯 | 플롯 유닛 그래프 하나. 프로젝트는 여러 플롯을 포함한다 |
| 미분류 플롯 | 독립 에피소드를 모으는 내장 플롯. 키는 `misc` |
| 에피소드 | 미분류 플롯의 최상위 계층 유닛 하나와 그 하위 유닛으로 이루어진 독립 서사 |
| 플롯 유닛 | 플롯을 구성하는 단위. 본문에서는 줄여서 유닛이라고 부른다 |
| 포함 트리 | 플롯 유닛의 부모-자식 관계로 이루어진 트리 |
| 말단 유닛 | 하위 유닛이 없는 유닛. 플레이라인은 말단 유닛 단위로 진행한다(6.5) |
| 계층 | 포함 트리의 한 층. 기본 템플릿은 act, sequence, scene, beat |
| 계층 스키마 | 프로젝트의 계층 정의 |
| 기본 계층 | 필수이며 cast·POV 같은 장면 정보를 담는 계층. 기본 템플릿의 scene |
| 출연 조건 | cast 중 state에 따라 등장 여부가 달라지는 캐릭터의 등장 조건 |
| 목표 분량 | 유닛에 지정하는 계획 분량. 실측 분량과 비교한다 |
| transition | 같은 계층 플롯 유닛 사이의 방향 있는 간선 |
| outcome | 유닛이 끝나는 방식. 이름과 effect를 가지며, transition은 outcome에 속한다 |
| 열린 transition | 출발 유닛이 해당 outcome으로 끝났고, 지금 조건을 만족하며, 닫히지 않은 transition. 다음 유닛 후보를 만든다 |
| proposal | 같은 outcome·조건에서 갈라지는 기획용 대안 transition |
| canon | proposal이 아닌 transition으로 이어진 경로 |
| 플롯라인 | 한 플롯에서 state에 따라 정해지는 유닛 경로. 보여 주는 순서 |
| 타임라인 포인트(TLP) | 작중 시간 순서상의 한 지점 |
| 타임라인 | 타임라인 포인트 순서. 작중 시간 순서 |
| 플레이라인 | 여러 플롯의 유닛과 state를 바꾸는 reaction 후보를 플레이어가 진행한 순서대로 하나로 이은 선 |
| 완료 경로 | 더 이상 후보가 생길 수 없는 state까지 이어진 플레이라인(6.8) |
| state | 특정 시점의 모든 변수 값, 방문 기록(유닛별 outcome과 transition을 따라 나갔는지 여부 포함), state를 바꾸는 reaction 후보의 실행 기록 |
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
| 블록 | 원고 섹션을 구성하는 요소(대사, 지문, 선택지, cue 등). 게임에 노출되는 블록과 cue는 요소 ID를 가진다 |
| cue | 원고에서 게임 연출이나 에셋이 필요한 지점을 표시하는 블록(11.15) |
| 질문 허브 | 고른 선택지가 사라지면서 반복되는 선택지 묶음. 원고 안에서 허용하는 유일한 반복 구조 |
| 지문 | 게임에 노출되는, 화자 없는 서술 텍스트. 영어 식별자는 `narration`이며 내레이터 음성을 뜻하지 않는다 |
| 연출 지시 | 게임에 노출되지 않는 장면 설명(장소, 행동, 분위기). 영어 식별자는 `direction`이다 |
| 프리셋 | 원고 섹션 안의 분기 선택을 고정한 조합 |
| 초고 | 원고 문법으로 변환하기 전에 경로별로 작성하는 자연어 글. 작업용이며 변환 후 삭제한다 |
| 지침 | 작성할 때 따르는 지침. 설명과 분리해 저장하며, 특정 리소스(`target`)나 조건(`when`)으로 대상을 정한다 |
| exemplar | 원고 블록이나 유닛을 특정 대상(엔티티, relationship, tone 등)의 모범 사례로 지정한 기록 |
| sketch | 아직 없는 장면이나 대사를 참고용으로 미리 써 둔 원고. 유닛에 대응하지 않는다 |
| 시나리오 | 입력 순서와 기대 결과를 담은 검증 단위 |
| 반례 경로 | 검증 위반을 재현하는 최단 플레이라인 |
| 합류 유닛 | 갈래나 변수 값이 다른 여러 경로가 들어오는 유닛. 합류 audit의 대상(12.3) |
| audit | 기계적으로 검사할 수 없는 정보 정합성을 에이전트가 읽고 판단하는 점검. kit은 읽을 내용을 묶어 준다 |
| 락 | 번역·녹음 이후 재작업 비용을 막기 위해 원고 섹션의 텍스트를 고정하는 표시 |
| 제작 단계 | 원고가 기획부터 락까지 거치는 진행 단계 |

## 3. 저장 구조

### 3.1 디렉터리

```
story/
├─ story.yaml                 # story 설정(3.2)
├─ schema/
│  ├─ levels.yaml             # 계층 스키마
│  ├─ traits.yaml             # 내장 트레잇 확장·커스텀 트레잇
│  ├─ tags.yaml
│  ├─ relationship-types.yaml
│  ├─ commands.yaml
│  └─ events.yaml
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
├─ sketches/<shard>/<sketch_id>.ms
├─ exemplars/<shard>.yaml      # exemplar
├─ guidelines/<shard>/<guideline_id>.md
├─ assertions.yaml            # assertion
├─ i18n/<lang>/<shard>/<resource_id>.yaml # 원고 섹션, reaction set, 텍스트 문서의 번역
├─ i18n/<lang>/fields/<shard>.yaml # 번역 대상 필드와 표시 이름 변형의 번역
├─ scripts/<name>.js          # JS 조건
├─ scenarios/<name>.json
└─ locks.yaml                 # 제작 락
```

- 샤드 규칙은 `design.md` 3.2를 따른다. 예: `story/texts/p/TX-p7w1.ms`, `story/plots/main/units/f/SCN-f7k2.md`, `story/entities/a/alice.md`, `story/timeline/k.yaml`(TLP-k3q1), `story/i18n/en/fields/o.yaml`(`old_key.flavor`).
- 유닛은 플롯 키와 ID로 경로를 계산한다. 유닛을 다른 부모로 옮겨도 파일은 움직이지 않는다.
- 리뷰 기록, 진단 억제, 코멘트, 용어집, 프로젝트 변수는 shared에 저장한다(`design.md` 3.2).

### 3.2 story.yaml

```yaml
tones: [calm, tense, sad, comic, romantic, eerie]
speech:                         # 말투 단계(relationship 방향별 호칭·말투)
  casual: 반말
  polite: 존댓말
cue_kinds:                      # cue 종류(11.15)
  cg: { label: 이벤트 CG }
  bgm: { label: BGM 전환 }
manuscript:
  section: { level: scene, label: 에피소드 }
  subsection: { level: beat, label: 파트 }
  groups:
    - { level: sequence, label: 챕터 }
limits:
  manuscript_paths: 1000        # 원고 섹션 하나의 경로 수
  analysis_combinations: 100000 # JS 조건을 진리표로 바꿀 때의 값 조합 수
  analysis_seconds: 10          # 도달성 분석 시간 제한(15.1)
  canvas_nodes: 300
text_length:                    # 블록 종류별 길이 제한(번역 검증)
  choice: 40
```

## 4. 식별자

### 4.1 ID 접두어

| 대상 | 형식 | 예시 |
| --- | --- | --- |
| 플롯 유닛 | 계층 접두어 + `-` + 랜덤 부분 | `SCN-f7k2` |
| 타임라인 포인트 | `TLP-` + 랜덤 부분 | `TLP-k3q1` |
| 원고 섹션 | `MS-` + 랜덤 부분 | `MS-k3q9` |
| sketch | `SK-` + 랜덤 부분 | `SK-v8r2` |
| 지침 | `GL-` + 랜덤 부분 | `GL-k4d2` |
| exemplar | `EX-` + 랜덤 부분 | `EX-x2qa` |
| reaction set | `RX-` + 랜덤 부분 | `RX-t6b3` |
| 텍스트 문서 | `TX-` + 랜덤 부분 | `TX-p7w1` |
| 대사 | `ln:` + 랜덤 부분 | `ln:f7k2a` |
| 지문 | `nr:` + 랜덤 부분 | `nr:h4k2p` |
| 선택지 | `ch:` + 랜덤 부분 | `ch:l2m8b` |
| 게임플레이 블록 | `gp:` + 랜덤 부분 | `gp:p9q1d` |
| reaction 후보 묶음 | `rc:` + 랜덤 부분 | `rc:w5n7k` |
| 텍스트 문서 제목 | `tt:` + 랜덤 부분 | `tt:l2m4q` |
| cue | `cu:` + 랜덤 부분 | `cu:k3m9p` |

- ID 규칙은 `design.md` 5.1을 따른다.
- 플롯 유닛 ID 랜덤 부분의 길이는 계층 스키마의 `id_length`(5.1)로 계층마다 다르게 지정할 수 있다.
- `TLP`, `MS`, `SK`, `GL`, `EX`, `RX`, `TX`와 다른 도메인·core의 접두어(`CM`, `TM` 등)는 예약 접두어라 계층 접두어로 사용할 수 없다.
- 원고의 요소(블록, cue)는 원고 문법으로 ID 없이 작성하며, 커밋이나 `kit ids`가 ID를 부여한다(`design.md` 4.3).

### 4.2 순서 확인

ID가 순서를 담지 않으므로 순서는 명령과 출력으로 제공한다.

- `kit story line`: 플롯라인을 순서대로 나열한다. 기본은 canon이고, state나 플레이라인을 지정할 수 있다.
- `kit story timeline`: 타임라인 순서로 나열한다.
- CLI 출력과 컨텍스트에는 위치 정보(`ACT-k > SEQ-d4ef > #5`)를 함께 표시한다.

## 5. 계층 스키마와 플롯 유닛

### 5.1 계층 스키마

```yaml
# story/schema/levels.yaml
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
| `id_length` | ID 랜덤 부분의 최소 길이(design.md 5.1). 생략하면 `id.length`를 따른다 |
| `description` | 계층 설명. 에이전트 컨텍스트에 포함된다 |
| `required` | 필수 여부. 기본 true |
| `base` | 기본 계층 여부. 정확히 한 계층만 지정한다 |
| `context` | 컨텍스트 조립 정책(design.md 14.2) |
| `fields` | 계층 전용 필드. 필드 스키마(design.md 6.3)를 따른다 |

규칙:

- 최상위 계층과 기본 계층은 필수다. 중간 계층과 기본 계층 아래 계층만 선택으로 지정할 수 있다.
- 같은 부모의 자식은 모두 같은 계층이다. 선택 계층을 건너뛰면 해당 부모의 모든 자식이 함께 건너뛴다.
- 유닛은 `parent`로 부모 하나만 가리키므로 포함 관계는 트리(포함 트리)를 이룬다.
- 기본 템플릿은 act, sequence, scene, beat이며, 프로젝트를 만들 때 사용한다.
- 계층 스키마는 프로젝트 전체에 하나다. 서브 플롯은 선택 계층을 건너뛰는 방식으로 더 얕은 구조를 사용할 수 있다.

### 5.2 공통 필드

| 필드 | 의미 |
| --- | --- |
| `id`, `parent`, `title` | 식별자, 부모 유닛, 제목 |
| `summary` | 사람과 에이전트가 빠르게 파악하기 위한 요약 |
| body | 본문(마크다운) |
| `tags` | 태그 |
| `tlp` | 타임라인 포인트. 없으면 가장 가까운 조상의 것을 상속하고, 조상에도 없으면 시점 미정이다(8.2) |
| `trigger` | 진입 트리거(7.3). `auto` 또는 이벤트(예: `talk(elder)`). 바깥에서 이 유닛으로 새로 들어올 때만 적용하며 하위 유닛에 상속하지 않는다(6.5) |
| `locals` | 유닛 로컬 변수. 말단 유닛에만 정의한다(design.md 8.1) |
| `assumes` | assumption. 이 유닛에 도달하는 모든 경로에서 진입 시점에 참이어야 하는 조건(6.8) |
| `on_enter` | 진입 effect |
| `may_change` | outcome 없이 원고에서 바꿀 수 있는 변수 |
| `outcomes` | outcome 정의. 상위 유닛의 outcome은 하위 유닛의 끝 outcome으로 정해진다(6.5) |
| `next` | transition |
| `target_length` | 목표 분량(원문 글자 수). 해당 유닛과 하위 유닛의 원고 전체(모든 갈래 합계)를 기준으로 실측과 비교한다(15.3) |
| 계층 전용 필드 | 계층 스키마 `fields`에 정의한 필드(tone 등) |

미분류 플롯의 최상위 계층 유닛(에피소드)은 플롯 설정 대신 다음 필드를 사용한다(7.2).

| 필드 | 의미 |
| --- | --- |
| `starts_when` | 에피소드 시작 조건. null이면 처음부터 후보가 된다 |
| `priority` | 자동 진행 시 후보 선택 우선순위 |
| `folder` | 사이드바 폴더(design.md 16.4) |

### 5.3 기본 계층 필드

| 필드 | 의미 |
| --- | --- |
| `time` | 작중 현재 기준 시간 위치. `past`, `present`, `future` |
| `cast` | 등장 캐릭터 엔티티 키 목록 |
| `presence` | 출연 조건. cast 중 state에 따라 등장 여부가 달라지는 캐릭터의 조건 |
| `pov` | 시점 인물. `cast` 중 하나 |
| `entities` | 관련 엔티티(물건, lore 등). 게임 엔티티는 `game:` 주소로 연결한다 |
| `location` | 장소. `location` 트레잇 엔티티 |

```yaml
cast: [alice, bob, carol]
presence:
  carol: "carol.in_party && carol.alive"
```

- 동행 여부가 갈리는 동료나 죽었을 수 있는 캐릭터에 출연 조건을 지정한다. `presence`에 없는 cast는 항상 등장한다.
- 출연 조건이 있는 캐릭터가 화자·청자인 블록은 해당 위치의 도달 가능한 모든 state에서 출연 조건이 참이어야 하며, 아니면 `warning`이다(11.5).

파생 규칙:

- 기본 계층 위 유닛의 `cast`, `entities`는 하위 기본 계층 유닛 값의 합집합으로 계산하며 저장하지 않는다.
- 기본 계층 아래 유닛은 `cast` 등을 지정할 수 있고, 지정한 값은 기본 계층 유닛 값의 부분집합이어야 한다. 지정하지 않으면 기본 계층 유닛 값을 따른다. `presence`는 기본 계층 유닛 값을 그대로 상속한다.

### 5.4 유닛 파일 예시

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

## 6. Transition과 분기

### 6.1 Transition

- 모든 계층에서 같은 계층 유닛끼리 transition으로 잇는다. transition 그래프는 DAG이며 순환을 허용하지 않는다.
- transition은 출발 유닛의 `next`에 저장한다.
- 부모가 다른 유닛끼리도 transition으로 이을 수 있으며, 이때 계층 간 규칙(6.5)을 따른다.

| 속성 | 의미 |
| --- | --- |
| `to` | 도착 유닛 |
| `outcome` | 소속 outcome. 생략하면 `default` |
| `when` | 조건(선언형 또는 JS) |
| `proposal` | true면 기획용 대안이며 canon이 아니다 |
| `strict` | true면 이 transition이 열려 있는 동안 도착 유닛만 후보가 되어 다른 플롯 유닛이 끼어들 수 없다(7.3) |

### 6.2 outcome과 진행

- outcome은 유닛이 끝나는 방식이며 이름, 표시 이름, effect로 구성된다.
- outcome을 정의하지 않은 유닛은 암묵적인 `default` outcome 하나를 가진다.
- 유닛이 끝날 때 확정하는 것은 outcome과 outcome effect뿐이며, 다음 유닛은 정하지 않는다.
  1. outcome을 결정한다. 말단 유닛은 원고가 있으면 원고의 결과 지정(`=> 이름`)이, 원고가 없으면 플레이 중 사용자가 결정한다. outcome이 하나면 자동으로 정해진다. 상위 유닛의 outcome은 하위 유닛의 끝 outcome으로 정해진다(6.5).
  2. outcome의 effect를 적용한다.
- 다음 유닛은 플레이라인 후보(7.3)를 모을 때마다 정한다. 여러 플롯이 동시에 진행되므로 유닛이 끝난 뒤 다음 유닛을 고르기 전까지 다른 플롯이 state를 바꿀 수 있기 때문이다.
  - 끝난 유닛의 outcome에 속한 canon transition 중, 후보를 모으는 시점의 state에서 조건을 만족하는 transition이 열린다. 열린 transition의 도착 유닛이 후보가 된다.
  - transition을 따라 진입하면 같은 유닛·outcome에 속한 나머지 transition은 닫힌다. 이후 조건이 바뀌어도 다른 갈래는 열리지 않는다.
  - 열린 transition이 없으면 조건이 바뀔 때까지 기다린다. 그동안 다른 플롯은 계속 진행된다.
- 플롯별 현재 위치는 저장하지 않으며, 필요하면 방문 기록에서 계산한다.
- 유닛이 끝나는 시점의 값으로 갈래를 고정하려면 outcome으로 나눈다. outcome은 유닛이 끝날 때 확정되고, `when`은 다음 유닛을 고를 때 평가된다.
- 플롯을 가르지 않는 변수 변화(호감도 +1 등)는 outcome으로 만들지 않고 `may_change`에 선언한 뒤 원고에서 바꾼다.
- 기획 초기에는 outcome만 정의해 두고, 원고는 각 outcome에 이르는 과정을 구현한다.

### 6.3 조건 분기와 proposal

- 조건 분기는 같은 outcome 안에서 `when`으로 갈라진다.
- `when`은 진행을 기다리게 하는 데도 사용한다. 예를 들어 서브 플롯 transition에 메인 플롯의 진행 조건을 지정하면, 메인 플롯이 해당 지점에 도달할 때까지 서브 플롯이 기다린다.
- proposal은 같은 outcome·조건에서 갈라지는 대안이다. `proposal: true`인 transition은 canon이 아니며, `kit story transition canon`으로 canon을 바꾼다.
- proposal transition도 이후 canon 유닛으로 합류할 수 있다.
- canon 1줄 규칙: 각 유닛·outcome에 대해 도달 가능한 모든 state에서 동시에 열리는 canon transition이 최대 하나여야 한다.
- softlock: outcome에 canon transition이 있는데 어떤 도달 경로에서 그중 어느 것도 끝내 열릴 수 없으면 `warning`으로 보고한다. 외부 변수는 언제든 바뀔 수 있는 값으로 취급한다.

### 6.4 진입 effect

- `on_enter`는 어느 transition으로 들어오든 적용하는 effect다. 합류하는 유닛에서 같은 effect를 transition마다 중복 작성하지 않기 위해 사용한다.
- 유닛 진행 순서는 진입 → `on_enter` → 원고 진행 → outcome 결정 → outcome effect다. 다음 유닛은 6.2에 따라 고른다.

### 6.5 계층 간 규칙

transition:

- 두 유닛이 같은 계층 L에 서로 다른 조상을 가진 채 transition으로 이어지면, 해당 두 조상 사이에도 transition이 있어야 한다. 한쪽에 계층 L이 없으면(선택 계층 생략) 그 계층은 검사하지 않는다.
- 상위 transition은 양쪽 유닛에 모두 하위 유닛이 생기면 최소 하나의 하위 transition으로 실현되어야 한다. 한쪽에라도 하위 유닛이 없으면 상위 transition이 가장 하위 transition으로 남는다.
- `outcome`, `when`, `proposal`은 경계를 넘는 transition 중 가장 하위 계층 transition에만 기록한다.
  - 하위 유닛이 아직 없으면 상위 transition이 가장 하위 transition이므로 top-down 기획을 그대로 지원한다.
  - 하위 transition이 생겼는데 상위 transition에 조건이 남아 있으면 `error`로 보고한다. `kit story transition push-down`이 outcome과 조건을 하위 transition으로 옮기며, outcome은 같은 이름의 하위 유닛 outcome이 된다.
  - GUI는 상위 transition에 하위 transition의 조건을 모아 보여 준다.
- 도달 가능성, canon 1줄 규칙 등 경로 분석은 가장 하위 계층 transition 기준으로 계산한다.

진행:

- 플레이라인은 말단 유닛 단위로 진행한다. 후보의 도착 유닛이나 시작 유닛이 상위 유닛이면 진입 자식을 따라 말단 유닛까지 내려간 유닛이 후보가 된다.
- 하위 transition을 따라 들어오면 해당 transition의 도착 유닛이 진입 자식이다. 그 밖의 경우(플롯·에피소드 시작, 하위 transition 없이 상위 계층 transition으로 들어오는 경우)에는 시작 자식이 진입 자식이다. 시작 자식은 들어오는 transition이 없는 자식이며, 하위 transition 없이 진입할 수 있는 상위 유닛은 시작 자식이 정확히 하나여야 한다.
- 진입은 바깥 유닛부터 처리한다. 새로 진입하는 상위 유닛의 `assumes` 검사와 `on_enter`를 진입 자식보다 먼저 처리하며, `visited()`는 진입 시점부터 참이다.
- 상위 유닛은 하위 경로가 상위 유닛 밖으로 나갈 때 끝난다.
  - 경계를 넘는 하위 transition을 따라 나가면 outcome 없이 끝난다.
  - 하위 유닛이 나가는 transition이 없는 outcome으로 끝나면, 상위 유닛은 같은 이름의 outcome으로 끝나고 하위 outcome effect 다음에 해당 outcome effect를 적용한다. 상위 유닛에 outcome을 정의하지 않았으면 `default`로 끝나며, 정의했는데 같은 이름이 없으면 `error`다.
  - 따라서 top-down으로 정의한 상위 outcome은 하위 유닛을 추가한 뒤에도 하위 유닛의 끝 outcome으로 실현된다.
- 진입 트리거는 새로 진입하는 유닛 중 `trigger`를 지정한 가장 바깥 유닛의 값을 사용하고, 지정한 유닛이 없으면 `auto`다. 이미 진행 중인 상위 유닛의 `trigger`는 하위 유닛 사이를 이동할 때 다시 적용하지 않는다.
- 로컬 변수는 말단 유닛에만 정의할 수 있다(design.md 8.1).

### 6.6 플롯의 시작과 끝

- 플롯 시작 유닛은 들어오는 transition이 없는 최상위 계층 유닛이며 `plot.yaml`의 `start`로 지정한다. 미분류 플롯은 각 에피소드의 최상위 계층 유닛이 시작 유닛이다(7.2).
- 시작 유닛에서 도달할 수 없는 유닛은 `warning`으로 보고한다. proposal transition을 거쳐야만 도달하는 유닛은 기획용 대안이므로 보고하지 않는다.
- 최상위 계층 유닛이 나가는 transition이 없는 outcome으로 끝나면 플롯의 끝이다. 하위 유닛의 끝 outcome은 6.5에 따라 상위 유닛으로 이어진다. transition이 있지만 열리지 않은 상태는 끝이 아니라 대기다.

### 6.7 JS 조건

선언형 조건으로 표현하기 어려운 분기는 JS로 작성할 수 있다.

```yaml
when:
  js: story/scripts/route_check.js
  reads: [main.route, alice.secret_known, alice~>bob.trust]
```

- 스크립트는 `vars`를 받아 boolean을 반환하는 순수 함수다.
- QuickJS(wasm) 샌드박스에서 I/O 없이 실행하며 시간 제한을 둔다.
- `reads`에 선언하지 않은 변수에 접근하면 실행 오류가 난다.
- 조건 계산에만 사용한다. effect와 커맨드는 선언형으로만 작성한다.
- Unity 내보내기 대상 분기에서 JS 조건을 사용하면 `check`가 `warning`으로 보고한다(design.md 14.5).

### 6.8 assertion

분기 조합이 많아 사람이나 에이전트가 모든 경로를 읽을 수 없으므로, 작가의 의도를 assertion으로 기록하고 도달성 분석(15.1)으로 검증한다.

assumption은 특정 지점에서 state가 만족해야 하는 조건이다.

- 유닛의 `assumes`: 유닛에 진입하는 시점에 참이어야 한다.
- 원고의 `?! 조건` 블록: 원고 흐름에서 해당 위치에 도달하는 시점에 참이어야 한다(11.2).
- assumption은 갈래를 가르지 않는다. 조건이 거짓인 도달 경로가 있으면 assertion 위반이다. 예를 들어 비밀을 언급하는 대사 앞에 `?! bob.secret_known`을 작성하면, 비밀을 듣지 않고 이 대사에 도달하는 경로를 찾아 보고한다.

path assertion은 `story/assertions.yaml`에 작성한다. 대상은 유닛 ID나 원고 블록 ID다.

```yaml
# story/assertions.yaml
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

- 경로는 플레이라인 기준이다. 완료 경로는 더 이상 후보(유닛, state를 바꾸는 reaction 후보)가 생길 수 없는 state까지 이어진 플레이라인이다. 지금 열린 transition이 없어도 다른 플롯의 진행, reaction, 외부 변수 변화로 열릴 수 있으면 완료가 아니라 대기다. 따라서 다른 플롯에서 회수하는 복선은 해당 플롯을 진행하지 않고 끝나는 플레이라인이 있으면 위반이다.
- 위반은 `warning`이다. `story/assertions.yaml`의 assertion에 `level: error`를 지정하면 `error`로 처리해 커밋을 막는다.
- `foreshadowing` 같은 태그는 분류용이며, 회수 여부 검증은 `payoff` assertion이 담당한다.
- 핵심 정보의 공개 순서처럼 결정적으로 검사해야 하는 내용은 `precede`나 assumption으로 기록한다. 그 밖의 정보 정합성은 audit(12.3)으로 확인한다.

## 7. 플롯과 플레이라인

### 7.1 플롯

```yaml
# story/plots/main/plot.yaml
key: main
title: 메인 플롯
start: ACT-f
starts_when: null          # null이면 처음부터 진행
priority: 0                # 자동 진행 시 후보 선택 우선순위
tags: [main_story]
folder: 주요 플롯           # 사이드바 폴더(design.md 16.4)
variables:
  route:
    type: enum
    values: { none: 미정, alice: 앨리스 루트, bob: 밥 루트 }
    default: none
    label: 루트
    description: 진행 중인 캐릭터 루트
```

- 서브 플롯(퀘스트 서사 등)은 `starts_when`으로 시작 조건을 지정한다.
- 조건에서 다른 플롯의 변수와 `visited()`를 참조할 수 있다. 다른 플롯 유닛을 봤는지는 transition이 아니라 조건으로 표현한다.
- 메인 스토리와 세력 스토리처럼 분량 있는 플롯은 여러 개가 동시에 진행될 수 있으므로 메인 플롯을 따로 구분하지 않는다. 플롯의 성격은 태그(10.3)로, 사이드바 정리는 폴더(design.md 16.4)로 표현한다.
- 단발성 서브 플롯은 별도 플롯 대신 미분류 플롯의 에피소드로 작성한다(7.2).

### 7.2 미분류 플롯

단발성 서브 플롯마다 플롯을 만들면 플롯이 수백 개로 늘어나므로, 독립 에피소드는 내장 플롯인 미분류 플롯(`misc`)에 모은다.

- 미분류 플롯의 최상위 계층 유닛 하나와 그 하위 유닛이 에피소드 하나다. 에피소드는 유닛 ID로 식별하므로 플롯 키가 필요 없다.
- `plot.yaml`이 없으며, 에피소드마다 `starts_when`, `priority`, `folder`를 최상위 계층 유닛에 지정한다(5.2).
- 최상위 계층 유닛끼리는 transition으로 이을 수 없다. 에피소드 안에서는 일반 플롯과 같이 transition으로 잇는다.
- 진행 위치를 저장하지 않으므로(6.2) 여러 에피소드가 동시에 진행될 수 있다.
- 미분류 플롯은 플롯 변수를 갖지 않는다. 에피소드에 상태 변수가 필요하면 `kit story plot promote`로 일반 플롯으로 승격한다. 유닛 ID는 그대로 유지된다.
- 컨텍스트 조립과 경로 분석은 에피소드 단위로 처리한다. 다른 에피소드의 유닛은 계층별 포함 정책(design.md 14.2)의 대상이 아니다.
- 최상위 계층이 필수이므로(5.1) scene 하나로 끝나는 에피소드도 최상위 계층 유닛이 필요하다.

### 7.3 플레이라인

- 플레이 중 다음에 진행할 수 있는 유닛 후보를 모든 플롯에서 모으고, 그중 하나를 골라 진행한다. 이렇게 이어진 진행 기록이 플레이라인이다.
- 후보:
  - 열린 transition(6.2)의 도착 유닛
  - 시작 조건을 만족한, 아직 시작하지 않은 플롯의 시작 유닛과 미분류 에피소드
- 직전에 끝난 유닛의 `strict` transition이 열려 있으면 그 도착 유닛만 후보가 된다.
- 사용자가 직접 고르거나, 자동 진행에서는 `priority`와 현재 플롯 우선 규칙으로 고른다.
- 게임에서는 진입 트리거(`trigger`)가 후보를 시작한다. `auto`는 후보가 되면 게임이 바로 시작하고, 이벤트 트리거는 해당 이벤트가 발생하면 시작한다. 예를 들어 장로에게 말을 걸면 시작되는 서브 스토리는 시작 유닛에 `trigger: talk(elder)`를 지정한다.
- 같은 이벤트에 진입 트리거 후보와 reaction(11.4)이 함께 걸리면 유닛 시작이 우선하며, reaction은 실행하지 않는다. 같은 이벤트로 시작하는 후보가 여럿이면 자동 진행과 같은 규칙으로 하나를 고른다.
- 유닛 사이에는 state를 바꾸는 reaction 후보(11.4)가 실행될 수 있으며, 실행 기록도 플레이라인에 포함한다.
- 플레이라인은 시나리오의 입력 순서로 저장한다(14장).

## 8. 타임라인

### 8.1 타임라인 포인트

```yaml
# story/timeline/p.yaml
- id: TLP-p8zr
  order: a0
  label: 환상향 성립
  body: 박리 결계가 세워져 바깥 세계와 분리된다. ...

# story/timeline/k.yaml
- id: TLP-k3q1
  order: a1
  label: 3년 전 겨울
```

- 포인트는 ID 기준 샤드 파일(design.md 3.2)에 나뉘어 저장되므로 작중 시간 순서는 `order`로 정한다. `order`는 fractional indexing 키라서 어떤 두 키 사이에도 새 키를 만들 수 있고, 포인트를 넣거나 옮길 때 다른 포인트를 다시 쓰지 않는다.
- `order`는 kit이 계산하며 직접 수정하지 않는다. 포인트 추가와 이동은 `kit story tlp add --after|--before <TLP>`와 `kit story tlp mv TLP-x --after|--before TLP-y`(GUI의 드래그 포함)로 한다. 형식이 틀렸거나 같은 키가 둘 이상이면 `check`가 `error`로 보고한다.
- 순서대로 볼 때는 `kit story timeline`을 사용한다(4.2).
- `label`은 선택이며 작중 날짜나 "+3년" 같은 자유 텍스트다.
- `body`는 선택이며 플롯 유닛과 독립된 포인트(세계관 사건, 유닛 기획 전의 역사 설계)에만 사용한다. 유닛을 가리키는 용도라면 비워 둔다.
- 여러 유닛이 같은 포인트를 참조할 수 있다(동시에 일어나는 사건).

### 8.2 참조와 상속

- 유닛은 `tlp`로 포인트를 참조하며, 없으면 가장 가까운 조상의 것을 상속한다. 조상에도 없으면 시점 미정이다.
- 시점 미정은 언제든 진행할 수 있는 에피소드나 서브 플롯처럼 작중 시점이 정해지지 않은 유닛에 사용한다.
- lore 엔티티, relationship phase, temporal 필드 값(design.md 6.3)도 포인트를 참조한다.

### 8.3 조회와 검증

- 경로(canon 또는 플레이라인)의 유닛을 포인트 순서로 나열하면 작중 시간 순서가 된다. 플롯라인 순서와 비교해 회상·예지 구간을 확인할 수 있다.
- `check`는 기본 계층 유닛의 `time`이 포인트 순서와 어긋나면 `warning`으로 보고한다. 기준이 되는 현재는 경로상 직전 `present` 유닛의 포인트다.
- 시점 미정 유닛은 타임라인 순서와 `time` 검사에서 제외하며, `kit story timeline`은 이를 따로 나열한다.

## 9. 스토리 엔티티

### 9.1 엔티티 파일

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
| `display_names` | state에 따라 바뀌는 표시 이름(9.3) |
| `traits` | 트레잇 목록 |
| `fields` | 트레잇이 정의한 필드 값 |
| `variables` | 트레잇 기본 변수 외의 엔티티 고유 변수 |
| `tlp` | lore 엔티티의 타임라인 포인트 |
| `tags`, `summary`, body | 태그, 요약, 설명 |
| `folder` | 사이드바 폴더(design.md 16.4) |

- 엔티티 구조는 `design.md` 6.1을 따르며, story는 별칭(`aliases`), 표시 이름 변형(`display_names`), lore의 타임라인 포인트(`tlp`)를 추가한다.
- 스토리 엔티티 파일은 본문이 있는 마크다운이다.
- temporal 필드(`temporal: true`, `design.md` 6.3)는 `{ from: TLP, value }` 목록으로 값을 지정한다. 위 예시의 `age`가 해당하며, 컨텍스트 조립은 대상 유닛의 타임라인 포인트에서 유효한 값을 사용한다.

### 9.2 내장 트레잇

내장 트레잇은 story가 특별하게 처리하는 트레잇이다.

| 트레잇 | story의 처리 |
| --- | --- |
| `character` | 화자·청자, POV, cast 대상. 표정 목록(`expressions`)과 의상 목록(`outfits`) 필드를 제공한다. asset이 보이스와 스탠딩 CG를 연결하는 대상이다 |
| `location` | 기본 계층 `location` 대상 |
| `prop` | 서사 속 물건 |
| `lore` | 세계관 개념. 타임라인 포인트 연결, 컨텍스트에서 세계관 설정으로 분류 |

- 트레잇이 없는 엔티티는 others로 취급한다.
- 트레잇은 여러 개를 함께 붙일 수 있다. 예를 들어 환상향은 `location` + `lore`다. 말하는 검은 스토리 엔티티(`character` + `prop`)로 만들고, 인게임 아이템으로서의 데이터는 게임 엔티티로 만들어 쌍으로 잇는다(`design.md` 7.3).
- `expressions`와 `outfits`는 asset이 스탠딩 CG의 변형(표정 × 의상)을 계산하는 근거다. 변형의 근거가 되는 데이터는 story가 소유하고 asset은 읽기만 한다.

`story/schema/traits.yaml`에서 내장 트레잇을 확장하거나 커스텀 트레잇을 정의한다. 형식은 `design.md` 6.2를 따른다.

```yaml
character:                       # 내장 트레잇 확장
  variables: character_state     # struct 타입. 모든 캐릭터에 alive 등이 생긴다
  fields:
    appearance: { type: markdown, label: 외형 }
faction:                         # 커스텀 트레잇
  description: 세력, 조직
  fields:
    leader: { type: entity, trait: character }
    motto: { type: text }
  variables:
    reputation: { type: int, range: [-3, 3], default: 0, label: 평판, description: 플레이어에 대한 세력의 평판 }
```

- 분류만 필요하면 태그를 사용한다(예: 종족). lore를 용어, 제도, 역사처럼 세분할 때도 트레잇 대신 lore 전용 태그를 사용한다.
- 퀘스트 목표, 보상 같은 게임 기획 정보는 게임 엔티티로 관리한다. 유닛이 `entities`에 `game:` 주소로 연결하면 컨텍스트에 게임 엔티티의 요약과 진행 변수(`related_entity`, 12.2)가 포함된다.

### 9.3 표시 이름 변형

정체가 드러나기 전의 인물처럼 state에 따라 표시 이름이 달라지는 엔티티는 `display_names`로 변형을 정의한다.

```yaml
# story/entities/b/bob.md frontmatter
name: 밥
display_names:
  - { key: stranger, when: "!bob.name_known", name: 낯선 남자 }
```

- 목록 순서대로 조건을 평가해 처음 만족하는 변형을 사용하고, 만족하는 변형이 없으면 `name`을 사용한다.
- 게임이 화자 이름을 표시할 때 조건을 평가하므로 조건에는 게임에 내보내는 일반 변수를 사용한다.
- 번역 키는 `<엔티티 키>.name.<key>`이며 번역 대상 필드와 같이 `story/i18n/<lang>/fields/<shard>.yaml`에 저장한다.
- 이름 유출: 변형 조건이 참일 수 있는 위치의 노출 블록 텍스트에 `name`이나 `aliases`가 나오면 `warning`이다. 이름을 밝히는 블록은 그 앞에서 조건 변수를 바꾼다. 부분 문자열로 찾으므로 오탐은 진단 억제(design.md 4.2)로 처리한다.

### 9.4 relationship

```yaml
# story/relationships/a/alice~bob.yaml
pair: [alice, bob]
phases:
  - from: TLP-k3q1
    kind: rival
    summary: 같은 배의 견습생 자리를 두고 경쟁한다.
  - from: TLP-p2lx
    kind: lover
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

- 구조는 `design.md` 7.1을 따른다. story는 타임라인 포인트별 종류(`phases`)와 방향별 호칭·말투(`address`)를 추가한다.
- `phases`는 타임라인 포인트 이후의 relationship 종류와 요약이다. 시간에 따라 관계가 바뀌면 core의 `kinds` 대신 `phases`를 사용한다. 분기에 따라 달라지는 부분은 변수로 표현한다.
- 공통 변수 주소는 `alice~bob.estranged`, 방향별 변수 주소는 `alice~>bob.trust`다.
- 방향별 `address`는 화자가 청자를 부르는 호칭(`call`)과 말투 단계(`speech`)다. 값은 타임라인 포인트(`from`) 이후로 유효하며, `speech`는 `story/story.yaml`의 `speech`에 정의한 값만 사용한다.
- 호칭은 원문 언어로 작성한다. 컨텍스트 조립은 cast 간 호칭·말투를 포함해 대사 작성과 번역(경어 수준 결정 등)의 기준으로 제공한다.
- 3명 이상의 관계는 쌍 relationship 여러 개로 표현한다. 파티나 조직 같은 집단은 엔티티(`faction` 등)로 만들고 소속(`member`) relationship으로 잇는다.
- 컨텍스트 조립은 현재 타임라인 포인트에서 유효한 phase만 포함한다.

### 9.5 relationship 종류

```yaml
# story/schema/relationship-types.yaml
sibling: { label: 남매, symmetric: true }
rival: { label: 라이벌, symmetric: true }
lover: { label: 연인, symmetric: true }
mentor: { label: 스승, inverse: student }
student: { label: 제자, inverse: mentor }
member: { label: 소속, inverse: has_member }
has_member: { label: 구성원, inverse: member }
```

- 형식은 `design.md` 7.2를 따른다.
- 비대칭 종류를 phase에 사용할 때는 `subject`로 주체를 지정한다. 예: `{ kind: mentor, subject: alice }`는 앨리스가 밥의 스승이라는 뜻이다.

## 10. tone과 지침

### 10.1 tone

- tone 값은 `story/story.yaml`의 `tones`에 정의한 enum만 사용한다.
- 계층 스키마에서 `tone` 필드를 정의한 계층에만 붙일 수 있다.

### 10.2 지침

- 지침은 작성할 때 따르는 지침이다. 설명(유닛·엔티티 본문)과 분리해 `story/guidelines/`에 저장한다. 설명만 필요한 대부분의 조회에서 지침을 읽지 않게 하기 위해서다.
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
- 특정 리소스에 걸리는 지침은 `kit story guideline ls --target alice`로 조회한다.
- 컨텍스트에 포함하는 규칙은 design.md 14.2를 따른다.

### 10.3 태그 범위

태그 정의 형식은 `design.md` 10장을 따른다. story는 다음 범위를 추가한다.

```yaml
# story/schema/tags.yaml
reunion: { scope: unit, levels: [scene], description: 재회 장면 }
main_story: { scope: plot, description: 메인 스토리 }
```

- `unit`은 `levels`로 붙일 수 있는 계층을 지정한다.
- `plot` 태그는 플롯의 성격(메인 스토리, 세력 스토리 등)을 나타낸다. 미분류 에피소드에는 최상위 계층 유닛의 `unit` 태그를 사용한다.

## 11. 원고

### 11.1 원고 섹션

```
---
id: MS-k3q9
unit: SCN-f7k2
number: 12
status: editing                # 제작 단계(11.13)
presets:
  honest_rich:
    choices: [ch:l2m8b]
    values: { gold: 1200 }
    gameplay: { gp:p9q1d: success }
---
(블록들)
```

- 원고 섹션은 플롯 유닛 하나에 대응한다. `manuscript.section.level`(기본은 기본 계층) 유닛에 대응하는 섹션이 최상위 섹션이고, 하위 섹션은 `manuscript.subsection.level` 유닛에 대응하며 `parent`로 상위 섹션을 가리킨다.
- 섹션 하나는 파일 하나(`story/manuscripts/x/MS-xxxx.ms`)다.
- 원고 섹션을 인자로 받는 명령(`kit story ms`, `kit story draft`, `kit story lock` 등)은 대응 유닛 ID도 받아 해당 섹션을 찾는다. `kit story unit show`는 대응 원고 섹션의 ID와 파일 경로를 함께 출력한다. 에이전트는 대개 유닛 ID를 알고 작업하므로, 섹션 ID를 따로 조회하지 않고 바로 원고를 다룰 수 있게 하기 위해서다.
- 표시 이름(에피소드, 파트 등)은 `story/story.yaml`에서 지정한다.
- 원고 그룹은 `manuscript.groups`에 지정한 계층의 유닛 기준으로 묶이며 별도 리소스가 없다(예: sequence = 챕터).
- 섹션 순서는 대응 유닛의 transition 순서를 따른다. 분기 때문에 순서가 정해지지 않는 섹션은 순서를 지정하지 않는다. 화면 표시용 번호가 필요하면 `number`를 지정한다.
- 하위 섹션이 있는 섹션은 자기 블록을 가지지 않는다.
- 인라인 분기는 섹션 경계를 넘지 않는다. 하위 섹션 사이 이동은 대응 유닛의 transition을 따른다.
- 원고가 없는 유닛도 플레이할 수 있다(13.2).

### 11.2 블록 문법(초안)

- 원고 문법은 에이전트와 kit이 사용하는 저장 형식이며 사람에게는 노출되지 않는다. 사람은 GUI의 원고 편집기(16.2)로 편집한다.
- kit은 원고를 파싱한 블록 구조로 검증, 인덱싱, 내보내기를 처리한다. 구조가 필요한 도구나 에이전트는 `kit story ms parse`로 블록 구조를 JSON으로 받을 수 있다.
- 문법은 운영하면서 바뀔 수 있으며 `format` 버전과 `kit migrate`로 관리한다.

| 블록 | 문법 | ID |
| --- | --- | --- |
| 연출 지시 | `(텍스트)` | 없음 |
| 지문 | `\| 텍스트` | `#nr:` |
| 대사 | `화자 > 청자1, 청자2: 텍스트` / `화자: 텍스트` | `#ln:` |
| 표정·연기 지시 | `화자(표정) [연기 지시] > 청자: 텍스트` | |
| 선택지 | `* 텍스트` + 들여쓴 내용. 조건부 선택지는 `* 텍스트 ? 조건`, 잠금 표시는 `* 텍스트 ? 조건 (locked)` | `#ch:` |
| 허브 선택지 | `** 텍스트` + 들여쓴 내용(11.3). 조건과 `locked`는 선택지와 같다 | `#ch:` |
| 조건 분기 | `? 조건` / `? else` + 들여쓴 내용 | |
| 합류 | `-` | |
| 게임플레이 | `[gameplay] 설명` + `on 이벤트:` + `-> 결과` | `#gp:` |
| reaction 후보 묶음 | `+ ? 조건 (속성, …)` + 들여쓴 내용(11.4) | `#rc:` |
| effect | `{식; 식}` | |
| 커맨드 | `@이름(인자)` | |
| 결과 지정 | `=> outcome` | |
| assumption | `?! 조건`(6.8) | |
| 제목 | `# 텍스트`. 텍스트 문서에서만 사용한다(11.10) | `#tt:` |
| cue | `[cue:종류] 설명`(11.15) | `#cu:` |
| 주석 | `// 텍스트` | |

- 노출 블록의 텍스트에는 인라인 표기와 placeholder를 사용할 수 있다(11.11).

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

### 11.3 분기 구조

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
- 소모 기록은 섹션 진행 중에만 유지한다. 세이브 계약(design.md 14.6)은 섹션 중간을 저장하지 않으므로 세이브에 포함되지 않는다.

### 11.4 게임플레이 블록과 reaction

- 게임플레이 블록은 설명, reaction, 결과 갈래로 구성된다.
- 결과 갈래는 선택지처럼 경로를 나눈다.
- 설명은 설계용 텍스트이며 번역·내보내기 대상이 아니다.

이벤트:

```yaml
# story/schema/events.yaml
player_near: { mode: bark, cooldown: 20, description: 플레이어가 가까이 왔다 }
hp_low: { mode: bark, variety: 2, description: 플레이어 체력이 낮아졌다 }
talk:
  mode: dialogue
  description: 플레이어가 말을 걸었다
  params:
    target: { type: entity, trait: character }
```

- 이벤트는 `story/schema/events.yaml`에 등록한 게임 이벤트나 플레이어 행동이다. kit은 이벤트를 평가하지 않는다.
- `mode`는 게임이 이벤트에 반응하는 방식이다. `bark`는 진행을 멈추지 않고 출력하며, `dialogue`는 진행을 멈추고 대화창을 띄우므로 선택지를 사용할 수 있다.
- `cooldown`(초)은 이벤트에 반응한 뒤 지정한 시간 동안 같은 이벤트에 반응하지 않게 한다. 자주 발생하는 바크 이벤트가 후보를 바꿔 가며 쉬지 않고 출력되는 것을 막는다. 매개변수가 있는 이벤트는 인자 조합별로 적용한다. `dialogue` 이벤트는 플레이어가 직접 시작하므로 반응을 거르면 안 된다. 그래서 `bark` 이벤트에만 지정할 수 있으며, 진입 트리거(7.3)에는 적용하지 않는다.
- `variety`는 이벤트에 기대하는 반복 후보의 최소 개수다. 지정하면 `check`가 후보가 부족한 위치를 보고한다(15.1). 설계 전용 값이며 내보내지 않는다.
- 매개변수 타입은 커맨드와 같다(design.md 9.3). 매개변수가 있는 이벤트는 `on talk(merchant):`, `trigger: talk(elder)`처럼 인자를 지정한다.
- 이벤트는 reaction의 발생 조건과 플롯 유닛의 진입 트리거(7.3)에 사용한다.

reaction:

- `on 이벤트:` 아래의 각 블록이 reaction 후보다. 여러 블록을 한 후보로 묶거나 조건·속성을 지정할 때는 `+`로 후보 묶음을 만든다.
- 후보에 넣을 수 있는 블록은 이벤트의 `mode`에 따라 다르다. 결과 지정은 어느 쪽에도 넣을 수 없으며, 유닛의 outcome은 원고의 일반 흐름이 정한다.

  | `mode` | 허용 블록 |
  | --- | --- |
  | `bark` | 대사, 지문, 커맨드, 연출 지시, effect |
  | `dialogue` | 결과 지정을 제외한 원고 블록 전부(선택지, 질문 허브, 조건 분기 포함) |

- effect는 `once` 후보에만 넣을 수 있다. state를 바꾸는 후보는 한 회차에 한 번만 실행되므로, 도달성 분석은 실행한 후보의 집합을 state에 추가해 정확히 계산한다(15.1). 질문 허브(11.3)와 같은 원리다. 반복 후보는 state를 바꾸지 않으므로 state 계산에서 제외한다.
- effect가 쓸 수 있는 변수는 게임플레이 블록 안의 reaction이면 대응 유닛의 `may_change`와 로컬 변수(11.5), reaction set이면 `writes`에 선언한 변수(11.9)다.
- 후보 속성:

  | 속성 | 의미 |
  | --- | --- |
  | `? 조건` | 조건을 만족할 때만 후보가 된다 |
  | `priority=N` | 우선순위. 기본값은 0 |
  | `once` | 한 회차에 한 번만 나온다 |
  | `cooldown=초` | 나온 뒤 지정한 시간 동안 다시 나오지 않는다 |

- 이벤트가 발생하면 게임은 다음 순서로 후보를 고른다. 같은 이벤트로 시작하는 유닛 후보가 있으면 reaction 대신 유닛을 시작한다(7.3).
  1. 조건을 만족하고 `once`·`cooldown`에 막히지 않은 후보 중 `priority`가 가장 높은 후보를 모은다.
  2. 모은 후보 중 이번 순환에서 아직 나오지 않은 후보만 남긴다. 모두 나왔으면 모은 후보의 순환 기록을 지우고 새 순환을 시작한다. 이때 모은 후보가 둘 이상이면 같은 이벤트(인자 포함)에서 직전에 나온 후보를 뺀다.
  3. 남은 후보 중 조건이 더 구체적인 후보를, 그래도 같으면 무작위로 고른다. 구체성은 이름 붙은 조건을 펼친 식의 최상위 `&&` 항 수로 판정하며, `during`(11.9)은 세지 않는다.
- 구체성과 무작위만으로 고르면 조건이 구체적인 후보가 매번 이기고, 무작위 선택도 같은 후보를 연달아 뽑을 수 있어 같은 대사가 반복된다. 그래서 같은 우선순위의 후보는 모두 한 번씩 나올 때까지 순환한다. 구체성은 순환 안에서 먼저 나올 후보만 정하므로, 조건을 만족할 때마다 항상 나와야 하는 후보는 `priority`를 높인다.
- 화자별 출력 간격, 동시에 출력하는 바크 수 같은 출력량 조절은 선택 규칙에 포함하지 않으며 게임의 바크 출력기가 담당한다.
- effect가 없는 후보의 `once`·`cooldown` 기록, 순환 기록, 이벤트 `cooldown` 기록은 게임이 관리하며 세이브 계약(design.md 14.6)에 포함되지 않는다. 후보별 기록은 후보 묶음의 `rc:` ID나 단일 블록의 ID를 키로 사용한다. effect가 있는 후보의 실행 기록은 서사 state이며 세이브 계약에 포함된다.
- reaction 블록도 일반 대사와 같이 ID, 화자 검증, 번역, 음성 대상이다.
- 원고의 일반 흐름에는 reaction 선택 규칙을 적용하지 않는다. 섹션은 한 번만 진행되므로 `once`·`cooldown`이 의미가 없고, state에 따른 변형은 조건 분기가 처리한다.

### 11.5 블록 규칙

- 게임에 노출되는 블록(대사, 지문, 선택지 텍스트, reaction 블록)은 ID를 가지며, 커밋할 때 kit이 부여한다(design.md 4.3).
- 연출 지시는 ID가 없고 번역·내보내기 대상이 아니다.
- 대사의 화자·청자는 대응 기본 계층 유닛의 `cast`에 있어야 한다. 청자를 생략하면 혼잣말이나 불특정 다수에게 하는 말이다.
- 화자·청자에 출연 조건(5.3)이 있으면, 해당 블록의 도달 가능한 모든 state에서 출연 조건이 참이어야 한다. 게임플레이 블록 안의 reaction 후보는 후보 조건과 게임플레이 블록 위치의 도달 가능 state를 함께 사용해 판정한다. 위반은 `warning`이다.
- 표정 `(…)`은 캐릭터 `expressions`의 키다. 캐릭터에 `expressions`를 정의했다면 `check`가 검증한다. asset은 같은 키로 스탠딩 CG의 표정 변형을 연결한다.
- 연기 지시 `[…]`는 음성 제작용 자유 텍스트이며 특정 TTS에 종속되지 않는다.
- 원고 effect는 `may_change`에 선언한 변수와 로컬 변수만 쓸 수 있다. outcome effect는 결과 지정으로만 적용된다.
- `locked`는 조건부 선택지에만 지정할 수 있다.
- 노출 블록 바로 위의 주석(`//`)은 해당 블록의 메모로 취급한다. `kit ctx <리소스> --lang <언어>`는 이를 번역 메모로 포함한다(design.md 11.5). 말장난, 의도적인 비문처럼 번역에 필요한 정보를 기록한다.

### 11.6 원고 검증

- 문법, ID 중복·누락
- 화자·청자의 cast 소속, 표정 키, 출연 조건
- 변수 쓰기 범위, 조건식, 커맨드·이벤트 정의
- 결과 지정 누락, 정의되지 않은 outcome, 사용되지 않는 outcome
- reaction 후보의 허용 블록(이벤트 `mode`별), `once`가 아닌 후보의 effect, 쓰기 범위 밖 변수
- 질문 허브 규칙(허브 중첩 금지, `-`로 끝남)
- 인라인 표기와 placeholder 문법(11.11)
- 락된 텍스트 변경(11.12)
- 섹션 경로 수가 `limits.manuscript_paths`를 넘으면 섹션 분할을 권하는 `warning`

### 11.7 프리셋

- 섹션 frontmatter의 `presets`에 선택지 ID, 조건 분기에 사용할 변수 값, 게임플레이 결과를 지정한다.
- 질문 허브의 선택지는 `choices`에 고른 순서대로 나열한다.
- `kit story ms render MS-xxxx --preset 이름`은 분기를 고정해 한 줄로 펼친 텍스트를 출력한다.
- `kit story ms diff MS-xxxx 프리셋A 프리셋B`는 프리셋 간 차이를 출력한다.
- 펼친 결과에서 reaction은 본문 흐름과 분리해 따로 모아 보여 준다.
- 프리셋이 존재하지 않는 선택지를 참조하면 `error`다.

### 11.8 sketch

- `story/sketches/x/SK-xxxx.ms`에 원고 문법으로 작성하며 유닛에 대응하지 않는다. 아직 존재하지 않는 비트, 대사, 묘사를 참고용으로 작성해 초기에 exemplar로 연결할 원고가 부족한 문제를 해결한다.
- 플레이, 내보내기, 번역 대상이 아니다. 컨텍스트에서는 sketch라고 표시한다.
- 실제 원고가 생기면 `kit story exemplar mv`로 exemplar를 실제 원고로 옮기고 sketch를 삭제한다.

### 11.9 reaction set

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

- reaction set 하나는 파일 하나(`story/reactions/x/RX-xxxx.ms`)다. 본문은 `on 이벤트:` 목록만 포함하며, 후보 규칙은 11.4를 따른다.
- 바크 이벤트와 대화 이벤트를 한 세트에 섞을 수 있다. NPC 단위로 묶을지 퀘스트 단위로 묶을지는 작성자가 정한다.
- 같은 이벤트에 여러 세트가 반응하면 모든 세트의 후보를 모아 11.4의 규칙으로 고른다. 예를 들어 상인의 기본 대화를 다른 세트에 작성해도, 탐문 기간에는 `priority`가 높은 퀘스트 후보가 먼저 선택된다.
- 화자·청자는 frontmatter의 `cast`에 있어야 한다.
- `writes`는 effect가 쓰는 변수 선언이다. effect는 여기에 선언한 변수만 쓸 수 있다.
- `during`은 세트가 활성인 구간이다. `after` 유닛을 지난 뒤부터 `until` 유닛에 진입하기 전까지 세트의 후보가 후보 자격을 얻으며, 둘 중 하나만 지정할 수도 있다. 조건식 `visited(after) && !visited(until)`과 같지만, 컨텍스트 조립(design.md 14.2)과 캔버스(16.1)가 이 정보로 세트를 플롯에 연결한다.
- frontmatter에 `presence`(5.3)를 지정할 수 있다. 출연 조건이 있는 캐릭터가 화자·청자인 후보는 후보 조건(`during` 포함)이 출연 조건을 함의해야 하며, 아니면 `warning`이다.
- 유닛에 대응하지 않으므로 결과 지정을 사용할 수 없다. 플롯 진행에 영향을 주려면 변수를 바꾸고 플롯의 transition 조건이 이를 읽는다. 위 예시에서 퀘스트 수락 유닛(`SCN-q4m7`)에서 컷씬(`SCN-v2c9`)으로 가는 transition에 `when: "lighthouse.clues >= 3"`을 지정하면, 탐문으로 조건을 만족할 때까지 기다린다(6.3).
- effect가 있는 후보의 실행은 플레이라인에 기록하고 시나리오 입력(`event`)으로 재현한다(14.1). effect가 없는 후보는 플레이라인과 시나리오의 대상이 아니다. 플레이 뷰에서 이벤트를 직접 발생시켜 현재 state에서 고를 후보를 확인한다(13.2).
- 번역, 음성, Unity 내보내기 대상이다.
- 이벤트 한 번으로 시작해 한자리에서 끝나는 대화는 reaction set으로, 여러 장면에 걸치거나 outcome으로 갈라지는 이야기는 플롯이나 미분류 에피소드로 작성한다. 말을 걸면 시작되는 서브 스토리는 시작 유닛에 진입 트리거를 지정한다(7.3).

### 11.10 텍스트 문서

코덱스, 편지·책 같은 읽을거리, 지난 이야기처럼 대사가 아닌 긴 서사 텍스트는 텍스트 문서로 작성한다. 한두 문장인 텍스트는 번역 대상 필드(design.md 6.3)를 사용한다.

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

- 텍스트 문서 하나는 파일 하나(`story/texts/x/TX-xxxx.ms`)다. frontmatter의 `title`은 설계용 이름이며, 게임에 노출되는 제목은 제목 블록(`# 텍스트`)으로 작성한다.
- `entity` 또는 `unit`으로 연결 대상을 지정할 수 있다. 연결은 GUI 표시와 컨텍스트 조립에 사용하며 진행에는 영향을 주지 않는다. 한 엔티티에 여러 문서를 연결할 수 있다.
- 사용할 수 있는 블록은 제목, 지문, 조건 분기, 연출 지시, 주석이다. 대사, 선택지, effect, 커맨드, 결과 지정은 넣을 수 없다. 문서는 언제든 몇 번이든 열람되므로, state를 바꾸는 블록을 허용하면 정적 분석이 실행 시점과 횟수를 알 수 없기 때문이다.
- 조건 분기는 게임이 문서를 표시하는 시점의 state로 평가한다. 플레이 뷰도 현재 state 기준으로 문서를 보여 준다.
- 문서를 언제 열지는 게임이 정한다. 서사 흐름에서 문서를 여는 시점을 지정하려면 `text_doc` 매개변수를 받는 커맨드를 사용한다(design.md 9.3). 예: `@unlock_text(TX-k4q2)`.
- ID 부여, 번역, 락, 인라인 표기·placeholder, 용어집 검사는 원고와 같다. Unity 내보내기 대상이며, 플레이라인과 시나리오의 대상은 아니다.

### 11.11 인라인 표기와 placeholder

노출 블록의 텍스트에는 다음 인라인 표기만 사용할 수 있으며, 원문과 번역문에 같은 규칙을 적용한다.

| 표기 | 의미 |
| --- | --- |
| `<em>텍스트</em>` | 강조 |
| `<wait=초>` | 일시정지 |
| `<speed=배율>텍스트</speed>` | 텍스트 출력 속도 |
| `<ruby=읽기>텍스트</ruby>` | 루비(후리가나 등) |
| `{이름…}` | placeholder |

placeholder는 게임이 값을 채우는 텍스트 조각이며 `shared/schema/placeholders.yaml`에 정의한다.

```yaml
# shared/schema/placeholders.yaml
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

- `josa`는 한국어 텍스트에서만 사용하며, 지원하는 조사(은/는, 이/가, 을/를, 과/와, 으로/로 등)는 kit이 정의한다. Smart Strings에 없는 포매터이므로 게임에 같은 이름의 커스텀 포매터를 구현한다(design.md 14.5).
- 블록마다 원문과 번역문이 사용하는 placeholder 이름 집합이 같아야 한다. 포매터는 언어마다 다를 수 있다(원문은 `josa`, 영어 번역은 `plural` 등).
- 인라인 표기는 열고 닫는 짝이 맞아야 한다. `em`, `wait`, `speed`는 원문과 번역문의 개수가 같아야 하며, `ruby`는 언어마다 자유롭게 사용한다.

### 11.12 락

번역·녹음이 끝난 텍스트가 바뀌면 재번역·재녹음 비용이 생기므로, 원고 섹션 단위로 텍스트를 고정한다.

```yaml
# story/locks.yaml
MS-k3q9: [source, en]
MS-a7w2: [source]
```

- 락 범위는 `source`(원문)와 대상 언어다.
  - `source`: 노출 블록의 추가·삭제와 텍스트·화자·청자·연기 지시 변경을 금지한다. 연출 지시, 주석, 게임플레이 설명 같은 비노출 요소는 수정할 수 있다.
  - 대상 언어: 해당 언어 번역 테이블의 수정을 금지한다.
- reaction set과 텍스트 문서도 같은 방식으로 락을 지정할 수 있다.
- 커밋은 스냅샷의 락을 기준으로 검사하며, 락된 텍스트가 바뀌면 `error`다. 수정하려면 `kit story lock rm`으로 락을 해제하고 해제를 먼저 커밋한다. 해제와 수정이 한 커밋에 섞이지 않으므로 락 해제는 항상 의도적인 단계가 된다.
- 픽업 목록(`kit story lock pickups`)은 락된 섹션에서 번역이 낡은 블록을 모아 재번역 대상으로 보여 준다. 낡음 판정은 번역 테이블의 원문 해시 비교(design.md 11.2)를 그대로 사용한다. 음성 낡음은 asset이 에셋 상태로 보여 준다(design-game-and-asset.md 2.4). 번역 낡음과 음성 낡음을 함께 보는 화면은 통합 층 기능이며 asset을 설계할 때 정한다.
- 일반적인 순서는 원문 락 → 번역 → 언어 락 → 녹음이다.

### 11.13 제작 상태

원고 문법으로 작성하는 리소스(원고 섹션, reaction set, 텍스트 문서)는 다음 제작 단계를 거친다.

| 단계 | 판정 |
| --- | --- |
| 기획 | 대응하는 원고 섹션이 없다(원고 섹션만 해당) |
| 초고 | 초고 파일(11.14)이 있다 |
| 작성 | `status: writing`(기본) |
| 교정 | `status: editing` |
| 승인 | `status: approved` |
| 락 | `story/locks.yaml`에 원문 락이 있다 |

- `status`는 frontmatter에 기록한다. 여러 판정에 해당하면 락, 초고, `status` 순으로 우선한다.
- `status`를 `approved`로 바꿔 커밋하면 당시 노출 블록 텍스트의 해시를 리뷰 기록에 남긴다. 이후 노출 텍스트가 바뀌면 `review`(승인된 원고가 바뀜)가 된다.
- `kit story stats`와 GUI 통계 화면은 단계별 리소스 수와 분량, 목표 분량(5.2) 대비 실측을 보여 준다(15.3).

### 11.14 초고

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

- 초고 파일은 원고 섹션마다 하나(`story/drafts/x/MS-xxxx.md`)다. 섹션의 갈래를 경로별로 처음부터 끝까지 이어지는 글로 나눠 작성하며, 경로마다 `## 경로 이름` 제목을 붙인다. 경로 이름은 변환 후 같은 이름의 프리셋(11.7)이 된다.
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
- 변환한 원고에는 블록 ID가 없으므로, 변환하는 에이전트는 `kit ids`(design.md 4.3)로 ID를 먼저 확정한 뒤 블록 ID를 참조해 프리셋을 작성한다.
- 초고는 작업용이며 커밋 검증 대상이 아니다. 변환을 마치면 삭제하고, 이력은 git에 남는다.

| 명령 | 동작 |
| --- | --- |
| `kit story draft init MS-xxxx` | 초고 파일을 만든다. 원고가 이미 있으면 모든 갈래(선택지, 허브 선택지, 조건 분기, 게임플레이 결과)를 한 번 이상 지나도록 원고의 프리셋을 보충한 뒤, 프리셋별로 펼친 텍스트(`kit story ms render`)로 경로를 채운다 |
| `kit story draft diff MS-xxxx` | 경로마다 같은 이름의 프리셋으로 원고를 펼쳐 초고와 문장 단위로 비교한다. 빠진 문장, 추가된 문장, 크게 바뀐 문장, 화자 불일치, 청자 불일치(초고에 표시했거나 두 인물 규칙으로 정해지는 경우), effect·outcome 불일치, 프리셋이 없는 경로를 보고한다 |

- 기존 원고를 고칠 때도 `kit story draft init`으로 펼친 초고를 고친 뒤 다시 변환한다. 초고의 어느 경로에도 없는 갈래는 다시 변환할 때 빠지므로, `draft init`은 모든 갈래를 경로로 펼친다. 텍스트가 바뀐 블록은 ID 보정(design.md 4.3)이 기존 ID를 이어받으므로 번역 항목과 에셋 연결이 유지된다. 낡은 번역은 `review`로 올라오고, 해당 대사의 음성은 asset이 낡음으로 표시한다.
- 초고에 화자, 경로, effect, outcome을 표시하므로 변환은 판단이 거의 필요 없는 작업이 되고, 결과는 `kit check`와 `kit story draft diff`로 검증된다. 따라서 초고 작성과 변환을 서로 다른 에이전트가 나눠 맡을 수 있다. 예를 들어 고성능 모델이 초고를 쓰고, 상대적으로 저성능인 모델이 두 검사를 통과할 때까지 변환한 뒤, 고성능 모델은 `draft diff` 보고, 분기 구조(공통 부분을 합친 위치, 선택지·조건 분기 구분, 프리셋 정의), 여럿이 등장하는 장면에서 추론한 청자만 검토한다.

### 11.15 cue

cue는 원고에서 게임 연출이나 에셋이 필요한 지점을 표시하는 블록이다. 이벤트 CG를 보여 주는 지점, BGM이 바뀌는 지점 등에 사용한다.

```
(비 내리는 항구. 앨리스가 우산 없이 서 있다.)
[cue:cg] 빗속에서 마주 선 두 사람. 앨리스는 젖은 머리를 넘기지 않는다.  #cu:k3m9p
alice > bob: 오랜만이네.  #ln:f7k2a
```

- 문법은 `[cue:<종류>] 설명`이며, 종류는 `story/story.yaml`의 `cue_kinds`에 정의한 값만 사용한다.
- cue는 요소 ID(`cu:`)를 가진다. 설명은 게임에 노출되지 않으며 번역 대상이 아니다.
- story는 cue에 어떤 에셋을 사용할지 모른다. asset의 에셋이 cue를 대상으로 지정한다(`design.md` 1.3). asset은 "CG cue마다 일러스트 하나" 같은 요구 규칙을 cue로 계산한다.
- 플레이 화면은 cue 위치에서 binding된 에셋을 보여 준다(`design.md` 14.4). Unity 내보내기는 원고 구조에 cue를 포함하며, 게임은 cue를 연출 트리거로 사용할 수 있다.
- 커맨드(`design.md` 9.3)는 게임이 실행하는 일회성 사건(전투 시작 등)이고, cue는 연출과 에셋이 필요한 지점이다. 게임 로직을 실행해야 하면 커맨드를 사용한다.
- 스탠딩 CG는 대사의 화자와 표정으로 정해지므로 cue가 필요 없다.

## 12. 에이전트 지원

### 12.1 exemplar

```yaml
# story/exemplars/x.yaml
- id: EX-x2qa
  source: ln:f7k3c
  targets: [alice~bob, tone:tense]
  description: 둘의 어색한 거리감이 잘 드러나는 대사
```

- exemplar는 원본을 특정 대상의 모범 사례로 지정하는 기록이다. 컨텍스트 조립은 대상이 일치하는 exemplar를 글쓰기 참고 자료로 포함한다(design.md 14.2).
- 원본: 원고 블록, 원고 섹션, 유닛, sketch
- 대상: 엔티티, relationship, tone, 태그, 지침
- 원본이 사라지면 `error`, 원본 텍스트가 바뀌면 `review`가 된다.

### 12.2 관련 변수

`kit ctx`는 변수 정의를 모두 넘기지 않고, 대상 유닛 시점에 관련 있는 변수만 골라 포함 이유와 이 시점의 값을 함께 보여 준다. 값은 도달성 분석(15.1)으로 계산한 가능한 값의 범위이며, `--playline`이나 `--state`를 지정하면 정확한 값이다.

| 등급 | 포함 이유 | 기준 |
| --- | --- | --- |
| `direct` | `used` | 이 유닛의 transition `when`, 원고 조건, outcome effect, `on_enter`, `may_change`, `assumes`에 나오는 변수. 쓰기가 닿는 이후 읽기(15.2)를 함께 표시한다 |
| `direct` | `varies` | 도달 경로에 따라 이 시점의 값이 둘 이상인 변수 |
| `direct` | `settled` | 모든 도달 경로에서 값이 같고, 그 값이 기본값과 다른 변수 |
| `possible` | `changed_before` | 들어오는 transition의 출발 유닛에서 쓰는 변수. `--playline`을 지정하면 플레이라인상의 직전 유닛(다른 플롯 유닛 포함)이 기준이다 |
| `possible` | `read_after` | 나가는 transition의 도착 유닛 조건이 읽는 변수 중 이 유닛의 `may_change`에 없는 변수. 이 유닛에서 바꿔야 할 값을 놓쳤을 가능성을 알린다 |
| `possible` | `related_entity` | `entities` 필드에 있는 엔티티의 변수. 게임 엔티티(퀘스트 진행 등)도 포함한다 |

```
alice~>bob.trust  int 0..5  at entry: 2..4
  - used (may_change), reaches: SCN-h4w1 condition
gold  int 0..9999  at entry: any (external)
  - used (transition condition)
alice.secret_known  bool  at entry: always true
  - settled (set in SCN-a1b2)
old_key.found  bool  at entry: true | false
  - related_entity
  - changed_before (SCN-g5h6)

omitted: alice 6 vars, main plot 3 vars
  → kit var at SCN-f7k2 --owner story:alice
```

- 출력 라벨은 CLI 텍스트이므로 영어로 표기한다.
- `varies`와 `settled`는 cast 엔티티, cast 간 relationship, 현재 플롯의 변수로 한정한다. 다른 플롯의 진행 상태까지 섞이면 목록이 커지기 때문이다.
- 모든 도달 경로에서 기본값 그대로인 변수는 `used`에 해당하지 않으면 포함하지 않는다. 과거부터 이어져 왔지만 대상 유닛과 상관없는 변수 대부분이 이 조건으로 빠진다.
- 한 변수에 이유가 여럿이면 모두 표시한다. struct는 필드 목록과 함께 묶어 보여 준다.
- 외부 변수, 영속 변수이거나 다른 플롯이 바꿀 수 있어 값의 범위가 넓어진 변수는 그 이유(`any (external)`, `any at run start (meta)`, `may be changed by main` 등)를 함께 표시한다.

선별에서 빠진 변수는 `kit var at`으로 조회한다.

```
kit var at <유닛> [변수...] [--owner <소유자>] [--playline <시나리오> | --state <파일>] [--explain]
```

- 임의의 변수에 대해 유닛 진입 시점에 가능한 값을 보여 준다. 값의 범위가 넓어진 이유는 ctx와 같은 방식으로 표시한다.
- `--explain`을 지정하면 값마다 마지막으로 쓴 위치를 보여 준다. 변수 영향(15.2)과 같은 쓰기-읽기 추적을 사용한다.

### 12.3 audit

누가 무엇을 아는지, 작중 사실이 맞는지 같은 정보 정합성은 모든 경로를 기계적으로 검사할 수 없으므로 에이전트가 읽고 판단한다. kit은 오류가 생기기 쉬운 지점을 골라 읽을 내용을 묶어 준다.

| 명령 | 기준 | 확인할 오류 |
| --- | --- | --- |
| `kit story audit merge <유닛>` | 경로 | 이 경로에서는 모르는 정보를 언급함, 다른 갈래에서 이미 한 설명을 반복함, 갈래나 변수 값마다 다른 상태(관계, 소지품 등)와 맞지 않는 서술 |
| `kit story audit cross <유닛\|reaction set\|텍스트 문서>` | 다른 플롯의 진행 범위 | 아직 일어나지 않았을 수 있는 다른 플롯의 사건을 전제함, 이미 지나갔을 수 있는 상황을 현재처럼 서술함 |
| `kit story audit timeline [--from <TLP>] [--to <TLP>] [--ms]` | 타임라인 | 나이, "3년 전" 같은 시간 언급, 사건 순서 |
| `kit story audit entity <엔티티\|relationship> [--plot <키>]` | 엔티티·relationship | 설정과 모순되는 서술, relationship에 정한 것과 다른 호칭·말투 |

- 사건이 언제 일어났는지는 타임라인이 정하지만, 누가 그 사실을 언제 알게 되는지는 플레이어가 지나온 경로에 따라 달라진다. 그래서 사실관계는 타임라인과 엔티티 기준으로, 누가 무엇을 아는지는 경로와 다른 플롯의 진행 범위 기준으로 확인한다.
- 캐릭터다운 말투나 톤 같은 글 품질은 audit 대상이 아니다. 지침(10.2)을 기준으로 리뷰한다.

합류 audit:

대상은 합류 유닛, 즉 다음 중 하나 이상에 해당하는 유닛이다. `kit story audit merge`는 해당하는 입력을 모두 묶는다.

| 해당 조건 | 입력 |
| --- | --- |
| 들어오는 canon transition(가장 하위 계층 기준)이 둘 이상이다 | 갈라진 지점부터 합류 직전까지의 갈래별 경로와 원고. 갈라진 지점은 모든 도달 경로가 공통으로 지나는 가장 가까운 유닛이다 |
| 들어오는 transition의 출발 유닛 원고에 갈래(선택지, 조건 분기, 게임플레이 결과)가 있다 | 출발 유닛 원고의 갈래별 경로. 갈래가 섹션 안에서 `-`로 합쳐졌더라도 갈래마다 한 말이 다르므로 대상이 된다 |
| 진입 시점에 `varies` 변수(12.2)가 있다 | `varies` 변수의 설명, 가능한 값, 값을 쓴 위치. 구조상 합류는 끝났지만 변수로 이어지는 차이를 확인한다 |

- 모든 경우에 합류 유닛의 원고와 다른 플롯의 진행 범위(design.md 14.2)를 함께 포함한다.
- 갈래가 많거나 길면 갈래별 summary만 포함하고, 원고는 `--route <번호>`로 나눠 조회한다.
- 갈래의 차이를 여러 유닛 뒤까지 이어 가야 하면 변수로 기록한다. 변수로 남은 차이는 `varies`로 대상이 되지만, 변수 없이 텍스트로만 남은 차이는 직전 유닛까지만 확인한다.
- 섹션 안에서 합류 이후의 흐름은 프리셋 비교(11.7)로 확인한다.

```
$ kit story audit merge SCN-mc1x
target: SCN-mc1x
merge: diverged at SCN-ma1x
  route 1: SCN-ma1x (trusted) > SCN-mb1x
  route 2: SCN-ma1x (doubted) > SCN-mb2x
branches in previous sections: SCN-mb1x (2 paths)
varies at entry: alice~>bob.trust 2..4 (set in SCN-ma1x, SCN-mb1x)
(route별 원고, 이어서 SCN-mc1x 원고)
```

진행 순서 audit:

- 다른 플롯과의 진행 순서가 고정되지 않은 콘텐츠를 대상으로 한다. 예를 들어 언제든 진행할 수 있는 에피소드에서 메인 플롯 ACT-p의 사건을 언급하면, ACT-p 전에 진행한 플레이어에게는 틀린 서술이 된다. 플롯 사이에는 transition이 없으므로 합류 audit으로는 찾을 수 없다.
- 대상은 다른 플롯의 진행 범위(design.md 14.2)가 둘 이상의 유닛에 걸친 유닛(미분류 에피소드, 서브 플롯 등), reaction set, 텍스트 문서다. reaction set은 활성 구간(`during`)과 후보 조건을, 텍스트 문서는 조건 분기와 해금 커맨드(11.10) 위치를 기준으로 진행 범위를 계산한다.
- 입력은 대상의 원고, 다른 플롯별 진행 범위, 범위에 걸친 다른 플롯 유닛의 summary다.

엔티티 audit:

- 엔티티 기준: summary, body, 필드(temporal 필드 포함), 연결된 텍스트 문서, 이름·별칭이 나오는 블록과 해당 캐릭터의 대사를 묶는다. 시간과 무관한 설정(출신, 외모 등)의 모순을 확인한다.
- relationship 기준: phase, 방향별 summary, 타임라인 포인트별 호칭·말투(9.4), 두 인물이 화자와 청자인 대사를 묶는다. 반말·존댓말과 호칭이 relationship과 어긋나는 대사를 확인한다.
- 주요 캐릭터처럼 분량이 크면 `--plot`으로 범위를 나눈다.

기록과 재실행:

- 합류 audit과 진행 순서 audit은 대상이 정해져 있다. `kit story audit done <대상>`은 audit 입력의 해시를 리뷰 기록에 남기고, 이후 입력이 바뀌면 `review`(audit이 낡았을 수 있음)가 된다. 주기적으로 다시 돌리지 않고, 입력이 바뀐 대상만 다시 확인한다.
- `kit story audit ls`는 합류 audit과 진행 순서 audit 중 기록이 없거나 낡은 대상을 보여 준다.
- 타임라인 audit과 엔티티 audit은 입력 범위가 넓어 거의 모든 편집에 입력이 바뀌므로 기록하지 않고 필요할 때 실행한다. 타임라인 audit은 포인트 순서대로 포인트 설명, 해당 포인트를 참조하는 유닛의 summary, temporal 필드 값과 relationship phase의 변화를 묶으며, `--ms`를 지정하면 원고도 포함한다.
- 판단과 수정은 에이전트가 한다. 결정적으로 검사해야 하는 핵심 정보는 `precede` assertion이나 assumption(6.8)으로 기록한다.

## 13. 실행 엔진

### 13.1 플레이 state

- 변수 값(영속 변수 포함), 방문 기록(유닛, 결정된 outcome, transition을 따라 나갔는지 여부), state를 바꾸는 reaction 후보의 실행 기록, 반복 후보의 순환 기록(11.4), 원고 진행 위치, 선택 기록으로 구성된다.
- 플롯별 현재 위치는 저장하지 않는다. 열린 transition과 후보는 방문 기록과 현재 변수 값으로 계산한다(6.2).
- state는 JSON 파일로 저장하고 불러올 수 있다.
- 새 회차를 시작하면 영속 변수(design.md 8.7)만 남기고 나머지 변수와 방문 기록을 초기화한다.

### 13.2 진행

1. 플레이라인 후보(7.3) 중 하나를 고른다. 후보는 진입 트리거와 함께 표시한다.
2. `on_enter`를 적용한다.
3. 원고가 있으면 블록을 순서대로 진행한다.
   - 선택지는 사용자가 고른다.
   - 조건 분기는 변수 값으로 정해진다.
   - 게임플레이 블록에서는 설명과 함께 결과를 사용자가 고른다. reaction은 이벤트별 후보 목록으로 보여 주고, 원하면 재생한다.
4. 원고가 없으면 summary와 body를 보여 주고 outcome을 고르게 한다.
5. outcome effect를 적용한다. 다음 유닛은 1단계에서 다시 고른다.

- 외부 변수는 언제든 직접 지정할 수 있다.
- assumption, 출연 조건이 거짓인 위치에 도달하면 기록에 위반을 표시한다. 완료 경로에 도달하면 path assertion 위반도 표시한다.
- 이벤트를 직접 발생시키면 게임플레이 블록과 reaction set에서 현재 state 기준으로 11.4의 규칙대로 후보를 골라 실행하고, 같은 이벤트의 다른 후보 목록도 함께 보여 준다. `dialogue` 이벤트의 후보는 원고처럼 선택지를 진행하며, effect가 있는 후보는 effect를 적용하고 플레이라인에 기록한다.
- 텍스트 문서는 현재 state 기준으로 조건 분기를 평가해 보여 준다.
- 커맨드는 `▶ start_battle(wolves)` 형태로 기록에 표시한다.
- 화자 이름은 현재 state 기준으로 표시 이름 변형(9.3)을 적용해 보여 준다.
- 엔진은 대사마다 대사 ID, 화자 키, 표정, 연기 지시를, cue마다 cue ID와 종류를 출력한다. 음성, 스탠딩 CG, 이벤트 CG 표시는 플레이 화면(design.md 14.4)이 담당한다.
- `--lang`으로 언어를 전환한다.

### 13.3 스텝 모드

- `kit play step --state <파일> [--choose <ID>] [--pick <유닛>] [--event <이벤트> [--candidate <후보 ID>]] [--outcome <이름>] [--set <변수=값>] [--new-run] --json`은 한 스텝을 진행하고 다음 입력 후보와 새 state를 반환한다. 에이전트가 플레이를 진행할 때 사용한다.
- `--candidate`를 지정하면 선택 규칙 대신 지정한 reaction 후보를 실행한다(14.1).
- `--new-run`은 현재 state의 영속 변수를 유지한 채 새 회차를 시작한다.

### 13.4 중간 시작

작가는 특정 장면을 확인할 때마다 처음부터 플레이하지 않고, 원하는 유닛에서 바로 시작할 수 있다.

- `kit play step --from <유닛> [--where <조건>] --json`과 GUI 플레이 뷰의 "여기서 시작"은 해당 유닛에 도달하는 최단 플레이라인을 찾아 자동으로 진행한 뒤, 해당 유닛 진입 시점부터 플레이를 시작한다.
- `--where`를 지정하면 진입 시점에 조건을 만족하는 플레이라인 중 최단 경로를 찾는다. 예: `--from SCN-mc1x --where "alice~>bob.trust >= 3"`.
- 방문 기록까지 실제 진행으로 만들어지므로 `visited()`와 닫힌 transition도 정확하다.
- 도달할 수 없거나 조건을 만족하는 경로가 없으면 오류를 낸다.
- 자동 진행한 플레이라인은 기록에 표시되며 시나리오로 저장할 수 있다.

## 14. 시나리오

### 14.1 형식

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
    "state": { "alice~>bob.trust": 3, "game:wolf_hunt.progress.stage": "done" },
    "commands": ["start_battle(wolves)"],
    "lines": null,
    "violations": []
  }
}
```

- `inputs`: 플레이라인 후보 선택, 이벤트 발생(state를 바꾸는 reaction 후보 실행), 선택지, 게임플레이 결과, 외부 변수 지정, 새 회차 시작(`{ "new_run": true }`)
- 이벤트 입력에는 실행한 후보 ID(`candidate`)를 함께 기록하며, 엔진은 선택 규칙 대신 지정한 후보를 실행한다. 같은 우선순위 후보 사이의 무작위 선택과 순환 기록(11.4)이 시나리오에 남지 않아, 이벤트만으로는 어떤 후보가 실행될지 재현되지 않기 때문이다. 해당 시점에 선택 규칙상 고를 수 없는 후보(조건 불만족, 우선순위가 더 높은 후보 존재 등)면 적용할 수 없는 입력으로 보고한다(14.2).
- `expect`: 통과한 유닛 순서, 끝 state의 변수 값, 실행된 커맨드, 대사 순서(선택), 진행 중 발생한 assumption·assertion·출연 조건 위반 목록(선택. 빈 배열이면 위반이 없어야 한다)

### 14.2 명령

| 명령 | 동작 |
| --- | --- |
| `kit story scenario add <이름> --witness <진단 키>` | 검증 위반의 반례 경로(15.1)를 `violations: []` 기대값과 함께 시나리오로 저장한다. 수정 전에는 실패하고 수정 후 통과하므로 회귀 테스트가 된다 |
| `kit story scenario gen` | 모든 transition(가장 하위 계층 기준), 원고 분기, state를 바꾸는 reaction 후보를 한 번 이상 지나는 시나리오 집합을 생성한다. 여러 플롯을 끼워 넣는 순서는 읽고 쓰는 변수가 겹치는 플롯끼리만 조합한다(15.1) |
| `kit story scenario run` | kit 플레이 엔진으로 실행하고 기대값과 비교한다 |
| `kit story scenario verify` | 게임이 남긴 기록 파일을 기대값과 비교한다 |

- `run`과 `verify`는 결과 끝에 실행한 시나리오가 한 번도 지나지 않은 transition, 선택지, 조건 분기, 대사를 요약한다. 직접 작성한 명세 시나리오가 의도를 검증하지 못한 분기나 게임 QA에서 실행되지 않은 범위를 확인하는 데 사용한다.
- 수정으로 반례 경로 자체가 사라져 입력을 적용할 수 없으면 `run`은 적용할 수 없는 입력 위치를 보고한다. 이때는 시나리오를 삭제하거나 다시 저장한다.

### 14.3 기대값 종류

- 회귀 시나리오: kit 플레이 결과를 기대값으로 저장한다. 변경 전후 동작이 같은지 확인한다.
- 명세 시나리오: 사람이나 에이전트가 의도를 기대값으로 직접 작성한다. kit 설계가 의도와 맞는지도 확인한다.
- 반례 시나리오: 검증 위반의 반례 경로로 만든다. 위반이 다시 생기지 않는지 확인한다.
- 시나리오 검증은 구조와 동작을 확인한다. 서사의 모순, 톤, 흐름은 에이전트나 사람이 읽고 판단한다(12.3).

### 14.4 게임 기록 형식

- 게임은 기록 항목을 순서대로 남긴다: `line`(대사 ID), `choose`(선택지 ID), `gameplay`(블록 ID, 결과), `event`(이벤트, 실행한 후보 ID), `set`(변수, 값), `command`(이름, 인자).
- kit은 대사 ID로 통과한 유닛을 역산하므로 게임은 유닛 ID를 몰라도 된다.
- 비교 기준:
  - 기본은 유닛 순서와 유닛 경계의 state(체크포인트)를 비교한다.
  - 대사 순서 비교는 선택이다. 게임에는 kit에 없는 텍스트가 섞일 수 있다.
  - state를 바꾸지 않는 reaction 후보는 비교에서 제외한다. state를 바꾸는 후보는 실행 순서를 비교한다.
  - 게임플레이 결과와 외부 변수는 게임의 디버그 훅으로 강제 지정한다.

## 15. 분석

### 15.1 정적 분석

`kit check`는 커밋 시에도 실행되며 다음을 검사한다.

| 분류 | 항목 |
| --- | --- |
| 파일·스키마 | 문법, 필드 타입, ID·키 형식, 예약 접두어, 타임라인 포인트 `order` 형식·중복, 포맷 버전 |
| 참조 | 유닛, 엔티티, relationship, 타임라인 포인트, 변수, 이름 붙은 조건, 커맨드, 이벤트, 태그 적용 범위, 지침, exemplar, assertion 대상, 텍스트 문서 연결 대상, 진입 트리거, 코멘트 대상, 용어집 엔티티 연결 |
| 구조 | 포함 트리, 형제 계층 일치, 필수 계층, transition 순환, 계층 간 규칙, 조건 기록 위치, 시작 자식, 상위 유닛 outcome 대응, 상위 유닛의 로컬 변수, 미분류 에피소드 간 transition |
| 분기 | canon 1줄 규칙, softlock, 만족할 수 없는 조건, 도달할 수 없는 유닛, 실행될 수 없는 reaction 후보, 반복 후보 부족, 사용되지 않는 outcome |
| 변수 | 읽기만 하는 변수(외부 변수 제외), 쓰기만 하는 변수, 미사용 변수, 이후 읽는 곳이 없는 쓰기(15.2), 이름 공간 충돌, 기본값 범위, 변수 간 비교의 타입, 이름 붙은 조건 순환 |
| assertion | assumption, path assertion(6.8) |
| 출연 조건 | 출연 조건이 있는 캐릭터의 블록(5.3, 11.5) |
| 원고 | 11.6의 항목 |
| reaction set | 허용 블록, effect 규칙, `writes`, `during` 대상(11.4, 11.9) |
| 표시 이름 | 이름 유출(9.3) |
| 텍스트 문서 | 허용 블록, 조건식(11.10) |
| 타임라인 | `time`과 포인트 순서 |
| 다국어 | design.md 11.4의 항목 |
| 내보내기 | Unity 내보내기 대상 분기의 JS 조건, C# 이름 충돌(design.md 14.5) |
| 호환성 | 출시 계약 변경(design.md 14.6) |

도달성 분석:

- 분기와 assertion은 유닛마다 도달 가능한 state 집합을 계산해 판정한다. 도달할 수 없는 값 조합까지 대입하면 오탐이 생기기 때문이다. 예를 들어 루트가 정해진 뒤에만 오는 유닛을 `route == alice`와 `route == bob`으로 나눠도, 그 시점에 불가능한 `route == none` 때문에 softlock `warning`이 나지 않는다.
- 시작 유닛부터 `on_enter`, 원고 effect, outcome effect를 따라 state 집합을 전파한다. transition 그래프가 DAG이고 모든 변수가 유한한 값을 가지므로(design.md 8.2) 샘플링 없이 정확히 계산할 수 있다. 원고 안의 질문 허브는 반드시 끝나는 반복이며 소모한 선택지 집합을 state에 추가해 계산한다(11.3). state 집합은 기호 표현으로 다룬다(표현 방식은 미결).
- 분석이 `limits.analysis_seconds`를 넘으면 중단하고 `warning`으로 알린다. 이때 도달성 분석에 의존하는 진단(`level: error` assertion 포함)과 ctx의 값 범위 등은 판정 불가로 표시하며, 커밋을 막지 않는다. state에 방문 기록과 실행 기록이 포함되어 정확한 계산이라도 비용이 클 수 있으므로, 분석 때문에 커밋이 멈추지 않게 한다.
- 외부 변수는 언제든 모든 값을 가질 수 있는 것으로 취급한다.
- reaction set의 effect 후보는 활성 구간과 후보 조건을 만족하는 동안 유닛 사이 어느 시점에든 실행될 수 있는 스텝으로 취급하고, 실행한 후보를 state에 기록한다. 각 후보는 한 번만 실행되므로 state 그래프는 DAG로 유지된다. 게임플레이 블록 안의 effect 후보는 해당 블록 위치에서 실행될 수 있는 스텝으로 취급한다.
- 이벤트별 후보 선택 규칙(11.4)을 적용해, 조건을 만족하는 state가 없거나, 우선순위가 더 높은 후보나 같은 이벤트로 시작하는 유닛 후보(7.3)에 항상 가려지는 후보를 실행될 수 없는 reaction 후보로 보고한다. 같은 우선순위의 후보는 순환하므로(11.4) 서로 가리지 않는다.
- 반복 후보 부족: `variety`를 지정한 이벤트(11.4)는 이벤트가 반응할 수 있는 위치(유닛 사이, 해당 이벤트에 반응하는 게임플레이 블록)의 도달 가능한 state마다, 조건을 만족하는 반복 후보 중 우선순위가 가장 높은 후보의 수를 센다. 하나 이상이면서 `variety`보다 적은 state가 있으면 `warning`이다. 반복 후보가 없는 위치는 의도한 침묵으로 보고 제외하며, `cooldown`은 무시하고 센다. 매개변수가 있는 이벤트는 후보가 있는 인자 조합별로 센다. 진단은 이벤트(인자 조합)마다 하나로 묶고 부족한 위치와 위치별 후보 수를 함께 보여 준다. 예: `variety@talk(merchant)`.
- 영속 변수는 회차 시작 시점에 모든 값을 가질 수 있고, 회차 중에는 kit 안의 쓰기로만 바뀌는 것으로 취급한다(design.md 8.7).
- 유닛이 끝난 뒤 다음 유닛을 고르기 전까지 다른 플롯의 유닛이 끼어들 수 있으므로(6.2), 다른 플롯의 진행도 유닛 사이에 실행될 수 있는 스텝으로 계산한다. `strict` transition이 열려 있는 구간은 예외다.
- 읽고 쓰는 변수가 겹치지 않는 플롯은 진행 순서가 서로의 결과에 영향을 주지 않으므로 따로 분석한다. 미분류 플롯은 에피소드 단위로, reaction set은 `writes`와 후보 조건이 읽는 변수로 판정한다. 시나리오 생성(14.2)도 같은 기준을 사용한다.
- JS 조건은 `reads`에 선언한 변수의 값 조합을 전부 실행해 진리표로 변환한다. 조합 수가 `limits.analysis_combinations`를 넘으면 해당 조건을 참·거짓 모두 가능한 것으로 취급하고 `warning`으로 보고한다.

반례 경로:

- 도달성 분석이 보고하는 위반(softlock, assumption, path assertion, 출연 조건)에는 위반을 재현하는 최단 플레이라인을 시나리오 입력 형식으로 함께 출력한다. JSON 출력에도 포함한다.
- 반례는 진단 키(design.md 4.2)로 가리킨다(예: `assumption@ln:f7k3c`, `presence@ln:a3f2r`). `kit story scenario add <이름> --witness <진단 키>`로 반례를 시나리오로 저장한다(14.2).

### 15.2 변수 영향

`kit var impact <변수>`는 변수 값이 이후 서사에 주는 영향을 경로 기준으로 보여 준다.

- 쓰기마다 실제로 닿을 수 있는 읽기를 연결한다. 모든 경로에서 읽기가 쓰기보다 먼저 일어나면 연결하지 않는다.
- 연결된 읽기마다 값에 따라 달라지는 콘텐츠(transition, 조건 분기, 조건부 선택지, reaction 후보)를 나열한다.
- `--writer <ID>`를 지정하면 특정 선택지·outcome·유닛·reaction 후보가 쓰는 변수의 영향만 모아 보여 준다. 선택지가 실제로 결과에 차이를 만드는지 확인하는 데 사용한다.
- 이후 읽는 곳이 없는 쓰기(마지막 장면의 `trust += 1` 등)는 `check`가 `warning`으로 보고한다. 변수가 다른 곳에서 읽히면 변수 단위의 "쓰기만 하는 변수" 검사로는 찾을 수 없는 경우다.

### 15.3 분량 지표

`kit story stats`는 원고 분량 지표를 출력한다.

- 경로별 최소·최대 분량(글자 수, 대사 수). 플롯 단위와 원고 섹션 단위로 계산하며 섹션 안의 인라인 분기도 반영한다.
- 캐릭터별 대사 수와 글자 수(언어별). 음성 녹음 예산과 일정의 기준이 된다.
- 한 회차에서 볼 수 있는 콘텐츠 비율(최대 경로 분량 / 전체 분량)
- 목표 분량(5.2) 대비 실측. 유닛별로 하위 유닛을 포함한 원고 전체 분량과 비교하며, 상위 유닛은 자기 목표와 하위 유닛 목표의 합계도 함께 보여 준다.
- 제작 단계(11.13)별 리소스 수와 분량

### 15.4 시뮬레이션

`kit story sim --runs <N> [--policy <파일>]`은 플레이 엔진으로 자동 플레이를 반복해 도달 분포를 추정한다.

- 선택 정책은 무작위가 기본이다. 정책 파일로 선택지·게임플레이 결과별 가중치, 플레이라인 후보 선택 방식, 이벤트 발생 방식, 외부 변수 값 분포를 지정할 수 있다.
- 결과로 플롯 끝(outcome)별 도달 비율, 유닛·원고 섹션별 도달 비율, 도달 비율이 낮은 콘텐츠 목록을 출력한다.
- 소수의 플레이어만 보는 콘텐츠에 비용을 많이 들이고 있는지 판단하는 근거로 사용한다.

## 16. GUI

이 장은 story 전용 화면을 정의한다. GUI 원칙과 공통 화면은 `design.md` 16장을 따른다.

### 16.1 캔버스

- 캔버스는 표시할 유닛 집합과 그 사이 transition을 보여 준다. 표시 집합을 고르는 방식은 다음과 같다.
  - drill-down: 컨테이너 하나를 더블클릭해 자식을 표시
  - 다중 선택: 여러 컨테이너를 선택해 자식을 함께 표시
  - 제자리 펼치기: 일부 유닛만 그 자리에서 자식으로 펼침
- 보이는 두 유닛은 각자의 하위 유닛끼리 하나라도 transition으로 이어져 있으면 선으로 잇는다.
- 표시 집합 밖과의 transition은 가장자리에 흐린 노드로 표시하고, 클릭하면 해당 위치로 이동한다.
- 여러 컨테이너의 자식을 표시할 때는 부모를 상자로 묶는다. 배치는 ELK.js 계층형 배치를 사용한다.
- canon은 굵은 선, proposal은 흐린 점선으로 표시하고, 조건과 outcome은 선 라벨로 표시한다.
- state를 지정하면 해당 플롯라인을 강조한다. "canon만 보기"를 켜면 canon 경로만 남는다.
- 상단에 현재 위치 경로(`main > ACT-k > SEQ-d4ef`)를 표시한다.
- 다른 플롯을 참조하는 조건은 노드 배지로 표시한다.
- `during`이 있는 reaction set은 `after` 유닛에서 `until` 유닛으로 가는 구간에 배지로 표시한다. 탐문처럼 transition 조건이 열리길 기다리는 동안 진행하는 대화를 플롯 흐름과 함께 볼 수 있다.
- 자동 배치는 기존 노드 순서를 최대한 유지한다.
- 표시 노드 수가 `limits.canvas_nodes`를 넘으면 경고한다.

### 16.2 원고 편집기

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
- 제작 단계(11.13)를 표시하고 `status`를 바꿀 수 있다.
- 블록 메모(번역 메모)를 블록에 붙여 편집한다.
- 코멘트(design.md 12장)를 블록에 표시하고, 블록을 골라 코멘트를 작성한다.
- 갈래 끝의 결과 지정은 대응 유닛의 outcome 목록에서 고른다.
- 화자·청자는 대응 유닛의 cast에서, 변수·outcome·커맨드·이벤트는 정의에서 자동완성한다.
- 커밋 검증 결과를 해당 블록에 표시한다.
- 프리셋을 고르면 분기를 고정해 한 줄로 펼친 미리보기를 보여 주고, 프리셋 간 차이를 비교한다.
- cue는 종류와 설명을 연출 지시와 구분되는 형태로 표시한다.
- asset에 binding된 음성이 있으면 대사 옆에서 재생하고, 음성이 낡았는지 표시한다. 여러 도메인을 함께 사용하는 표시이므로 통합 층 기능이다(design.md 14.1).
- 블록을 선택해 exemplar(12.1)로 지정할 수 있다.
- sketch, reaction set, 텍스트 문서 편집에도 같은 편집기를 사용한다. 텍스트 문서에서는 허용 블록(11.10)만 추가할 수 있다.

### 16.3 그 밖의 화면

| 화면 | 내용 |
| --- | --- |
| 라인 뷰 | 플롯라인·플레이라인을 순서대로 나열 |
| 타임라인 뷰 | 타임라인 포인트 순서와 플롯라인 순서 비교. 드래그로 포인트 순서 변경, 독립 포인트 추가·편집, 시점 미정 유닛 목록 |
| assertion | assertion 목록과 편집, 위반 경로 표시, 반례 경로를 시나리오로 저장 |
| 지침 편집 | `target`과 `when`을 편집하고, 조건에 걸리는 유닛을 미리 보여 준다 |
| exemplar | exemplar 목록과 대상별 보기 |
| 시나리오 화면 | 시나리오 목록과 실행, 기대값과 어긋난 유닛·변수·위반 표시, 지나지 않은 분기 요약, 플레이 기록을 시나리오로 저장 |
| 통계 | 분량 지표(15.3), 목표 분량 대비 실측, 제작 단계별 현황, 시뮬레이션 결과(15.4) |
| 락 | 섹션별 락 상태, 락 지정·해제, 픽업 목록 |

- 사이드바에는 폴더(`design.md` 16.4)로 묶은 플롯·미분류 에피소드·reaction set·텍스트 문서와 포함 트리(플롯 > 계층별 유닛)를 표시한다.
- 상세 패널은 유닛을 선택하면 이전·다음 유닛 목록, 해당 유닛에 걸리는 지침, 연결된 텍스트 문서를 함께 보여 준다.
- 엔티티·relationship·변수 편집, 플레이 뷰, 번역 뷰 등 공통 화면은 `design.md` 16.3을 따른다. story는 엔티티 편집에 표시 이름 변형(9.3)을, relationship 편집에 phase와 방향별 호칭·말투(9.4)를 추가한다.

## 17. CLI

```
kit story plot       add | ls | show | promote | rename
kit story unit       add | mv | rm | ls | show
kit story transition add | rm | canon | push-down
kit story tlp        add | mv | ls
kit story ms         add | ls | parse | render | diff
kit story draft      init | diff
kit story reaction   add | ls
kit story text       add | ls
kit story sketch     add | ls
kit story exemplar   add | mv | ls
kit story guideline  add | ls
kit story lock       add | rm | ls | pickups
kit story line
kit story timeline
kit story audit      merge | cross | timeline | entity | done | ls
kit story stats
kit story sim
kit story scenario   add | gen | run | verify
```

- 엔티티, relationship, 변수, 이름 붙은 조건, 코멘트, 용어집, 컨텍스트, 플레이, 요소 ID 보정은 최상위 명령(`design.md` 17장)을 사용한다.
- 에이전트용 스킬 문서는 플롯 기획, 원고 작성, 번역, 검증, audit, 코멘트 처리 단위로 구성한다. 원고 작성 스킬은 초고 작성과 변환의 두 단계(11.14)로 정의한다.
- story 스킬 문서에는 공통 규칙(`design.md` 17장)과 함께 다음 규칙을 포함한다.
  - 사람의 판단을 기록하는 작업에는 원고 `status`를 `approved`로 바꾸기, 락 지정·해제, "승인된 원고가 바뀜" `review`의 확인이 포함된다. 사람이 요청한 경우에만 실행한다.
  - 원고 블록과 cue는 ID 없이 작성한다.
  - 타임라인 포인트의 `order`는 직접 수정하지 않고 `kit story tlp add`·`kit story tlp mv`를 사용한다(8.1).

## 18. 미결 사항

- 원고 문법 결정(11.2는 초안)
- 대사의 독백(속마음) 표시 문법. 지금은 청자를 생략한 혼잣말과 구분되지 않는다
- 플레이라인 후보 자동 선택 정책의 세부 규칙
- 도달 가능 state의 기호 표현 방식(BDD, SAT 등). 분석에 의존하는 기능이 많으므로 구현 초기에 실제 규모의 데이터로 비용을 검증한다
- 플롯별로 다른 계층 스키마가 필요한지
- 캔버스 수동 위치 고정과 저장 방식. 다른 기기와 공유하려면 SOT 파일에, 기기별로 두려면 로컬 상태(`design.md` 3.6)에 저장한다
- 순환 구조(루프 transition) 지원 여부
- 타임라인 포인트 `label`을 자유 텍스트로 둘지 작중 달력으로 구조화할지
- 의상 지정 방식. 원고에서 장면별로 지정할지, 캐릭터 변수로 정할지(9.2)
- cue 종류별 추가 속성(BGM 페이드 등)이 필요한지(11.15)
- cue에서 이벤트 CG의 차분을 지정하는 방식(11.15)

## 19. 보류한 기능

| 기능 | 다시 검토할 조건 |
| --- | --- |
| 효과음 자막 블록 | 접근성(청각 장애인용 자막)을 지원할 때 |
| 블록별 음성 등급 | 일부 대사만 녹음하는 부분 음성으로 제작할 때 |
