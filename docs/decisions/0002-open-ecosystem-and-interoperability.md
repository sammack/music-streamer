# ADR-002: Open ecosystem and interoperability

Date: 2026-12-29  
Status: Accepted in principle

## Context

Manufacturers should be able to sell proprietary speakers, DSP, controllers and other independently developed products without recreating a manufacturer-locked ecosystem for users of the standard.

## Decision

Open, independently implementable, versioned protocols are the common contract. Both first-party and third-party products claiming compatibility must interoperate for the standard capabilities they share. A device need not implement every capability. Proprietary extensions are allowed but must not disable or restrict ordinary standardized functionality across manufacturers. First-party software gets no privileged integration interface.

The intended enforcement approach is shared-code licensing plus public specifications, automated conformance testing and a separately governed compatibility mark, rather than restrictions on independent implementations.

## Consequences

Define baseline and optional capability profiles; provide cross-implementation tests and accessible conformance procedures. Protecting shared code via copyleft and enabling proprietary integrations via permissive SDKs is the proposed licensing approach, not a finalized licence decision. Legal review is needed for the compatibility mark and governance. Do not claim that software licences can prevent all closed competing ecosystems.
