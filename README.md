# OreInsightForge

**Mineral-exploration decision support that brings multiple evidence sources together to support prospect comparison and expert exploration planning.**

OreInsightForge is a concept for helping exploration teams review geological, geochemical, geophysical, satellite, sample, and drilling evidence in a more coherent context. The intended direction is to make the basis for prospect assessment easier to inspect, compare, and discuss while keeping interpretation and planning decisions with qualified exploration professionals.

**Status: Discovery-stage concept.**

## Current status

This repository currently contains its inherited engineering/repository baseline and product-discovery documentation. It does **not** establish that an application, data ingestion pipeline, scoring engine, validated model, external integration, customer deployment, or operational acceptance exists.

The concept and its boundaries are documented in the [product overview](docs/product-overview.md).

## What the concept is intended to support

- Bring different exploration evidence families into a coherent review context.
- Make evidence origin, quality, coverage, uncertainty, and gaps visible where the necessary metadata is available.
- Support expert comparison of candidate prospects.
- Help exploration professionals frame questions and plan further investigation.
- Keep assumptions and supporting evidence inspectable by reviewers.

These are product directions for discovery, not a claim that the capabilities are implemented.

## Evidence in the concept

- Geological evidence
- Geochemical evidence
- Geophysical evidence
- Satellite-derived evidence
- Field sample and laboratory evidence
- Drilling evidence

The actual formats, source systems, coordinate conventions, quality rules, licensing, and first-release integrations remain to be decided. See [evidence and data boundaries](docs/evidence-and-data-boundaries.md).

## Decision boundary

Prospect comparison is intended as decision support, not an autonomous decision. Outputs must not be represented as mineral-resource or reserve estimates, feasibility conclusions, investment recommendations, or validated probabilities of discovery. The concept does not authorize automated drill-target selection, field instructions, or drilling approval. Qualified experts and the applicable organizational and regulatory processes remain responsible for consequential decisions.

## Documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and exclusions](docs/capability-scope.md)
- [Evidence and data boundaries](docs/evidence-and-data-boundaries.md)
- [Candidate user journeys](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Project positioning](docs/project-positioning.md)
- [Product documentation index](docs/product-documentation-index.md)

## Repository engineering

This repository retains its inherited engineering baseline, policies, tests, and repository automation. The original template README is preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md); its relative links have been adjusted for its new location.

For routine repository work, use the authenticated GitHub integration. For privileged repository administration, use the configured Gateway Issue Inbox when the exact operation is registered and the target is eligible. A dedicated Gateway tool is not required: the authenticated GitHub integration provides Issue transport, and the protected Gateway workflow performs the privileged action. A missing direct connector action is not a tooling blocker. See [Gateway operation routing](docs/gateway-operation-routing.md).

The canonical public Agent Skills remain discoverable in [.agents/skills/](.agents/skills/) and their [catalog](.agents/skills/README.md). The inherited [Pending Work recovery contract](docs/architecture/pending-work-recovery.md) documents repository-local recovery semantics.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [repository governance](docs/repository-governance.md), and [agent guidance](AGENTS.md). Product-specific implementation work must begin only after the open discovery questions, data rights, technical method, and acceptance criteria have been resolved and explicitly authorized.
