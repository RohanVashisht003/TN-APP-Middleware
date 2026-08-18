# Listing APIs

Category, premium, SDK, and Glance news listings.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/listing`

Category / section news listing.

| Query | Required | Notes |
| --- | --- | --- |
| `seopath` | Often | Category slug |
| `hostid` | Often | Channel host id |
| `msid` | No | Section msid |
| `pageNo` | No | Default `1` |
| `limit` | No | Page size |
| `section` | No | Default `catListing` |
| `hasChildren` | No | Child-section listing |
| `fromWidget` | No | `true` / `false` |
| `apiType` | No | Listing variant |
| `calltype` | No | `update` to skip cache |

Movie-review SEO paths (`entertainment-news/reviews`, `entertainment/movie-reviews`) use a special listing from `fv >= 1009`.

Source: `src/pages/listing/newsListing.js`

## `GET /request/listing/etnow`

ET Now category listing.

## `GET /request/sdk/listing`

Same handler as `/request/listing`, behind `authClientListing` (client `seopath` / `hostid` / `limit` overrides).

Source: `src/middleware/authClientListing.js`

## `GET /request/premiumListing`

Times Now premium / SocioPress listing.

| Query | Notes |
| --- | --- |
| `pageNo`, `limit` | Pagination |
| `fromWidget` | Widget vs full listing |
| `calltype` | Cache bypass |

Source: `src/pages/premiumListing/premiumListing.js`

## `GET /request/premiumListing/etnow`

ET Now premium listing (`hostid` from ET Now config).

## `GET /request/glance/newsListing/etnow`

Glance / ET Now news listing.

Source: `src/pages/glanceNews/glanceNews.js`
