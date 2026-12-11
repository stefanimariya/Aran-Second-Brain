# HelpLink LK — Commission-Only Revenue Model & Implementation Specification

> **Document status:** Updated project proposal / implementation reference  
> **Last updated:** 6 November 2026  
> **Product:** HelpLink LK (combined nearby paid-services and free disaster-assistance platform)  
> **Suggested repository location:** `docs/commission-model.md`  
> **Currency:** Sri Lankan rupees (`LKR`, commonly written `Rs.`)  
> **Implementation status:** Business-model decision documented; payment processing and commission collection are **not assumed to be implemented or live**.

## 1. Purpose

This document is the proposed **single source of truth for how HelpLink LK earns money**. It replaces earlier monetization proposals that included fixed 10% commissions, paid provider plans, NGO premium plans, featured listings, or corporate sponsorship revenue.

HelpLink LK has two distinct modules:

1. **Commercial nearby-services module:** Customers find and book providers for paid work, such as plumbing, electrical repairs, vehicle repair, air-conditioning servicing, carpentry, locksmith work, and similar everyday jobs. **This is the only revenue-generating module.**
2. **Humanitarian/disaster-assistance module:** Affected people, donors, NGOs, and volunteers coordinate requests and delivery of donated essentials and emergency-related assistance. **This module is free and is never a commission source.**

The goal is to make onboarding simple (no fees to register) and let the platform earn a commission **only when a commercial job is successfully completed and paid**.

### 1.1 Current monetization decisions

| Item | Current project direction |
|---|---|
| Revenue source | **Progressive commission on completed, paid commercial service jobs only** |
| First LKR 10,000 of eligible service labor | **10%** |
| Next LKR 40,000 of eligible service labor | **15%** |
| Eligible service labor above LKR 50,000 | **20%** |
| Provider registration / basic access | **Free** |
| Provider premium subscription | **Removed — no premium tier** |
| NGO premium subscription | **Removed — no premium tier** |
| Featured/sponsored listing fees | **Removed** |
| Corporate sponsorship as platform revenue | **Removed from the model** |
| Commission on donated relief goods, volunteers, relief deliveries, SOS | **Never charged** |
| Materials / replacement parts in a paid job | **Excluded from commission base** |

**Important interpretation:** The percentages above are **marginal (progressive)** rates, *not* whole-job rates. A LKR 100,000 labor job is **not** charged 20% on all LKR 100,000.

---

## 2. Plain-language business explanation

HelpLink LK connects a customer with a service provider. When the provider completes a **paid commercial job**, the app earns a small percentage of the **labor charge**. The labor amount is divided into three portions: the first LKR 10,000 pays 10%; the next LKR 40,000 pays 15%; and anything **above** LKR 50,000 pays 20%. The provider keeps the remainder of the labor payment, plus the full amount charged for genuine materials.

There are **no monthly provider fees or NGO fees**. Disaster relief is always free.

## 3. Progressive commission rules

### 3.1 Commission brackets

| Portion of **eligible labor charge** | Marginal commission on that portion | Maximum commission contributed by this bracket |
|---|---:|---:|
| LKR 0 to LKR 10,000 | 10% | LKR 1,000 |
| Labor **above LKR 10,000 through LKR 50,000** (at most LKR 40,000) | 15% | LKR 6,000 |
| Labor **above LKR 50,000** | 20% | No fixed maximum |

At **exactly** LKR 10,000, the commission is LKR 1,000. At **exactly** LKR 50,000, it is LKR 7,000. The higher percentage applies **only to the amount above its threshold**.

### 3.2 Formula

Let:

- `L` = final eligible labor charge in LKR, with `L >= 0`.
- `M` = final separately itemized material / replacement-part cost in LKR, with `M >= 0`.
- `C(L)` = HelpLink LK's **total** commission on labor.

```text
first_portion  = min(L, 10,000)
second_portion = min(max(L - 10,000, 0), 40,000)
third_portion  = max(L - 50,000, 0)

commission = first_portion  × 0.10
           + second_portion × 0.15
           + third_portion  × 0.20

customer_total          = L + M
provider_labor_net      = L - commission
provider_total_before_other_costs = L + M - commission
```

