# Changelog

## 0.27.0

- Checkout sessions (sync and async): `checkout.sessions.create({"amountCop": 100000, ...})` charges an exact amount in whole Colombian pesos (Bre-B, Nequi and Daviplata charge exactly that, whatever the rate). Only `cop` is offered, it needs the COP method on your account and `merchantId` is not accepted; `amountUsd` is derived at your COP rate. Send exactly one of `amountUsd`, `amountVes` or `amountCop`. `CheckoutSessionResponseDto.amountCop` reads it back (`None` unless the session was created with it).
- Webhooks: `WEBHOOK_EVENT_NAMES` (and the events you can register with `webhook_endpoints.create/update`) gain `payment.refund_requested` (a buyer who paid part of a Pago Móvil and won't finish asked for the money back; approve or decline it in the portal, Devoluciones) and `payment.refund_updated` (each step of that request: `approved`, `sending`, `sent` with `bankReferences`, `declined`, `failed` or `needs_ops`). Partner accounts also get `seller.updated`, `seller.needs_info`, `seller.approved` and `seller.suspended` (a seller you referred changed status: `seller.id`, `status`, `reason`, `message`).
- Billing: customers take `reference` on `customers.create/update`, your own label for the customer (an apartment, a student, a contract; up to 60 characters, unique among your customers ignoring case and surrounding spaces, 409 `reference_taken` otherwise). `CustomerResponseDto.reference` reads it (`None` when unset).
- Invoices: `invoices.list({"collection": "col_…"})` filters by a Cobros collection. `InvoiceResponseDto` adds `collection` and `description` (the collection title). On a collection invoice `subscription`, `periodStart`, `periodEnd` and `attemptsTotal` are `None`, so those fields are now `Optional`, and it is due at 23:59 Caracas time on its due date. Cobros is off for every account until VEX Pay turns it on, so other accounts keep seeing subscription invoices only.
- COP: the models know the `pse` channel: `cop.payments.create({"channel": "pse", "pse": {"bankCode": …}, "returnUrl": …})` (`CopPseDto`; buyer `documentType` `CC` or `NIT` and `phone` required), `next.type == "redirect"` with `url` (the buyer's bank page; coming back from it is not proof of payment), and `CopChannelDto.banks` (`CopPseBankDto`) and `documentTypes` for `pse`. Refunding a PSE payment answers 202 with `refund == {"status": "requested"}`: the amount leaves your available balance at once, VEX Pay pays the buyer back and sends `payment.reversed` when that is done. PSE is not offered yet: `cop.channels()` does not list it and a `pse` payment is refused until VEX Pay turns it on.
- PyPI `Homepage` link now https://vexpay.app/desarrolladores (`Documentation` stays https://docs.vexpay.app/python-sdk).

## 0.26.0

- Webhook endpoints: `webhook_endpoints.list_deliveries(id, {"status", "event", "limit", "cursor"})` (iterate for every page), `resend_delivery(id, delivery_id)` and `rotate_secret(id, {"expiresInHours": …})`. Failed deliveries are now retried automatically (`retrying` with `nextAttemptAt`), always with the same body and `VexPay-Event-Id`, so deduplicate on it. During a rotation both secrets sign (two `v1=` entries); `Webhook.construct_event` already accepts either.
- Payments: `payments.list(filters)` (`status`, `method`, `merchantId`, `externalRef`, `createdFrom`, `createdTo`; iterate for every page) and `payments.export(filters)`, which returns the CSV text (at most 366 days and 50,000 rows: `export_range_too_long`, `export_too_large`).
- Payment links: `payment_links.create({"amount", "description", "reference", "expiresAt"})` makes a one-shot link (`OneShotPaymentLinkDto`), `payment_links.list({"kind", "status"})` lists one-shot and product links, and `payment_links.cancel(id)` cancels a one-shot link. `payment_links.retrieve(id)` now returns `OneShotPaymentLinkDto` or `PaymentLinkResponseDto` (check `kind`); `update` and `delete` are unchanged and work on product links only. `PaymentLinkResponseDto` gains `kind` (`"product"`).
- Errors: `VexPayError.code` reads the API's new stable `code` field first and falls back to `error`, so validation errors now have a code (`validation_failed`) and risk or bank declines keep theirs (`CARD_VELOCITY_BLOCKED`, `AM04`). New `VexPayError.doc_url` links to the code on https://docs.vexpay.app/errors.

- `PagoMovilReceivingAccountDto` (`payments.pago_movil.receiving_account()`) no longer has `provider`: the API stopped returning it (tenant-facing responses never name the bank provider). Use `bankCode` / `bankName` to show the buyer where to pay.

## 0.25.0

- Webhooks: `PaymentWebhookData` gains `transfers` (`PaymentWebhookTransfer`: `reference`, `vesAmount`, `at`), `paidVesAmount`, `missingVesAmount`, `expiresAt` and `refundPending`. A Pago Móvil paid in several transfers now sends `payment.pending` for each transfer that does not complete it yet (same `paymentId` every time, so handle it idempotently). If the rest never arrives, the expired `payment.failed` carries `paidVesAmount`, `transfers` and `refundPending: True`: VEX Pay support refunds the buyer.

## 0.24.0

- Checkout sessions: `CheckoutSessionResponseDto.payment_in_progress` / `paymentInProgress` (`paidVesAmount`, `missingVesAmount`, `expiresAt`) is set while the buyer has paid part of the total by Pago Móvil. Buyers can now pay one checkout in several Pago Móviles; the session stays `open` past `expiresAt` (at least 24 hours after the first transfer) until that payment completes or ends, so keep the order open meanwhile. The `payment.completed` webhook for such a payment lists every transfer in `transfers` (`reference`, `vesAmount`, `at`).

## 0.23.0

- Merchants: `CreateMerchantDto` / `UpdateMerchantDto` add `displayName` (the name buyers see on the hosted checkout, 1–60 characters on one line; `None` = show `name`) and `logoUrl` (a public https PNG, JPEG or WebP up to 2 MB; VEX Pay downloads it once and stores its own copy; `None` removes it). `MerchantResponseDto.logoUrl` reads VEX Pay's copy back.

## 0.22.0

- A `429` is retried only when it comes from VEX Pay's rate limiter: the body has `error` = `rate_limited` or the response has a `RateLimit` header. The SDK waits `Retry-After` (capped at 60 s) before retrying. Other 429s are risk declines (`CARD_VELOCITY_BLOCKED`, `PAYER_BLOCKED`) and now raise at once instead of being retried.
- `RateLimitError` adds `is_rate_limit`, `retry_after_seconds`, `rate_limit` (the `RateLimit` header) and `rate_limit_policy` (the `RateLimit-Policy` header).

## 0.21.0

- Every request sends a `VexPay-Client` header (SDK name and version, Python version) so VEX Pay can measure SDK usage. New `app_info={"name": ..., "version": ...}` option on `VexPay` and `AsyncVexPay` for plugins and platforms built on the SDK: added to the header and the `User-Agent`, validated when the client is created. `AppInfo` is exported.
- Merchants: `CreateMerchantDto.brandColor` / `UpdateMerchantDto.brandColor` set the merchant's hosted-checkout brand color (`#RRGGBB`; null = the account's color). `MerchantResponseDto.brandColor` reads it back.

## 0.20.0

- `CreateMerchantDto` takes `applicationFeePercent` (the merchant's commission, set on create). Product `imageUrl` and payment-link `redirectUrl` are nullable: `null` or `""` clears them. C2P `debtorBankCode` documents that the GET /v1/banks code string ("0102") is accepted too.
## 0.19.0

- Checkout sessions: `CreateCheckoutSessionDto.successButtonLabel` sets the text of the button that takes the buyer to `successUrl` after paying (default «Continuar»; plain text, 1–40 characters, one line; requires `successUrl`). `CheckoutSessionResponseDto.successButtonLabel` reads it back (`None` when unset).

## 0.18.0

- Checkout sessions: `CreateCheckoutSessionDto.amountVes` charges an exact bolívar amount (Pago Móvil, Débito Inmediato and card charge exactly that, whatever the rate). Send exactly one of `amountUsd` or `amountVes`; `amountUsd` is now optional. `CheckoutSessionResponseDto.amountVes` is the Bs amount (`null` for USD-priced sessions).
- Webhooks: `PaymentWebhookData.requestedVesAmount` (optional). Set on a Pago Móvil `payment.completed` when the payer sent more than asked (up to Bs 500 more is accepted): the bolívar amount originally asked; `vesAmount` / `usdAmount` are then what arrived.
- COP: Bre-B, Nequi and Daviplata are the only Colombian peso channels (card, PSE and Bancolombia transfer / QR were removed with their processor). Generated models drop `CopPseDto`, `CopPseBankDto`, `CopTermsDto`, `CopBuyerDto.personType` / `termsAccepted`, `CopChannelDto.needsTermsAcceptance` / `checkoutOnly`, `CopChannelsDto.pseBanks` / `terms` and the `redirect` / `redirect_pending` next steps. Refunds are accepted within 96 hours on every channel.

## 0.17.0

- Marketplace: `splits` (up to 10 shares: `merchantId`, `amount`, optional `applicationFeeVes` / `applicationFeePercent`, `reference`; `SplitShareDto`) on débito execute, C2P request / execute, Pago Móvil verify and VPOS create. Payments read back `splits` (`PaymentSplitViewDto`) with each share's commission, VEX Pay fee and net.
- New `merchants.marketplace_settings.retrieve()` / `update()` (sync and async; `MarketplaceSettingsDto`, `UpdateMarketplaceSettingsDto`) for the comercio auto-payout default and minimum; `merchants.create` takes an optional `autoPayoutEnabled`.

## 0.16.0

- Payout account: `tenant_payout_account.upsert` takes `"type": "bank_account"` with `cuenta` (20 digits), `cedula` and `titular` to receive instant credits on a checking account; omitting `type` keeps the Pago Móvil account. Responses add `type`, `holderName` and the masked `destination`.
- Error messages and docstrings write the brand as "VEX Pay" (was "VEXPay").
- Package metadata: the PyPI homepage is https://vexpay.app, with Documentation (https://docs.vexpay.app/python-sdk), Source and Issues links; the author is "VEX Pay".

## 0.15.0

- The default API origin is now `https://api.vexpay.app`. The earlier host `https://api.pay.vexwallet.co` keeps working with no end date; pass it as `base_url` to keep using it.

## 0.14.0

- Test mode (sync and async): `crypto.simulate_deposit({"customerRef": ..., "network": ..., "amount": ...})` makes a deposit arrive at one of your stablecoin deposit addresses: the same payment, fee, balance hold and `payment.completed` webhook (`livemode: false`) as a real deposit. Live keys get 403 `test_mode_only`; an address you have not requested gets 404 `not_found`.

## 0.13.0

- COP (sync and async): new channels `pse`, `bancolombia_transfer` and `bancolombia_qr` (and `card`, taken only on the hosted checkout). `cop.channels()` lists the channels your account can use now, the PSE banks and the terms links. `cop.payments.create` takes `pse.bankCode`, `buyer.firstName`/`lastName`/`personType` and `buyer.termsAccepted`; `next` adds `redirect` (with `url`), `redirect_pending`, `processing` and `qrSvgBase64`. Card payments carry `card` (`brand`, `last4`); `failureCode` adds `chargeback`. Refunds of channels without API refunds fail with `refund_not_supported`.
- Disbursements (sync and async): `merchants.transfer(id, {...})` credits a seller from your balance (`amountUsd` converted at the official BCV rate, or `amountVes`; `transferKey` makes it idempotent). `merchants.list_transactions(id)` (auto-paginates), `merchants.retrieve_statement(id, {"month": "YYYY-MM"})` and `retrieve_statement_csv`. Payout webhooks report `feePaidByTenant` and `feeVes` when your balance pays a disbursement's withdrawal fee.
- Balance top-ups (sync and async): `balance.topups.create / list / retrieve / instant / simulate` load your own Bs balance by Pago Móvil. Enabled per account (`topups_not_enabled`); monthly limit `topup_cap_exceeded`. New balance transaction types `topup`, `topup_fee`, `topup_instant_release`, `topup_instant_fee`.

## 0.12.0

- Billing (sync and async): `customers` (`create`, `list`, `retrieve`, `update`, `delete`), `customers.payment_methods.list(customer_id)`, `prices` (`create`, `list`, `retrieve`, `update`), `subscriptions` (`create`, `list`, `retrieve`, `update`, `cancel`), `invoices` (`list`, `retrieve`, `void`, `mark_uncollectible`, `pay`), `setup_sessions` (`create`, `retrieve`) for domiciliación authorization links, and `payment_methods` (`retrieve`, `detach`). Lists auto-paginate; creates and invoice actions accept `idempotency_key`. `payments.methods()` (the bolívar pay-in methods, `GET /v1/payment-methods`) is unchanged.
- Billing webhook events (`customer.*`, `customer.subscription.*`, `invoice.*`, `payment_method.*`) are part of `WEBHOOK_EVENT_NAMES`.

## 0.11.0

- Checkout sessions can split the payment with one of your merchants: `merchantId` (UUID or `mrc_` id) and optional `applicationFeePercent` (0–100) on create, echoed on create and retrieve. Sessions with a merchant offer bolívar methods only (`c2p`, `pago_movil`, `vpos`); when the payment completes your commission stays with you and the seller's net goes to the merchant's balance. Sessions may also be refused with `invalid_data` for a method you turned off in Portal → Payment methods.

## 0.10.0

- Balances are held 24h before payouts can spend them (tenant balance hold). Balance reads add `heldVes`/`held`/`heldCop` and `nextReleaseAt`; `GET /v1/balance` adds `balanceHoldHours`; balance movements carry `availableAt` while held. Payout `insufficient_balance` errors include the held amount and `nextReleaseAt`. Onward payouts add the `waiting_release` status with `sendAfter` (converted, waiting for the hold to end before sending). All new fields are optional.

## 0.9.0

- Pay in bolívars, receive USDT (sync and async): `payments.pago_movil.verify()`, `payments.c2p.request()` and `payments.c2p.execute()` accept `onwardPayout: {"network", "address", "tag"?}`. Once the payment completes, its net VES is converted to USDT and sent to that wallet. Payment reads and `payment.*` webhooks carry `onwardPayout` (status `pending` | `converting` | `sending` | `completed` | `held` | `failed` | `canceled`, with `conversionId`, `payoutId`, `amountUsdt`, `feeUsdt`, `txHash`, `reason`). New webhook event `onward_payout.updated`.
- Quotes and payment receipts add `rate` and `rateSource` (`BCV` | `MARKET`): the Bolívar rate the amount was priced at, per your account's rate setting.
- VPOS payments accept an optional `beneficiary` (who the funds are for when it is not a merchant; shown to ops only).

## 0.8.0

- Add `payments.methods()` — the bolívar methods your account can take now (`pago_movil`, `c2p`, `vpos`), with a `reason` when unavailable. Sync and async.
- C2P accepts `vesAmount` on `payments.c2p.request()` and `execute()`: it locks the exact bolívars debited (USD derived at BCV); `usdAmount` is now optional. Executing an intent charges the bolívar amount stored on the intent; amounts sent on execute must match it.
- Checkout sessions accept `"methods": ["pago_movil"]` (Pago Móvil the buyer sends from their bank app).

## 0.7.0

- Conversions accept Colombian pesos (sync and async): `conversions.quotes.create({"sourceCurrency": "COP", "sourceAmount": "1000000"})` (or `targetAmountUsdt`) converts COP to USDT at the market rate plus your COP spread. Quotes and conversions add `sourceCurrency`, `sourceAmount`, `origin` (`api` | `auto`) and `paymentId`; `sourceAmountVes` is `None` on COP conversions. `conversions.list()` filters by `sourceCurrency`.
- Add `conversions.settings.retrieve()` / `update()` — read your spreads, minimum and caps, and turn on auto-convert (`autoConvert.COP.percent`).
- New webhook event `conversion.created`.

## 0.6.0

- Add `cop` (sync and async) — Colombian pesos through Bre-B, Nequi and Daviplata: `cop.payments.create()`, `retrieve()`, `submit_otp()`, `cancel()`, `refund()` and `cop.balance.retrieve()`. COP must be enabled on your account.

## 0.5.0

- Checkout sessions accept `"methods": ["cop"]`: Colombian pesos through Bre-B, Nequi and Daviplata on the hosted checkout, priced from `amountUsd` at VEX Pay's USDT/COP rate. `cop` is offered by default when COP is enabled on your account. COP payment reads and `payment.*` webhooks for checkout payments add `amountUsd` and `copRate`.

## 0.4.0

- Add `balance.transactions.list()` (sync and async): every movement in your VES balance (payments, fees, payouts, reversals, card chargebacks, adjustments, seller transfers, conversions), newest first and auto-paginating. The amounts sum to `ledgerNetVes` from `balance.retrieve()`, so your ledger can reconcile automatically.
- New webhook events `payment.chargeback` and `payment.chargeback_closed` for bank chargebacks on card payments, with `ledgerEntryIds` matching `balance.transactions`. `payment.reversed` adds `reversalType` (`reversal` | `chargeback`); the balance adds `chargebackFeesVes`.

## 0.3.0

- Add `conversions` (sync and async) to turn available VES into your USDT balance: `conversions.quotes.create()` locks a rate for 60 seconds (`sourceAmountVes` or `targetAmountUsdt`), `conversions.create({"quoteId": ...})` debits the VES and returns a `PENDING` conversion, plus `conversions.retrieve()`, `conversions.list()` (auto-paginating) and `conversions.cancel()`. New webhook events `conversion.completed` and `conversion.canceled`; the VES balance adds `convertedVes`. Conversions are enabled per account (403 `conversions_not_enabled` otherwise).
- Add USDC (Polygon and Base) to `crypto` (sync and async): `crypto.balance.retrieve()`, `crypto.deposit_addresses.create()`, `crypto.networks.list()` and `crypto.payouts.create()` accept `"currency": "USDT" | "USDC"` (default USDT, so existing calls are unchanged). New `crypto.balances.list()` returns every stablecoin balance.
- Payouts take `amount` (`amountUsdt` stays as a USDT-only alias). Crypto responses and `payment.completed` / `payout.*` events add `currency`, `amount` and `fee` for both coins. Checkout sessions accept `"methods": ["usdc"]`.

## 0.2.1

- `merchants.update()` (sync and async) accepts `applicationFeePercent` to set a merchant's negotiated marketplace commission (`None` returns the merchant to the tenant's default commission), and merchant responses include it. Charges that pass `merchantId` without `applicationFeeVes` / `applicationFeePercent` now apply that commission.

## 0.2.0

- Add `crypto` for USDT (sync and async): `crypto.balance.retrieve()`, `crypto.deposit_addresses.create()`, `crypto.networks.list()`, `crypto.payouts.create()` / `retrieve()`. USDT settles in USDT in its own balance; the calls raise `method_not_allowed` (403) when USDT isn't enabled on the account.
- Checkout sessions accept `"methods": ["usdt"]`; USDT `payment.completed` events add `amountUsdt`, `feeUsdt`, `network`, `txHashes`, `customerRef`, `underpaid` and `checkoutSession`.

## 0.1.1

- Add `payments.pago_movil.receiving_account()` (sync and async) for `GET /v1/payments/pago-movil/receiving-account`: the Pago Móvil account your customers pay into (bank, phone, identification), resolved with the same routing as `verify`, plus `configured` / `missing`.

## 0.1.0

- First release: sync `VexPay` and async `AsyncVexPay` clients, typed models, automatic `Idempotency-Key` and retries, auto-pagination, and webhook verification (`Webhook.construct_event`).
