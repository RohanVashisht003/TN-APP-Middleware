# Times Now App Backend — API Reference

Express backend for the Times Now and ET Now mobile apps. Docs are split by API type under [`docs/apis/`](./docs/apis/README.md).

Default local port: `8030` (`yarn dev`).

| Prefix | Source | Purpose |
| --- | --- | --- |
| `/` | `index.js` | Health checks |
| `/request` | `src/pages` | App-facing page APIs |
| `/api` | `src/apis` | Internal / ops APIs |

## Docs by type

| Doc | APIs |
| --- | --- |
| [Common headers & conventions](./docs/apis/README.md) | Required headers, query params, response shape, caching |
| [Health](./docs/apis/health.md) | `/`, `/healthcheck`, `/checkapi` |
| [Bootstrap](./docs/apis/bootstrap.md) | `/request/master`, `/request/bottom`, `/request/forceUpdate`, `/request/translation` |
| [Home](./docs/apis/home.md) | `/request/home`, `/request/homeTabs`, `/request/sectionWidget` |
| [Listing](./docs/apis/listing.md) | `/request/listing`, `/request/premiumListing`, `/request/sdk/listing` |
| [Discover & search](./docs/apis/discover-search.md) | `/request/discover`, `/request/search`, `/request/topic` |
| [Detail](./docs/apis/detail.md) | `/request/detail`, `/request/similarVideo`, `/request/moviereview` |
| [Live](./docs/apis/live.md) | `/request/live`, `/request/liveblog`, `/request/breakingNews` |
| [Video & shorts](./docs/apis/video-shorts.md) | `/request/videoList`, `/request/shorts`, `/request/socialVideos` |
| [Stories & photos](./docs/apis/stories-photos.md) | `/request/webstories`, `/request/photogallery`, `/request/briefList` |
| [Personalization](./docs/apis/personalization.md) | `/request/myfeed`, `/request/locate`, `/request/notifications` |
| [CarPlay](./docs/apis/carplay.md) | `/request/carPlay`, `/request/testSection` |
| [ET Now markets](./docs/apis/etnow-markets.md) | `/request/financial/*`, stocks, MF, IPO, Apex |
| [Internal `/api`](./docs/apis/internal.md) | purge, Redis, queue, ratings |

Start with [docs/apis/README.md](./docs/apis/README.md) for headers and response conventions.