Equivalent piecewise rule:

```text
L <= 10,000:               C(L) = 0.10 × L
10,000 < L <= 50,000:      C(L) = 1,000 + 0.15 × (L - 10,000)
L > 50,000:                C(L) = 7,000 + 0.20 × (L - 50,000)
```

The **effective** rate (`commission / labor`) may be lower than the highest bracket. For example, commission on LKR 100,000 of labor is LKR 17,000 — an effective rate of **17%**, although the final portion is charged at 20%.

### 3.3 Worked examples (labor only, no materials)

| Eligible labor charge | First 10% portion | Next 15% portion | Above-50k 20% portion | **Platform commission** | **Provider labor net** |
|---:|---:|---:|---:|---:|---:|
| LKR 0 | 0 | 0 | 0 | **0** | **0** |
| LKR 5,000 | 500 | 0 | 0 | **500** | **4,500** |
| LKR 10,000 | 1,000 | 0 | 0 | **1,000** | **9,000** |
| LKR 15,000 | 1,000 | 750 | 0 | **1,750** | **13,250** |
| LKR 25,000 | 1,000 | 2,250 | 0 | **3,250** | **21,750** |
| LKR 50,000 | 1,000 | 6,000 | 0 | **7,000** | **43,000** |
| LKR 60,000 | 1,000 | 6,000 | 2,000 | **9,000** | **51,000** |
| LKR 100,000 | 1,000 | 6,000 | 10,000 | **17,000** | **83,000** |
| LKR 150,000 | 1,000 | 6,000 | 20,000 | **27,000** | **123,000** |

**Example — LKR 60,000 in labor:**

1. First LKR 10,000 × 10% = LKR 1,000.
2. Next LKR 40,000 × 15% = LKR 6,000.
3. Remaining LKR 10,000 × 20% = LKR 2,000.
4. **Platform commission: LKR 9,000. Provider labor net: LKR 51,000.**

**Example — LKR 100,000 in labor:** LKR 1,000 + LKR 6,000 + LKR 10,000 = **LKR 17,000**. The platform does *not* collect LKR 20,000 under this system.

### 3.4 Why progressive brackets were selected

The original idea was to apply 10% to the *whole* job below LKR 10,000, 15% to the *whole* job from LKR 10,000, and 20% to the *whole* job from LKR 50,000. That would create sharp fee jumps at the thresholds:

- At about LKR 10,000, a 1-rupee change could suddenly increase the fee by roughly LKR 500.
- At about LKR 50,000, a 1-rupee change could suddenly increase the fee by roughly LKR 2,500.

The **progressive approach avoids those jumps**: a slightly more expensive job results in only a slightly larger commission. This is easier to explain and creates less pressure to price work immediately below a threshold.

---

## 4. Charge on labor, not materials

Service jobs may include replacement parts, supplies, or other pass-through costs. **The commission base is the approved labor/service charge only**; legitimate, separately identified material costs are excluded.

### Example: Electrical repair

| Bill component | Amount | Commission treatment |
|---|---:|---|
| Electrician's labor | LKR 15,000 | **Eligible** |
| Replacement electrical materials | LKR 35,000 | **Not eligible** |
| **Customer's total invoice** | **LKR 50,000** | |
| Platform commission on labor | **LKR 1,750** | 10% of first 10k + 15% of next 5k |
| Provider labor net | **LKR 13,250** | 15k − 1,750 |
| Provider receives/retains for materials | **LKR 35,000** | Before their actual purchase costs |
| **Total provider entitlement** | **LKR 48,250** | Before expenses, fees, refunds, and taxes |

**Do not calculate 20% of LKR 50,000** for this invoice. LKR 50,000 is the overall bill, **not** the eligible labor charge.

### 4.1 Quote and invoice requirements

Every paid service quote and final invoice should identify:

- Labor/service charge (`labor_amount`).
- Material/part costs (`materials_amount`), individually itemized where appropriate.
- Final total payable by customer (`labor_amount + materials_amount`).
- Commission due to HelpLink LK, shown to the provider.
- Net amount payable/owed to the provider, based on how payment is collected.
- A time-stamped price confirmation and, if applicable, a price-change history.

