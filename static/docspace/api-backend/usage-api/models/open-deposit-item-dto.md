# OpenDepositItemDto
One wallet top-up that is not finished yet: how much it is for, what the bank charges, and where the payer can see it.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **id** | **String** | The identifier of the top-up's invoice at the payment provider, for support and for reconciliation with the  bank statement. | [optional] [example: `in_1QAbc`] [nullable] |
| **status** | [**OpenDepositStatus**](open-deposit-status.md) | The state of this one top-up: `Processing` while the bank settles it, `ActionRequired` while it waits for the  payer. | [optional] [enum: `None`, `Processing`, `ActionRequired`] |
| **amount** | **Double** (double) | The amount the top-up adds to the wallet, before tax, in `currency`. Show this amount to the payer rather than  `chargedAmount`. | [optional] [example: `50.0`] |
| **currency** | **String** | The currency of `amount`, as an upper-case three-letter ISO 4217 code. | [optional] [example: `USD`] [nullable] |
| **chargedAmount** | **Double** (double) | What the bank actually charges for the top-up, with tax, in `chargedCurrency`. It differs from `amount` for a  taxed or a SEPA payment, and is meant for reconciliation rather than for display. | [optional] [example: `55.0`] |
| **chargedCurrency** | **String** | The currency of `chargedAmount`, as an upper-case three-letter ISO 4217 code. A SEPA transfer is charged in  `EUR` whatever `currency` is. | [optional] [example: `USD`] [nullable] |
| **created** | [**ApiDateTime**](api-date-time.md) | When the top-up's invoice was created, as an ISO 8601 timestamp that carries its own offset: that of the  portal's time zone, written as `Z` for a portal in UTC. | [optional] |
| **url** | **String** | The provider's page of the invoice, where the payer can see the payment and, when `status` is `ActionRequired`,  finish it. | [optional] [example: `https://invoice.stripe.com/i/abc`] [nullable] |
