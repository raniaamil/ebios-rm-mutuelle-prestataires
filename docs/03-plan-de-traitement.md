# Plan de traitement des risques

Version 1.0 · décembre 2026

## Objet

Ce document décrit les mesures qui traitent les huit scénarios du registre des risques (voir [02-registre-des-risques.md](02-registre-des-risques.md)). Il distingue les mesures additionnelles, à mettre en place, et les mesures existantes, déjà en place.

## Mesures additionnelles M1 à M9

Ordre : priorité P1, puis P2, puis P3, puis échéance. La colonne Actifs donne le nombre d'actifs reliés à la mesure ; le détail suit le tableau.

| ID | Intitulé | Catégorie | Fonction de sécurité | Exigences ISO 27001:2022 (Annexe A) | Responsable | Priorité | Échéance | Impact | Effort | Coût | Scénarios traités | Actifs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M1 | Clauses de sécurité et de notification d'incident dans les contrats prestataires | Processus | Gouverner | A.5.19 Sécurité de l'information dans les relations avec les fournisseurs<br>A.5.20 La sécurité de l'information dans les accords conclus avec les fournisseurs<br>A.5.21 Gestion de la sécurité de l'information dans la chaîne d'approvisionnement des technologies de l'information et de la communication (TIC)<br>A.5.24 Planification et préparation de la gestion des incidents de sécurité de l'information | RSSI | P1 | 31/03/2027 | Haut | Moyen | non chiffré | R.01, R.02, R.04, R.05, R.07, R.08 | 4 |
| M3 | Authentification forte obligatoire sur tous les accès aux données Mamori | Technique | Protéger | A.5.17 Informations d'authentification<br>A.8.5 Authentification sécurisée | DSI | P1 | 31/03/2027 | Très haut | Moyen | non chiffré | R.01, R.03, R.04, R.06, R.07 | 5 |
| M6 | Double validation de tout changement de coordonnées bancaires | Processus | Protéger | A.5.3 Séparation des tâches | Direction | P1 | 31/03/2027 | Haut | Petit | non chiffré | R.06, R.07 | 2 |
| M2 | Évaluation de sécurité du prestataire avant contrat puis chaque année | Processus | Gouverner | A.5.19 Sécurité de l'information dans les relations avec les fournisseurs<br>A.5.21 Gestion de la sécurité de l'information dans la chaîne d'approvisionnement des technologies de l'information et de la communication (TIC)<br>A.5.22 Surveillance, révision et gestion des changements des services fournisseurs<br>A.5.23 Sécurité de l'information dans l'utilisation de services en nuage | RSSI | P2 | 30/06/2027 | Moyen | Moyen | non chiffré | R.01, R.02, R.04, R.05, R.07 | 4 |
| M4 | Droits d'accès minimaux et revue régulière des comptes prestataires | Processus | Protéger | A.5.15 Contrôle d'accès<br>A.5.18 Droits d'accès | DSI | P2 | 30/06/2027 | Moyen | Petit | non chiffré | R.01, R.03, R.06, R.07 | 4 |
| M5 | Journalisation et alerte sur les extractions en masse de données adhérents | Technique | Détecter | A.8.15 Journalisation<br>A.8.16 Activités de surveillance | DSI | P2 | 30/06/2027 | Haut | Grand | non chiffré | R.01, R.03 | 3 |
| M8 | Sauvegardes testées et plan de repli du tiers payant | Technique | Récupérer | A.8.13 Sauvegarde des informations<br>A.5.30 Préparation des TIC pour la continuité d'activité | DSI | P2 | 30/06/2027 | Haut | Grand | non chiffré | R.04, R.05 | 4 |
| M9 | Procédure écrite de notification à la CNIL et à l'ACPR, testée chaque année | Processus | Répondre | A.5.5 Contact avec les autorités<br>A.5.24 Planification et préparation de la gestion des incidents de sécurité de l'information | RSSI | P2 | 30/06/2027 | Moyen | Petit | non chiffré | R.08 | 1 |
| M7 | Validation des mises à jour de l'éditeur avant déploiement | Processus | Protéger | A.8.32 Gestion des changements<br>A.5.21 Gestion de la sécurité de l'information dans la chaîne d'approvisionnement des technologies de l'information et de la communication (TIC) | DSI | P3 | 30/09/2027 | Faible | Petit | non chiffré | R.02 | 1 |

