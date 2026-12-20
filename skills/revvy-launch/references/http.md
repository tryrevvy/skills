# Revvy Launch API over HTTP

Use this only when neither the Revvy MCP nor `@tryrevvy/sdk` can be used. Both run the checks below for you.

- Base URL: `https://api.revvypad.fun/v1`
- Every request: `Authorization: Bearer <API key>` read from the environment (`REVVY_API_KEY`). Never put the key in a
  URL, a log line or the chat.
- JSON bodies with `Content-Type: application/json`, except the image upload (multipart).
- Errors: `{ "error": { "code": "…", "message": "…", "details": { … }, "requestId": "…" } }`. What to do for each
  code: [errors.md](errors.md).

## Limits

Per key: 60 requests per minute and 20 launches per UTC day. Per project: 50 launches per UTC day across all its keys,
and 5 active keys. Daily counts reset at 00:00 UTC. A refusal for a limit carries `Retry-After` or
`details.retryAfterSeconds`: wait that long, once.

## Routes

| Method and path | What it does |
| --- | --- |
| `GET /quotes/clanker-v5?q=&kind=` | The pairs a launch can use now; a dev buy only where `devBuyAvailable`, up to `maxDevBuyWei` |
| `GET /launchpads` | The `clanker-v5` entry lists the reward programs a launch may pick and the pairs they work on |
| `POST /uploads/token-image` | Multipart field `file`: PNG, JPG, WebP or GIF, at most 2 MB. Returns `imageId`, `url` |
| `POST /launches` | Prepares a launch. Needs an `Idempotency-Key` header |
| `POST /launches/{id}/submitted` | Body `{ "txHash": "0x…" }`: reports the launch transaction. Safe to repeat |
| `GET /launches/{id}` | The launch status; follow `Retry-After` between calls |
| `POST /launches/{id}/cancel` | Cancels a launch nothing was sent for |
| `GET /tokens/{address}` | A launched token's details |

## Prepare: `POST /launches`

Send a fresh random `Idempotency-Key` (a UUID) per launch, and reuse the same one when you retry that request after a
timeout or a 5xx, so a retry never prepares a second launch.

```json
{
  "creator": "0x…the wallet that signs…",
  "token": { "name": "Dev Test A", "symbol": "DTA", "imageId": "…", "description": "A test token." },
  "clankerV5": { "quote": "ETH", "devBuyWei": "1000000000000000" },
  "config": { "treasuryBps": 2000, "treasuryTo": "0x…a wallet the human named…" }
}
```

- `token.socials` (optional): `website` (an http(s) URL), `x`, `farcaster`, `telegram` (handles, not links).
- `config` (optional): the fee split in basis points. Launches made with a key have no mind share, so leave
  `mindBps` out; the creator line takes what the treasury line leaves. A treasury line without `programs` needs
  `treasuryTo`.
- `programs` (optional): only picks the `GET /launchpads` answer offers.

The answer carries `id`, `status: "pending_tx"`, `predictedToken`, `feeSummary` (`lines` and a plain `text`),
`clankerV5.deadline` (10 minutes ahead), and `tx`:

- `tx.chainId` (8453), `tx.to` (the Revvy launch factory), `tx.value` with `tx.valueBreakdown` (`launchFeeWei`,
  `devBuyWei`, `startingCreditsWei`), optional `tx.gas`;
- `tx.from`: the creator, the only wallet that may send it;
- `tx.data`, `tx.dataSuffix` (Revvy's ERC-8021 attribution) and `tx.dataWithSuffix` (`data` with the suffix appended).

## Check before anyone signs

The API answer alone is not proof. Before the wallet opens, check that:

1. `tx.chainId` is 8453 and `tx.from` is the `creator` you sent, which is the signing wallet;
2. `tx.to` is a Revvy launch factory from a trusted list, never only because the answer says so. In JavaScript,
   `checkPreparedLaunch(prepared, { account })` from `@tryrevvy/sdk` decodes the call and holds that list;
3. `tx.value` equals the sum of `tx.valueBreakdown` and fits the human's budget, and `devBuyWei` is the dev buy asked
   for;
4. the deadline is still ahead.

Then show the human the summary (name, symbol, pair, cost and breakdown, `tx.from`, `feeSummary.text`) and wait for a
yes.

## Send

Send from `tx.from` only, in one of two ways, never both:

- **A plain wallet or a local account:** one transaction `{ to: tx.to, value: tx.value, data: tx.dataWithSuffix }`
  (with `gas: tx.gas` when given).
- **An ERC-5792 wallet whose `wallet_getCapabilities` reports `dataSuffix` on Base:** `wallet_sendCalls` with one call
  `{ to: tx.to, value: tx.value, data: tx.data }` and the capability `dataSuffix` set to `tx.dataSuffix`.

Then report the transaction hash with `POST /launches/{id}/submitted`. After `wallet_sendCalls`, report
`receipts[].transactionHash` from `wallet_getCallsStatus`, never the bundle id.

## Follow

Call `GET /launches/{id}` until `status` is `live`, `failed` or `expired`, waiting `Retry-After` seconds between calls
(a few seconds at least). A `live` answer carries the token and the transaction hash in `steps`. While the status is
`pending_tx` or `confirming`, never prepare another launch for the same creator. If the human wants other details and
the transaction was never sent, cancel with `POST /launches/{id}/cancel`, then prepare again.
