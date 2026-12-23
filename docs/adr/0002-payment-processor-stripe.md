# ADR-0002: Payment processor: Stripe

| | |
|---|---|
| Status | Proposed |
| Date | 2026-12-23 |
| Backlog | [TCC-015](https://github.com/guyreams/tcc-os/issues/11) |
| Requirements | `FR-PAY-01` to `FR-PAY-10`, `FR-DON-01`, `FR-DON-02`, `FR-EVT-05`, `FR-MEM-06`, `NFR-SEC-03`, `NFR-SEC-05` |
| Reviewed by | Pending: at least one other contributor |

## Context

The club takes payments today through its Square Online store, where memberships, classes, tournament entries, sponsorships, donations, and goods are sold as shop products. On 2026-12-17 the club decided to use Stripe and to stop using Square in R1, when TCC-OS replaces the website ([#146](https://github.com/guyreams/tcc-os/pull/146), Q4, Q27). This ADR records why, and settles how TCC-OS uses Stripe.

TCC-OS needs to take payment for:

- Memberships, each a rolling 12-month term (`FR-MEM-03`), paid up front or monthly with a saved card (`FR-PAY-09`, needed in R1).
- Courses and lessons, and event and tournament entry fees (`FR-EVT-07`).
- Donations, one-time or monthly (`FR-DON-01`).
- A small range of merchandise (`FR-PAY-10`).
- Drop-in fees at the door, by cash or card (`FR-EVT-05`).

The constraints that matter most:

- Card data never reaches TCC-OS. Payments go through the processor's hosted pages (`FR-PAY-01`, `NFR-SEC-05`).
- Payment status comes from the processor's webhooks, processed idempotently, and never from the browser being sent back (`FR-PAY-05`).
- The Treasurer issues refunds (`FR-PAY-06`) and reconciles payouts, including fees (`FR-PAY-08`).
- Part-time volunteers must be able to maintain it (`G5`). It should be cheap (`NFR-COST-02`) and not lock the club in (`NFR-OPS-10`).

The club is a 501(c)(3). Most of its card payments will be memberships, course fees, and entry fees, and donations will be a smaller share.

## Decision

TCC-OS takes all online card payments through Stripe, using Stripe's hosted pages and webhooks.

1. **Hosted pages only.** Payments go through Stripe Checkout, which supports both one-time payments and subscriptions. Members manage their saved card and monthly plan in Stripe's customer portal. TCC-OS never shows a card field, so card data never touches our servers, and the club's PCI DSS self-assessment is the shortest form (SAQ A).
2. **TCC-OS keeps its own records.** Each payment and its line items live in TCC-OS (`FR-PAY-03`), and the Checkout line items mirror them. TCC-OS stores Stripe's IDs (customer, Checkout Session, payment, subscription, refund, payout) but never card details. Each household's billing contact (`FR-MEM-02`) is one Stripe customer.
3. **Webhooks decide payment status** (`FR-PAY-05`):
   - Check Stripe's signature on the raw request body, and reject anything unsigned or invalid.
   - Store each event's ID, and skip any event that has already been processed.
   - Events can arrive late, more than once, or out of order. On each event, fetch the current object from Stripe and update from that, rather than trusting the event's copy.
   - Answer within a few seconds and do the work in the background.
   - In live mode Stripe retries a failed delivery for up to three days, but in a sandbox only for a few hours. A daily job also asks Stripe for recent completed Checkout Sessions and fixes any payment that TCC-OS missed.
   - Every request to Stripe that creates something sends an idempotency key, so a retry never charges twice.
4. **Monthly payments use Stripe Billing.** Monthly memberships and monthly donations are subscriptions created through Checkout. Stripe retries failed charges and lets members update their card. This adds 0.7% of the recurring amount on Stripe's pay-as-you-go Billing plan. Memberships paid up front are one-time payments, renewed after TCC-OS sends a reminder (`FR-MEM-06`), so they carry no Billing fee.
5. **Refunds** are issued from TCC-OS by the Treasurer through Stripe's API, in full or in part, and recorded in the audit log (`FR-PAY-06`). Stripe doesn't return its processing fee when a payment is refunded, so each refund costs the club that fee.
6. **Payouts** go automatically to the club's bank account. To reconcile them (`FR-PAY-08`), TCC-OS lists the transactions in each payout, each with its gross amount, Stripe's fee, and the net, and matches them to its own payments. Stripe lists transactions by payout only for automatic payouts, so payouts stay automatic.
7. **Receipts come from TCC-OS** (`FR-PAY-04`, and `FR-DON-02` for donations), so Stripe's own emailed receipts are turned off to avoid sending two. Card statements show "TEMECULA CHESS CLUB".
8. **Payment links until TCC-OS is ready.** Until TCC-OS sells them itself, donations, sponsorships, and merchandise use Stripe payment links made in the dashboard, with no code (TCC-224, Q28).
9. **Card payments in person** (`FR-EVT-05`): a drop-in pays by scanning a QR code that opens a payment link or Checkout page on their own phone. Card readers (Stripe Terminal) wait until the club asks for them.
10. **Keys and environments.** Development and staging use a Stripe sandbox and test cards only. The live secret key exists only in production, in Secret Manager (`NFR-SEC-03`), and is put there by the repository owner. Production uses a restricted key with only the permissions TCC-OS needs. Contributors who need the dashboard get their own Stripe login with a limited role, never a shared login or live keys.
11. **One payments module.** All calls to Stripe go through a single module. The rest of TCC-OS works with its own payment records and never calls Stripe directly.

### Fees

Stripe's published US prices, checked on 2026-12-23:

| What | Fee |
|---|---|
| Online payment with a US card | 2.9% + 30¢ per successful payment |
| Card from outside the US | An extra 1.5% |
| Subscription payment (Billing, pay-as-you-go) | An extra 0.7% of the amount |
| In person with a Stripe card reader | 2.7% + 5¢ |
| Checkout, payment links, customer portal | No extra charge |
| Refund | No fee, but the original processing fee isn't returned |
| Monthly fee | None |

Examples, with made-up prices: a $50 payment costs $1.75 in fees (3.5%). A $120 membership paid at once costs $3.78. The same $120 paid as twelve $10 monthly charges costs $7.92, because each charge pays the 30¢ and the Billing fee.

**Nonprofit pricing.** Stripe offers lower fees to 501(c)(3) organizations, but only when at least 80% of their payments are donations, and membership fees, tuition, tickets, and registrations don't count as donations. The club is unlikely to qualify while memberships and fees make up most of its payments. If donations ever become the larger share, the club can apply by email with its EIN. Stripe doesn't apply the discount to past payments.

## Alternatives considered

| Option | Volunteer maintenance (`G5`) | Security | Monthly cost (`NFR-COST-02`) | Portability (`NFR-OPS-10`) |
|---|---|---|---|---|
| Stripe Checkout and Billing (chosen) | Widely used, with a TypeScript library, sandboxes, a command-line tool that sends webhooks to a laptop, and test clocks for trying a subscription's whole life in minutes | Hosted pages (SAQ A), signed webhooks, restricted keys | No monthly fee. 2.9% + 30¢ online, plus 0.7% on subscriptions | Records live in TCC-OS. Saved cards can be exported to another PCI-compliant processor on request |
| Square, through its APIs | Has APIs for hosted checkout and subscriptions, but the club's use today is the Square Online store, which TCC-OS replaces | Hosted checkout available | No monthly fee on the Free plan. 2.9% + 30¢ through its API (3.3% + 30¢ through Square Online on the Free plan) | Similar to Stripe |
| Stripe, with TCC-OS running monthly charges itself | TCC-OS would schedule charges, retry failures, handle expired cards and banks asking for confirmation, and email members: code volunteers would maintain | Same as the chosen option | Saves the 0.7% Billing fee, about $7 a month for every $1,000 of monthly payments | Slightly better: the schedule lives in TCC-OS |

**Square** could do most of this technically, and its fees through the API are the same as Stripe's. The club chose to leave Square with the old website, and Stripe's tools for subscriptions and webhooks (the customer portal, failed-payment retries, test clocks, and the command-line tool) mean less code for volunteers to write and maintain. Square's strength is its in-person hardware, and the club's in-person card needs are small.

**Running monthly charges in TCC-OS** saves a small fee, but it is exactly the kind of code that breaks quietly and that part-time volunteers struggle to maintain. If the Billing fee ever matters, a later ADR can revisit this.

**No spike** is needed for the choice of processor: the club has made it, and Stripe's documented features cover each requirement above. The uncertain part is the integration, so TCC-070 starts with a spike in the sandbox: a one-time Checkout payment, a monthly subscription, a refund, the webhook handler tested with Stripe's command-line tool, and a test clock that runs a subscription through a failed payment.

## Consequences

- Card data stays with Stripe, and the club's PCI compliance stays at the lightest level.
- The webhook handler is the part most likely to go wrong. It needs tests with the Stripe command-line tool and the daily catch-up job from the start.
- TCC-070 (Checkout and webhooks), TCC-155 (monthly payments), TCC-074 (refunds), and TCC-152 (payout reconciliation) build on this ADR. TCC-224 can start now: payment links need only the dashboard.
- Small monthly charges carry proportionally higher fees than payments made up front. The board may want to price the monthly option with that in mind.
- Refunds cost the club Stripe's original fee, which the refund policy (Q24) should take into account.
- The club depends on Stripe. If Stripe changed its prices or closed the account, TCC-OS's own records would survive, and the payments module is the only code to replace. Monthly subscriptions would have to be set up again with the new processor, and saved cards moved through Stripe's export.
- The Stripe account shouldn't depend on one person. At least two board members, such as the repository owner and the Treasurer, should each have their own login.

## Open questions

- **Q2:** membership types and prices. Is the monthly option month to month, or a 12-month term paid in 12 installments? The answer decides whether a subscription ends by itself after 12 payments.
- **Q24:** course prices and the refund policy.
- **Q4:** does CaissaChess take entry fees today, and through which processor?
- **Sales tax on merchandise:** a question for the Treasurer. If it's needed, Checkout can collect it, through Stripe Tax at extra cost or a fixed tax rate set by the club.
- **Donation acknowledgments:** the Treasurer approves the wording (`FR-DON-02`).

## References

Checked on 2026-12-23:

- Stripe: [Payments pricing](https://stripe.com/us/payments/pricing), [Billing pricing](https://stripe.com/billing/pricing), [Nonprofit pricing program](https://support.stripe.com/questions/fee-discount-for-nonprofit-organizations), [Fees for refunded payments](https://support.stripe.com/questions/understanding-fees-for-refunded-payments), [Manage webhook endpoints](https://docs.stripe.com/events/manage-webhook-endpoints), [Request a payment data export](https://docs.stripe.com/get-started/data-migrations/pan-export).
- Square: [Processing fees](https://squareup.com/help/us/en/article/6109-processing-fees).
