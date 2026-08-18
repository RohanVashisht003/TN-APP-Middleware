# Internal `/api` routes

Ops / CMS / cache tools. Not primary app screens.

Router: `src/apis/index.js`

## `GET /api/redisData`

Inspect or delete Redis keys. Host must be in `ALLOW_ORIGIN`.

| Query | Required | Notes |
| --- | --- | --- |
| `rediskey` | Yes | Key or `prefix_*` pattern |
| `fun` | No | Function selector (get / list / expire / delete) |
| `type` | No | Operation type |

Source: `src/apis/getRedisData.js`

## `POST /api/purge`

Denmark / CMS webhook. Cache invalidation + delayed queue.

**Body (required):** `{ "msid", "operation", "hostId" }`

Optional: `mstype`, `hisactive`, `isRetried`.

Returns immediately `{ "status": true, "message": "Request Received" }` then processes asynchronously. Deduped per `msid` for 10 seconds.

Source: `src/apis/denmarkWebhook.js`

## `GET /api/getsection`

Section metadata by `seopath`.

| Query | Notes |
| --- | --- |
| `seopath` | Section slug |
| `hostid` | Channel |
| `upcache` | Cache refresh |

Source: `src/apis/getSection.js`

## `POST /api/setnotification`

Append notification rows to the daily S3 CSV.

Source: `src/apis/notificationData.js`

## `GET /api/getNotification`

Fetch stored notification data.

Source: `src/apis/getNotificationData.js`

## `GET /api/setElectionStatus`

**Required query:** `status` — writes election-widget status.

Source: `src/apis/election/electionStatus.js`

## `POST /api/setRating`

Writes an app rating row to Google Sheets.

Requires [common headers](./README.md#common-request-headers).

**Body:** `date`, `rating`, `comment`, `appVersion`, `osVersion`, `deviceId`, `deviceName`.

Source: `src/apis/setRating.js`

## `GET /api/paraPhrasingList`

List paraphrased shorts.

Requires [common headers](./README.md#common-request-headers).

Source: `src/apis/appshorts/paraPhrasingList.js`

## `GET /api/setCategoryWidgetsData`

Rebuild category / banner widget cache.

Source: `src/apis/categoryBanner.js`

## Queue monitoring

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/queue/health` | Bull queue health |
| GET | `/api/queue/stats` | Queue stats |
| POST | `/api/queue/cleanup` | Clean stuck jobs |
| GET | `/api/queue/job/:jobId` | Job detail |
| POST | `/api/queue/job/:jobId/retry` | Retry a job |
| DELETE | `/api/queue/job/:jobId` | Remove a job |

Source: `src/apis/queue/queueMonitoring.js`
