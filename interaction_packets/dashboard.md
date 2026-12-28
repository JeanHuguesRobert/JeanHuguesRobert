---
title: Interaction Packets — Tableau de bord (JHR)
description: Public, traceable dashboard of interactions of general interest initiated by JHR in his open, volunteer, non-profit activities.
author: Jean Hugues Noël Robert, baron Mariani
affiliation: Institut Mariani — émanation R&D de C.O.R.S.I.C.A., 1 cours Paoli, F-20250 Corte, Corsica
date: '2026-05-29'
status: journal
license: CC BY 4.0
canonical_url: https://github.com/JeanHuguesRobert/JeanHuguesRobert/blob/main/interaction_packets/dashboard.md
last_stamped_at: 2026-06-01T00:00:00.000Z
document_role: operational
document_kind: continuation-packet
visibility: public
lifecycle_state: active
classification_source: cogentia.js
classification_version: '1'
classification_rule: continuation-packet
classification_confidence: strong
language: fr
update_policy: UP-DEFAULT-REVIEWED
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


# Jean Hugues Robert — Tableau de bord Interaction Packets

## Objet

Ce tableau de bord suit certaines interactions d’intérêt général initiées par Jean Hugues Robert dans le cadre de ses activités ouvertes, bénévoles et non lucratives.

Il s’agit d’un tableau de bord personnel public, attaché au compte GitHub `JeanHuguesRobert`.

La méthode générique est documentée dans le dépôt `cogentia`, mais les traces vivantes ont vocation à résider dans le dépôt attaché à la personne, à l’organisation ou au compte opérationnel concerné.

## Méthode

Chaque interaction peut être documentée sous forme :

- d’entrée dans un registre Markdown ;
- de paquet interactionnel YAML ;
- de copie lisible ;
- de copie brute ou quasi brute, éventuellement masquée ;
- de correction lorsque l’interprétation initiale était incomplète ou erronée.

L’objectif est de tracer :

- demandes ;
- réponses ;
- refus explicites ;
- refus de fait ;
- délais ;
- silences ;
- relances ;
- corrections.

## Principe de divulgation

La publicité est le principe par défaut.

Les masquages restent possibles lorsqu’ils sont nécessaires : données personnelles, éléments sensibles, sécurité, informations concernant des tiers, obligations juridiques ou confidentialité explicite.

Lorsqu’une coupe est effectuée, elle doit être signalée.

## Registre actuel

Registre principal :

- [mail_trace.md](./mail_trace.md)

Politique d’archivage :

- [archive_policy.md](./archive_policy.md)

## Projection opérationnelle (Agent JHN)

