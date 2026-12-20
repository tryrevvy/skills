# Revvy launch errors

Every refusal carries a `code` and a `message`. The Revvy MCP and `@tryrevvy/sdk` add `advice` (what to do next) and
keep `details` and `requestId`; the HTTP API answers `{ "error": { "code", "message", "details", "requestId" } }` with
the HTTP status in brackets below. Follow the advice, tell the human what happened in plain words, and never work around
a refusal (another key, another creator, a split launch).

General rules:

- A refusal before the wallet signed spent nothing.
- Wait times come in `Retry-After` or `details.retryAfterSeconds`. Wait them once; never retry in a tight loop.
- Quote `requestId` when the human contacts Revvy.

## Launch API codes

<!-- developer-errors:start (generated from the shared developer error list: pnpm gen:errors) -->
- **`API_KEY_INVALID`** (401, Key not recognised): Send the whole key as `Authorization: Bearer rvy_live_…`. If it was copied correctly, it was never a Revvy key: make a new one on the Developers page.
- **`API_KEY_REVOKED`** (401, Key revoked): This key was revoked, rolled, or its project was deleted. Make a new key, or use the one that replaced it after a roll.
- **`API_KEY_EXPIRED`** (401, Key expired): The key passed its expiry date. Roll it on the Developers page to get a new secret with the same settings.
- **`IP_NOT_ALLOWED`** (403, IP not allowed): The request came from an address outside this key's IP list. Add the address (or its range) in the key's settings, or call from a listed address.
- **`RULE_BLOCKED`** (403, Blocked by a launch rule): A project launch rule refused the launch; `details.rule` names it. Change the launch to fit the rule, or change the rule on the Launch rules page. Nothing was spent.
- **`KEY_CAP_EXCEEDED`** (403, Above the key cap): The launch costs more than this key allows, or the key's cap is above the project's rule. Lower the dev buy, or raise the cap within the project's rule.
- **`LAUNCH_QUOTA`** (429, Daily launches used): This key (or the whole project, see `details.scope`) used its launches for the UTC day. Wait `details.retryAfterSeconds`, use another key within the project limit, or ask for a higher limit in Settings.
- **`MIND_NOT_AVAILABLE`** (400, No mind over the API): Launches made with a key have no mind. Leave `config.mindBps` out (or 0), and send no `mindDraftId` and no `clankerV5.startingCreditsWei`; the creator line gets the mind share.
- **`LAUNCHPAD_NOT_AVAILABLE`** (400, Clanker v5 only): API keys launch on Clanker v5 only (`launchpad: "clanker-v5"`). Quantum mode and connecting an existing token are on the web only.
- **`CREATOR_REQUIRED`** (400, Creator missing): Name the wallet that will sign and own the launch in `creator`. Revvy never signs for it.
- **`CREATOR_MISMATCH`** (422, Not the launch from its creator): The reported transaction is not this launch sent from the `creator` wallet (`tx.from`). Report the hash of the transaction the creator wallet sent for this launch, or send the prepared launch from that wallet. Do not prepare it again before it expires, 10 minutes after its deadline: the launch still waits for its own transaction.
- **`DEVELOPER_API_DISABLED`** (404, Launch API not open): The Launch API is not open to this project yet. Check the API status page, or try again later.
- **`PROJECT_EXISTS`** (409, Project exists): A wallet owns one project. Open it on the Developers page, or sign in with another wallet.
- **`KEY_LIMIT`** (409, Key limit reached): The project holds as many active keys as it may. Revoke a key you no longer use, or ask for a higher limit.
<!-- developer-errors:end -->

## Other API codes a launch can meet

Requests and retries:

- **`VALIDATION_FAILED`**: a field is missing or malformed; `message` names it. Fix the input and prepare again.
- **`IDEMPOTENCY_KEY_REQUIRED`**: `POST /launches` needs an `Idempotency-Key` header (a fresh UUID per launch).
- **`IDEMPOTENCY_CONFLICT`**: the same `Idempotency-Key` was used with another body. Use a new key for a new launch;
  reuse a key only to retry the identical request.
- **`RATE_LIMITED`**: too many requests for this key. Wait `retryAfterSeconds`, then slow down.
- **`NOT_FOUND`**: the launch id or token address is unknown. Check it.
- **`FORBIDDEN`**: this key may not do that. Do not retry.
- **`INTERNAL`**, **`UPSTREAM_UNAVAILABLE`**, **`INDEXER_LAGGING`**: a temporary problem on Revvy's side. Wait a
  minute and try again; for a launch that was already sent, keep following its status instead.

The launch itself:

- **`LAUNCH_IN_PROGRESS`**: a launch for this creator is still open (`details.launchId`). If its transaction was sent,
  report it and follow it. If it was never sent, cancel it, then prepare again. Never prepare a second launch beside it.
- **`INVALID_STATE`**: the launch is past that step (for example a report or cancel after it settled). Read its status.
  With `retryAfterSeconds` on a report, another report of this launch is being checked: report again after that wait
  (the SDK and the MCP do this for you).
- **`TX_NOT_FOUND`**: shown as a launch's `error` while Revvy has not found the reported transaction on Base. Check that
  the reported hash is the transaction hash (not an ERC-5792 bundle id) and keep following the launch.
