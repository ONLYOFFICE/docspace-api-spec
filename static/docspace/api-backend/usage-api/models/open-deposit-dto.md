# OpenDepositDto
Whether the portal has a wallet top-up that is not finished yet, and the top-ups themselves.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **status** | [**OpenDepositStatus**](open-deposit-status.md) | The state of the wallet top-ups that are not finished yet. When one waits for the payer and another is in the  bank, it is `ActionRequired`. | [optional] [enum: `None`, `Processing`, `ActionRequired`] |
| **deposits** | [**List**](open-deposit-item-dto.md) | The top-ups that are not finished yet, oldest first. It is empty when none is open, which is when `status` is  `None`. | [optional] [example: `[{id=in_1QAbc, status=ActionRequired, amount=50.0, currency=USD, chargedAmount=55.0, chargedCurrency=USD, created=2026-12-14T08:13:20Z, url=https://invoice.stripe.com/i/abc}]`] [nullable] |
