# Night City · 미국 주식판

사이버펌크 스타일 미국 주식 대시보드입니다. AI·반도체, 보험, 제약, 은행·부동산 100개 종목의 시세·거래대금·시가총액·등랫률과 뉴스를 한 화면에 보여 줍니다.

**페이지:** https://ohbb0411-web.github.io/stock-dashboard/

매일 오전 8시(Asia/Seoul, KST) 스냅샷으로 갱신됩니다. 브라우저에서 열면 상단에 **최종 업데이트** 시각이 KST로 크게 표시됩니다.

장중 실시간 시세(5분마다 외부 API 호출)는 넣지 않았습니다. 키 없이, CORS를 허용하는 안정적인 무료 시세 API를 찾지 못했기 때문입니다. 페이지를 열어 둔 상태라면 같은 저장소의 `data/quotes.json`을 5분마다 다시 읽어, 아침 스냅샷이 올라온 뒤에는 새로고침 없이도 반영됩니다.

이 페이지의 숫자는 사실 정리일 뿐 **투자 조언이 아닙니다.**

## 구성

- `index.html` — 대시보드 (스냅샷 데이터가 포함되어 있습니다)
- `data/quotes.json` — 같은 스냅샷 (열린 탭 갱신용)
- `fonts/` — 로컬 글꼴(없어도 Google Fonts로 표시됩니다)
- `.nojekyll` — GitHub Pages가 Jekyll로 파일을 건너뛰지 않게 합니다

업데이트는 데스크 컴퓨터의 `/workspace/trading-desk/stocks-dashboard/publish.sh`가 빌드한 뒤 이 저장소 `main` 루트에 올립니다.