- **`TX_REVERTED`**: the reported transaction reverted on chain. Only gas was spent, and the report is not stored: the
  launch still waits for its own transaction until it expires, 10 minutes after its deadline. Tell the human; the
  creator wallet may send the prepared launch again, or report the transaction that landed. Never prepare it again
  before then.
- **`INSUFFICIENT_ETH`**: the creator wallet cannot pay the launch fee, dev buy and gas
  (`details.requiredWei`). The human funds it or lowers the dev buy.
- **`SANCTIONED_ADDRESS`**, **`REGION_BLOCKED`**: Revvy cannot serve this launch. Do not retry with other details.
- **`LAUNCHPAD_DISABLED`**: Clanker v5 launches are paused. Try again later.

The pair, the dev buy and the picture:

- **`QUOTE_NOT_ENABLED`**: the pair is not offered now. Choose one that `list_pairs` lists.
- **`DEV_BUY_UNAVAILABLE`**: this pair takes no dev buy now. Leave the dev buy out, or choose another pair.
- **`DEV_BUY_ETH_ONLY`**: this launch takes a dev buy only on an ETH pair. Leave the dev buy out, or choose ETH.
- **`IMAGE_INVALID`**: use a PNG, JPG, WebP or GIF of at most 2 MB, upload it, and use the new `imageId`.

The fee split and tax:

- **`SPLITS_INVALID`**, **`SHARES_INVALID`**: the basis points do not add up or are out of range. Fix `config`.
- **`RECIPIENT_INVALID`**: `treasuryTo` is not a usable wallet. Ask the human for the right address.
- **`TAX_RATE_INVALID`**: a tax in `params` is out of range.
- **`FALLBACK_UNAVAILABLE`**: that `fallback` cannot be used with this split.

Programs:

- **`PROGRAMS_DISABLED`**, **`PROGRAMS_PRESET_DISABLED`**: that program is not offered now. Choose from
  `list_programs`, or launch without programs.
- **`PROGRAMS_QUOTE_UNSUPPORTED`**: the program does not work on this pair. Choose a pair it lists.
- **`PROGRAMS_TREASURY_CONFLICT`**: programs set the treasury recipient to their pool. Remove `treasuryTo`.
- **`PROGRAMS_NFT_NOT_ERC721`**, **`PROGRAMS_NFT_SUPPLY_TOO_LARGE`**, **`PROGRAMS_NFT_IDS_UNSCANNABLE`**: the NFT
  collection cannot be used for an NFT program. Ask the human for another collection.
- **`PROGRAMS_YAP_EXCLUSIVE`**, **`PROGRAMS_YAP_LAUNCHPAD`**, **`PROGRAMS_YAP_GATES`**: the Yap program's picks do not
  combine; `message` says which. Fix them as it says.
- **`PROGRAMS_FACTORY_MISMATCH`**, **`PROGRAMS_V5_NOT_READY`**, **`MIX_NEEDS_FACTORY_V5`**: these picks cannot be
  launched together right now. Launch with fewer programs, or try later.

## SDK codes

`@tryrevvy/sdk` raises these itself:

- **`PREPARED_TX_MISMATCH`**: the prepared transaction is not the launch that was asked for. It was not signed and the
  launch was cancelled. Tell the human what `mismatches` lists. If it names an unknown factory, update the package.
- **`NETWORK`**: the API could not be reached. Check the network and try again.
- **`INVALID_RESPONSE`**: the API answered in a shape this version does not know. Update the package.
- **`WALLET_UNSUPPORTED`**: the wallet client has no account. Use the creator wallet as its account.
- **`WRONG_NETWORK`**: the wallet is not on Base (8453). Switch it to Base.
- **`TX_REJECTED`**: the wallet refused to sign. Nothing was sent and the launch was cancelled.
- **`SEND_FAILED`**: the wallet failed while sending; the transaction may still reach the chain. Follow the launch;
  cancel only if the wallet never sent it.
- **`SEND_PENDING`**: the wallet accepted the launch but returned no transaction hash in time. Follow the launch; never
  prepare it again.

## Revvy MCP codes

The Revvy MCP raises these itself. Nothing was sent when one of them comes back.

- **`CREATOR_REQUIRED`**: pass `creator`, the wallet that will sign.
- **`CREATOR_NOT_SIGNER`**: with the local signer, the signer is the creator. Leave `creator` out.
- **`NOT_PREPARED_HERE`**: that id was not prepared by this MCP session. Use an id `prepare_launch` returned here.
- **`CONFIRMATION_MISMATCH`**: `send_launch` restated another name, symbol or dev buy than the prepared launch. Prepare
  again with what the human wants and show the new summary.
- **`ALREADY_SENDING`**: the launch is being sent right now. Follow it with `launch_status`.
- **`ALREADY_SENT`**: its transaction was sent, so it cannot be cancelled. Follow it with `launch_status`.
- **`SPEND_CAP_EXCEEDED`**, **`DEV_BUY_CAP_EXCEEDED`**, **`DAILY_CAP_EXCEEDED`**: the local signer's caps refused it.
  Ask the human for a smaller launch; only the human changes the caps.
- **`SPEND_RECORD_UNAVAILABLE`**: the signer's spend record cannot be read. The human checks the file named in the
  message.
- **`IMAGE_FILE_INVALID`**: the local file is not a PNG, JPG, WebP or GIF of at most 2 MB.
