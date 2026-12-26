# Evidence and data boundaries

## Purpose

This document describes the evidence families named in the project's public description and the minimum questions that must be resolved before accepting real exploration data. It is not a data schema, ingestion specification, or authorization to process customer data.

## Evidence families

| Evidence family | Examples to investigate | Questions that remain open |
|---|---|---|
| Geological | Maps, lithology, structures, alteration interpretations, field observations | Which authoritative sources, scales, mapping conventions, and interpretation versions are accepted? |
| Geochemical | Sample assays, geochemical surveys, laboratory reports | Which analytes, units, methods, detection limits, QA/QC rules, and laboratory metadata are required? |
| Geophysical | Survey measurements and interpreted products | Which survey techniques, acquisition parameters, processing history, and interpretation standards are in scope? |
| Satellite | Satellite imagery and derived geospatial products | Which sensors/products, licensing terms, spatial/temporal resolution, preprocessing, and cloud/no-data rules apply? |
| Samples | Field sample identifiers, locations, collection metadata, custody records | How are samples identified, located, transferred, prepared, and linked to analytical results? |
| Drilling | Drillholes, collars, downhole surveys, intervals, assays, recovery records | Which drilling methods, interval conventions, coordinate references, validation rules, and source systems apply? |

The examples are discovery prompts only. They are not confirmed input requirements.

## Provenance requirements to define

Before data onboarding, specify how the product will preserve, where applicable:

- Source organization and source record identifier.
- Data owner, license, permitted purpose, and retention conditions.
- Collection, publication, import, and modification timestamps.
- Coordinate reference system, units, spatial extent, and measurement method.
- Instrument, laboratory, survey, or processing method metadata.
- Quality-control results, uncertainty, detection limits, and known limitations.
- Transformations, derived products, and the relationship to source observations.
- Version history and the identity of the person or system responsible for each change.

Do not create placeholder provenance values that look authoritative.

## Spatial and temporal integrity

Any future integration must define coordinate reference systems, axis order, units, spatial resolution, geometry validity, temporal reference, and handling of duplicate or overlapping observations. A coordinate or timestamp without its reference context may be unusable or misleading.

Do not compare or aggregate observations across incompatible spatial scales, survey methods, time periods, or units without a documented and reviewed normalization method.

## Quality and uncertainty

Missing, censored, below-detection, low-quality, stale, conflicting, and invalid observations require explicit semantics. They must not be silently converted to zero, a negative result, or a stable/low-risk conclusion.

Quality flags and uncertainty should remain distinguishable from the underlying measurement. Any derived score must disclose the evidence and assumptions on which it depends.

## Rights, privacy, and security

No real customer, license-restricted, confidential, or site-specific dataset should be uploaded or processed until ownership, license scope, purpose limitation, access controls, retention, deletion, and any cross-border or contractual requirements are reviewed.

The current repository does not establish a data classification model, access-control design, encryption architecture, retention policy, or external provider approval. Do not claim those controls are implemented.

## Decision boundary

Evidence aggregation and prospect comparison may inform expert review. They do not replace qualified geological interpretation, independent technical review, permitting, environmental assessment, land/access rights, or any applicable regulatory process. No output should autonomously authorize field activity or drilling.
