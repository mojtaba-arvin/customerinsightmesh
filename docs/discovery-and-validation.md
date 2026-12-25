# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the CustomerInsightMesh product concept. It is not an approved execution plan, customer-service standard, architecture, privacy assessment, or release gate.

## Users and service workflows

- Who is the primary buyer and day-to-day user?
- Which industries, channels, languages, and customer-service workflows should be considered first?
- Which recurring issues and support failures are most costly or difficult to identify?
- Which teams own customer contact, case handling, refunds, retention, complaints, and service improvement?
- What decisions should the product support, and which remain outside its authority?

## Channels and interaction sources

- Which call, ticket, chat, messaging, complaint, and case systems are available under appropriate rights?
- What fields, transcripts, metadata, attachments, and timing information are available?
- How are source quality, transcription accuracy, missing fields, and channel coverage assessed?
- Which interactions may be linked across channels, and under what authorization?
- How are duplicate contacts, reopened cases, and merged conversations represented?

## Recurring issues and customer friction

- Which topic and issue taxonomies are useful to support and product teams?
- How are recurring symptoms distinguished from root causes?
- Which patterns indicate repeated contacts, unresolved issues, transfers, delays, or avoidable effort?
- How should complex but legitimate cases be distinguished from poor service?
- What evidence threshold is needed before a pattern is surfaced as recurring?

## Churn and refund signals

- Which interaction patterns may justify review for potential churn or refund concerns?
- How are cancellation intent, explicit refund requests, repeated unresolved issues, and negative outcomes distinguished?
- What context is needed to prevent false interpretation?
- How should signals vary by customer segment, contract, market, or product?
- Which decisions depend on policy or contract terms and must remain with authorized case owners?

## Operational improvement

- Which issue patterns should inform product, policy, knowledge-base, or support-process review?
- How are insights assigned to an accountable owner?
- Which improvements can be evaluated through later interaction evidence?
- How are policy changes, service incidents, and product releases linked to observed interaction patterns?
- What evidence is needed to determine whether an intervention helped?

## Privacy, fairness, and governance

- Which lawful basis, consent, recording notices, and platform agreements apply to each source?
- What personal, payment, health, or other sensitive disclosures may appear in interactions?
- How should transcript redaction, purpose limitation, retention, and deletion work?
- Which roles may see raw interactions, derived summaries, issue clusters, and customer-level signals?
- How can inferred sentiment, intent, emotion, or churn indicators be corrected or challenged?
- How are bias and disproportionate impact assessed across languages and customer groups?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Every insight should identify its source channel, time period, coverage, and available interaction context.
2. Recurring issue clusters should preserve representative evidence and distinguish shared wording from a verified common cause.
3. Customer-friction indicators should expose context such as repeated contact, transfer, delay, or unresolved status.
4. Churn/refund indicators should be treated as uncertain signals and not as predictions or entitlement decisions.
5. Inferences about emotion, intent, or customer risk should remain explainable, reviewable, and correctable.
6. Customer contact, refunds, retention offers, case closure, and policy changes should remain with authorized human or existing system workflows.
7. Customer conversation data should respect source rights, consent, privacy, access, retention, deletion, and audit requirements.

## Evidence required before claims are made

Do not claim churn prediction accuracy, emotion inference, refund eligibility, root-cause accuracy, improved retention, reduced support cost, privacy compliance, or production readiness without evidence appropriate to the exact channel, language, customer population, policy, and evaluation method.

Useful evidence may eventually include authorized de-identified calls, tickets, chats, complaints, reviewed recurring-issue examples, known friction cases, churn/refund outcomes under appropriate permissions, support-process changes, and feedback from service teams. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose contact-center connectors, ticketing APIs, transcription providers, identity resolution, conversation schemas, issue taxonomies, sentiment or emotion methods, churn algorithms, refund rules, customer-data platforms, databases, APIs, programming languages, model providers, deployment platforms, delivery forms, or release processes.

Those decisions should follow validated customer-service workflows, source permissions, privacy and fairness requirements, human review needs, and measurable evaluation evidence rather than being inferred from this discovery note.
