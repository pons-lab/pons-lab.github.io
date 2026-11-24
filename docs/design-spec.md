# 디자인 스펙 (자세히)

CLAUDE.md 에서 옮김 (D-20261124-06). 핵심 규칙은 CLAUDE.md 에 남아 있고, 여기는 토큰 값·클래스 목록·섹션 순서다.

**디자인 기준은 `src/` 안의 실제 코드다.** 토큰(색상·글꼴·간격·그림자)과 공통 클래스는 전부
`src/styles/global.css` 의 `:root` 와 유틸리티 클래스에 있고, 섹션별 세부 스타일은 각 `.astro`
컴포넌트의 `<style>` 블록에 있다. 새 화면을 만들 때는 아래 토큰과 공통 클래스를 재사용한다.

> 초기 시안 `design-reference.html` 은 역할이 끝나 저장소에서 삭제했다.
> 필요하면 git 이력(`git show 29e9b7d:design-reference.html`)에서 꺼내볼 수 있다.

- **톤**: 라이트 아카데믹 — 밝은 배경, 학술적 신뢰감 + 현대적 미니멀. 다크모드 없음.
- **색상 토큰** (`global.css` `:root`): 잉크 `--ink #0e1525`, 본문 `--body #44536e`,
  뮤트 `--muted #5f6d86`, 포인트 `--accent #2153c4`, 진한 포인트 `--accent-deep #17408f`,
  포인트 배경 `--accent-soft #e8eefc`, 페이지 `--page #ffffff`, 카드 `--card #ffffff`,
  라인 `--line #e3e9f2`, 밴드 배경 `--tint #f3f5f9` (섹션 교차용). 청록 등 다른 강조색은 쓰지 않는다.
- **AI 티 금지 (2026-11 리디자인)**: 배경 번짐(radial-gradient)·글로우, 모든 제목 위의 대문자 트래킹
  라벨(kicker), 01/02/03 번호 카드, 깜빡이는 점, 호버 시 떠오르기, 스톡 이미지를 쓰지 않는다.
  구분은 카드 테두리보다 굵은 잉크 선(2px)과 가는 라인으로 한다. 그림은 연구실 논문 그림만 쓴다.
- **타이포**: **영문·국문, 제목·본문 모두 Pretendard 하나**로 통일한다(npm `pretendard` 패키지의
  가변 동적 서브셋을 `BaseLayout.astro` 에서 불러온다. `--font-display` 는 `--font-sans` 별칭).
  세리프는 쓰지 않는다. 굵기와 자간으로 위계를 만든다. 한국어 본문은 `word-break: keep-all`.
- **글자 크기는 반드시 `global.css` `:root` 의 스케일에서 고른다** — 고정 크기
  `--text-3xs`(0.7rem) ~ `--text-3xl`(1.35rem) 10단계와, 화면 폭에 따라 늘어나는
  `--text-h1/h2/h3/--text-block-title/--text-lead`. **새 `font-size: 0.885rem` 같은
  값을 만들지 않는다.** 0.1px 차이는 보이지 않으면서 같은 성격의 요소가 화면마다
  어긋나게 만든다. 한 컴포넌트에서만 쓰는 장식용 큰 글자(404 숫자, P·O·N·S 머리글자)는
  예외로 그 컴포넌트에 둔다.
- **레이아웃 토큰**: `--container 1200px`, `--container-narrow 880px`, `--radius 14px`,
  `--radius-lg 22px`, `--section-y clamp(4rem, 8vw, 7rem)`, 그림자 `--shadow-sm/--shadow-md`.
- **공통 클래스**: `.container` / `.section` / `.section-tight` / `.card` `.card-hover` /
  `.btn`(`-primary` 잉크색 채움 `-ghost` 잉크 테두리 `-light` `-outline-light`, 알약형) /
  `.kicker`(작은 회색 소제목 라벨. 대문자·앞 선 없음, 꼭 필요할 때만) / `.lead` / `.tag` `.tag-quiet` / `.link-arrow`(호버 시 화살표 이동) /
  `.band-dark` / `.grid` `.grid-2~4` / `.mono-num`.
- **메인 페이지 섹션 순서 (현행)**: ① 히어로(아주 큰 태그라인 h1 → 굵은 잉크 선 → 왼쪽 소속 두 줄 +
  소개문 + 버튼 2개, 오른쪽 EEG·ECG·RESP·EMG 4채널 파형 SVG(단색 선, 꾸밈 없음) + 신호 범례) →
  ② 모집 리본(`--tint` 띠, "모집 중"/"Now recruiting" 굵은 글씨) → ③ Research(2단 머리: 제목 + 리드,
  굵은 선 아래 세 연구 축 기둥) → ④ Why PONS? 밴드(스토리 + P·O·N·S 큰 머리글자가 한 선 위에 서는
  4칸, 모바일 2×2) → ⑤ 최근 소식 · 대표 논문 나란히(좁으면 위아래, 논문은 제목·저널·연도만) →
  ⑥ Join 밴드(다크, 제목 "함께할 연구원을 모집합니다"/"Join our lab" + 모집·지원 방법 + 버튼, 두 언어 같은 구조. 제목에 다리 비유를 쓰지 않는다) → ⑦ 푸터(다크).
  Join 밴드 배경 그림(`site.yaml` `join_background`)은 비워 두었다. 논문 그림을 받으면 넣는다.
- **서브 페이지 패턴**: 모두 `PageHero`(h1 + lead, 흰 배경 + 하단 라인, kicker 없음)로 시작하고,
  본문은 흰 배경 섹션과 `--tint` 밴드를 번갈아 쌓는다.
- **헤더**: sticky + 반투명 blur, 좌측 브랜드(로고 마크 + `PONS Lab` + 풀네임), 우측 내비 + EN/KO 토글.
  1040px 이하에서 내비가 햄버거 패널로 접힌다.
- **모션**: 절제해서 쓴다 — 히어로 파형 그려지기 정도. 반복 애니메이션(펄스·신호 이동)과
  호버 떠오르기는 쓰지 않는다. 새 애니메이션을 넣을 때도 `prefers-reduced-motion` 처리를 반드시 포함.
- **참고**: 신뢰 지표(숫자 통계) 스트립은 사용자 결정으로 제외함 — 넣지 말 것
- 반응형 필수(모바일 우선 점검)
- 성능: 이미지는 `astro:assets` 의 `<Image>` 로 최적화, Lighthouse 90점 이상 목표