**Control to design:** The team must define how it checks that labor has not been incorrectly relabeled as materials to avoid commission. Material receipts or itemization may help, while avoiding unreasonable burdens on small providers.

## 5. When a commission is generated

Commission is associated with a **genuine, completed, paid commercial booking**. Booking creation or provider acceptance alone must not be reported as earned or collected commission.

**Recommended commercial workflow:**

```mermaid
flowchart TD
    A[Customer requests paid service] --> B[Provider reviews and accepts]
    B --> C[Labor and materials quoted separately]
    C --> D[Customer confirms quote]
    D --> E[Provider performs job]
    E --> F[Final price and completion confirmed]
    F --> G{Payment method}
    G -->|In-app payment| H[Reconcile payment and settlement]
    G -->|Cash or external payment| I[Record provider commission receivable]
    H --> J[Record commission collected when settled]
    I --> K[Provider pays commission invoice]
    K --> J
    J --> L[Admin reports and audit trail]
```

A successful job can have different **job**, **payment**, and **commission** states. Never treat them as identical.

Suggested separate statuses:

| Domain | Suggested statuses | Purpose |
|---|---|---|
| Job | `pending`, `accepted`, `in_progress`, `completed`, `cancelled`, `disputed` | Tracks service work |
| Customer payment | `unpaid`, `pending`, `paid`, `partially_refunded`, `refunded`, `failed` | Tracks customer payment |
| Platform fee | `not_due`, `due`, `partially_paid`, `collected`, `reversed`, `disputed` | Tracks commission receivable and collection |

### 5.1 Online/in-app payments (future integration)

If the customer pays through an approved integrated payment provider, HelpLink LK can record the gross job price, calculate commission, and arrange provider settlement **according to the payment provider's actual supported features and contract**. Net provider settlement is not guaranteed by displaying a calculation in the app. Processing charges and reversals must also be reconciled.

### 5.2 Cash payments / external payments

If the customer pays the provider directly in cash, the app has **not automatically received its commission**.

Example with LKR 5,000 labor and no materials:

- Customer pays the provider LKR 5,000 cash.
- Commission calculated = LKR 500.
- The app records **LKR 500 due from the provider**.
- **Cash commission collected by the app remains LKR 0** until the provider settles the amount.
- An agreed invoice, wallet, or settlement process is required for real operation.

For an academic/FYP prototype, it is reasonable to **simulate** payment confirmation, commission due, provider settlement, and admin reconciliation, while clearly labeling them as demo transactions.

### 5.3 Refunds, cancellations, discounts, and disputes

The following are **recommended implementation policies, not yet confirmed commercial/legal terms**:

- **Cancelled before service / no paid work:** No commission; void any estimated fee.
- **Final quote differs from estimate:** Calculate commission from the **approved final paid labor amount**, not the initial estimate.
- **Unpaid job:** Do not display commission as cash collected. Track an unresolved job/payment state instead.
- **Full refund of eligible labor:** Reverse the corresponding commission entry and reconcile any already collected fee.
- **Partial labor refund:** Recalculate commission on the **net eligible labor retained after the refund**, then post a traceable adjustment. Do not silently overwrite the original financial record.
- **Material-only refund:** Does not change the labor commission unless the actual labor charge also changes.
- **Disputed completion, chargeback, or fraud concern:** Hold/review the fee according to a documented dispute policy; record reason, actor, time, and evidence.
- **Taxes, tips, transport fees, discounts, and third-party payment fees:** Define their treatment explicitly before live launch; do not infer that each is automatically commissionable labor.

---

## 6. Humanitarian/non-commercial boundary — no monetization

The humanitarian module exists for **disaster assistance**, including requests for food, drinking water, medicine, temporary shelter, baby supplies, hygiene items, NGO inventory allocation, donation management, volunteer coordination, relief delivery confirmation, and SOS/emergency alerts.

**No commission, subscription, advertising charge, or premium eligibility gate may be applied to:**

- Affected people requesting or receiving aid.
- Donors offering goods or supporting donations.
- NGOs coordinating essential aid and using relief-management features.
- Volunteers delivering donated essentials.
- Donated goods, medical supplies, relief inventory, or volunteer time.
- Emergency/SOS alerts, rescue contact, or emergency priority.

