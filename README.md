# Bidadi Property Verification

A dated snapshot of the links, phone numbers and documents that actually decide whether a plot in the Bidadi / GBIT belt of Greater Bengaluru is safe to pay for.

**Last updated: 13 December 2026.** Records change. Treat every row as "true on this date" and re-check before you rely on it.

Maintained alongside [BidadAI City](https://bidadaicity.com).

## Why this exists

Most money lost on plots in this corridor is lost the same way: a token advance paid before four documents were checked. The four checks live in four different government systems, each with its own vocabulary, and nobody publishes them in one place with the dates they were last verified. This repo does.

## What is in here

| File | What it holds |
|---|---|
| [`data/verification-links.csv`](data/verification-links.csv) | The official portals, what each one proves, and when each URL was last checked |
| [`data/emergency-contacts.csv`](data/emergency-contacts.csv) | Police, municipal, health and helpline numbers for the belt, with the source for each |
| [`data/gbit-villages.csv`](data/gbit-villages.csv) | The nine villages named in GBIT reporting, and what to confirm for each |
| [`CHECKLIST.md`](CHECKLIST.md) | The printable pre-payment checklist |

## What this does not cover

- **Title.** Nothing here verifies ownership. That needs an advocate and the original documents.
- **Prices.** No price data is published here. Asking prices are not transaction prices.
- **Live status.** Acquisition notifications, buffer boundaries and RERA registrations change without notice. This is a starting point for your own checks, not a substitute for them.
- **Anything personal.** No owner names, no broker numbers, no Aadhaar, no survey-level personal data.

## Method

Portal URLs were opened and confirmed reachable on the date shown in each row. Phone numbers are taken from the publishing authority where one exists — district administration, Karnataka State Police, the fire service directory, the department running the service, or the institution's own page — and the source column names it. Where no published number exists, the row says so rather than guessing.

Village names come from public reporting of the Greater Bengaluru Integrated Township proposal. No village is labelled "notified" or "not notified" here, because that status changes per notification and only the current record can settle it.

## Contributing

Corrections are the point of this repo. If a number is dead, a URL moved, or a row is simply wrong:

1. Open an issue with the row and a source for the correct value.
2. Or send a pull request editing the CSV and updating the `last_verified` date.
3. One correction per issue, please — it makes the change easy to check.

Please do not add estate-agent listings, prices, or contact details for individuals.

## Maintained by

[Ravi Ramaiah](https://bidadaicity.com/about) — [BidadAI City](https://bidadaicity.com), an independent buyer-information project for the Bidadi / GBIT belt. Not a broker, not affiliated with any government body. Information, not legal advice.

MIT licensed — copy it, print it, reuse it.
