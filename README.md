# Analyse de risques EBIOS RM : une mutuelle face aux risques de ses prestataires

Étude de risques numériques menée avec la méthode EBIOS Risk Manager, centrée sur les prestataires d'une mutuelle et en particulier l'opérateur de tiers payant.

Version 1.0 · décembre 2026

Auteure : Rania – [LinkedIn](https://www.linkedin.com/in/rania-amil/)

## Cadre de l'étude

Mamori est une mutuelle fictive : ce dossier est un exercice de portfolio en gouvernance, risques et conformité, pas une mission réelle. L'étude a été conduite dans CISO Assistant, un outil open source, avec la méthode EBIOS Risk Manager de l'ANSSI en mode Express : les ateliers 1 à 4 figurent dans le cadrage, et l'analyse de risque porte l'atelier 5, le traitement du risque. Le périmètre couvre la gestion des adhérents, les remboursements et le tiers payant ; le thème est le risque lié aux prestataires.

## Résultats en bref

| ID | Scénario | Niveau actuel → résiduel |
|---|---|---|
| R.01 | Accès aux dossiers adhérents détourné via le gestionnaire délégué | Élevé → Moyen |
| R.02 | Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Moyen → Moyen |
| R.03 | Extraction en masse avec des comptes de professionnels de santé compromis | Élevé → Moyen |
| R.04 | Ransomware sur la plateforme de l'opérateur de tiers payant | Élevé → Faible |
| R.05 | Ransomware sur l'infrastructure de l'hébergeur | Moyen → Faible |
| R.06 | Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Moyen → Faible |
| R.07 | Modification de coordonnées bancaires via le gestionnaire délégué | Élevé → Moyen |
| R.08 | Notification tardive ou incomplète à la CNIL ou à l'ACPR après un incident chez un prestataire | Moyen → Faible |

Plan de traitement : 9 mesures additionnelles (M1 à M9), réparties en 3 vagues.
- Priorité 1, échéance 31/03/2027 : M1, M3, M6.
- Priorité 2, échéance 30/06/2027 : M2, M4, M5, M8, M9 ; priorité 3, échéance 30/09/2027 : M7.

Audit ISO 27001:2022 de départ : le diagnostic initial porte sur 20 mesures de l'Annexe A de la norme ISO/IEC 27001:2022 : 5 conformes, 13 partiellement conformes et 2 non conformes.
L'outil compte 123 entrées évaluables dans son référentiel (30 clauses du SMSI et 93 mesures de l'Annexe A) ; 103 ne sont pas évaluées (les 30 clauses et 73 mesures de l'Annexe A).

## Lire le dossier

| Document | Contenu |
|---|---|
| [01 – Cadrage de l'étude](docs/01-cadrage-etude.md) | Objectifs, périmètre, rôles (RACI) et résultats des ateliers 1 à 4. |
| [02 – Registre des risques](docs/02-registre-des-risques.md) | Les 8 scénarios, avec une fiche par scénario et les risques résiduels à faire accepter. |
| [03 – Plan de traitement](docs/03-plan-de-traitement.md) | Les mesures M1 à M9 et E1 à E12, leurs freins, la couverture des scénarios et le suivi des risques. |
| [04 – Synthèse pour la Direction](docs/04-synthese-direction.md) ([Word](docs/04-synthese-direction.docx)) | L'essentiel en deux pages et les décisions demandées. |
| [05 – Audit ISO 27001:2022 : état initial](docs/05-audit-iso27001-etat-initial.md) | Les 20 exigences évaluées, leurs observations et leurs mesures liées. |
| [06 – Notes sur l'outil et les exports](docs/06-notes-outil.md) | Champs non utilisés, particularités des CSV et des PDF produits par l'outil. |

- [exports/](exports/) : exports de l'outil, trois CSV (scénarios, mesures appliquées, exigences de l'audit) et deux PDF (rapport d'analyse de risque, plan d'action).
- [captures/](captures/) : huit captures d'écran de l'outil (étude, registre, matrice, plan d'action, audit).

## Limites et choix de l'auteur

- Les niveaux de gravité et de vraisemblance sont des jugements de l'auteure, sans statistiques.
- Les mesures additionnelles sont « à faire » : le risque résiduel est un objectif, pas un constat.
- Aucun risque inhérent n'est évalué : l'étude donne seulement le niveau actuel et le niveau résiduel.
- La stratégie de traitement « Atténuer » est retenue pour tous les scénarios.
- Les coûts des mesures ne sont pas chiffrés : seul l'effort est estimé, de façon qualitative.
- L'étude utilise le mode Express de l'outil ; les particularités de l'outil sont décrites dans [docs/06](docs/06-notes-outil.md).

## Transparence

Rédaction et relecture réalisées avec l'aide d'outils d'IA ; les choix de méthode, les évaluations et les validations sont ceux de l'auteure.

## Licence et références

Les documents et exports de ce dépôt sont publiés sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr) (texte dans le fichier [LICENSE](LICENSE)). Les contenus tiers restent soumis à leurs propres conditions : intitulés et textes du catalogue ISO/IEC 27001:2022 repris par l'outil, référentiel NIST CSF 2.0, guide EBIOS RM de l'ANSSI. Cette licence n'accorde aucun droit sur les textes de la norme. L'outil utilisé est CISO Assistant (licence AGPL-3.0 pour l'édition Community) ; il n'est pas redistribué ici.

Références :
- Guide EBIOS Risk Manager, ANSSI : [page de la méthode](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/).
- NIST Cybersecurity Framework (CSF) 2.0.
- ISO/IEC 27001:2022.

## Summary in English

This repository is a training project: an EBIOS Risk Manager analysis of Mamori, a fictional French mutual health insurer (mutuelle).
It focuses on risks coming from service providers, especially the third-party payment operator.
The scope covers member management, reimbursements and third-party payment.
The study was carried out in CISO Assistant, an open-source tool, in Express mode.
Eight risk scenarios were retained: four are High today and four are Medium.
Once the nine additional measures M1 to M9 are in place, no scenario stays High: four are Medium and four are Low.
The measures are planned in three waves: 31/03/2027, 30/06/2027 and 30/09/2027.
The starting point is an ISO/IEC 27001:2022 assessment of 20 Annex A controls: 5 compliant, 13 partially compliant and 2 non-compliant.
The tool lists 123 assessable entries (30 ISMS clauses + 93 Annex A controls); 103 are not assessed (the 30 clauses and 73 Annex A controls).
Risk levels are the author's judgements, the measures are not yet deployed, and their costs are not estimated.
All documents are in French and published under CC BY 4.0.
