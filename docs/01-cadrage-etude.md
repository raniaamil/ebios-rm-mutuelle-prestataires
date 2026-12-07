# Cadrage de l'étude et ateliers 1 à 4

Version 1.0 · novembre 2026

Ce document résume le cadrage de l'étude EBIOS RM et les résultats des ateliers 1 à 4. L'atelier 5 (traitement du risque) est détaillé dans le registre des risques et le plan de traitement.

## 1. Objet, périmètre et contexte

L'étude porte sur Mamori, une mutuelle santé entièrement inventée pour ce projet. Aucune donnée réelle n'est utilisée.

Objectifs de l'étude :

- apprécier les risques numériques liés aux prestataires de la mutuelle, en particulier l'opérateur de tiers payant ;
- alimenter le registre des risques et le plan de traitement ;
- éclairer la décision de la Direction sur les risques à accepter ;
- servir de base à un projet suivant : un mini-SMSI ISO 27001 et une cartographie DORA.

Périmètre : gestion des adhérents, remboursements et tiers payant.

Hors périmètre : placements financiers, fonctions support internes, réseau de soins propre.

Contexte : l'étude s'inspire d'incidents rapportés publiquement touchant des prestataires de tiers payant et des mutuelles, notamment la cyberattaque subie en mai 2026 par l'opérateur de tiers payant Almerys (sources : [communication d'Alan](https://alan.com/fr-fr/blog/tout-alan/a/incident-securite-almerys) ; [analyse de Leto](https://www.leto.legal/news/almerys-fuite-donnees-tiers-payant-mutuelles-mai-2026)). Les conséquences retenues pour Mamori sont des hypothèses d'étude. Les chiffres revendiqués par des attaquants ne sont pas présentés comme des faits.

Contrainte : l'étude est menée en mode Express. Pour chaque chemin d'attaque, seul le mode opératoire le plus vraisemblable est décrit et coté.

## 2. Hypothèses de cadrage

Pour que le cas soit réaliste, l'étude pose les hypothèses suivantes :

- Mamori est une mutuelle de taille moyenne : environ 210 000 adhérents et 320 salariés.
- Mamori est soumise à Solvabilité II, donc à DORA.
- Le tiers payant est confié à un opérateur externe unique, relié aux professionnels de santé par un portail de prise en charge.

DORA s'applique aux entreprises d'assurance et de réassurance relevant du régime Solvabilité II (voir la [notice de l'ACPR du 18 décembre 2024 sur le cadre de gestion des risques liés aux TIC (DORA)](https://acpr.banque-france.fr/system/files/2024-12/20241218_Notice_DORA_TIC.pdf)).

## 3. Rôles et responsabilités

La matrice RACI n'est pas saisie dans l'outil : aucun cadre RACI n'est chargé dans l'instance. Elle est donnée ici.

R : réalise. A : approuve et rend compte (une seule fonction par ligne). C : consulté. I : informé.

| Activité | Direction | RSSI | DPO | DSI | Service remboursements |
|---|---|---|---|---|---|
| Cadrage et périmètre (atelier 1) | A | R | C | C | C |
| Socle de sécurité (audit ISO 27001 initial) | I | A/R | C | C | I |
| Sources de risque (atelier 2) | I | A/R | I | C | I |
| Écosystème et scénarios stratégiques (atelier 3) | I | A/R | C | C | C |
| Scénarios opérationnels (atelier 4) | I | A/R | I | C | C |
| Traitement du risque et plan d'action (atelier 5) | A | R | C | C | C |
| Acceptation du risque résiduel | A/R | C | C | C | I |
| Mesures M1 et M2 (exigences et évaluation des prestataires) | I | A/R | C (M1 uniquement, notification à la CNIL) | C | I |
| Mesures M3, M4, M5, M7 et M8 (portées par la DSI) | I | C | C (M5 uniquement) | A/R | I |
| Mesure M6 (double validation des changements de coordonnées bancaires) | A/R | C | I | C | C |
| Mesure M9 (procédure de notification à la CNIL et à l'ACPR) | C | A/R | C | C | I |

Les fonctions A/R des lignes M1 à M9 correspondent aux responsables du [plan de traitement](03-plan-de-traitement.md).

## 4. Atelier 1 : cadrage et socle de sécurité

### Actifs (10)

| Actif | Type |
|---|---|
| Encaisser les cotisations et gérer les coordonnées bancaires | Valeur métier |
| Gérer les adhésions et le dossier adhérent | Valeur métier |
| Protéger les données de santé et le numéro de Sécurité sociale | Valeur métier |
| Rembourser les soins et assurer le tiers payant | Valeur métier |
| Respecter les obligations réglementaires et assurer la continuité | Valeur métier |
| Comptes et postes du service remboursements (interne) | Bien support |
| Hébergement cloud (prestataire) | Bien support |
| Logiciel de gestion des adhérents (éditeur, SaaS) | Bien support |
| Numérisation du courrier et des pièces justificatives (prestataire) | Bien support |
| Opérateur de tiers payant (prestataire) et portail de prise en charge | Bien support |

Le bien support « Numérisation du courrier et des pièces justificatives (prestataire) » est assuré par le gestionnaire délégué des dossiers adhérents, partie prenante de l'atelier 3.

### Événements redoutés (6)

| Événement redouté | Gravité | Qualifications |
|---|---|---|
| Fuite massive de données de santé et de numéros de Sécurité sociale | Critique | Confidentialité, Image, Juridique |
| Coordonnées bancaires ou prélèvements détournés | Important | Financier, Intégrité |
| Notification tardive ou incomplète à la CNIL ou à l'ACPR après un incident chez un prestataire | Important | Gouvernance, Juridique |
| Remboursements faussés ou détournés | Important | Financier, Intégrité |
| Tiers payant à l'arrêt plusieurs jours | Important | Disponibilité, Financier, Image |
| Dossiers adhérents inaccessibles ou corrompus plusieurs jours | Significatif | Disponibilité, Intégrité |

### Socle de sécurité

Le socle de sécurité est un audit de conformité ISO 27001:2022 initial, mené sur une sélection d'exigences. Ses résultats sont présentés dans la [synthèse pour la Direction](04-synthese-direction.md) et détaillés exigence par exigence dans l'[état initial de l'audit](05-audit-iso27001-etat-initial.md).

## 5. Atelier 2 : sources de risque

Sept couples source de risque / objectif visé ont été évalués ; trois sont retenus.

| Source de risque | Objectif visé | Motivation | Ressources | Pertinence |
|---|---|---|---|---|
| Crime organisé | Voler et revendre des données de santé et des numéros de Sécurité sociale d'adhérents | Fort | Important | Très pertinent |
| Crime organisé | Bloquer le tiers payant et les dossiers adhérents pour obtenir une rançon | Significatif | Important | Assez pertinent |
| Tiers opportuniste | Détourner des remboursements ou des prélèvements | Significatif | Limité | Partiellement pertinent |

Dans l'outil, la source du troisième couple est classée dans la catégorie « Autre » ; son objectif visé précise qu'il s'agit d'un tiers opportuniste.

### Couples évalués et non retenus (4)

| Source de risque | Objectif visé | Pertinence |
|---|---|---|
| Autre | Collaborateur interne ou prestataire : détourner des données ou des remboursements | Partiellement pertinent |
| État | Espionnage : obtenir des informations stratégiques sur le secteur de la santé et de la protection sociale | Partiellement pertinent |
| Activiste | Influence : dénoncer ou discréditer la mutuelle et publier des données pour faire pression | Non pertinent |
| Amateur | Challenge et amusement : tester ses compétences en s'introduisant dans le système d'information | Non pertinent |

Les quatre couples non retenus ne sont rattachés à aucun événement redouté de l'étude ; leur pertinence est « Partiellement pertinent » (deux) ou « Non pertinent » (deux).

## 6. Atelier 3 : écosystème et scénarios stratégiques

### Parties prenantes (5)

| Partie prenante | Type | Criticité actuelle | Criticité résiduelle | Zone (état actuel) |
|---|---|---|---|---|
| Gestionnaire délégué des dossiers adhérents | Fournisseur | 2.25 | 0.67 | Danger |
| Hébergeur du système d'information | Fournisseur | 1.33 | 1 | Contrôle |
| Opérateur de tiers payant | Fournisseur | 2 | 1 | Contrôle |
| Professionnels de santé | Partenaire | 1 | 0.5 | Veille |
| Éditeur du logiciel de gestion | Fournisseur | 1.5 | 0.67 | Contrôle |

Les professionnels de santé sont en zone de veille, mais ils sont retenus : leurs comptes sont le point d'entrée du troisième couple source de risque / objectif visé.

### Scénarios stratégiques (3) et chemins d'attaque (7)

| Scénario stratégique | Gravité | Chemin d'attaque | Partie prenante utilisée |
|---|---|---|---|
| S1 : Vol et revente de données de santé | Critique | S1-1 : Accès aux dossiers adhérents détourné via le gestionnaire délégué | Gestionnaire délégué des dossiers adhérents |
| | | S1-2 : Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Éditeur du logiciel de gestion |
| | | S1-3 : Extraction en masse avec des comptes de professionnels de santé compromis | Professionnels de santé |
| S2 : Blocage du tiers payant contre rançon | Important | S2-1 : Ransomware sur la plateforme de l'opérateur de tiers payant | Opérateur de tiers payant |
| | | S2-2 : Ransomware sur l'infrastructure de l'hébergeur | Hébergeur du système d'information |
| S3 : Détournement de remboursements | Important | S3-1 : Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Professionnels de santé |
| | | S3-2 : Modification de coordonnées bancaires via le gestionnaire délégué | Gestionnaire délégué des dossiers adhérents |

## 7. Atelier 4 : scénarios opérationnels

La cotation est faite en mode Express : pour chaque chemin d'attaque, l'étude cote uniquement le mode opératoire le plus vraisemblable.

| ID | Chemin d'attaque | Vraisemblance | Gravité | Niveau | Chaîne d'actions élémentaires |
|---|---|---|---|---|---|
| R.01 | S1-1 : Accès aux dossiers adhérents détourné via le gestionnaire délégué | Très vraisemblable | Critique | Élevé | A1 → A2 → A3 → A6 → A8 |
| R.02 | S1-2 : Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Vraisemblable | Critique | Moyen | A1 → A4 → A7 → A6 → A8 |
| R.03 | S1-3 : Extraction en masse avec des comptes de professionnels de santé compromis | Très vraisemblable | Critique | Élevé | A1 → A2 → A3 → A8 |
| R.04 | S2-1 : Ransomware sur la plateforme de l'opérateur de tiers payant | Très vraisemblable | Important | Élevé | A1 → A2 → A7 → A9 |
| R.05 | S2-2 : Ransomware sur l'infrastructure de l'hébergeur | Vraisemblable | Important | Moyen | A1 → A5 → A7 → A9 |
| R.06 | S3-1 : Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Vraisemblable | Important | Moyen | A1 → A2 → A3 → A10 |
| R.07 | S3-2 : Modification de coordonnées bancaires via le gestionnaire délégué | Très vraisemblable | Important | Élevé | A1 → A12 → A11 |

Actions élémentaires :

| Code | Action |
|---|---|
| A1 | Repérer la cible en sources ouvertes |
| A2 | Hameçonnage ciblé d'un employé ou d'un professionnel |
| A3 | Utiliser des identifiants volés sur un accès légitime |
| A4 | Piéger une mise à jour ou une maintenance à distance |
| A5 | Attaquer un service exposé sur Internet |
| A6 | Cartographier les bases de données utiles |
| A7 | Élever ses droits et se déplacer dans le réseau |
| A8 | Extraire en masse les données des adhérents |
| A9 | Chiffrer serveurs et sauvegardes (ransomware) |
| A10 | Déposer de fausses demandes de remboursement |
| A11 | Modifier des coordonnées bancaires |
| A12 | Se faire passer pour un adhérent auprès du gestionnaire |

Le huitième scénario du registre, R.08 (notification tardive ou incomplète à la CNIL ou à l'ACPR), est un risque de gouvernance et de conformité. Il ne découle d'aucun chemin d'attaque et n'a pas de scénario opérationnel.

## 8. Suite

- [Registre des risques](02-registre-des-risques.md) : les 8 scénarios, leurs mesures et leurs niveaux actuel et résiduel.
- [Plan de traitement](03-plan-de-traitement.md) : les mesures M1 à M9, leurs responsables et leurs échéances.
- [Synthèse pour la Direction](04-synthese-direction.md) : l'essentiel en deux pages et les décisions demandées.
- [Audit ISO 27001:2022 : état initial](05-audit-iso27001-etat-initial.md) : les 20 exigences évaluées et leurs mesures liées.
