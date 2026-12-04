# 니니즈SEO — 소개·포트폴리오 원페이지

홈페이지 SEO·GEO(AI 검색)·CRO(전환) 진단 서비스 **니니즈SEO**의 공식 소개 페이지입니다.

- 사이트: https://cheuah.github.io/ninizseo/
- 크몽: https://kmong.com/@니니즈SEO
- 문의: social4841@gmail.com

## 이 페이지가 보여주는 것

- 진단하는 7개 영역 (크롤링·색인 / 온페이지 / 구조화 데이터 / 성능 / AI 검색 / 전환 / 카피)
- 세 상품과 패키지 가격 (검색 진단·전환 카피·경쟁사 비교)
- 익명 처리한 사례 3건 (병원·제약 / 법무 / 제조·B2B)
- 자주 묻는 질문과 문의 경로

## 구조

```
index.html        단일 파일 (CSS 내장, JS 없음)
robots.txt        크롤러 정책 (AI 검색 크롤러 허용 명시)
sitemap.xml       사이트맵 (URL 1개)
llms.txt          AI 검색용 요약 (서비스·가격·사례·연락)
assets/           로고, 사례 표지 3장, OG 카드, Pretendard 서브셋(woff2), 숏폼 영상·포스터
.nojekyll         GitHub Pages에서 Jekyll 처리 생략
```

## SEO·GEO 구현 메모

- `<title>`, `<meta name="description">`, Open Graph / Twitter 카드, canonical
- JSON-LD: `ProfessionalService`(서비스·가격·연락·활동 지역) + `FAQPage`(8문항)
- 시맨틱 `h1`~`h3`, `details` 기반 FAQ(JS 없이 동작)
- 폰트는 실제 사용 글자만 서브셋한 woff2 3종(합계 약 136KB), 이미지는 webp

## 배포

GitHub Pages, `main` 브랜치 루트. 별도 빌드 과정 없음 — 파일을 그대로 올리면 됩니다.
