# Revora — proposed AWS architecture

Revora is designed on AWS so large revenue files are processed quickly, every agency's data stays isolated in its chosen region, and every finding is traceable to its source.

## Request flow

1. Revenue files
2. Amazon S3
3. AWS Glue
4. AWS Lambda
5. SageMaker AI
6. DynamoDB
7. Officer review
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host the matching and anomaly models

Trains entity-resolution models on officer-confirmed matches and anomaly detectors on historical collections, evaluating every new version before it scores live records.

### Amazon S3

**Role:** Store source files and evidence

Holds assessment registers, receipts and bank settlement files with encryption at rest, object versioning and per-agency prefixes so evidence is never altered or mixed.

### AWS Glue

**Role:** Normalise files from every channel

Cleans and standardises bank statements, gateway exports and agent remittance sheets into one schema before matching, with data-quality checks on every load.

### AWS Lambda

**Role:** Run the reconciliation pipeline

Orchestrates each load: triggers normalisation, calls the matching endpoint, stores findings and notifies the review queue — scaling with file volume.

### Amazon DynamoDB

**Role:** Keep matches, findings and decisions

Stores match results, discrepancy findings, officer decisions and audit events with fast reads for the workspace and dashboards.

### Amazon Bedrock

**Role:** Draft case summaries

Turns confirmed findings into plain-language case summaries and answers questions about collections, grounded in the agency's records and edited by an officer.

## Principles

- **Data stays with the agency** — Records remain in the AWS region agreed with each agency, isolated from every other customer.
- **Evidence is immutable** — Source files are versioned and never edited; every finding links to the original record.
- **Scales with collections** — Serverless processing handles month-end peaks without idle infrastructure.

## Safeguards

- **Officers decide** — Revora flags discrepancies. An authorised officer reviews every finding before any action is taken.
- **Explainable matches** — Every match shows which fields agreed and which did not, so officers can challenge it.
- **Flags are not conclusions** — A discrepancy may have an innocent explanation. Revora presents evidence, not verdicts.
- **Least-privilege access** — Role-based permissions, encrypted data and a full audit trail of who viewed and decided what.

## MVP scope

We start with a single revenue head or market. Your team loads assessments, receipts and settlement files; Revora matches them and flags discrepancies; officers review each finding and the confirmed results form the first reconciliation report.

- Assessment, receipt and settlement file import
- Taxpayer entity matching with officer confirmation
- Duplicate, shortfall and delay detection
- Officer review queue with notes
- Monthly reconciliation report
