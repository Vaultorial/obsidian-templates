---
type: standup
date: 2026-05-19
project: Client Portal
attendees:
  - Sarah Chen
  - Priya Nair
  - Marcus Webb
---

# Client Portal Daily Standup

## Yesterday

- Sarah: checked with Marcus that the upload API lands before the upload UI.
- Priya: claim-status timeline component merged.
- Marcus: first batch of 200 synthetic claims loaded, all with the same event history.

## Today

- Sarah: confirm the demo slot with Helen at Brightleaf.
- Priya: start the document list view against Marcus's staging API.
- Marcus: upload endpoint with virus scan on staging.

## Blockers

- Marcus: the staging document store rejects files over 10 MB; the real claim photos are bigger. Needs a decision on limits, not a fix in standup.

## Action items

- [ ] Sarah — book a 30-minute call on upload size limits with Marcus and Helen 📅 2026-05-20
