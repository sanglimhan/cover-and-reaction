# COVER & REACTION — 커버 앤 리액션

전시 〈COVER & REACTION〉 웹사이트입니다.

- 기간: 2026. 11. 29 — 12. 06
- 장소: 금천예술공장 3층 PS333 (서울특별시 금천구 범안로15길 57)
- 참여 작가: 곽인탄, 김신욱, 남수현, 이대희, 최인아, 한상임
- 기획: 신정균

## 구조

```
index.html     사이트 전체 (HTML · CSS · JS 한 파일)
images/        포스터, 지도, 작품 이미지, 전시 전경
_headers       Cloudflare Pages 캐시 설정
```

빌드 과정이 없는 정적 사이트입니다. 페이지 이동은 주소 뒤의 `#about`, `#works`, `#archive`, `#visit` 해시로 처리합니다.

## 내용 수정

- 작가·작품 정보: `index.html` 안의 `const ART={...}` 블록
- 전시 전경 순서와 배치: `const arch=[...]` 블록 (`'w'` 전체 폭, `'h'` 절반, `''` 1/3)
- 이미지를 바꿀 때는 `images/` 폴더에 같은 이름으로 덮어쓰면 됩니다.

## 배포

GitHub 저장소를 Cloudflare Pages에 연결해 두면, `main` 브랜치에 커밋할 때마다 자동으로 다시 배포됩니다.

- Framework preset: None
- Build command: 비워 두기
- Build output directory: 비워 두기 (저장소 루트)
