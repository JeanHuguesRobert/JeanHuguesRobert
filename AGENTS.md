---
shared_instructions: https://github.com/JeanHuguesRobert/cogentia/blob/main/instructions/AGENTS.shared.md
document_role: operational
document_kind: agent-mandate
visibility: public
lifecycle_state: active
classification_source: cogentia.js
classification_version: '1'
classification_rule: agent-mandate
classification_confidence: strong
license: CC BY-SA 4.0
affiliation: Institut Mariani / C.O.R.S.I.C.A., 1 cours Paoli, F-20250 Corte, Corsica
language: en
date: '2026-09-15'
update_policy: UP-DEFAULT-REVIEWED
status: working-paper
review:
  status: unreviewed
  reviewed_by: []
provenance:
  origin_type: unknown
  origin_repository: unknown
  origin_ref: unknown
  origin_date: unknown
  derived_from: []
---


# JeanHuguesRobert agent mandate

Read the shared Cogentia agent instructions referenced above before making changes. This local mandate activates the corpus-wide operational layer for this repository.

## Repository role for the first Cogentia Digital Twin

This public repository is the canonical public instance layer for the JHN Personal Digital Twin.

Keep the architectural separation explicit:

```text
Cogentia / Inseme
= generic Digital Twin machinery and COP semantics

JeanHuguesRobert/JeanHuguesRobert
= public definition of TwinRoot JHN and Agent JHN / John

JeanHuguesRobert/registre-mariani
= private/restricted overlay for the same Twin
```

This repository may define public identity, public constitutional constraints, public corpus references, public Agent John profiles and public specialization defaults. It must not redefine generic COP concepts merely to fit JHN; reusable abstractions belong in Cogentia/Inseme.

**Style mandate:** when present, root [`STYLE.md`](STYLE.md) describes how representation agents (Agent John / Guide faces) should sound and reason for this principal. It is parallel to AGENTS.md (do / authority) but covers **cognitive and writing style**, not tool grants. Quality-first inject on answer surfaces; estimated spend still accounted.

`TwinRoot JHN` and `Agent JHN / John` are not synonyms. The TwinRoot represents durable cognitive continuity associated with the represented subject; John is the first durable `LogicalAgent` operating within that Twin under explicit mandates.

## Public/private composition

The private registry is an additional governed source for the same Twin, not a second private Twin. Public agents and artifacts must never infer that permission to read private material implies permission to disclose it.

When private evidence affects a public conclusion, preserve provenance and disclosure boundaries. Prefer public reasoning that can be supported from public sources whenever the private basis cannot itself be disclosed.

## Specializations

John may have situated profiles such as coding, research, publication, correspondence or administration. A profile describes potential behavior and preferred capabilities; it does not grant authority.

Actual authority always comes from the current COP Mandate and its budget/resource limits. Create a distinct sub-`LogicalAgent` only when separate durable mandate continuity, budget, revocation or accountability is materially required.

Start with [`twin/README.md`](twin/README.md) for the public JHN Twin definition.


## Correspondance institutionnelle — copie d'archivage

**Décision du Principal, 9 décembre 2026.** Lorsqu'Agent John prépare une correspondance au nom de C.O.R.S.I.C.A. ou de l'Institut Mariani, ajouter par défaut `institutmariani@gmail.com` en copie visible (Cc), sauf instruction contraire ou raison concrète de confidentialité dûment signalée. Ne pas dupliquer une adresse déjà présente dans les destinataires. Cette règle vaut pour tous les handlers et projets du Twin JHN, y compris les réponses et relances institutionnelles, indépendamment du fournisseur de messagerie. Elle ne s'étend pas aux correspondances strictement personnelles.

Avant de présenter un brouillon, contrôler la qualité dans laquelle le Principal intervient, puis les champs To/Cc/Bcc réellement enregistrés. Lors de la consolidation périodique des interactions, relever les messages institutionnels effectivement envoyés sans cette copie et préparer la correction d'archivage appropriée. Ne jamais prétendre qu'un transfert ultérieur était une copie de l'envoi initial. Une correction d'archivage, une relance ou une transmission externe reste soumise au mandat applicable et n'autorise aucun autre envoi.

La copie institutionnelle est une règle de continuité documentaire, pas une autorisation d'expédier un courriel.
