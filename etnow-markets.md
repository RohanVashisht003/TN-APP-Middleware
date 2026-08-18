# ET Now market APIs

Stocks, indices, commodities, IPOs, mutual funds, and Apex news.

Requires [common headers](./README.md#common-request-headers).

Typical market query: `upcache` (`2` refreshes cache). Default host is often `382`.

Router: `src/pages/financialAPI/index.js`

## Financial (`/request/financial`)

| Method | Path | Description |
| --- | --- | --- |
| GET | `/request/financial/getIndices/etnow` | Trending indices (NSE) |
| GET | `/request/financial/getIndices/v2/etnow` | Indices v2 |
| GET | `/request/financial/stockslisting/etnow` | Trending stocks |
| GET | `/request/financial/get-stock-listing/etnow` | Stock listing |
| GET | `/request/financial/datapage/commodity/etnow` | Metals / commodities |
| GET | `/request/financial/stocks/topStock/etnow` | Top stocks |
| GET | `/request/financial/stocks/ipo/etnow` | IPO detail / tabs |
| GET | `/request/financial/stocks/ipoListing/etnow` | IPO listing |
| GET | `/request/financial/mfoverview/etnow` | Mutual-fund overview |
| GET | `/request/financial/getApexTab/etnow` | Apex news tabs |
| GET | `/request/financial/getApexNews/etnow` | Apex news items (`upcache` supported) |
| GET | `/request/financial/trendingMf/etnow` | Trending mutual funds |
| GET | `/request/financial/getMFCategories/etnow` | MF categories |
| GET | `/request/financial/stocks/activeStock/etnow` | Active stocks |
| GET | `/request/financial/getTrendingStocks/etnow` | Top trending stocks |

## Other ET Now mounts

| Method | Path | Description | Source |
| --- | --- | --- | --- |
| GET | `/request/stocks/etnow` | Stock page widgets (`hostid` default `382`, `upcache`) | `src/pages/stockpage` |
| GET | `/request/stocks/topNews/etnow` | Stock top news | `src/pages/stocks/stockTopNews.js` |
| GET | `/request/stocks/topNews/listing/etnow` | Stock top-news listing | `src/pages/stocks/stockTopNewsListing.js` |
| GET | `/request/getRecommendedStocks/etnow` | Stock recommendations | `src/pages/stocks/stockRecommendation.js` |
| GET | `/request/getRecommendedMF/etnow` | MF recommendations | `src/pages/stocks/mfRecommendation.js` |
| GET | `/request/mf/etnow` | Mutual-fund page (`query` can override host; default `382`) | `src/pages/mf` |
| GET | `/request/getApexTab/listing/etnow` | Apex listing tabs | `src/apis/apexnews/apexListingTab.js` |
