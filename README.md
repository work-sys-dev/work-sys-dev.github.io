# 픽노트 GEO (PickNo1 GEO) — AI·GEO 정적 사이트

`https://work-sys-dev.github.io` 에 배포할 정적 HTML 사이트입니다. (GitHub Pages user site — 저장소 이름 `work-sys-dev.github.io`)

- 티스토리(`https://pickno1.tistory.com`) basic `robots.txt`가 AI 검색 크롤러를 차단해, AI·GEO 메인 기지로 분리한 사이트입니다.
- 순수 정적 HTML/CSS · JavaScript 없음 · 빌드 도구 불필요(파일을 그대로 올리면 됩니다).
- 가격·스펙은 2026-12-21 / 2026-12-22 조회 기준의 3자 가격 추적 참고값이며, 각 글에 그 기준과 한계를 적어 두었습니다.

## 폴더 구성

```
pickno1-geo-site/
├── .nojekyll                     # GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 서빙
├── README.md                     # 이 문서
├── index.html                    # 홈: 카테고리 필터(실시간 정보/생활가전/겨울가전)·글 카드 16편·대가성 고지·AI 인용 가이드
├── style.css                     # 공용 스타일(반응형, 인쇄 스타일 포함)
├── robots.txt                    # 전면 Allow + 주요 AI 봇 12종 명시 허용 + Sitemap
├── llms.txt                      # AI용 사이트 소개·인용 가이드·카테고리별 글 목록
├── sitemap.xml                   # 홈 + 글 16편 URL·lastmod
├── rss.xml                       # RSS 2.0 피드(최신순 16편)
├── assets/
│   └── images/                   # 글 대표 이미지 10장(1000×1000, downloads/ 원본 복사)
└── posts/
    ├── egg-steamer-compare/index.html
    ├── electric-shaver-compare/index.html
    ├── formula-kettle-compare/index.html
    ├── countertop-dishwasher-compare/index.html
    ├── food-waste-processor-compare/index.html
    ├── folding-foot-bath-compare/index.html
    ├── heating-cushion-vs-mini-mat/index.html
    ├── waffle-maker-compare/index.html
    ├── water-flosser-compare/index.html
    ├── mini-rice-cooker-compare/index.html
    ├── cu-personal-data-leak-2026/index.html        # 실시간 정보 (2026-12-28, 광고·제휴 없음)
    ├── finance-pqc-migration-2026/index.html        # 실시간 정보 (2026-12-28, 광고·제휴 없음)
    ├── boiler-away-mode-heating-bill/index.html     # 실시간 정보 (2026-12-28, 광고·제휴 없음)
    ├── gasoline-price-cap-lifted-2027/index.html    # 실시간 정보 (2027-01-01, 광고·제휴 없음)
    ├── tesla-korea-price-hike-2027/index.html       # 실시간 정보 (2027-01-01, 광고·제휴 없음)
    └── volvo-korea-data-leak-2027/index.html        # 실시간 정보 (2027-01-01, 광고·제휴 없음)
```

각 글 페이지 URL은 `https://work-sys-dev.github.io/posts/{slug}/` 입니다.

