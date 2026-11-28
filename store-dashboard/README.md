# CELLESTIAL 20평 매장 디자인 대시보드

윤곽청천 오프라인 매장 디자인 제안(THE MONOLITH LAB)의 도면 12매, 발표 슬라이드 35장, 공간·예산 지표, 스펙 표를 한 화면에서 보는 정적 대시보드입니다. 빌드 과정이 없습니다.

- `index.html` — 대시보드 (d3는 jsDelivr CDN에서 로드)
- `data/*.csv` — 존 면적, 예산, 집기·조명·사인·마감재, 절감안, 도면·슬라이드 목록
- `assets/` — 도면·슬라이드 이미지
- `files/` — 원본 PPT(.pptx)와 SVG 도면 묶음(.zip)

숫자를 바꾸려면 `data/` 의 CSV만 수정하면 차트와 카드가 함께 갱신됩니다. 예산은 개략 추정치(VAT 별도)입니다.

Vercel: 프로젝트 Root Directory = `store-dashboard`, Framework = Other, Build Command 없음.
