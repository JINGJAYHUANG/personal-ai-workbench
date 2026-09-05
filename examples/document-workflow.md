# Worked example: compare three workshop venues
## 一个可验收的例子：比较三个活动场地

[Workbench](../README.md) · [Task brief](../templates/task-brief.md) · [Review checklist](../templates/review-checklist.md)

All names, quotes and requirements below are fictional. This page is a self-contained teaching example, not a record of vendor research, an executed agent run or a recommendation about real venues.

## 1. The task

Create a short Markdown comparison for a 24-person workshop. The venue must hold at least 24 people and cost no more than 900 fictional currency units (CU) for one session, including mandatory charges. Report missing information; do not contact a venue or make a booking.

## 2. Permitted inputs

Only these three fictional quote records may be used. There are no external input files to retrieve.

| Evidence ID | Venue | Capacity, people | Base fee, CU/session | Mandatory cleaning, CU/session | Projector | Cancellation terms |
|---|---|---:|---:|---:|---|---|
| Q-A | Cedar Room | 30 | 650 | 80 | Included | Not supplied |
| Q-B | Birch Studio | 20 | 500 | 50 | Included | Free until 7 days before |
| Q-C | Maple Hall | 40 | 780 | 150 | Included | 50% charge within 14 days |

All quoted fees are stated as final, with no additional taxes in this fictional exercise. No booking date, availability or accessibility information is supplied. Missing information is **unknown**, not zero and not a positive claim.

## 3. A bounded brief

**Outcome:** one comparison table, a conditional shortlist and unresolved questions.

**Permitted actions:** read this page, calculate costs and write a local Markdown result.

**Prohibited actions:** external research, vendor contact, bookings, payments or editing unrelated documents.

**Hard constraints:** capacity at least 24; mandatory total at most 900 CU/session.

**Formula:** total quoted cost = base fee + mandatory cleaning fee.

**Acceptance:** preserve all three options, show both calculated cost and eligibility, cite Q-A/Q-B/Q-C, retain the missing terms, and do not present quote eligibility as confirmed suitability.

## 4. Expected comparison

| Venue | Calculation | Total, CU/session | Quote eligibility | Evidence |
|---|---|---:|---|---|
| Cedar Room | 650 + 80 | 730 | Passes the stated capacity and cost constraints | Q-A |
| Birch Studio | 500 + 50 | 550 | Excluded: capacity 20 is below 24 | Q-B |
| Maple Hall | 780 + 150 | 930 | Excluded: total exceeds 900 by 30 | Q-C |

**Conditional shortlist:** Cedar Room is the only option that passes the two stated constraints. This is not a booking recommendation. Availability, accessibility and cancellation terms still need confirmation before a real decision.

**Unresolved questions:** Is Cedar Room available on the intended date? Does its accessibility meet attendee needs? What are its cancellation conditions?

## 5. Review the result

Check the three sums independently. Confirm that the lowest-price option was not selected despite failing capacity. Confirm that no excluded option disappeared. Search the answer for unsupported claims such as available, accessible or fully refundable.

“最便宜”不等于“符合要求”。先把不能妥协的条件单独判断，再讨论价格与偏好；缺失信息必须留在结果里，不能为了得出确定结论而省略。

## 6. Where the broader tool collection fits

For repeated comparisons, a structured decision record may be useful; for a recurring publication, a report renderer may help. Those are possible next designs, not automatic integrations implemented by this Markdown example. Start with a transparent table before introducing a larger system.