Note sur le coût : le [guide EBIOS RM de l'ANSSI](https://messervices.cyber.gouv.fr/documents-guides/250129_np_anssi_guide_ebios_fr_final_collection_WEB.pdf) (version 1.5, atelier 5) demande, pour chaque mesure, une estimation du coût ou de la complexité. L'étude retient la complexité (colonne Effort) ; les coûts en euros ne sont pas chiffrés, faute de données pour une mutuelle inventée.

Note sur l'impact et l'effort : ce sont les valeurs saisies dans l'outil pour chaque mesure.

### Freins et difficultés

Ces freins sont le jugement de l'auteur ; ils sont à confirmer avec chaque responsable.

| Mesure | Principaux freins |
|---|---|
| M1 | Un prestataire peut refuser de modifier un contrat en cours. Mamori n'a du poids qu'à la signature, au renouvellement ou par avenant, et l'opérateur de tiers payant est difficile à remplacer. |
| M2 | Les prestataires répondent de façon inégale aux questionnaires (certificats génériques, délais). Il faut construire une grille d'évaluation, et la charge annuelle repose sur le RSSI. |
| M3 | L'opérateur de tiers payant et l'éditeur du logiciel doivent proposer la double authentification, ce que Mamori ne maîtrise pas. Les équipes de remboursement, très sollicitées, peuvent y voir une contrainte. |
| M4 | Mamori voit mal les comptes créés côté prestataire. La revue suppose un échange régulier avec chaque prestataire et avec les métiers. |
| M5 | Dépend des journaux que l'hébergeur et l'éditeur acceptent de fournir. Les seuils d'alerte sont à régler pour éviter les fausses alertes, et personne ne traite les alertes en continu. |
| M6 | Ralentit un peu le traitement des demandes. Les gestionnaires doivent rappeler l'adhérent ou le prestataire sur un numéro déjà connu. |
| M7 | Priorité basse, car elle dépend de l'éditeur (calendrier des mises à jour). Elle suppose une procédure de test que l'éditeur doit rendre possible. |
| M8 | Effort le plus lourd du plan. Le repli doit être testé avec l'opérateur, qui doit y participer. |
| M9 | Effort faible, mais il faut coordonner RSSI, DPO et direction, et tenir réellement l'exercice chaque année. |

## Actifs reliés à chaque mesure

Les actifs listés sont ceux reliés à la mesure dans l'outil ; une mesure peut aussi protéger indirectement d'autres actifs via les scénarios qu'elle traite.

| ID | Nombre | Actifs reliés |
|---|---|---|
| M1 | 4 | Hébergement cloud (prestataire) ; Logiciel de gestion des adhérents (éditeur, SaaS) ; Numérisation du courrier et des pièces justificatives (prestataire) ; Opérateur de tiers payant (prestataire) et portail de prise en charge |
| M2 | 4 | Hébergement cloud (prestataire) ; Logiciel de gestion des adhérents (éditeur, SaaS) ; Numérisation du courrier et des pièces justificatives (prestataire) ; Opérateur de tiers payant (prestataire) et portail de prise en charge |
| M3 | 5 | Hébergement cloud (prestataire) ; Logiciel de gestion des adhérents (éditeur, SaaS) ; Numérisation du courrier et des pièces justificatives (prestataire) ; Opérateur de tiers payant (prestataire) et portail de prise en charge ; Comptes et postes du service remboursements (interne) |
| M4 | 4 | Hébergement cloud (prestataire) ; Logiciel de gestion des adhérents (éditeur, SaaS) ; Numérisation du courrier et des pièces justificatives (prestataire) ; Opérateur de tiers payant (prestataire) et portail de prise en charge |
| M5 | 3 | Hébergement cloud (prestataire) ; Logiciel de gestion des adhérents (éditeur, SaaS) ; Protéger les données de santé et le numéro de Sécurité sociale |
| M6 | 2 | Encaisser les cotisations et gérer les coordonnées bancaires ; Logiciel de gestion des adhérents (éditeur, SaaS) |
| M7 | 1 | Logiciel de gestion des adhérents (éditeur, SaaS) |
| M8 | 4 | Hébergement cloud (prestataire) ; Opérateur de tiers payant (prestataire) et portail de prise en charge ; Rembourser les soins et assurer le tiers payant ; Respecter les obligations réglementaires et assurer la continuité |
| M9 | 1 | Respecter les obligations réglementaires et assurer la continuité |

## Mesures existantes E1 à E12

Ces mesures proviennent de l'audit de conformité initial (socle ISO 27001).

| ID | Intitulé | Exigence(s) ISO 27001:2022 (Annexe A) | Fonction de sécurité | Responsable | Scénarios où elle est comptée |
|---|---|---|---|---|---|
| E1 | Accès aux applications accordé par profil métier | A.5.15 Contrôle d'accès | Protéger | DSI | R.01, R.02, R.03, R.06, R.07 |
| E2 | Revue annuelle des droits d'accès | A.5.18 Droits d'accès | Protéger | DSI | R.01, R.03, R.06, R.07 |
| E3 | Vérifications de sécurité à la signature du contrat prestataire | A.5.19 Sécurité de l'information dans les relations avec les fournisseurs | Gouverner | RSSI | R.02, R.04, R.05, R.08 |
| E4 | Clauses de sécurité générales dans les contrats prestataires | A.5.20 La sécurité de l'information dans les accords conclus avec les fournisseurs | Gouverner | RSSI | R.02, R.04, R.05, R.08 |
| E5 | Chiffrement des données sensibles et des données hébergées dans le cloud | A.8.24 Utilisation de la cryptographie<br>A.5.23 Sécurité de l'information dans l'utilisation de services en nuage | Protéger | DSI | R.01, R.02, R.03 |
| E6 | Procédure interne de gestion des incidents et canal de signalement | A.5.24 Planification et préparation de la gestion des incidents de sécurité de l'information<br>A.5.26 Réponse aux incidents de sécurité de l'information<br>A.6.8 Déclaration des événements de sécurité de l'information | Répondre | RSSI | R.01, R.02, R.04, R.05, R.07, R.08 |
| E7 | Sauvegardes régulières avec restauration testée | A.8.13 Sauvegarde des informations | Protéger | DSI | R.04, R.05 |
| E8 | Plan de continuité d'activité existant | A.5.30 Préparation des TIC pour la continuité d'activité | Récupérer | Direction | R.04, R.05 |
| E9 | Double authentification exigée pour les administrateurs | A.8.5 Authentification sécurisée | Protéger | DSI | R.01, R.03, R.06 |
| E10 | Conservation des journaux d'activité | A.8.15 Journalisation | Protéger | DSI | R.01, R.02, R.03, R.06, R.07 |
| E11 | Formation annuelle de sensibilisation du personnel | A.6.3 Sensibilisation, enseignement et formation en sécurité de l'information | Protéger | RSSI | R.01, R.03, R.06, R.07 |
| E12 | Délégué à la protection des données et registre des traitements | A.5.34 Protection de la vie privée et des données à caractère personnel (DCP) | Gouverner | DPO | R.01, R.08 |

## Matrice de couverture : scénarios et mesures additionnelles

| Scénario | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 |
|---|---|---|---|---|---|---|---|---|---|
| R.01 | x | x | x | x | x |  |  |  |  |
| R.02 | x | x |  |  |  |  | x |  |  |
| R.03 |  |  | x | x | x |  |  |  |  |
| R.04 | x | x | x |  |  |  |  | x |  |
| R.05 | x | x |  |  |  |  |  | x |  |
| R.06 |  |  | x | x |  | x |  |  |  |
| R.07 | x | x | x | x |  | x |  |  |  |
| R.08 | x |  |  |  |  |  |  |  | x |
| Total | 6 | 5 | 5 | 4 | 2 | 2 | 1 | 2 | 1 |

## Règles de désignation des responsables

- Le responsable d'une mesure est la fonction qui détient le levier opérationnel : le DSI pour les mesures techniques, les accès et les changements, le RSSI pour les exigences de sécurité envers les prestataires.
- Le DPO conseille Mamori et contrôle le respect du RGPD ; Mamori reste responsable de sa conformité.
- La Direction est responsable des décisions d'arbitrage, par exemple la validation des changements de coordonnées bancaires (M6).

## Suivi des risques

Cette section répond à la dernière activité de l'atelier 5 de la méthode EBIOS Risk Manager (ANSSI) : garder les risques à jour après la décision de traitement.

**Qui et quand.** Le RSSI tient le registre. Il fait le point sur l'avancement des mesures chaque trimestre, à partir des échéances du plan (31/03, 30/06 et 30/09/2027). Une fois par an, il reprend l'étude entière avec la direction : sources de risque, scénarios, niveaux et mesures.

**Ce qui déclenche une revue sans attendre.**
- un incident de sécurité ou un arrêt de service chez un prestataire de Mamori, ou une attaque rendue publique chez un prestataire de même nature ;
- l'arrivée d'un nouveau prestataire qui accède aux données des adhérents, ou le départ d'un prestataire ;
- une nouvelle obligation réglementaire qui touche Mamori (par exemple DORA) ;
- un résultat négatif à un test ou à une évaluation prévus par les mesures (évaluation d'un prestataire, test de restauration, exercice de notification) ;
- un changement notable du périmètre de l'étude (nouveau service, nouvelle offre).

**Indicateurs suivis.** Les cibles sont posées par l'auteur.

| Indicateur | Mesure | Cible |
|---|---|---|
| Mesures du plan réalisées | M1 à M9 | 9 sur 9, à l'échéance de chacune |
| Prestataires évalués depuis moins de 12 mois | M2 | 4 sur 4 |
| Contrats prestataires avec les clauses de notification | M1 | 4 sur 4 |
| Accès aux données de Mamori protégés par une authentification forte | M3 | 100 % |
| Comptes prestataires revus dans le trimestre | M4 | 100 % |
| Date du dernier test de restauration et de repli | M8 | moins de 12 mois |
| Date du dernier exercice de notification à la CNIL et à l'ACPR | M9 | moins de 12 mois |

**Règle de lecture.** Un risque résiduel n'est considéré comme atteint que si ses mesures sont faites. Si une mesure a plus de trois mois de retard, le risque est relu à son niveau actuel, sans cette mesure, et la direction en est informée. Après mesures, aucun risque ne dépasse la tolérance de l'étude (Moyen).
