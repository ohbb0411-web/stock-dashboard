# US Stock Dashboard (One UI 9.0 Style)

미국 주식 100종목 + QQQ·SPY 지수 리서치 보드입니다. (리서치 전용 · 투자 조언 아님)

## Files
- `index.html` — One UI 9.0 스타일 정적 웹 페이지 (`/*__BAKED_DATA_START__*/` ~ `/*__BAKED_DATA_END__*/` 사이에 최신 스냅샷 내장, 5분마다 `data/quotes.json` 재조회)
- `build_data.py` — yfinance 시세 + `/workspace/trading-desk/research/stock-news.json` 결합 후 `data/quotes.json` 생성 및 `index.html` 내장 (`--quotes-only`는 시세만 갱신)
- `tickers.json` — 5페이지 100종목 및 QQQ/SPY 구성

## News Schema (`/workspace/trading-desk/research/stock-news.json`)

주간 뉴스 새로고침 루틴은 아래 스키마를 따릅니다.

```json
{
  "updated": "2026-12-30T00:53:38Z",
  "tickers": {
    "NVDA": {
      "key": {
        "title": "원문 기사 제목",
        "summary_ko": "한국어 한 문장 요약",
        "source": "Reuters",
        "published": "2026-12-29T19:41:19Z",
        "url": "https://..."
      },
      "latest": [
        {
          "title": "최신 기사 제목 (3개)",
          "summary_ko": "한국어 한 문장 요약",
          "source": "CNBC",
          "published": "2026-12-28T10:56:26Z",
          "url": "https://..."
        }
      ],
      "more": [
        {
          "title": "더보기 팝업용 추가 기사 (최대 7개)",
          "summary_ko": "한국어 한 문장 요약",
          "source": "Bloomberg",
          "published": "2026-12-27T14:20:00Z",
          "url": "https://..."
        }
      ]
    }
  }
}
```

- `key`: 종목별 주요 뉴스 1개 (`summary_ko` 필수)
- `latest`: 종목별 최신 뉴스 3개 (각 항목에 `summary_ko` 포함, 카드 본문에 표시)
- `more`: 종목별 추가 뉴스 최대 7개 (각 항목에 `summary_ko` 포함, 카드 우측 `⋮` 팝업/바텀시트에 `key` + `latest` + `more` 순으로 표시)
- `build_data.py`는 리서치 뉴스가 비어 있거나 개수가 부족할 경우 yfinance 뉴스로 자동 보완하며, 자동 보완 항목의 `summary_ko`는 선택 사항입니다.

## 즐겨찾기 (v5)

- 검색창은 탭 줄 오른쪽 자리에 고정됩니다. 즐겨찾기를 추가하거나 지워도 검색창과 그 아래 내용은 움직이지 않습니다. 예전 탭 줄의 즐겨찾기 상자와 QQQ·SPY 아래 즐겨찾기 카드 섹션은 제거했습니다.
- 화면 폭 1280px 이상: 왼쪽 여백에 "★ 즐겨찾기" 사이드바가 있고, 스크롤해도 따라옵니다(position: sticky). 각 항목은 티커, 이름, 가격, 등락률(상승 빨강·하락 파랑)과 삭제 ×를 보여 줍니다. 보드 밖 종목은 이름과 거래소만 표시합니다. 항목은 끌어서 순서를 바꿀 수 있습니다(마우스).
- 1280px 미만(모바일 포함): 왼쪽 아래 ★ 버튼을 누르면 즐겨찾기 목록이 왼쪽에서 서랍처럼 열립니다.
- 즐겨찾기 항목을 누르면 그 항목 위치에서 상세 팝업이 펼쳐집니다(약 320ms, 닫을 때는 항목 쪽으로 약 260ms 동안 줄어듦). 배경은 어두워지고 살짝 흐려집니다. prefers-reduced-motion이면 애니메이션을 끕니다. 카드의 ⋮ 뉴스 팝업도 같은 방식으로 펼쳐집니다.
- 보드 종목의 상세 팝업: 가격, 등락률, 거래대금, 시가총액, 주요 뉴스와 한글 요약, 최신 뉴스 3개와 한글 요약, 더 많은 뉴스.
- 보드 밖 종목의 상세 팝업: 티커, 이름, 거래소, "보드 밖 종목 · 시세는 다음 업데이트에 반영", Yahoo Finance·Google Finance 링크. 브라우저에서 키 없이 CORS로 읽을 수 있는 무료 시세 소스를 찾지 못했습니다(Yahoo chart, Nasdaq API, Stooq는 브라우저에서 Failed to fetch). 즐겨찾기는 브라우저별 localStorage에만 저장되므로 주간 빌드에 보드 밖 즐겨찾기를 추가하지 않습니다.
- 저장 키는 기존과 같은 oneui_stock_favorites(티커 문자열 배열)이며, 보드 밖 티커도 그대로 저장됩니다.

## 전체 티커 검색

- 검색창에 포커스하면 data/all_tickers.json(미국 상장 전체 심볼, ETF 포함, 약 16,000개)을 불러와 드롭다운으로 보여 줍니다. 티커, 영문 종목명, 한글 종목명으로 검색됩니다.
- 모든 검색 결과에 ☆가 있어 어떤 종목이든 즐겨찾기할 수 있습니다. 보드 종목을 누르면 해당 카드로 이동하고, 보드 밖 종목을 누르면 상세 팝업이 열립니다. 입력 중에는 아래 카드 목록을 필터링하지 않습니다.
- build_all_tickers.py가 Nasdaq Trader 심볼 디렉터리와 SEC company_tickers_exchange.json에서 목록을 만들고, build_data.py는 전체 빌드(quotes-only 제외) 때 이를 실행합니다.
- 게시할 파일: index.html, data/quotes.json, data/all_tickers.json.