**Distinguish disaster assistance from later commercial repair work:** A household may later *choose* to book a paid electrician or plumber after it is safe. That is a **new, independent commercial service booking**, with explicit consent and normal labor-only commission rules. Relief records must not be shared with commercial providers without appropriate permission, and paid bookings must never improve eligibility for emergency aid.

### 6.1 Separation requirement

A financial record for the commercial marketplace must reference a **commercial booking**, never a donation, relief request, volunteer delivery task, or SOS event. The app should maintain separate permissions, reporting, and data handling for these flows.

---

## 7. Functional requirements by role

### Customer — commercial bookings

- View providers, request service, and see estimated labor/material costs if quoting is included.
- See the **final total job price** and approve changes before payment.
- Receive a receipt for a completed paid job when supported.
- See job status and raise a dispute or report an incorrect invoice.
- Not be required to buy a subscription or premium membership.

### Service provider

- Register and list services for free.
- Receive, accept, and complete jobs without subscription payment.
- Quote labor and materials separately; update and seek approval for changes.
- View estimated/actual commission **before confirming a final quote**.
- See a breakdown by bracket, final labor income, materials, and any commission due/paid.
- View transaction history and settlement/invoice statuses.
- Request review of incorrect prices, fees, or refund adjustments.

### NGO, volunteer, donor, affected user

- Access their essential humanitarian workflows without any commercial fee.
- Have **no** paid upgrade required for aid, inventory, volunteer assignment, reporting needed to run essential operations, or delivery verification.

### Admin / platform operator

- Configure and version commission brackets (subject to administrator controls).
- View commercial job value, eligible labor, materials, calculated commission, commission due, collected cash, refunds, and outstanding balances **as separate metrics**.
- Audit fee calculations, price edits, completion evidence, cash invoices, settlements, and disputes.
- Distinguish simulated/demo transactions from real collected payments.
- Enforce humanitarian exclusions.

---

## 8. Suggested financial data model (technology-agnostic)

The existing project sources mention alternative possible stacks (Flutter/Dart with Firebase/Firestore for the nearby-services concept; and Flutter, a web dashboard, FastAPI, and PostgreSQL for the disaster module). **Do not treat either stack as finalized solely because it appears in a planning document.** The field design below can be adapted to the backend actually chosen.

### 8.1 Commercial booking / final invoice

| Field | Type / example | Why it matters |
|---|---|---|
| `booking_id` | string / UUID | Unique commercial booking |
| `customer_id`, `provider_id` | IDs | Ownership and authorization |
| `booking_type` | `commercial_service` | Prevents fees on relief workflows |
| `job_status` | status enum | Tracks service outcome |
| `labor_amount_minor` | integer, nonnegative | Eligible base; minor currency units |
| `materials_amount_minor` | integer, nonnegative | Excluded base |
| `customer_total_minor` | integer | Labor + materials, excluding separately modeled charges |
| `currency` | `LKR` | Explicit currency |
| `commission_policy_version` | e.g. `progressive-v1` | Reproduce historic fee calculations |
| `commission_amount_minor` | integer | Total platform fee |
| `provider_labor_net_minor` | integer | Labor minus commission |
| `provider_total_entitlement_minor` | integer | Labor + materials minus commission |
| `quote_approved_at`, `completed_at` | timestamps | Provenance / workflow |
| `payment_status`, `commission_status` | enums | Separate paid and collected states |
| `invoice_version` | integer | Supports corrections / revisions |

**Money representation:** Prefer integer **minor units** in code (for LKR, 100 minor units = LKR 1.00), not binary floating-point `double`. The amount/rounding convention must be consistent throughout the project.

### 8.2 Immutable commission ledger (recommended)

Rather than changing past financial records in place, consider one record per posting or adjustment:

```json
{
  "ledger_entry_id": "example-entry-001",
  "booking_id": "example-booking-001",
  "entry_type": "commission_assessed",
  "commission_policy_version": "progressive-v1",
  "currency": "LKR",
  "amount_minor": 900000,
  "payment_channel": "cash",
  "settlement_status": "due",
  "created_at": "<server_timestamp>",
  "created_by": "<authorized_actor_id>",
  "is_demo": true
}
```

