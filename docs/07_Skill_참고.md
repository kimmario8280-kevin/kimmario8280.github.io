# Skill 참고 

---
date: 2026-12-09 04:43:54
created: 2026-10-29 06:29:17
categories:
- 002_Area_책임영역_지속관리_업무역량_건강_재테크 / 03_서비스 개발 툴
---

## 07\_Skill 참고

- Skills 참고 사이트 → [The Agent Skills Directory](https://www.skills.sh/)

<br>

### GitHub Copilot vs Claude Code skill  설치 위치

> 정리 전에 각 CLI의 정확한 설치 범위 지정 방식을 확인하겠습니다.
> 
> 이제 Claude Code 쪽 스킬 설치 방식을 확인하겠습니다.
> 
> Claude Code의 네이티브 스킬 설치 방식(플러그인/마켓플레이스 여부)을 한 번 더 확인하겠습니다.
> 
> 좋습니다. 핵심부터 짚고 정리하겠습니다.
> 
> ## 먼저 알아야 할 핵심 차이
> 
> 두 도구는 **스킬 설치 방식 자체가 다릅니다.**
> 
> - **GitHub Copilot** → 전용 스킬 설치 CLI가 있음 (`copilot ... --skill --scope`)
> - **Claude Code** → 전용 "스킬 설치" 명령이 따로 없고, **플러그인/마켓플레이스**로 설치하거나 폴더를 직접 넣음. 스킬은 Anthropic의 공식 마켓플레이스나 추가한 마켓플레이스의 플러그인으로 제공되며, 설치 중에 스코프를 고릅니다.
> 
> ## 설치 위치 (모델과 무관, 도구가 결정)
> 
> | <br> | 프로젝트 스킬 | 개인 스킬 |
> | --- | --- | --- |
> | **GitHub Copilot** | `.github/skills/` | `~/.copilot/skills/` |
> | **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
> 
> * * *
> 
> ## ① GitHub Copilot (회사)
> 
> Copilot CLI는 파일/URL로 스킬을 설치할 때 `--scope`로 범위를 지정합니다. `--scope user`(기본값)는 개인 계정(`~/.copilot/skills/`)에, `--scope project`는 현재 저장소의 `.github/skills/`에 설치됩니다.
> 
> ```
> # 프로젝트 스킬 (.github/skills/)
> copilot plugins install <스킬 URL 또는 파일> --skill --scope project
> 
> # 개인 스킬 (~/.copilot/skills/) — user가 기본값이라 --scope 생략 가능
> copilot plugins install <스킬 URL 또는 파일> --skill --scope user
> 
> ```
> 
> > 여기서 `<스킬 URL 또는 파일>`은 **SKILL.md가 들어있는 하나의 스킬**을 직접 가리켜야 합니다. `mattpocock/skills`처럼 여러 스킬이 든 저장소에서 `grill-me`만 골라 넣는 건 이 명령으로는 안 되고, 아래 ③의 방법을 씁니다.
> 
> * * *
> 
> ## ② Claude Code (개인)
> 
> Claude Code는 터미널 세션 안에서 `/plugin` 슬래시 명령으로 설치합니다. `install` 실행 시 **설치 스코프를 선택하는 화면**이 떠서 거기서 프로젝트/개인을 고릅니다.
> 
> ```
> # Claude Code 세션 안에서
> /plugin marketplace add <owner/repo 또는 로컬 경로>
> /plugin install <플러그인명>@<마켓플레이스명>
> #   → 설치 중 scope 선택: Project(.claude/skills) / Personal(~/.claude/skills)
> 
> ```
> 
> 마켓플레이스 없이 **스킬 폴더를 직접 넣는** 방법도 됩니다:
> 
> - 프로젝트 → 저장소의 `.claude/skills/grill-me/` 에 `SKILL.md` 배치
> - 개인 → `~/.claude/skills/grill-me/` 에 배치
> 
> * * *
> 
> ## ③ 실전 추천: 두 도구를 오간다면 `npx skills` 로 통일
> 
> 회사(Copilot)와 개인(Claude Code)을 둘 다 쓰고, 특정 저장소에서 **스킬 하나만** 골라 넣고 싶다면 — `--agent` 플래그만 바꿔 동일한 명령 패턴을 쓰는 게 가장 간단합니다. 이 CLI는 각 도구의 규격 위치에 맞게 설치해 줍니다(Copilot→`.github/skills/`, Claude→`.claude/skills/`, 모두 프로젝트 스코프).
> 
> ```
> # 회사: Copilot 프로젝트 스킬로
> npx skills add mattpocock/skills --skill grill-me --agent github-copilot
> 
> # 개인: Claude Code 프로젝트 스킬로
> npx skills add mattpocock/skills --skill grill-me --agent claude
> 
> ```
> 
> > 단, 이 CLI는 `--agent`를 줘도 기본 폴더(`.agents/skills/`)로 들어가는 이슈가 보고된 적이 있으니, 설치 후 `copilot skill list`(Copilot) / 실제 `.claude/skills` 폴더(Claude)로 들어갔는지 확인하세요. 개인 스킬로 넣고 싶으면 홈 경로(`~/.copilot/skills`, `~/.claude/skills`)를 출력으로 지정하면 됩니다.
> 
> * * *
> 
> 정리하면, **Copilot은 `copilot plugins install --skill --scope ...`로 스코프를 직접 지정**, **Claude Code는 `/plugin install` 중 스코프를 선택**하는 방식입니다. 두 환경을 동시에 관리한다면 `npx skills add --agent ...` 한 패턴으로 통일하는 게 혼란이 적습니다.
> 
> **Sources:**
> 
> - [GitHub Copilot CLI — plugin reference (`--skill`/`--scope`)](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
> - [GitHub Copilot CLI — adding skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
> - [Claude Code — plugins overview](https://code.claude.com/docs/en/plugins/overview) · [plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)

<br>

<br>

### REA로 노션 개발하기

- 관련 영상 → [https://www.youtube.com/watch?v=Qy\_2a8-lUhE](https://www.youtube.com/watch?v=Qy_2a8-lUhE)
- 실행 단계

    - 노션 분석 → 노션앱이 어떻게 만들어졌는지 REA로 분석해줘
    - 노션 공개 페이지 → 문서 다운 받아 클로드에 분석
    - 노션 생성 → 방금 찾은 걸 근거로 내 컴퓨터에서 도는 노션을 만들어줘

<br>

- REA 설치 방법
    - [https://www.youtube.com/watch?v=Jipn-\_GNQAQ](https://www.youtube.com/watch?v=Jipn-_GNQAQ)

<br>

### 스킬 소개

> **영상에서는 깃허브에서 화제가 된 클로드(Claude)용 유용한 플러그인 및 스킬 30가지를 5가지 분야로 나누어 소개하고 있습니다**.
> 
> - **코딩 (시니어 개발자급 작업 지원):** 슈퍼파워스, 맷 포콕 스킬스, ECC, 카파시 스킬스, 포니테일, 에이전트 스킬스 ([0:09](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=9s))
> - **리서치 및 내용 파악 ([0:09](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=9s)):** 그래피파이, 에이전트 리치, 언더스탠드 애니싱, last30days, career-ops, rea ([0:09](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=9s))
> - **토큰 절약 (대규모 프로젝트 관리) ([0:21](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=21s)):** 지스택, 케이브맨, 클로드 멤, 헤드룸, GSD, BMAD 메서드 ([0:21](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=21s))
> - **디자인 및 비주얼 작업 ([0:33](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=33s)):** UI UX 프로 맥스, taste, 아키파이, 임페커블, PPT 마스터, 다이어그램 디자인 ([0:33](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=33s))
> - **글쓰기 및 영상 제작 ([0:33](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=33s)):** 스킬스 바이 앤트로픽, 오픈몽타주, 하이퍼프레임즈, 휴머나이저, I Have ADHD, 마케팅 스킬스 ([0:33](https://www.youtube.com/watch?v=FLpnpy2VlYQ&t=33s))
> 
> 모두 깃허브 공개 저장소 기반이며, 비개발자의 경우 디자인이나 글·영상 분야의 스킬부터 먼저 활용해 보는 것을 권장합니다.
> 
> 특정 **분야나 개별 스킬의 구체적인 기능**이 궁금하시다면 말씀해 주세요. 깃허브 저장소 정보를 찾아 자세히 안내해 드릴 수 있습니다.

<br>

> - agent-brower → ai가 사용하는 브라우저, cli 기반의 text 웹 브라우저
>     - 이 스킬을 이용해서 나만의 웹 크롤링 스킬을 만들어 사용하면 효과 적임.

<br>

<br>

### 유용한 스킬

> - Code Mode 
>     - 도구를 불러올 때마다 토큰이 소비됨. 
>         - → 도구를 불러올 때마다 앞에 대화 전체를 다시 불러옴
>         - → Code Mode를 사용하면 자바스크립트를 짜서 여러도구를 한번에 부름
>     - **사용 방법 → 클로드코드에 “Code Mode를 기본으로 켜줘” 라고 입력 하면 됨.**
>         - 터미널에서 실행한 클로드코드에서만 사용가능
>     - 관련 주요 내용
>         - [https://app.notion.com/p/Code-Mode-41f25cf8ef0d819188f3f7cce32837f1#41f25cf8ef0d8195bf2dc6b302ea7663](https://app.notion.com/p/Code-Mode-41f25cf8ef0d819188f3f7cce32837f1#41f25cf8ef0d8195bf2dc6b302ea7663)

<br>

> - **슈퍼파워스 ([obra/superpowers](https://github.com/obra/superpowers))**
>     - **체계적인 소프트웨어 개발 프레임워크입니다.**
>     - 코드를 바로 짜기 전에 브레인스토밍으로 의도를 파악하고 상세 계획서를 먼저 작성합니다. 특히 실패하는 테스트 코드를 먼저 작성한 뒤 최소한의 코드로 통과시키는 **테스트 주도 개발(TDD)**, 4단계 근본 원인 추적 디버깅, 작업 간 코드 리뷰 프로세스를 강제하여 코드 품질을 높입니다. \[[1](https://github.com/obra/superpowers)\]

<br>

> - **포니테일 ([DietrichGebert/ponytail](https://github.com/dietrichgebert/ponytail))**
>     - **'가장 게으른 시니어 개발자' 모드를 부여하는 스킬입니다.**
>     - "가장 좋은 코드는 아예 작성하지 않은 코드"라는 철학 아래, 문제를 해결할 수 있는 **가장 적고 단순한 코드**만 작성하도록 만듭니다. 불필요한 외부 라이브러리를 설치하는 대신 프로젝트에 이미 있는 기능이나 브라우저/언어 기본 기능을 우선 활용하며, 코드량과 토큰 비용을 대폭 줄여줍니다

<br>

<br>

### 디자인 및 비주얼 작업 스킬

> 영상에서 소개된 **디자인 및 비주얼 작업 분야 6가지 스킬**은 AI 특유의 뻔하고 투박한 결과물(이른바 'AI 슬롭')을 벗어나, 상용 서비스 수준의 UI/UX, 발표 자료, 다이어그램을 제작할 수 있도록 돕는 도구들입니다.
> 
> 각 스킬의 핵심 내용은 다음과 같습니다.
> 
> - **UI UX 프로 맥스 ([nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill))**
>     - **데이터 기반의 UI/UX 디자인 시스템 자동 생성기입니다.**
>     - 수십 가지 UI 스타일, 색상 팔레트, 폰트 조합, UX 가이드라인 데이터베이스를 바탕으로 프로젝트 요구사항을 추론해 맞춤형 디자인 시스템([MASTER.md](http://master.md/))을 설계해 줍니다. 웹(React, Next.js, Tailwind 등)은 물론 모바일 앱(SwiftUI, Flutter 등) 스택까지 폭넓게 지원합니다. \[[1](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [2](https://velog.io/@okorion/AI%EA%B0%80-%EB%94%94%EC%9E%90%EC%9D%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C%EA%B9%8C%EC%A7%80-%EA%B3%A8%EB%9D%BC%EC%A3%BC%EB%8A%94-UIUX-%EC%8A%A4%ED%82%AC-UI-UX-Pro-Max-%EC%A0%95%EB%A6%AC-ugucs856), [3](https://github.com/waamengineer/ui-ux-pro-max-skill), [4](https://www.ui-skills.com/skills/nextlevelbuilder/ui-ux-pro-max)\]
> - **taste ([Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) / [senlindesign/taste-skill](https://github.com/senlindesign/taste-skill))**
>     - **AI에게 감각적인 아트 디렉션과 디자인 안목을 주입하는 스킬입니다.** _(영상 설명란 안내처럼 자막에는 '페이스트'로 표기되었으나 정확한 이름은 `taste`입니다.)_
>     - 흔한 AI 템플릿 느낌을 없애기 위해 정선된 레이아웃, 타이포그래피, 실제 사진 및 아이콘을 조합하고 헤드리스 브라우저로 화면 깨짐이나 여백 불균형까지 스스로 검수합니다. 또한 특정 웹사이트 URL의 디자인 토큰과 설계 의도를 역분석해 내 프로젝트에 적용하는 기능도 활용됩니다. \[[1](https://github.com/leonxlnx/taste-skill), [2](https://github.com/senlindesign/taste-skill)\]
> - **아키파이 ([tt-a1i/archify](https://github.com/tt-a1i/archify))**
>     - **아이디어, 기획서, 또는 코드베이스를 인터랙티브 시스템 다이어그램으로 변환해 주는 스킬입니다.**
>     - 단순한 정적 그림이 아니라 브라우저에서 바로 열어 노드를 클릭하고 경로를 탐색할 수 있는 **단독 HTML 파일** 형태로 결과물을 생성합니다. 아키텍처, 워크플로, 시퀀스, 데이터 흐름, ERD 등 10여 가지 유형의 다이어그램을 지원하며 레이아웃 검증 기능까지 내장되어 있습니다. \[[1](https://github.com/tt-a1i/archify), [2](https://discuss.pytorch.kr/t/archify/11536)\]
> - **임페커블 ([pbakaus/impeccable](https://github.com/pbakaus/impeccable))**
>     - **프론트엔드 디자인의 완성도를 다듬고 감사(Audit)하는 디자인 어휘집이자 툴킷입니다.**
>     - `/polish`(다듬기), `/critique`(비평), `/audit`(감사), `/bolder`(더 과감하게), `/quieter`(더 차분하게), `/animate`(애니메이션 추가) 등 20여 개의 직관적인 명령어를 통해 기존 화면의 시각적 결함을 잡아내고 세련되게 고도화합니다. \[[1](https://github.com/pbakaus/impeccable), [2](https://github.com/pbakaus/impeccable/blob/main/.claude/skills/impeccable/SKILL.md)\]
> - **PPT 마스터 ([hugohe3/ppt-master](https://github.com/hugohe3/ppt-master))**
>     - **프레젠테이션 기획부터 슬라이드 생성까지 지원하는 발표 자료 전용 스킬입니다.**
>     - 문서나 원고 내용을 구조화된 슬라이드 구성으로 변환해 주며, 비개발자도 클로드를 통해 일관된 레이아웃과 가독성을 갖춘 프레젠테이션 초안을 빠르게 제작할 수 있도록 돕습니다. \[[1](https://github.com/hugohe3/ppt-master/blob/main/CLAUDE.md)\]
> - **다이어그램 디자인 ([cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design))**
>     - **브랜드 톤앤매너에 맞춘 에디토리얼(잡지·출판물 스타일) 다이어그램을 그려주는 스킬입니다.**
>     - 아키텍처나 순서도 같은 기술 도표뿐만 아니라 벤다이어그램, 퍼널, 사분면, 산키(Sankey) 차트, 피쉬본 등 40여 가지 시각 도표를 지원합니다. 웹사이트나 브랜드의 배경색, 텍스트 색상, 폰트를 자동으로 추출해 시각적 일관성을 유지해 주는 것이 특징입니다. \[[1](https://github.com/cathrynlavery/diagram-design), [2](https://discuss.pytorch.kr/t/archify/11536)\]
> 
> 이 중에서 **실제로 적용해 보고 싶은 작업 유형**(예: 웹/대시보드 UI 구축, 아키텍처 및 데이터 흐름 시각화, PPT 제작)을 알려주시면, 가장 잘 맞는 스킬의 **설치 및 실행 명령어**를 바로 정리해 드릴 수 있습니다.

<br>

<br>

### unslop 스킬 - 웹 화면에서 ai 티 없애기

### \[메모\] unslop 스킬 요약

- **개요**
    - AI 코딩 환경(Claude Code, Codex 등)에서 생성된 화면의 **'AI 티' 나는 UI 디자인을 진단하고 다듬어 주는 스킬/플러그인**
    - 참고 영상: [클로드 디자인 필수 플러그인 5개](http://www.youtube.com/watch?v=3o-v9n9TAPw)
- **잡아내는 흔한 'AI 티' 요소**
    - 보라색 그라데이션, 과한 빛/글로우 효과
    - 이모지 라벨 남발, 획일적인 카드 세트 배치
    - 과장된 문구, 들쭉날쭉한 간격·여백
- **작동 흐름(4단계)**
    1. **진단**: 화면에서 AI 흔적과 어색한 요소·위치 파악
    2. **방향 제안**: 제품 성격과 어울리는 분위기·방향 제시 및 확인
    3. **9단계 순차 수정**:
        - `간격` → `색상` → `아이콘` → `문구` → `글꼴` → `배치` → `세부 요소` → `시각 자료` → `모션`
    4. **검증 및 정리**: 수정 후 화면을 초기 진단과 대조하고 변경 내역 요약
- **설치 및 실행 방법**
    - **설치**: `claude plugin install unslop --marketplace heydamir/unslop` (또는 `.claude/skills/`, `.agents/skills/` 경로 배치 후 새 세션 / `/reload-plugins`)
    - **실행**: `/unslop` (충돌 시 `/unslop:unslop`, Codex는 `$unslop`) + 수정 대상/요청 사항 입력
    - **입력**: 기존 프로젝트 코드, 공개 URL(로컬 사본 기준 검토·수정안), 스크린샷(정적 HTML 재구성 등)
- **주의사항**
    - 도구 자체는 무료(CC BY 4.0)이나 진단·수정 과정에서 **AI 사용량(토큰) 소모**
    - 기존 디자인 토큰·컴포넌트 규칙이 있다면 **새 규칙 임의 생성 대신 기존 체계 유지** 지시 권장
    - 색상 대비, 반응형(모바일), 접근성 및 실제 동작은 **최종 화면에서 직접 확인** 필요

원하시면 위 내용을 바탕으로 **실제 프로젝트에 바로 붙여 쓸 수 있는 `/unslop` 실행 프롬프트 템플릿**도 만들어 드릴 수 있습니다. `<ElicitationsGroup message="필요한 내용을 선택해 보세요:"> <Elicitation label="실행 프롬프트 템플릿 만들기" query="메모용 unslop 요약에 이어서 바로 복사해 쓸 수 있는 /unslop 실행 프롬프트 템플릿을 만들어 줘."/> <Elicitation label="기존 디자인 시스템 유지 프롬프트 보기" query="기존 디자인 토큰과 스타일 규칙을 깨뜨리지 않고 unslop을 실행할 때 쓰는 프롬프트 예시를 알려줘."/> </ElicitationsGroup>`

<br>

<br>

### 홈 마크 스킬 - 웹 다자인 초기에 AI 흔적 없이 디자인 하도록 구현

<br>

메모장에 그대로 복사해 붙여넣기 좋게 [Hallmark](https://github.com/nutlope/hallmark) 핵심 내용을 요약 정리했습니다. (참고 영상: [클로드 디자인 필수 플러그인 5개](http://www.youtube.com/watch?v=3o-v9n9TAPw))

<br>

### \[메모\] Hallmark(홀마크) 스킬 요약

- **개요**
    - AI 코딩 도구([Claude Code](https://github.com/nutlope/hallmark), Codex, Cursor 등)로 웹 화면을 만들 때 특유의 **'AI 슬롭(대충 만든 티)'을 줄이고 목적에 맞게 설계·재구성**하도록 돕는 디자인 스킬
    - 공식 사이트: [usehallmark.com](https://www.usehallmark.com/)
- **핵심 특징**
    - **테마·소재 기반 구성**: 고정 템플릿 복붙 대신 테마(질감·색상·타이포그래피·표면 규칙)와 페이지 역할에 맞춰 레이아웃 설계
    - **사실 기반 구성**: 필요한 자료를 묻고 확인하며, 임의 허위 문구·수치 삽입 억제
    - **자동 점검·검토**: 대비, 포커스, 모션 축소, 모바일 레이아웃 깨짐 등 기본 품질 검사(`sloplint` 등) 및 검토 단계 지원
    - **재설계·점검 명령**: 기존 내용·동작 연결을 유지하며 스타일·구조를 바꾸는 재설계(`/hallmark redesign`)나 점검(`/hallmark audit`) 활용 가능
- **주요 대상 및 한계**
    - **주 활용**: 웹 화면(랜딩 페이지, 웹 서비스·대시보드 등) 제작 및 리디자인
    - **앱 UI 참고**: 웹 기반 앱·좁은 화면 레이아웃 점검에는 일부 유용하나, 네이티브 앱 플랫폼 규칙이나 복잡한 상태·인터랙션 설계는 별도 진행 필요
- **설치 및 실행 방법**
    - **설치**: `npx skills add nutlope/hallmark -g`
    - **실행**: `/hallmark` 명령 또는 새 페이지 제작·재설계 요청과 함께 호출
- **주의사항**
    - 브라우저 렌더링 점검 기능 활용 시 관련 브라우저/자동화 패키지 환경 필요
    - 기존 디자인 시스템이나 사내 스타일 규약이 있다면 충돌 여부를 함께 확인

앞서 정리해 둔 **unslop 메모**와 함께 두면, 새 화면/리디자인 설계(Hallmark)와 **기존 화면의 AI 흔적 순차 교정(unslop)** 기준을 한눈에 비교해 쓰실 수 있습니다. `<ElicitationsGroup message="이어서 필요한 내용을 골라 보세요:"> <Elicitation label="웹 앱·네이티브 앱 활용 차이 더 보기" query="웹 기반 앱과 네이티브 앱 UI 작업에서 Hallmark와 unslop을 어떻게 다르게 쓰면 좋은지 자세히 알려줘."/> <Elicitation label="실전 프롬프트 예시 받기" query="Hallmark와 unslop을 실제 웹 화면 작업에 바로 적용할 수 있는 프롬프트 예시를 알려줘."/> </ElicitationsGroup>`

<br>

<br>

### Computer use 

\==================================================  
\[Computer Use (컴퓨터 사용) 핵심 요약 및 활용 가이드\]  
\==================================================  
<br>
1\. 기능 요약  
\- 개념: AI가 컴퓨터 화면을 직접 보고(스크린샷 인식), 사람처럼 마우스 클릭·스크롤·키보드 타이핑을 수행하는 에이전트 스킬.  
\- 핵심 장점: 별도의 API 연동이나 코딩 없이도 화면에 보이는 모든 프로그램, 웹사이트, 사내 시스템(레거시 툴)을 조작할 수 있음.  
\- 동작 원리: 화면 캡처 → AI 상황 판단 및 좌표 계산 → 마우스/키보드 실행 → 결과 확인 반복.  
<br>
<br>
2\. 설치 및 활성화 방법 (주요 데스크톱 앱 기준)  
<br>
\[A. ChatGPT 데스크톱 앱\]  
1) ChatGPT 공식 사이트에서 macOS 또는 Windows용 데스크톱 앱 설치 및 로그인.  
2) 앱 설정(Settings) > \[Computer use\] 메뉴로 이동하여 기능 활성화.  
3) OS 시스템 권한 허용: 화면 기록(Screen Recording) 및 손쉬운 사용(Accessibility) 권한 승인.  
4) 사용법: Work 또는 Codex 채팅창에서 '@Computer' 또는 '@앱이름'을 멘션하여 작업 지시.  
<br>
\[B. Claude 데스크톱 앱\]  
1) claude.com/download 에서 운영체제에 맞는 Claude Desktop 설치 및 로그인.  
2) 앱 설정(Settings) > \[General\] 메뉴에서 'Browser use'와 'Computer use' 토글 켜기.  
3) OS 권한 요청 팝업이 뜨면 화면 기록 및 접근성 권한 허용.  
4) 사용법: 앱 내 'Cowork' 또는 'Claude Code' 탭에서 새 세션을 열고 작업 지시.  
<br>
<br>
3\. 바로 써먹는 예시 프롬프트  
<br>
\[워밍업 / 권한 테스트용\]  
\- "계산기 앱을 열어서 125 \* 48을 계산해 줘."  
\- "메모장을 새로 열고 오늘 날짜와 '회의 준비, 메일 회신' 두 줄을 적은 뒤 바탕화면에 저장해 줘."  
<br>
\[웹 브라우저 조사 및 수집\]  
\- "브라우저를 열고 '2026년 AI 트렌드'를 검색한 뒤, 상위 3개 기사의 제목과 핵심 요약을 정리해 줘."  
\- "쇼핑몰 사이트에 접속해서 '무선 기계식 키보드'를 검색하고, 리뷰 많은 순으로 정렬해서 상위 5개 가격을 비교해 줘."  
<br>
\[문서 및 파일 정리 자동화\]  
\- "다운로드 폴더에 있는 파일들을 확인해서 PDF는 '문서' 폴더로, 이미지 파일은 '사진' 폴더로 각각 옮겨 줘."  
\- "현재 열려 있는 엑셀 시트의 빈칸을 확인하고, '합계' 열에 수식을 입력해 줘."  
<br>
<br>
4\. 안전하게 사용하는 팁  
\- 결제, 메일 발송, 중요 파일 삭제 등 되돌릴 수 없는 작업은 반드시 실행 전 승인(수동 모드)을 거치도록 설정할 것.  
\- AI가 작업하는 동안 마우스나 키보드를 동시에 조작하면 오작동할 수 있으므로 잠시 대기할 것.  
\==================================================  

<br>

<br>