# Payment reconciliation

Nightly comparison of our payments against the payment processor's settlement file, plus the merchant fee on each payment.

## Language

**Payment**:
A charge we recorded, identified by a payment id and an amount in cents.

**Settlement line**:
One entry in the processor's nightly settlement file, with a payment id and an amount in cents.
_Avoid_: Settlement record, processor row

**Settled**:
A payment for which the settlement file has a line with the same payment id and the same amount.

**Mismatch**:
A settlement line with a payment's id but a different amount; it does not settle the payment.

**Unsettled**:
A payment with no settlement line matching both its id and its amount.

**Merchant fee**:
Amount × rate / 100, in whole cents, with half a cent rounded up.

**Rate**:
The merchant's fee percentage as written in their contract, e.g. "2.9".