| slug | 카테고리 | 티스토리 원문 | 가격·스펙 조회 기준일 |
|---|---|---|---|
| `egg-steamer-compare` | 생활가전 | https://pickno1.tistory.com/88 | 2026-12-22 |
| `electric-shaver-compare` | 생활가전 | https://pickno1.tistory.com/89 | 2026-12-22 |
| `formula-kettle-compare` | 생활가전 | https://pickno1.tistory.com/90 | 2026-12-22 |
| `countertop-dishwasher-compare` | 생활가전 | https://pickno1.tistory.com/91 | 2026-12-22 |
| `food-waste-processor-compare` | 생활가전 | https://pickno1.tistory.com/92 | 2026-12-22 |
| `folding-foot-bath-compare` | 겨울가전 | https://pickno1.tistory.com/73 | 2026-12-21 |
| `heating-cushion-vs-mini-mat` | 겨울가전 | https://pickno1.tistory.com/74 | 2026-12-21 |
| `waffle-maker-compare` | 생활가전 | https://pickno1.tistory.com/75 | 2026-12-21 |
| `water-flosser-compare` | 생활가전 | https://pickno1.tistory.com/76 | 2026-12-21 |
| `mini-rice-cooker-compare` | 생활가전 | https://pickno1.tistory.com/77 | 2026-12-21 |
| `cu-personal-data-leak-2026` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2026-12-28 |
| `finance-pqc-migration-2026` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2026-12-28 |
| `boiler-away-mode-heating-bill` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2026-12-28 |
| `gasoline-price-cap-lifted-2027` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2027-01-01 |
| `tesla-korea-price-hike-2027` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2027-01-01 |
| `volvo-korea-data-leak-2027` | 실시간 정보 (광고·제휴 없음) | — (정적 사이트 단독) | 2027-01-01 |

## 실시간 정보 글 (2026-12-28) 작성 규칙

- 광고·제휴 링크가 없는 순수 정보 글이다: 본문·푸터에 제휴 문구나 구매 링크를 넣지 않는다.
- 카테고리 `실시간 정보`(`badge-trend`·`card-trend`·`filter-trend`·`#trend`)를 사용한다.
- 본문 첫 요소는 `.summary-box`(한눈에 요약), 그 다음 `.toc`, 표(`.table-wrap`), 체크리스트(`ol.checklist`), Q&A, 출처 링크 순서.
- JSON-LD `Article`·`BreadcrumbList`·`FAQPage`의 `articleSection`은 `실시간 정보`, `datePublished`/`dateModified`는 각 글의 기준일(2026-12-28 또는 2027-01-01) KST.
- 사실·수치는 공개 보도·기관 자료 원문 URL로 확인된 것만 적고, 미확인·해석은 본문에서 구분해 표시한다.

## 각 글 페이지에 들어간 것

- 본문 맨 첫 요소 빨간 대가성 문구(색 `#d32f2f` · 18px · 굵게)
- 목차(섹션 앵커) · 스펙 비교표(가로 스크롤 래퍼) · 가격 고지 인용 블록 · Q&A 5문항
- 쿠팡 파트너스 링크 2개(각 글) — `rel="sponsored nofollow noopener"` · `target="_blank"`
- 티스토리 관련 글 링크는 절대 URL(`https://pickno1.tistory.com/{번호}`) 그대로 유지
- `<title>`, `<meta name="description">`(80~155자), `canonical`, Open Graph/Twitter 메타
- JSON-LD: `Article` + `BreadcrumbList` + `FAQPage` (하나의 `@graph`)
- 대표 이미지 1장: `assets/images/` 상대 경로(`../../assets/images/...`)

## 로컬 미리보기

```bash
cd pickno1-geo-site
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

## 처음 배포 (아직 원격 저장소는 만들지 않은 상태)

GitHub 계정 `@work-sys-dev`의 user site 저장소 `work-sys-dev.github.io`(public)에 이 폴더 내용을 올리면 `https://work-sys-dev.github.io/` 로 공개됩니다.

### 방법 A — `gh` CLI

```bash
cd pickno1-geo-site
git init -b main
git add -A
git commit -m "초기 구축: 픽노트 GEO 정적 사이트"
gh auth status                      # 계정이 @work-sys-dev 가 맞는지 확인 (아니면 gh auth switch --user work-sys-dev)
gh repo create work-sys-dev.github.io --public --source=. --remote=origin --push
```

### 방법 B — GitHub 웹

