# CELLESTIAL 디지털 마케팅 대시보드 (내부용)

`main` 브랜치의 홍보 사이트와 별도로 배포하는 정적 대시보드입니다. 빌드 없이 `index.html`을 그대로 서빙합니다.

- 데이터: `index.html`에 들어 있는 **샘플 데이터**(8주 × 5채널). 실제 방문·주문 기록이 아닙니다.
- 실데이터 전환: 사이트에 Vercel Web Analytics와 이벤트 추적(add_to_cart, checkout_start, pay_method_select 등)을 붙인 뒤 데이터 부분을 교체합니다.
- d3 v7.8.5를 `d3.min.js`로 함께 배포합니다 (ISC 라이선스).
