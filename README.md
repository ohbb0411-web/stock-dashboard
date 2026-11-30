# Night City · 미국 주식판

사이버펑크 스타일 미국 주식 대시보드입니다. AI·반도체, 보험, 제약, 은행·부동산 100개 종목의 시세·거래대금·시가총액·등락률과 뉴스를 한 화면에 보여 줍니다.

**페이지:** https://ohbb0411-web.github.io/stock-dashboard/

매일 오전 8시(Asia/Seoul, KST) 스냅샷으로 갱신됩니다. 브라우저에서 열면 상단에 **최종 업데이트** 시각이 KST로 크게 표시됩니다.

장중 실시간 시세(5분마다 외부 API 호출)는 넣지 않았습니다. 키 없이, CORS를 허용하는 안정적인 무료 시세 API를 찾지 못했기 때문입니다. 페이지를 열어 둔 상태라면 같은 저장소의 `data/quotes.json`을 5분마다 다시 읽어, 아침 스냅샷이 올라온 뒤에는 새로고침 없이도 반영됩니다.

이 페이지의 숫자는 사실 정리일 뿐 **투자 조언이 아닙니다.**

## GitHub Pages 켜기 (한 번만)

저장소와 파일은 이미 공개되어 있습니다. GitHub Actions의 기본 토큰으로는 Pages를 처음 켤 수 없어서(HTTP 403), 아래를 **한 번만** 해 주세요.

1. [Pages 설정](https://github.com/ohbb0411-web/stock-dashboard/settings/pages)을 엽니다.
2. Build and deployment → Source에서 **Deploy from a branch**를 고릅니다.
3. Branch는 **main**, folder는 **/ (root)** 로 두고 Save를 누릅니다.

1–2분 뒤 https://ohbb0411-web.github.io/stock-dashboard/ 에서 최신 스냅샷이 열립니다. 이후 아침 업데이트는 이 주소에 자동으로 반영됩니다.

## 구성

- `index.html` — 대시보드 (스냅샷 데이터가 포함되어 있습니다)
- `data/quotes.json` — 같은 스냅샷 (열린 탭 갱신용)
- `fonts/` — 로컬 글꼴(없어도 Google Fonts로 표시됩니다)
- `.nojekyll` — GitHub Pages가 Jekyll로 파일을 건너뛰지 않게 합니다

업데이트는 데스크 컴퓨터의 `/workspace/trading-desk/stocks-dashboard/publish.sh`가 빌드한 뒤 이 저장소 `main` 루트에 올립니다. 이 박스에는 `git push` 자격이 없어서, 올린 파일은 GitHub 커넥터의 `push_files`로 `index.html`과 `data/quotes.json`을 갱신합니다.