This **illustrative** example represents LKR 9,000 in commission (in minor units) from a LKR 60,000 eligible labor charge; it is **not** evidence of a real paid transaction. Reversals should reference their original ledger entry; authorization and transaction guarantees are required in the real backend.

### 8.3 Integrity and security requirements

- **Calculate commissions on the server**, not from a user-provided `commission_amount`.
- Validate `booking_type`, job status, payment/settlement state, customer/provider identity, nonnegative prices, and approved quote changes.
- Only authorized parties may confirm final amounts and change relevant statuses.
- Prevent double fees through idempotent settlement/ledger operations and unique booking/policy references where appropriate.
- Use transactions or concurrency-safe mechanisms for final settlement; do not rely only on client UI state.
- Preserve an audit trail of edits, adjustments, refunds, and who approved them.
- Protect contact, customer location, NGO records, and provider financial data with appropriate role-based access.

---

## 9. Dart reference implementation (pure calculation)

The following is **illustrative code to integrate into the agreed Dart codebase**, not an assertion about existing project files or architecture. Store all amounts as integer minor currency units; round the **total weighted commission once** to the nearest minor unit using positive half-up rounding.

```dart
class CommissionBreakdown {
  final int laborMinor;
  final int materialsMinor;
  final int commissionMinor;
  final int providerLaborNetMinor;
  final int providerTotalEntitlementMinor;
  final int customerTotalMinor;

  const CommissionBreakdown({
    required this.laborMinor,
    required this.materialsMinor,
    required this.commissionMinor,
    required this.providerLaborNetMinor,
    required this.providerTotalEntitlementMinor,
    required this.customerTotalMinor,
  });
}

/// Progressive HelpLink LK commercial service commission, version v1.
/// All inputs/outputs are LKR MINOR units (100 = LKR 1.00).
CommissionBreakdown calculateCommission({
  required int laborMinor,
  required int materialsMinor,
}) {
  if (laborMinor < 0 || materialsMinor < 0) {
    throw ArgumentError('Amounts must not be negative');
  }

  const firstCap = 10000 * 100;  // LKR 10,000
  const secondCap = 50000 * 100; // LKR 50,000 cumulative

  final first = laborMinor < firstCap ? laborMinor : firstCap;
  final aboveFirst = laborMinor > firstCap ? laborMinor - firstCap : 0;
  final second = aboveFirst < (secondCap - firstCap)
      ? aboveFirst
      : (secondCap - firstCap);
  final third = laborMinor > secondCap ? laborMinor - secondCap : 0;

  // Each rate is in whole percent. Round only the combined fee.
  final weighted = first * 10 + second * 15 + third * 20;
  final commissionMinor = (weighted + 50) ~/ 100;

  return CommissionBreakdown(
    laborMinor: laborMinor,
    materialsMinor: materialsMinor,
    commissionMinor: commissionMinor,
    providerLaborNetMinor: laborMinor - commissionMinor,
    providerTotalEntitlementMinor:
        laborMinor + materialsMinor - commissionMinor,
    customerTotalMinor: laborMinor + materialsMinor,
  );
}
```

### 9.1 Sample Dart checks

```dart
void main() {
  int fee(int laborRupees) => calculateCommission(
        laborMinor: laborRupees * 100,
        materialsMinor: 0,
      ).commissionMinor;

  assert(fee(0) == 0);
  assert(fee(5000) == 50000);      // LKR 500.00
  assert(fee(10000) == 100000);    // LKR 1,000.00
  assert(fee(15000) == 175000);    // LKR 1,750.00
  assert(fee(25000) == 325000);    // LKR 3,250.00
  assert(fee(50000) == 700000);    // LKR 7,000.00
  assert(fee(60000) == 900000);    // LKR 9,000.00
  assert(fee(100000) == 1700000);  // LKR 17,000.00

  final withParts = calculateCommission(
    laborMinor: 15000 * 100,
    materialsMinor: 35000 * 100,
  );
  assert(withParts.customerTotalMinor == 50000 * 100);
  assert(withParts.commissionMinor == 1750 * 100);
  assert(withParts.providerTotalEntitlementMinor == 48250 * 100);
}
```

