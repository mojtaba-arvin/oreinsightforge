# Product discovery questions

The public project description establishes a useful direction but not a validated product specification. Resolve the questions below with prospective users and qualified domain experts before implementation decisions are made.

## Customer and problem

- Which exploration organizations and project types are the initial target?
- Which commodity, deposit style, geography, and exploration stage are in scope first?
- What decision is currently difficult, delayed, costly, or poorly supported?
- Who performs the work, who reviews it, who approves next steps, and who funds the solution?
- What existing tools, datasets, spreadsheets, GIS workflows, or specialist services are already used?
- What measurable outcome would demonstrate value without overstating geological certainty?

## Prospect definition and workflow

- What is the unit being compared: license area, target, anomaly, prospect, drill target, or another entity?
- How are boundaries, names, aliases, and parent/child relationships managed?
- What does "rank prospects" mean in the customer's actual decision process?
- Which exploration planning decisions should the product support, and which must remain outside it?
- What review, sign-off, and audit steps are required?

## Data and interoperability

- Which specific formats, coordinate reference systems, units, and source systems must be supported?
- Which evidence families are mandatory for the first use case?
- How are sample IDs, drillhole IDs, intervals, assays, and survey records linked?
- What laboratory and survey QA/QC practices must be represented?
- What licenses permit storage, transformation, visualization, model use, and export?
- What data may be hosted, and what must remain in customer-controlled infrastructure?

## Method and validation

- What geological hypotheses and criteria are appropriate for the initial domain?
- Is the desired output a qualitative evidence summary, transparent rule-based comparison, statistical model, or something else?
- How will uncertainty, missing data, contradictory evidence, and data leakage be handled?
- What historical or independently reviewed cases can support retrospective validation?
- Which qualified experts define acceptance, and what would falsify a proposed method?
- How will the team guard against overfitting, spatial leakage, biased sampling, and misleading confidence?

## Product and operations

- Is the product a standalone workspace, an integration into existing GIS/data platforms, or a customer-hosted capability?
- What user identity, project isolation, access control, audit, retention, and deletion requirements apply?
- What availability, performance, backup, recovery, and support expectations exist?
- Which external data providers or model services, if any, are permitted?
- What is the smallest useful pilot, and what explicit evidence is required before expanding scope?

## Decisions required before a technical specification

A technical specification should not be approved until the initial user/problem, prospect entity, first evidence sources, data rights, validation protocol, review authority, deployment constraints, and explicit non-goals are documented.