1. https://github.com/new → Repository name에 `work-sys-dev.github.io` 입력, Public 선택 → Create repository
2. 저장소 화면의 "uploading an existing file" 안내에 따라 `pickno1-geo-site` 폴더의 파일 전체를 업로드(폴더 구조 유지)
   또는 로컬에서:
   ```bash
   cd pickno1-geo-site
   git init -b main
   git add -A
   git commit -m "초기 구축: 픽노트 GEO 정적 사이트"
   git remote add origin https://github.com/work-sys-dev/work-sys-dev.github.io.git
   git push -u origin main
   ```

### Pages 설정 확인

- 저장소 → Settings → Pages → Build and deployment
  - Source: **Deploy from a branch**
  - Branch: **main** / **/(root)** → Save
- `work-sys-dev.github.io` 저장소는 user site라서 보통 1~5분 안에 `https://work-sys-dev.github.io/` 에서 공개됩니다.
- `.nojekyll` 파일이 있으므로 Jekyll이 파일을 가공하지 않고 그대로 서빙합니다.

### 배포 후 확인

```bash
curl -sI https://work-sys-dev.github.io/ | head -1
curl -s  https://work-sys-dev.github.io/robots.txt | head -5
curl -sI https://work-sys-dev.github.io/posts/egg-steamer-compare/ | head -1
curl -s  https://work-sys-dev.github.io/sitemap.xml | head -5
curl -s  https://work-sys-dev.github.io/rss.xml | head -5
```

- Google Search Console·Bing 웹마스터 도구·네이버 서치어드바이저에 `https://work-sys-dev.github.io` 사이트를 추가하고 `sitemap.xml`·`rss.xml`을 제출합니다. (Bing은 URL Submission으로 글 URL도 제출 가능)
- 확인할 점: 모든 페이지 HTTP 200, `robots.txt`의 `Allow: /`, AI 봇 12종 항목, 10편 canonical이 `https://work-sys-dev.github.io/posts/{slug}/`인지.

## 업데이트 방법

1. 기존 글을 고칠 때: `posts/{slug}/index.html`의 본문·메타만 수정하고, `sitemap.xml`의 해당 `<lastmod>`를 수정일로 바꿉니다. (필요하면 `rss.xml`의 `<pubDate>`는 그대로 두고 `lastBuildDate`만 갱신)
2. 새 글을 추가할 때:
   - `posts/{새-slug}/index.html` 생성 — 기존 글 HTML의 머리·꼬리(헤더/푸터/JSON-LD/OG)를 복사해 제목·설명·canonical·날짜·이미지·본문을 바꿉니다.
   - 대표 이미지를 `assets/images/`에 복사합니다.
   - `index.html`에 카드 추가(해당 카테고리 섹션), `sitemap.xml`·`rss.xml`·`llms.txt`에 항목 추가.
3. 이 폴더를 만든 생성 스크립트: `handoffs/🌐-ai-geo-정적-사이트-초기-구축/build_site.py`
   검증 스크립트: `handoffs/🌐-ai-geo-정적-사이트-초기-구축/verify_site.py`
4. 변경 사항을 커밋·푸시하면 GitHub Pages가 자동으로 다시 배포합니다.
   ```bash
   git add -A && git commit -m "글 추가: ..." && git push
   ```

## 새 글 작성 체크리스트

- [ ] 본문 맨 첫 요소에 빨간·굵게·18px 대가성 문구(`#d32f2f`) — 쿠팡 파트너스 링크가 있는 글
- [ ] 쿠팡 파트너스 링크에 `rel="sponsored nofollow noopener" target="_blank"`, 티스토리 관련 글 링크는 절대 URL
- [ ] `<title>`, `<meta name="description">`(80~155자, 대가성 문구로 시작하지 않게), `canonical`, OG 메타
- [ ] JSON-LD `Article` + `BreadcrumbList` + `FAQPage`
- [ ] 가격은 조회일·3자 추적 참고값 명시, 단정적 표현(할인 과장 표현 등) 0건
- [ ] 이미지에 `alt`, `width`/`height`, 상대 경로
- [ ] `index.html` 카드 · `sitemap.xml` · `rss.xml` · `llms.txt` 갱신
