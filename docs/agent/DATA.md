Read when: touching order files, rate-limit state, SEO ledger/report data, or asking "where is X stored" (there is no database).
Verified: 2026-12-14 @ 600d9b4
Covers: api/lib/config.php,api/lib/booking.php,api/create-order.php,api/cancel-booking.php,api/reconcile-pending.php,seo-reports/data/*

# Data

No database. State = JSON files on the web host (orders) and in git (SEO).

## Order store: `PENDING_ORDERS_DIR` = `dirname(__DIR__,3)/ezee-pending-orders` (`api/lib/config.php:40`)
One level above the docroot: never web-reachable, never touched by FTP deploy, created 0700 by `ensure_pending_dirs()`. Must be writable by PHP.
| Folder | Holds | File name | Moves to |
|---|---|---|---|
| `pending/` | order created, unpaid or unconfirmed | `<order_id>.json` | `processing/` (claim), `abandoned/` (>24 h unpaid) |
| `processing/` | claimed, eZee being called | `<order_id>@<unixtime>.json` | `done/`, `failed/`, back to `pending/` (retry) |
| `done/` | booked | `<order_id>.json` | terminal; `find_done_record()` (`api/lib/booking.php`) scans it by `reservation_no` for cancel and lookup |
| `failed/` | needs a human | `<order_id>.json` | manual |
| `abandoned/` | unpaid cart after 24 h; cron emails an owner alert once when it moves the file | `<order_id>.json` | back to `processing/` if paid late |
| `refunds/` | cancel trace | `<reservation_no>.json` | `status`: cancelling, refunded, manual |
| `processing/<order>.alerted` | marker for the legacy-claim alert (touched by cron, repeats daily) | | |
| `ratelimit/` | disposable counters `{start,hits}` | sha256(bucket\|ip or subject).json | pruned by cron after 1 h |
| (root) | `bookings.log` | append-only text | never rotated by the app; 2245 B / 18 lines on 2026-10-29 (first entry 2026-08-29), so size is not a concern |
Order id shape `^order_[A-Za-z0-9]{6,40}$`; payment id `^pay_[A-Za-z0-9]{6,40}$` (enforced in `confirm_paid_order`).

### Order record keys (`create-order.php` writes; booking adds)
`order_id, amount (paise), total (rupees), check_in, check_out, room_units[] (per physical room: roomtypeunkid, ratetypeunkid, roomrateunkid, baserate/extradultrate/extrachildrate as per-night comma lists, adults, children, child_ages, title, first_name, last_name, gender, special_request), first_name, last_name, email, phone ("<code> <digits>"), nationality, special_request, created_at`.
Deposit option (create-order writes): `pay_option` (`full`|`deposit`), `pay_now` (rupees Razorpay charges; `amount` is the same in paise), `due_at_hotel` (total minus pay_now, rupees). Records from before the option lack them; readers fall back to `total`. `confirm_paid_order` also writes `inventory_mode` (from InsertBooking, default `REGULAR`) and `room_assigned_at` (set once ProcessBooking ConfirmBooking succeeds; the cron skips the assign step when present).
Added later: `attempts, last_attempt_at, last_failure, reservation_no, sub_reservation_no, razorpay_payment_id, confirmed_at`.
PII: names, email, phone live in these files and in eZee. Treat as personal data; never paste into docs or logs.

## Where each fact has ONE owner
Prices/availability/reservations/payments posted: eZee. Money movement and refunds: Razorpay. Neither is mirrored locally except the order records above.

## SEO data (in git unless ignored)
`seo-reports/data/findings-ledger.json` (`findings[]`, `next_id`; last finding F-0160 as of 2026-12-14), `seo-reports/data/<date>/` snapshots (`<source>.metrics.json` per extractor, written by `extract-all.sh`; 2026-12-07 pull committed in 03e2a96; 2026-12-14 extract-all.sh failed (Codex DNS), data from MCP queries), `seo-reports/<date>.md` reports. Source pulls `seo-reports/{gsc,ga4,bing,clarity,gbp,cwv,lighthouse,commoncrawl}/*.json` are git-ignored except older tracked files; `.cache/` and `runs/*/` ignored. Claude SEO drift baselines live in `~/.cache/claude-seo/drift` by default.
