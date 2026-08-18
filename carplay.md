# CarPlay and test APIs

Apple CarPlay listing and internal test section.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/carPlay`

Apple CarPlay news listing. Language is forced to `en`.

| Query | Notes |
| --- | --- |
| `section` | CarPlay section |
| `pageno`, `limit` | Pagination |
| `calltype` | Cache bypass |

Source: `src/pages/carPlay`

## `GET /request/testSection`

Internal / test section listing.

Source: `src/pages/testing`
