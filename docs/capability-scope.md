# Capability scope

## Confirmed concept

The repository description establishes only this high-level concept:

- Mineral-exploration decision support.
- Integration of geological, geochemical, geophysical, satellite, sample, and drilling evidence.
- Comparison or ranking of prospects.
- Support for expert exploration planning.

This statement defines a product direction, not a shipped feature set.

## Candidate capabilities for discovery

The following are reasonable capability areas to investigate. None should be represented as implemented or committed until separately specified and accepted.

1. **Evidence inventory:** identify which evidence categories are available for a prospect and which are absent.
2. **Evidence context:** retain source, collection or publication date, spatial/temporal coverage, units, method, and quality notes where available.
3. **Prospect comparison:** help experts compare prospects using transparent, reviewable criteria.
4. **Uncertainty and gaps:** make missing, conflicting, stale, or low-confidence evidence visible rather than silently treating it as positive or negative.
5. **Exploration planning:** help experts record questions, rationale, and proposed next investigations.
6. **Review and traceability:** preserve who reviewed an interpretation and which evidence supported a decision, if governance requirements are established.

## Explicitly out of scope until authorized and validated

- Autonomous drill-target selection or drilling instructions.
- Automated field dispatch, equipment control, or safety-critical field operations.
- Mineral-resource or reserve estimation, economic feasibility, or investment recommendations.
- Claims of probability of discovery, grade, tonnage, or time-to-discovery without a validated domain-specific method and evidence.
- Cross-project or cross-commodity scoring thresholds without demonstrated comparability.
- Ingestion of proprietary, licensed, restricted, or site-specific exploration data without documented rights and authorization.

## Design constraints for future work

- Preserve the distinction between raw observations, processed products, interpretations, and expert decisions.
- Keep source provenance and transformation history visible.
- Do not silently combine incompatible units, coordinate systems, spatial scales, time periods, or analytical methods.
- Treat missing evidence as unknown, not as evidence of absence or evidence of low prospectivity.
- Surface conflicting observations and data-quality limitations.
- Make ranking criteria and their limitations inspectable by qualified reviewers.
- Require domain-expert review before any output is used to prioritize costly or consequential field activity.

## Readiness

No approved architecture, implementation plan, data contract, ranking method, validation set, or operational acceptance protocol is established in the current public project record. The discovery questions must be resolved before those artifacts can be specified responsibly.
