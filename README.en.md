# Workhorse Arbitration (牛马仲裁)【Workhorse Lie-Flat】Mini Program

**A labor-rights field guide that gets you to the right door in 30 seconds.**

[中文](./README.md) · WeChat Mini Program · Fully offline · No backend · No account

---

## What this is

A WeChat Mini Program. It takes nine real situations — unpaid wages, being fired, no written contract, unpaid overtime, missing social insurance, workplace injury, probation traps, a blocked resignation, and being pushed to quit "voluntarily" — and breaks each one into the same fixed set of actions:

> **What to do first → Who to call → Where to file → What evidence to keep → How much you may be owed**

It does **not** replace a lawyer, and does **not** replace a government agency. Every complaint, report, and arbitration filing happens inside official channels. This tool only walks you to the door and tells you what to say once you're inside.

*牛马 (niúmǎ, literally "ox and horse") is Chinese internet slang for an overworked, underpaid employee — roughly "beast of burden."*


### Why it's worth building

| Real pain point | Status quo | What this does |
|---|---|---|
| No idea who to call | First reaction is to vent on social media | Symptom → exit on the home screen: number and portal within one screen |
| Wrong number, or nobody picks up | 12333 / 12345 / 12351 are indistinguishable | Scenario-based call cards with one-tap dialing, a call script, and what to do if no one answers |
| Afraid of arbitration | Assumed to cost money, need a lawyer, take forever | 5-step timeline plus cost, limitation period, jurisdiction, and claim templates |
| No evidence | Attendance and pay records turn out to be gone after quitting | A 21-item evidence checklist, surfaced before anything goes wrong |
| Can't work out the amount | N, N+1, 2N get mixed up | 4 calculators that **show every substituted step**, not just a total |

---

## Features

Four tabs at the bottom: **Niuma** (emergency) · **Calculate** · **Contract** · **Me**

| Page | Contents |
|---|---|
| Emergency home | 9 scenario entries, 3 quick-dial numbers, "do these 3 things first," direct links to official portals |
| Scenario detail | Every scenario uses the same five parts: 3 actions → which number → which portal → which evidence → how much |
| Hotline directory | 8 channels (12333 / 12345 / 12351 / 12348 / 12315 / 12319 / 110 / local labor inspection), one-tap dialing + call script |
| Official portals | 8 portals (national wage-arrears platform, 12333 app, online mediation, court e-services, corporate credit registry, legal services network, 12345, local HR bureau), copy link or search keyword |
| Arbitration guide | 5-step timeline, 5 must-know facts, materials checklist with saved progress, 7 claim templates |
| Calculate | Severance N / N+1 / 2N, double pay for no written contract, overtime, unused annual leave |
| Contract checkup | 12 yes/no checks producing a risk score, 9 mandatory-clause explainers, 8 common traps |
| Evidence list | 21 items in 5 groups, checkbox progress saved locally, each with "how to capture it" |
| FAQ | 14 high-frequency questions, searchable |
| Me | Feature index, one-tap dial for free legal aid (12348), disclaimer, clear local data |

The interaction budget is deliberately tight: **≤ 3 taps from the home screen to a phone call, ≤ 2 taps to the materials checklist.**

---

## Calculation rules

| Calculator | Formula | Key constraints |
|---|---|---|
| Severance (N) | Years of service × monthly average wage (1 month per full year; 6–12 months counts as 1 year; under 6 months = 0.5) | Capped at 3× the local average wage, max 12 years; base is the average **gross** wage over the 12 months before leaving |
| N + 1 | N + one month's pay in lieu of notice | Only three statutory situations; **cannot** be claimed together with 2N |
| 2N | N × 2 | Compensation for unlawful termination |
| Double pay | Monthly wage × months, max 11 | Starts the day after one full month without a contract; after one year it's deemed an open-ended contract |
| Overtime | Hourly wage × 150% / 200% / 300% × hours | Hourly = monthly ÷ 21.75 ÷ 8; rest-day overtime already offset by time off isn't paid again |
| Unused annual leave | Daily wage × unused days × 200% | The 300% includes normal pay, hence the extra 200% |

Every result expands its arithmetic — the substituted numbers, the formula, each intermediate step — and always carries this note:

> This is an estimate. It does not account for differences in local adjudication; the arbitration commission or court has the final say.

---

## Compliance boundaries

Tools like this get rejected often, so the boundaries were fixed before any code was written:

- **Positioning**: a public-interest information tool — not a rights platform, not a naming-and-shaming board
- **Reporting**: describe official portals and how to reach them only; never collect third-party data, never submit on the user's behalf
- **Legal opinion**: no "you will win" or "you are owed X" conclusions; calculators are always labelled as estimates
- **Data**: nothing goes to a server; only checkbox progress and calculator drafts stay local, clearable in one tap
- **Category**: "Utilities – Productivity"; avoid "Legal Services," which requires qualifications
- **Disclaimer**: shown on first launch and permanently under "Me"

## Disclaimer

This Mini Program is a public-interest information tool. It is not a government agency, not a law firm, and not an advocacy organization. All hotlines, portals, and statute references are compiled from public sources and carry a verification date; policies and local practice change, so the answer from your local HR bureau or arbitration commission prevails. Calculator output is an estimate and must not be used as the basis for a claim. This tool never files a complaint or report for you — every submission happens inside official channels.

For anything significant, call **12348** for free legal consultation, or apply for legal aid at your local legal aid center.

---

## Scan to try it

<img src="./qrcode.png" alt="Niuma Arbitration Mini Program code" width="240">

Scan with WeChat to open **Niuma Arbitration**.
