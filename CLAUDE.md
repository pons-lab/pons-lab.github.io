# PONS Lab 홈페이지 프로젝트

연세대학교 미래캠퍼스 의공학부 **PONS Lab — Physiological & On-body Neural Systems Lab** (PI: Hodam Kim 조교수)의 연구실 홈페이지. 기존 Google Sites(https://sites.google.com/view/npstlab)를 대체하는 리뉴얼 프로젝트다.

- **국문 명칭**: 뇌·신체·기계 인터페이스 연구실. 영문 직역이 아니라 같은 철학(뇌+몸+잇기)을 담은 별도 명칭.
- **병기 원칙 (중요)**: 국문명은 항상 "뇌·신체·기계 인터페이스 연구실(PONS Lab)"처럼 영문 약칭을 병기한다. /ko/ 의 사이트 제목·푸터·소개문 전부.
- **태그라인**: "Connecting brain, body, and technology" (2026-11-23 "Bridging" 에서 바꿈) — 히어로와 메타 설명에 사용.
- **다리(bridge) 비유는 어떤 문구에도 쓰지 않는다** (2026-11 사용자 결정).
- **Why PONS? 스토리·P·O·N·S 4칸 문구**는 정해진 문구를 그대로 쓴다. 값은 `src/data/site.yaml`, 원문은 `docs\brand-copy.md`.
- **주의**: 옛 이름(NeuroPhysio Systems & Technology Lab, NPST Lab)은 모두 PONS Lab 으로 바꾼다.

## 사용자에 대해

- GitHub·웹 개발 경험이 거의 없다. Git/GitHub 조작(커밋·푸시·저장소·배포)은 네가 직접 하고, 전문 용어는 짧게 풀어 설명한다.
- 대화는 한국어로 한다.
- 되돌리기 어려운 작업(저장소 삭제, 강제 푸시, DNS 변경 등)은 실행 전에 반드시 확인받는다.

## 기술 스택 (확정)

- **Astro** 정적 사이트, TypeScript 최소화, React 등 없이 순수 Astro 컴포넌트 우선
- **배포**: GitHub Pages + GitHub Actions (push 시 자동 배포)
- **주소**: 저장소 `<계정명>.github.io` → base path 없음. 학교 서브도메인(예: ponslab.yonsei.ac.kr) 연결 예정이므로 base path 없는 구조 유지.
- **다국어**: 영문 기본(`/`), 한국어 `/ko/`. Astro 공식 i18n 라우팅. UI 문자열은 딕셔너리 파일, 데이터는 언어 공통 한 곳.

## 콘텐츠 관리 원칙 (중요)

논문·멤버·뉴스·강의는 코드가 아니라 **데이터 파일**로 관리한다:

```
src/data/site.yaml           # 연구실명·태그라인·주소·연락처 (이름 변경 시 이 파일만 수정)
src/data/publications.yaml   # 논문 (연도, 저자, 저널, DOI, 태그: first/corresponding/member)
src/data/members.yaml        # PI·멤버·알럼나이
src/data/lectures.yaml       # 학기별 강의
src/content/news/*.md        # 뉴스 (파일 1개 = 글 1개)
```

- 연구실명·태그라인·연락처는 반드시 site.yaml 에서만 참조 (하드코딩 금지)
- 논문 저자 표기: 1저자 `1`, 교신저자 `*`, 랩 멤버 강조. 연도별 역순 그룹핑, DOI 링크 포함

## 사이트 구조

`/` Home · `/research` · `/people` · `/publications` · `/lectures` · `/news` · `/gallery` · `/contact` · 동일 구조의 `/ko/…`

- **뉴스는 글 목록**(날짜·태그·제목·요약·첨부문서). 카드가 아니라 리스트.
- **갤러리는 행사별 카드**(대표 사진·제목·날짜·장수) → 라이트박스로 넘겨 봄.
- 회식·생일 같은 일상은 갤러리에만. 뉴스는 공지·수상·과제·연구실 이력만.

## 디자인 (기준 = 현재 사이트 코드)

자세한 토큰 값·공통 클래스·메인 섹션 순서·헤더는 `docs\design-spec.md`. 토큰은 `src/styles/global.css` `:root` 에 있고 새 화면은 그것을 재사용한다.

- **톤**: 라이트 아카데믹, 다크모드 없음. 강조색은 `--accent` 계열 파랑만(청록 등 금지).
- **AI 티 금지**: radial-gradient 번짐·글로우, 모든 제목 위 대문자 kicker, 01/02/03 번호 카드, 깜빡이는 점, 호버 떠오르기, 스톡 이미지 금지. 구분은 2px 잉크 선과 가는 라인. 그림은 연구실 논문 그림만.
- **글꼴**: 영문·국문, 제목·본문 모두 Pretendard 하나. 세리프 없음. 한국어 본문 `word-break: keep-all`.
- **글자 크기는 `global.css` 스케일(`--text-3xs`~`--text-3xl`, `--text-h1/h2/h3/...`)에서만 고른다.** 새 `font-size` 값을 만들지 않는다(404 숫자·P·O·N·S 머리글자만 예외).
- **서브 페이지**: `PageHero`(h1 + lead, kicker 없음)로 시작, 흰 섹션과 `--tint` 밴드를 번갈아.
- **모션**: 절제(히어로 파형 그리기 정도). 반복 애니메이션·호버 떠오르기 금지. 새 애니메이션은 `prefers-reduced-motion` 처리 필수.
- 신뢰 지표(숫자 통계) 스트립은 넣지 않는다 (사용자 결정).
- 반응형 필수(모바일 우선). 이미지는 `astro:assets` `<Image>`, Lighthouse 90점 이상 목표.

## SEO

- noindex 금지. sitemap, robots.txt, 페이지별 title/description, Open Graph 필수
- 구조화 데이터(JSON-LD, Person/Organization)

## 콘텐츠 출처·연락처

- 기존 Google Sites 콘텐츠(Home, People, Research, Publications, Lecture, Board, Contact)를 이전, 연구실명만 PONS Lab 으로.
- **실험실** 산학관 204호(+82-33-760-2859), **교수 연구실** 백운관 201호(+82-33-760-2490). Contact 는 둘 다(지도는 산학관), 푸터와 CV 는 교수 연구실 기준.

## 작업 방식

- 단계가 끝날 때마다 로컬 미리보기로 확인시킨다. 의미 있는 변경마다 영어로 간결하게 커밋. 배포 후 실제 URL 을 알린다.
- 작업 시작 전 `git pull` 로 편집 화면(Pages CMS)에서 들어온 커밋을 먼저 받는다.

### 콘텐츠 업데이트 요청 처리 (중요)

뉴스·멤버·논문·강의·갤러리 요청은 짧거나 모호해도 **되묻지 말고 저장소를 먼저 확인**한다.

1. **한 줄로 요약해 보여준다.** ("publications.yaml 에 논문 1편 추가 → 논문 페이지·CV·PDF 반영")
2. 사용자가 확인하면 **수정 → `npm run qa` → 커밋 → 푸시 → 배포까지 한 번에** 진행한다.
3. 배포가 끝나면 실제 URL 과 반영된 곳을 알린다.

"추측 금지" 항목이 빠져 있으면 **그 부분만** 묻고 나머지는 진행한다.

### 추측 금지, 확인 필수 (중요)

**공개 사이트에 올라가는 사실 정보는 요청에 없으면 지어내지 말고 묻는다.** 물어볼 것:

1. **사람 이름의 영문 표기** — 본인이 논문·여권에 쓰는 것이 정답
2. **날짜·기간** — 합류·졸업 시기, 과제 기간, 임기
3. **과제의 역할 구분** — 연구책임자(PI)인지 참여 연구자인지
4. **논문 서지 정보** — DOI, 저널명, 권·호·페이지, IF·분위. **기억으로 채우지 않고** 사용자가 준 출처에서만 옮긴다
5. **기관·학회·과제의 공식 영문 명칭** — 임의 번역 금지, 필요하면 공식 자료 확인
6. **삭제인지 이동인지** — 멤버 삭제 vs 알럼나이로 이동 등
7. **개인정보·수치를 공개할지** — 연락처, 수상 상세, 통계 숫자

묻지 않고 진행: 문구 다듬기·번역 톤·제목 문장화, 표시 방식, 디자인·컴포넌트 구조·파일 배치·필드 이름, 작업 순서.
저장소 데이터·공식 문서로 알 수 있는 사실은 묻기 전에 먼저 확인한다.

### 멤버 온보딩·오프보딩 (중요)

멤버가 들고 날 때 **구글 드라이브 Lab meeting 폴더**도 함께 챙긴다. 폴더 이름은 `members.yaml` `name_en` 풀네임 그대로, 떠나면 `Lab meeting/Alumni/` 로 **옮기고 절대 삭제하지 않는다**. 드라이브 경로는 `local.paths.json`. 단계·경로 찾기는 `docs\content-workflow.md`.

### 뉴스 문구 (중요)

제목은 헤드라인이 아니라 **따뜻한 톤의 문장**. 이모지 금지, 날짜·태그를 제목에 다시 쓰지 않음, 과제는 1건 1항목 + 끝에 `(Principal investigator)` / `(Participating researcher)`. 유형별 틀·태그 목록은 `docs\content-workflow.md`.

### 고유명사 줄바꿈 (중요)

주소·기관명·연구실명은 의미 단위로 나누고 단위 안에서 줄바꿈하지 않는다(`site.yaml` `contact.address.lines_*`, `text.js` `keepTogether()`). 자세한 것은 `docs\content-workflow.md`.

### UI 를 고친 뒤에는 (중요)

UI·레이아웃을 바꿨으면 **반드시 `npm run qa` 를 통과시키고 `qa/` 스크린샷을 직접 열어 본 뒤 커밋**한다.

- 검사: 요소 겹침 · 텍스트 넘침 · 가로 스크롤 · 깨진 내부 링크 · 콘솔 에러. 1280·820·390 세 폭.
- 같은 검사가 GitHub Actions 에서도 돌아, 실패하면 배포되지 않는다. 보기 좋은지는 스크린샷으로 판단.

### 편집 화면(Pages CMS)과 자동 검사 (중요)

사용자는 https://app.pagescms.org 에서 데이터 파일을 고친다. **데이터 파일에 새 칸(key)을 만들면 `.pages.yml` 에도 같은 커밋에서 추가한다.** 자동 정리(`scripts/content-check.mjs --fix`)는 형식만 고치고 사실 정보는 바꾸지 않는다. 자세한 것은 `docs\content-workflow.md`.

### 문서 갱신 (중요)

**워크플로·데이터 구조·명령어가 바뀌면 `README.md` 를 같은 커밋에서 갱신한다.**

### 원재료 파일 다루기 (중요)

사용자가 넣은 엑셀·docx·원본 이미지·PDF 는 **절대 git 에 커밋하지 않는다**(커밋 전 `git status` 확인). 반영이 끝나면 원본과 대조하고 **사용자에게 알린 뒤** 지운다. 다시 쓸 원본은 `_originals/`(gitignore). 자세한 것은 `docs\content-workflow.md`.
