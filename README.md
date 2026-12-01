# 생활법률 체크노트

내용증명·소액심판·임금체불·전세 분쟁 절차 정리 — 생활 법률·노무·분쟁 절차 안내 블로그.

- 사이트: https://law.hrhw-lv.com/
- GitHub Pages 주소: https://hrhwabba.github.io/law-blog/ (커스텀 도메인으로 리디렉션됨)
- 정적 사이트: 순수 HTML/CSS (Jekyll 미사용, `.nojekyll` 포함)

## 구조

```
index.html                  홈
posts/index.html            글 목록
posts/*.html                개별 글 (요약·목차·표·체크리스트·FAQ)
about.html                  블로그 소개
privacy.html                개인정보처리방침 (AdSense 정책 대응)
ads.txt                     AdSense 승인 확인용
robots.txt / sitemap.xml    검색엔진 수집
assets/style.css            공통 스타일 (라이트/다크 모드)
assets/favicon.svg          파비콘
```

## 애드센스

- 모든 페이지 `<head>`에 `google-adsense-account` 메타 태그와 `adsbygoogle.js` 스크립트가 들어 있습니다.
- 광고 슬롯은 본문 상단·중단·하단 3곳이며 `data-ad-slot`은 임시 번호입니다.
  AdSense에서 광고 단위를 만든 뒤 실제 슬롯 ID로 바꿔 주세요.
  - 상단 `1111111111`, 중단 `2222222222`, 하단 `3333333333`
- `ads.txt`에 승인된 판매자 정보가 들어 있습니다.

## 도메인 연결 상태

- `CNAME` 파일에 `law.hrhw-lv.com`가 들어 있고, GitHub Pages 커스텀 도메인도 설정되어 있습니다.
- DNS: `law.hrhw-lv.com`의 A 레코드가 GitHub Pages IP(185.199.108.153 ~ .111.153)를 가리킵니다.
- 모든 페이지의 canonical·og:url, `sitemap.xml`, `robots.txt`는 `https://law.hrhw-lv.com/` 기준입니다.
- 저장소 Settings → Pages에서 **Enforce HTTPS**를 켜면 http 접속이 https로 넘어갑니다.

## 글 추가

`posts/`에 HTML 파일을 추가하고 `posts/index.html`·`index.html`·`sitemap.xml`에 링크를 넣습니다.
요약 박스 → 목차 → 본문(표·체크리스트) → FAQ 순서를 유지합니다.

## 주의

이 블로그의 글은 절차 안내이며 법률 자문이 아닙니다. 모든 글 하단에 그 사실을 표시합니다.