En plus de ce registre Git/Markdown, Agent JHN maintient une **projection SQL**
Packet-Backed des paquets YAML publics (Inseme #77) :

- tables / vue : `interaction_cases`, `interaction_case_revisions`, `interaction_cases_desk`
- instance : Supabase JHN (`twin:jhn`)
- rafraîchir depuis les YAML : `node scripts/refresh-interaction-cases-jhn.js` (dépôt `inseme`)
- consulter : `node scripts/query-interaction-cases-jhn.js list|get` ou `cogentia.js interactions …`

La projection est un état courant opérationnel ; elle ne remplace pas les paquets YAML
ni `mail_trace.md` comme traces documentaires.

## Cas actuellement tracés

| ID | Date | Sujet | Interlocuteur | Statut | Divulgation | Paquet | Copie lisible | Copie brute |
|---|---:|---|---|---|---|---|---|---|
| 2026-12-28-001 | 2026-12-28 | Corte — rapport AUE, meublés de tourisme | Mairie de Corte — DGS | Envoi vérifié le 28/12 à 05:45:44 CET ; réponse documentaire attendue ; revue le 28/01/2027 | D4 | [YAML](./packets/2026/2026-12-28-corte-aue-meubles-tourisme.yaml) | [Courriel intégral](./readable/2026/2026-12-28-corte-aue-meubles-tourisme.md) | — |
| 2026-12-21-001 | 2026-12-21 | SOLENT — recherche de style.h | SOLENT — Yoann Lamy / archives PHILOG | Envoi vérifié le 21/12 à 22:20:27 CET ; réponse attendue ; revue le 07/01/2027 | D3 | [YAML](./packets/2026/2026-12-21-solent-style-h.yaml) | [Lisible](./readable/2026/2026-12-21-solent-style-h.md) | — |
| 2026-11-22-002 | 2026-11-22 | Minesteggio — AUE / ORELI, demande de règles de rénovation | AUE Corse | Envoi vérifié le 22/11 à 12:43:18 CET ; communication des conditions et pièces demandée ; réponse non vérifiée | D3 | [YAML](./packets/2026/2026-11-22-aue-oreli-minesteggio.yaml) | — | — |
| 2026-11-22-001 | 2026-11-22 | Minesteggio — inscription MH publiée, suivi DRAC | DRAC Corse — CRMH | Envoi du 22/11 à 11:04:25 CET vérifié ; volet privé du courriel mixte exclu de cette projection | D3 | [YAML](./packets/2026/2026-11-22-minesteggio-drac-public.yaml) | — | — |
| 2026-11-16-001 | 2026-11-16 | Inria–Hivenet — demande documentaire Alvearium et CUPSELI | Inria — PRADA (Mme Amandine Deniau) | Envoi vérifié le 16/11 à 17:24:56 CET ; réponse documentaire attendue, réception non établie | D3 | [YAML](./packets/2026/2026-11-16-inria-hivenet-demande-documentaire.yaml) | [Lisible](./readable/2026/2026-11-16-inria-hivenet-demande-documentaire.md) | — |
| 2026-11-13-001 | 2026-11-13 | ADEME Bénéfriches — retour sur trois évaluations | ADEME — programme Bénéfriches | Sollicitation reçue le 13/11, réponse souhaitée avant le 19/11 ; réponse non retrouvée au 16/11 | D3 | [YAML](./packets/2026/2026-11-13-ademe-benefriches-retour.yaml) | [Lisible](./readable/2026/2026-11-13-ademe-benefriches-retour.md) | — |
| 2026-11-01-001 | 2026-11-01 | Rossignol — alertes reçues en novembre | Témoin privé (anonymisé) | Alertes illustrées des 01/11 et 14/11 ; visite du 16/11 : Rossignol décrit « en pleine forme » et rattaché à Casteli Pochon ; photos non publiées | D2 | [YAML](./packets/2026/2026-11-01-rossignol-alertes-observations.yaml) | — | — |
| 2026-10-22-002 | 2026-10-22 | Musée de la Corse — comité des usagers | Collectivité de Corse — Musée de la Corse | Participation confirmée ; rappel du 25/11 ; rencontre évoquée dans le suivi ; proposition à Elsa Olu préparée, non envoyée au 28/11 ([#163](https://github.com/JeanHuguesRobert/barons-Mariani/issues/163)) | D3 | [YAML](./packets/2026/2026-10-22-musee-corse-comite-usagers.yaml) | [Lisible](./readable/2026/2026-10-22-musee-corse-comite-usagers.md) | — |
| 2026-10-22-001 | 2026-10-22 | CADA — avis demandé sur les traces du courriel vidéo du 11 septembre | CADA — secrétariat général | Accusé de réception du 22/10 ; échec limité à une adresse en copie ; avis sur le fond non retrouvé au 16/11 | D2 | [YAML](./packets/2026/2026-10-22-cada-avis-courriel-video.yaml) | [Lisible (métadonnées)](./readable/2026/2026-10-22-cada-avis-courriel-video.md) | — |
| 2026-10-21-001 | 2026-10-21 | Article 72-5 — transmission de l'amendement d'effectivité | Wanda Mastor — Université de Corse | Courriel et PDF envoyés le 21/10 ; aucune réponse retrouvée dans Gmail du 21 au 26/10 | D4 | — | — | — |
| 2026-10-14-001 | 2026-10-14 | Rossi 1900 — demande de reproduction des pages 136–141 | BnF reproduction (Institut Mariani en copie) | Réponse reçue le 20 octobre : accès Gallica et modalités de reproduction communiqués | D3 | [YAML](./packets/2026/2026-10-14-rossi-bnf-reproduction.yaml) | [Lisible](./readable/2026/2026-10-14-rossi-bnf-reproduction.md) | — |
| 2026-10-14-002 | 2026-10-14 | Contribution et questionnaire — autonomie de la Corse | Commission des lois du Sénat | Quatre réponses administratives reçues du 14 au 16/10 ; examen de fond inconnu | D3 | — | — | — |
| 2026-09-22-001 | 2026-09-22 | Statut de résident — proposition d’un test d’effectivité | Alain Nebbia / Marcel Torracinta | Courriel public envoyé ; réponse attendue | D4 | [YAML](./packets/2026/2026-09-22-statut-resident-effectivite.yaml) | [lisible](./readable/2026/2026-09-22-statut-resident-effectivite.md) | — |
| 2021-02-11-001 | 2021-02-11 | Mariani Village — AUE / Université | AUE / Université de Corse | Réponse institutionnelle contestée ; statut administratif non résolu ; enquête suspendue | D3 | [YAML](./packets/2021/2021-02-11-mariani-village-aue-universite.yaml) | [Lisible](./readable/2021/2021-02-11-mariani-village-aue-universite.md) | — |
| 2026-05-04-001 | 2026-05-04 | Session MareNostrum | Université de Corse | Réponse reçue : négative | D3 | [YAML](./packets/2026/2026-05-04-session_marenostrum.yaml) | [lisible](./readable/2026/2026-05-04-session_marenostrum.md) | [quasi brute masquée](./raw/2026/2026-05-04-session_marenostrum_redacted.eml.md) |
| 2026-05-24-001 | 2026-05-24 | Courrier public — projet de loi constitutionnelle sur la Corse | Six parlementaires corses | Aucune réponse individuelle retrouvée au contrôle Gmail du 21/10/2026 | D4 | [YAML](./packets/2026/2026-05-24-courrier_parlementaires.yaml) | [lisible](./readable/2026/2026-05-24-courrier_parlementaires.md) | [copie publique](./raw/2026/2026-05-24-courrier_parlementaires_redacted.eml.md) |
| 2026-05-25-001 | 2026-05-25 | Autonomie de capacité — contribution Commission des Lois | Florent Boudié / Commission des Lois | Contribution transmise puis officiellement mentionnée dans le rapport n° 2865 | D4 | [YAML](./packets/2026/2026-05-25-autonomie-capacite-commission-lois.yaml) | [lisible](./readable/2026/2026-05-25-demande_audience_boudie.md) | [copie publique](./raw/2026/2026-05-25-demande_audience_boudie_redacted.eml.md) |
| 2026-05-29-001 | 2026-05-29 | Information des parlementaires corses — contribution Autonomie de capacité | Six parlementaires corses | Aucune réponse individuelle retrouvée au contrôle Gmail du 21/10/2026 | D4 | [YAML](./packets/2026/2026-05-29-information_parlementaires_autonomie_capacite.yaml) | [lisible](./readable/2026/2026-05-29-information_parlementaires_autonomie_capacite.md) | [copie publique](./raw/2026/2026-05-29-information_parlementaires_autonomie_capacite.eml.md) |
| 2026-03-11-001 | 2026-03-11 | Clinique du droit — proposition de coopération et relances | Université de Corse / Anne-Marie Luciani | Deux courriels envoyés, rappel oral effectué ; aucune réponse écrite retrouvée lors du contrôle Gmail ciblé du 2026-10-21 | D3 | [YAML](./packets/2026/2026-03-11-clinique-du-droit-cooperation.yaml) | [lisible](./readable/2026/2026-03-11-clinique-du-droit-cooperation.md) | — |\n
## Cas 2026-05-04-001 — MareNostrum / Université de Corse

### Demande

Une proposition a été envoyée à l’Université de Corse dans le contexte d’ICOME.

Le sujet était MareNostrum :

- énergie solaire insulaire ;
- souveraineté computationnelle ;
- inférence IA ;
- coopération méditerranéenne.

Après le refus d’intégrer MareNostrum au programme officiel de la conférence, une demande plus légère a été formulée :

- mise à disposition d’une salle ;
- un soir des 8, 9 ou 10 juin ;
- table ronde informelle ;
- hors programme officiel ;
- durée d’environ 90 minutes ;
- sans demande de budget ;
- avec participation possible de personnes présentes à ICOME si elles le souhaitaient.

### Résultat

Une réponse négative a été reçue le 2026-05-05.

La réponse indiquait que :

- la proposition de session spéciale avait déjà reçu une réponse négative ;
- la demande de salle pour une table ronde informelle hors programme officiel était également refusée.

### Correction

Ce cas avait initialement été interprété comme `aucune réponse détectée`.

L’inspection du fil a montré qu’une réponse avait bien été reçue.

Le registre a été corrigé en conséquence.

Cette correction est méthodologiquement importante : le système doit tracer les faits, et non simplement confirmer des impressions.

## Cas 2026-05-25-001 — Autonomie de capacité / Commission des Lois

### Contexte public

Dans un entretien publié par Corse-Matin le 25 mai 2026, Florent Boudié, rapporteur du projet constitutionnel relatif à la Corse à l’Assemblée nationale, indiquait vouloir échanger avec :

- les institutions ;
- la Collectivité ;
- l’État ;
- les acteurs socio-économiques ;
- les acteurs associatifs ;
- les acteurs culturels.

Il indiquait également vouloir aller au contact de chacun, y compris de sensibilités non représentées à l’Assemblée de Corse.

### Demande initiale

Le 25 mai 2026 à 09:44, une demande d’audience a été adressée par la voie officielle à Florent Boudié, avec copie au secrétariat de la commission des Lois et à l’Institut Mariani.

Cette demande présentait une contribution associative et citoyenne autour de l’Autonomie de Capacité :

- distinction entre autonomie institutionnelle et capacité réelle d’agir ;
- nécessité d’éviter une autonomie seulement formelle ou procédurale ;
- place des acteurs associatifs et territoriaux ;
- expérimentation territoriale ;
- approche ouverte, documentée, vérifiable et non partisane.

Formule centrale :

> L’autonomie juridique ne produira ses effets que si elle devient une véritable autonomie de capacité, c’est-à-dire une capacité effective d’agir, de produire, de protéger, d’expérimenter et de transmettre.

### Réponse de la Commission

Le 28 mai 2026 à 19:35, le service de la commission des Lois a répondu que :

- le cycle d’auditions était terminé ;
- le texte devait être débattu prochainement en commission ;
- aucun créneau supplémentaire ne pouvait être ajouté ;
- une contribution écrite pouvait néanmoins être transmise ;
- cette contribution pourrait être mentionnée dans le rapport sur le projet de loi constitutionnelle, au même titre que les auditions réalisées ;
- le format était libre ;
- l’envoi était souhaité d’ici la fin de la semaine suivante afin d’être pris en compte avant les débats en séance publique.

### Contribution transmise

Le 28 mai 2026 à 23:44, une contribution écrite a été transmise avec un lien GitHub public :

- [Contribution Commission des Lois — Autonomie de Capacité](https://github.com/JeanHuguesRobert/barons-Mariani/blob/main/research/contribution_commission_lois_autonomie_capacite.md)

Le message précisait que la contribution :

- faisait suite à la réponse du service de la commission des Lois ;
- concernait le projet de loi constitutionnelle pour une Corse autonome au sein de la République ;
- proposait un point d’amélioration ciblé ;
- visait à préciser que l’autonomie reconnue à la Corse doit être orientée vers une capacité effective de réponse aux déséquilibres spécifiques du territoire ;
- était issue de travaux associatifs et citoyens ouverts, conduits dans le cadre de C.O.R.S.I.C.A. et de l’Institut Mariani ;
- avait été structurée avec l’aide d’outils d’intelligence artificielle ;
- restait placée sous l’arbitrage et la responsabilité exclusive de Jean Hugues Noël Robert.

Formule méthodologique :

> Sa rédaction a été structurée avec l'aide d'outils d'intelligence artificielle, sous mon arbitrage et ma responsabilité exclusive. Cette transparence méthodologique est volontaire : elle illustre la possibilité d'utiliser l'IA comme outil de clarification sans lui transférer la responsabilité de l'acte.

### Suites du 29 mai 2026

Le 29 mai 2026 à 06:32, les parlementaires corses et des contacts institutionnels de la Collectivité de Corse ont été informés de la contribution transmise à la commission des Lois.

Le 29 mai 2026 à 06:40, un message d’archive a été envoyé à l’Institut Mariani afin de corriger l’absence de copie dans l’envoi précédent.

Ces deux suites ne constituent pas des cas autonomes : elles prolongent le même dossier institutionnel et sont donc suivies dans le paquet consolidé.

### Statut actuel

Le statut est désormais : `contribution transmise ; représentants corses informés ; archive Institut Mariani effectuée`.

Points à surveiller :

- accusé de réception éventuel ;
- publication du rapport de la commission des Lois ;
- mention éventuelle de la contribution ;
- amendements ou débats en commission ;
- débats en séance publique ;
- préparation ultérieure de la loi organique.

### Point méthodologique

Ce cas ne prouve pas une prise en compte politique ou normative de l’Autonomie de Capacité.

Il établit en revanche qu’une contribution écrite documentée a été transmise dans le canal institutionnel pertinent, après transformation d’une demande d’audience impossible en trace parlementaire potentiellement mentionnable.

La mention explicite de l’aide de l’IA illustre la doctrine de traçabilité des actes : l’IA assiste, structure et clarifie, mais ne porte pas la responsabilité de l’acte.

## Couche interprétative générale

Ces cas peuvent illustrer une difficulté plus générale à établir des coopérations locales ou institutionnelles autour d’initiatives ouvertes, bénévoles et d’intérêt général.

Ils ne démontrent pas, à eux seuls, une thèse générale.

Ils constituent des cas documentés, destinés à être accumulés, comparés, corrigés et discutés dans le temps.

## Documents liés

Méthode générique :

- [Interaction Packets dans cogentia](https://github.com/JeanHuguesRobert/cogentia/tree/main/interaction_packets)
- [Architecture de la méthode](https://github.com/JeanHuguesRobert/cogentia/blob/main/interaction_packets/architecture.md)
- [Package réutilisable](https://github.com/JeanHuguesRobert/cogentia/blob/main/interaction_packets/PACKAGE.md)

Traces personnelles :

- [Registre personnel](./mail_trace.md)
- [Politique d’archivage](./archive_policy.md)

## Règle

Les faits d’abord.

Les interprétations ensuite.

Les corrections doivent rester visibles lorsqu’elles sont importantes.
<!-- BEGIN_AUTO: backlinks -->
### Backlinks

*These documents link to this file:*
- [Test du critère Rossignol](https://github.com/JeanHuguesRobert/barons-Mariani/blob/main/research/test_critere_rossignol.md)
- [Individual and Collective Digital Twins](https://github.com/JeanHuguesRobert/cogentia/blob/main/research/individual_and_collective_digital_twins.md)
- [Inria–Hivenet — demande de documents sur Alvearium et CUPSELI](readable/2026/2026-11-16-inria-hivenet-demande-documentaire.md)
- [Interaction lisible — Clinique du droit / Université de Corse](readable/2026/2026-03-11-clinique-du-droit-cooperation.md)
- [Interaction lisible — Courrier public aux parlementaires corses (projet de loi constitutionnelle)](readable/2026/2026-05-24-courrier_parlementaires.md)
- [Interaction lisible — Demande de reproduction Rossi 1900 à la BnF](readable/2026/2026-10-14-rossi-bnf-reproduction.md)
- [Interaction lisible — Session MareNostrum / Université de Corse](readable/2026/2026-05-04-session_marenostrum.md)
- [Research Index — Jean Hugues Noël Robert (Profile / Entry Point)](../research/index.md)
- [SOLENT — recherche du document historique style.h (Perform / Sage)](readable/2026/2026-12-21-solent-style-h.md)
<!-- END_AUTO: backlinks -->
## Actualité vérifiée du 14 octobre 2026 — Commission des lois du Sénat

Une demande du secrétariat de la commission des lois sollicitait la transmission en format Word d'une contribution C.O.R.S.I.C.A. relative au projet constitutionnel n° 782. Réponse envoyée à 12 h 22 avec **une seule pièce Word**. Les PDF et Markdown ont été conservés dans un brouillon distinct non envoyé. La réception définitive, l'exploitation parlementaire et tout dépôt de l'amendement citoyen sont **non établis**. Voir le [registre chronologique public](mail_trace.md) et les [sources documentaires du dossier sénatorial](https://github.com/JeanHuguesRobert/barons-Mariani/blob/main/research/autonomia/dossier_rapporteur_senat_2026-10-09.md).