**Production note:** Use a proper automated testing framework (such as Dart `test`) for the real project. Add boundary tests at LKR 9,999.99, 10,000.00, 10,000.01, 49,999.99, 50,000.00, and 50,000.01; negative input validation; large numbers; refunds; and idempotent transaction handling. If the backend is not Dart, port the same math and verify identical expected outputs across services.

### 9.2 Pseudocode for backend eligibility guard

```text
if booking.type != COMMERCIAL_SERVICE:
    commission = 0
    do not create commercial commission ledger entry
else if not confirmed_completed_and_paid(booking):
    do not mark any commission as collected
    optionally calculate a labeled estimate / receivable
else:
    fee = progressive_commission(final_paid_eligible_labor)
    record fee with policy version and evidence
    reconcile according to actual payment channel
```

The distinction between **fee calculated**, **fee due**, and **cash actually collected** must be preserved in every implementation.

---

## 10. UI and reporting recommendations

### On provider quote and completion screens

Display:

```text
Labor                             LKR 60,000
Materials                          LKR 0
Customer total                    LKR 60,000

Platform commission:
  First LKR 10,000 @ 10%            LKR 1,000
  Next  LKR 40,000 @ 15%            LKR 6,000
  Remaining LKR 10,000 @ 20%        LKR 2,000
Total HelpLink LK commission       LKR 9,000
Provider total entitlement        LKR 51,000
```

If materials are present, display them separately and state **“Commission applies to labor only.”** The customer should see an understandable final price; provider fee details should be clear to the provider before confirmation.

### On admin dashboard

Separate at least these measurements:

| Metric | Meaning |
|---|---|
| Gross commercial job value | Labor + materials of commercial transactions |
| Eligible labor value | Portion on which commission is based |
| Calculated/assessed commission | Fees generated by rules, subject to adjustments |
| Commission receivable | Amount providers still owe (particularly cash jobs) |
| Cash commission collected | Money the platform actually received |
| Refunds/reversals | Reductions associated with original jobs |
| Payment-processing costs | Expense, **not** commission revenue |
| Net operating result | Revenue less applicable operating costs; not the same as gross fees |

Do **not** count donated goods, donor contributions, volunteer hours, or humanitarian aid deliveries as HelpLink LK commercial sales.

---

## 11. Hypothetical monthly revenue examples

Commission-only revenue depends on the **distribution of labor charges**, not just on a single average job price, because the percentages are progressive.

| Example monthly paid commercial activity | Commission per job | Number of jobs | Total **calculated** commission |
|---|---:|---:|---:|
| Small repair: LKR 2,500 labor | LKR 250 | 100 | LKR 25,000 |
| Medium job: LKR 25,000 labor | LKR 3,250 | 40 | LKR 130,000 |
| Large job: LKR 100,000 labor | LKR 17,000 | 5 | LKR 85,000 |
| **Combined illustrative month** | | **145 jobs** | **LKR 240,000** |

These are **illustrations, not forecasts or real earnings**. If fees remain unpaid by providers, **collected platform cash is lower**. Hosting, maps/API usage, messaging/SMS, support, staff, payment gateway charges, fraud losses, taxes, and refunds can all reduce net profit.

---

## 12. Important decisions still needed before launch

The percentage formula and removal of alternative revenue sources reflect the latest project discussion. The items below are **open implementation/business decisions**, not agreed facts:

1. **Payment collection:** Which approved local provider/payment gateway (if any) will process payments and settlements? How will cash-paying providers settle commission invoices?
2. **Exact fee trigger:** What proof counts as confirmed completion, paid labor, and authorization to assess a commission?
3. **Price itemization and verification:** What is accepted as labor versus material/parts? How are false classifications handled fairly?
4. **Refund/dispute policy:** Who approves refunds, what happens to commissions after partial refunds, and how are chargebacks handled?
5. **Taxes and extra charges:** Are separately charged transport, call-out fees, discounts, tips, or taxes included in the eligible labor base? Define and disclose them.
6. **Precision and rounding:** The sample code uses integer minor units with rounding of the total fee once. Confirm that convention in the billing requirements.
7. **Provider acceptance:** Test whether the effective fees are acceptable to local electricians, plumbers, mechanics, and other providers, especially on high-value labor jobs.
8. **Commercial/legal readiness:** Verify applicable Sri Lankan tax, consumer protection, platform/payment, invoicing, and privacy obligations before collecting real payments.
9. **Changes to rate schedule:** Establish approval, notification, effective-date, and versioning procedures so old completed jobs are not retroactively recalculated.
10. **Scope of the MVP:** Decide whether the first project submission simulates payment/settlement or integrates a real provider. A displayed fee calculator by itself is **not a live revenue collection system**.

