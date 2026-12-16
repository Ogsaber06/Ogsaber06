# WastePassport Agent

**Atreem Das · Team AI Starz (T029) · Runner-Up, Ulster University Agentic AI Hackathon 2026**

## The problem

A ship-waste coordinator can have an outbound weigh ticket and several receiving receipts. When the amounts disagree, the coordinator needs to identify the missing evidence before closing the job. I built a local prototype to make that follow-up specific, repeatable, and reviewable.

## What I built

1. The agent reads the weigh ticket and receiving receipts, keeping a link to the source behind each extracted field.
2. Deterministic checks compare batch IDs, units, weights, and duplicate receipts. The agent requests the specific missing record and rechecks the batch when it arrives.
3. The agent prepares a versioned review record. A person approves it, and a QR code opens the resulting read-only passport.

**Example:** In a synthetic handover, 120 kg left the ship and receipts covered 80 kg. The agent requested evidence for the remaining 40 kg. After the matching receipt arrived, it reconciled the quantities and prepared the handover for human approval.

## Prototype screenshot

![Synthetic WastePassport demo showing source receipts, agent trace, and human approval](wastepassport-demo.png)

## Results

| Metric on frozen synthetic holdout | Single-pass rules | WastePassport agent |
| --- | ---: | ---: |
| Correct final states | 17/25 | 23/25 |
| Recoverable evidence gaps resolved | 0/5 | 5/5 |
| Invalid advances | 0 | 0 |

The two remaining errors were conservative holds on complete cases. The benchmark used the offline policy and scripted replies. Real port documents, OCR quality, and deployment outcomes remain to be evaluated.

## Implementation and next step

I built the evidence workflow in Python with SQLite for documents and audit events, deterministic validation, a small set of tools, and a browser-based review interface. The system can stop when evidence is insufficient and leaves approval to the coordinator. The next step would be to evaluate it with redacted historical records and measure review time and unresolved discrepancies.

I also developed requirements for a proposed Singapore pilot and prepared a pitch for IITB–Groww INV.ENT. The prototype and evaluation used synthetic records throughout.

[Engineering portfolio](README.md) · [LinkedIn](https://www.linkedin.com/in/atreem-das-85998b258/)
