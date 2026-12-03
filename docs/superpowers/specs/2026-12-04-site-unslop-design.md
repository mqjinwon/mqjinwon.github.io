# Site unslop redesign (fuller scope)

Date: 2026-12-04. Branch: `unslop-redesign`.
Philosophy source: https://github.com/heydamir/unslop (CC BY 4.0, Damir Sokolovsky).

## Intent

- 사이트는 이미 대부분 디자인되어 있다(light slop). 목표는 UI 일관성과 인상 개선이다.
- 사용자는 범위 2(fuller)를 골랐다. nav, type, profile 배치까지 바꾼다.
- 내용(copy, data)도 함께 리뷰하고 고친다.

## Direction

- Product: 사족보행 로봇 자율주행 연구자 김진원의 학술 홈페이지. 채용 담당자와 공동연구자가 논문과 이력을 훑는다.
- Character: exact, field-tested, quiet.
- World: 논문 지면과 실험 로그. 흰 종이 위의 네이비 잉크.
- Moments: 논문/프로젝트 썸네일. 색은 썸네일만 가진다.
- Signature: 날짜와 venue를 mono tabular 숫자로 한 열에 맞춘다.

## Goals / non-goals / anti-goals

- Goals: 텍스트 3단계, 4px spacing, radius 3단계, weight 400-600, 한 개 accent(navy #111535), 모바일 줄바꿈 수정, focus ring.
- Non-goals: 새 섹션, 새 기능, 다크 모드, JS 프레임워크.
- Anti-goals: glass, grain, gradient, glow, hover로 떠오르는 카드. 섹션 순서 변경.

## Approaches

1. Polish: 현재 nav와 레이아웃 유지, audit 항목만 수정. 인상 유지.
2. Fuller (선택): 1 + 흰 nav, IBM Plex 폰트, 좌측 정렬 profile. 첫인상이 바뀌고 웹폰트 로딩이 추가된다.

## Design (builder calls marked "call")

### Tokens (`_variables.scss`)

- Text: primary #171a2b, secondary #4b5565, muted #6b7487 (call: ink ramp from unslop tokens).
- Surface: page #ffffff, raised #f4f5f8, hairline rgba(23,26,43,0.08).
- Accent: navy #111535. Active filter, link underline, focus ring only.
- Venue red #c92a2a 삭제. venue는 mono secondary.
- Type: IBM Plex Sans + IBM Plex Sans KR (interface), IBM Plex Mono (date, venue, meta). Google Fonts, 400/500/600, `display=swap` (call).
- Sizes: 12, 13, 14, 15, 16, 20, 32. Weights 400/500, 600 only for own-name emphasis.
- Radius: 6 (small button, filter), 8 (thumb), 12 (card, video).
- Motion: `cubic-bezier(0.22, 1, 0.36, 1)`, 150ms, color/border/background only.
- Korean: `word-break: keep-all`.

### Layout

- Nav: white, sticky, 1px hairline bottom, 56 tall. Name 16/500. Links 14 secondary. Mobile: two rows (name, then links) (call: no JS menu).
- Profile: photo 128 circle with hairline ring, no shadow, text left of it. Bio aligned to the same left edge. Email becomes a `mailto:` link.
- Section title: 20/500 primary, 1px hairline under it. Section gap 64.
- News, Awards: one mono date column, width 64.
- Publications: thumb 144x96 (mobile 96x64), title 16/500, authors 14 secondary, venue 13 mono. Link buttons 28 tall, radius 6, hairline, used the same on detail pages (fix: `.pub-links` moves out of `.pub-item`).
- Projects: card radius 12, hairline, no shadow. Hover changes border color only.
- Footer (new, tiny): `© {year} Jinwon Kim · Privacy`, muted 13.
- Inline links: always underlined with a 30% accent hairline. Hover makes the line solid.

### Content changes

- Remove the Google-tool paragraph from the homepage. The privacy link moves to the footer (see open question 2).
- Bio: remove italic, keep bold on 4 key terms, replace em dashes.
- News: remove 🎉. Use one pattern, `<what> at <where>: <work>.` with a colon, not an em dash. "V60" -> "Vision 60" (matches Awards).
- Awards: title is the award or patent name, meta is `org · detail`. No em dash. Patent number in meta.
- Publications: "S. Yoon" -> "Sung-Eui Yoon" (call). Add "* Corresponding author" under the list (call). Remove the `?si=` tracking param from the ICCAS 2025 video URL.
- Projects: "Methods" -> "Method" for one heading style. Remove em dash in Decorate Face description.
- `_config.yml` `url` -> `https://mqjinwon.com` (GitHub Pages CNAME is mqjinwon.com). Blog link -> `/blogs/`, same tab (call).
- `docs/` added to `exclude`.

## Resolved questions

1. 드론봇챌린지 2024 paper: both venues are true. The pub keeps venue 드론봇챌린지 2024. The poster award at 국방로봇학회 stays in News and Awards.
2. Homepage privacy link: not required unless the Google OAuth app is in (or will go through) verification. Default: keep one muted `Privacy` word in the footer. The `/privacy/` page stays.

## Left to the builder

- Exact spacing values inside the scale, thumb crop, font subset.

## Later (not in this change)

- No project page exists for 2023+ KRM work (ATBT etc.). Add one when ready.