## 13. Implementation acceptance checklist

- [ ] Exactly one source of platform income is modeled: completed paid commercial-job commission.
- [ ] Fee schedule is **progressive**: 10% of first LKR 10k, 15% of next LKR 40k, 20% above LKR 50k.
- [ ] `LKR 10,000` labor → `LKR 1,000` commission.
- [ ] `LKR 50,000` labor → `LKR 7,000` commission.
- [ ] `LKR 60,000` labor → `LKR 9,000` commission.
- [ ] `LKR 100,000` labor → `LKR 17,000` commission.
- [ ] A `LKR 15k labor + LKR 35k materials` job → `LKR 1,750` commission.
- [ ] No fee on materials, relief requests, donated goods, NGO tools, volunteer tasks, or SOS.
- [ ] No provider/NGO subscriptions, featured listing revenue, or sponsorship revenue.
- [ ] Job, customer payment, and platform commission states are tracked separately.
- [ ] Commission is computed by trusted backend logic with policy versioning.
- [ ] Provider sees the breakdown before finalizing an eligible quote.
- [ ] Cancellations, refunds, disputes, and duplicate settlements have explicit handling.
- [ ] Admin distinguishes **assessed**, **receivable**, and **collected** platform commissions.
- [ ] Prototype/demo payments are unmistakably labeled as simulated.

---

## 14. Relationship to earlier project documents

This document updates the **revenue policy only**. It does not replace the full feature/architecture specifications in:

- `Project_Summary_Nearby_Service_App.txt` — nearby paid-services concept, customer/provider flows, proposed stack.
- `RescueLink_LK_Complete_Project_Master_Details.pdf` — disaster-relief stakeholders, workflows, safety rules, proposed stack.
- `HelpLink_LK_Revenue_Model_and_Stakeholders_Revised.pdf` (28 October 2026) — historical combined-app business proposal.
- `Offline_XY_Tracking_Formal_English_Guide.pdf` — tracking design reference; not a source for monetization.

**Superseded monetary assumptions from the 28 October PDF:**

| Earlier proposal | Replacement as of 6 November 2026 |
|---|---|
| Flat **10% of total completed job price** | **Progressive 10% / 15% / 20% of eligible labor only** |
| Provider Premium: **LKR 299/month** | **Removed** |
| NGO advanced plan: **LKR 999/month** | **Removed** |
| Featured listings: **LKR 199/month** | **Removed** |
| Corporate sponsors as possible revenue | **Removed from revenue model** |
| Subscription-based revenue scenarios | **No longer applicable** |

The earlier revenue PDF remains a **historical proposal**. When developing commission code, UI text, reports, or project presentation material, use **this document's updated rule set** instead. The new policies are a **planned design** and must not be presented as already deployed, legally approved, or earning actual income.

---

## 15. One-paragraph summary for future project contributors

**HelpLink LK uses a commission-only business model.** Service-provider registration and essential functionality are free. For each successfully completed and paid **commercial** booking, HelpLink LK calculates a **progressive fee on final eligible labor charges**: 10% of the first LKR 10,000, 15% of the next LKR 40,000, and 20% of labor above LKR 50,000. Separately itemized genuine materials are excluded. For LKR 60,000 of labor, the platform fee is LKR 9,000, leaving LKR 51,000 in provider labor income before other costs. The business has no subscriptions, featured listings, sponsorship revenue, or other platform fee sources under the current plan. The disaster-assistance side—including NGOs, donors, volunteers, relief deliveries, and SOS—remains fully free. Calculated commissions must be distinguished from amounts due and money actually collected.
