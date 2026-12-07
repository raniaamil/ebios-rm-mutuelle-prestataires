# Synthèse pour la Direction : risques liés aux prestataires

Version 1.0 · novembre 2026

Auteure : Rania

## Objet et périmètre

Cette note présente les résultats de l'étude des risques liés aux prestataires de la mutuelle Mamori, une mutuelle entièrement inventée pour ce projet. L'étude est partie d'incidents rapportés publiquement (sources citées dans le cadrage), dont une cyberattaque chez un opérateur de tiers payant en mai 2026. Le périmètre couvre la gestion des adhérents, les remboursements et le tiers payant. L'étude suit la méthode EBIOS RM (EBIOS Risk Manager) : une méthode d'analyse des risques numériques en cinq ateliers, qui part des sources de risque pour construire des scénarios d'attaque. Le seuil de tolérance retenu est « Moyen ».

## L'essentiel

- L'étude retient 8 scénarios de risque.
- Aujourd'hui, 4 scénarios sont au niveau Élevé (R.01, R.03, R.04, R.07) et 4 au niveau Moyen.
- Une fois les mesures additionnelles réalisées, aucun scénario ne reste Élevé : 4 sont au niveau Moyen et 4 au niveau Faible.
- Selon la légende de la matrice de l'outil, « Moyen » est tolérable sous contrôle (suivi et amélioration continue) et « Élevé » est inacceptable : des mesures de réduction du risque doivent être prises à court terme.

## Décisions demandées à la Direction

1. Accepter ou refuser le niveau résiduel Moyen de R.01, R.02, R.03 et R.07. Pour R.02, les mesures additionnelles ne font pas baisser le niveau : il reste Moyen avant et après. R.02 est tolérable dès aujourd'hui, mais sa gravité critique justifie de le traiter quand même (M1, M2 et M7). En cas de refus, de nouvelles mesures devront être étudiées ; l'étude n'en prévoit pas à ce stade. Piste de l'auteure, non évaluée ni planifiée : si la Direction refuse que R.02 reste au niveau Moyen, la voie la plus directe est de réduire la gravité plutôt que la vraisemblance. Pour réduire la gravité, étudier une limitation des données auxquelles le logiciel de l'éditeur peut accéder.
2. Approuver les mesures prioritaires (P1) et leurs responsables, y compris M6 (double validation des changements de coordonnées bancaires), dont la Direction est responsable.
3. Décider des moyens et du budget à allouer, les coûts n'étant pas chiffrés.
4. Valider le calendrier du plan d'action.

## Les 8 scénarios

Le niveau actuel tient compte des mesures déjà en place. Le niveau résiduel est le niveau attendu une fois les mesures additionnelles réalisées.

| ID | Scénario | Niveau actuel | Niveau résiduel |
|---|---|---|---|
| R.01 | Accès aux dossiers adhérents détourné via le gestionnaire délégué | Élevé | Moyen |
| R.02 | Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Moyen | Moyen |
| R.03 | Extraction en masse avec des comptes de professionnels de santé compromis | Élevé | Moyen |
| R.04 | Ransomware sur la plateforme de l'opérateur de tiers payant | Élevé | Faible |
| R.05 | Ransomware sur l'infrastructure de l'hébergeur | Moyen | Faible |
| R.06 | Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Moyen | Faible |
| R.07 | Modification de coordonnées bancaires via le gestionnaire délégué | Élevé | Moyen |
| R.08 | Notification tardive ou incomplète à la CNIL ou à l'ACPR après un incident chez un prestataire | Moyen | Faible |

## Plan d'action

Neuf mesures additionnelles sont prévues (M1 à M9). Les trois mesures prioritaires (P1) ont pour échéance le 31/03/2027 :

- M1 : clauses de sécurité et de notification d'incident dans les contrats prestataires. Responsable : RSSI.
- M3 : authentification forte obligatoire sur tous les accès aux données Mamori. Responsable : DSI.
- M6 : double validation de tout changement de coordonnées bancaires. Responsable : Direction.

M1 traite six des huit scénarios ; M3 en traite cinq. M6 demande un effort petit : elle vise directement la modification de coordonnées bancaires (R.07) et n'intervient sur les fausses demandes de remboursement (R.06) que si la fraude passe par un changement de coordonnées bancaires.

Cinq mesures P2 suivent au 30/06/2027 (M2, M4, M5, M8, M9) et une mesure P3 au 30/09/2027 (M7). Les coûts ne sont pas chiffrés dans cette étude.

Le suivi des risques (revues, déclencheurs, indicateurs) est décrit dans la section [« Suivi des risques »](03-plan-de-traitement.md#suivi-des-risques) du plan de traitement.

## État de départ : audit de conformité ISO 27001:2022

Le diagnostic initial porte sur 20 mesures de l'Annexe A de la norme ISO/IEC 27001:2022 : 5 sont conformes, 13 partiellement conformes et 2 non conformes. L'outil compte 123 entrées évaluables dans son référentiel (30 clauses du SMSI et 93 mesures de l'Annexe A) ; 103 ne sont pas évaluées (les 30 clauses et 73 mesures de l'Annexe A).

Les faiblesses se concentrent sur les prestataires : 9 des 15 faiblesses les concernent. Sont comptées les exigences qui portent sur les fournisseurs (A.5.19 à A.5.23) et celles dont l'observation de l'audit vise un prestataire, y compris l'opérateur de tiers payant (A.5.9, A.5.24, A.5.26, A.5.30).

- La mutuelle ne connaît pas les sous-traitants de ses prestataires.
- Elle ne revoit pas régulièrement ses prestataires.
- Les vérifications de sécurité s'arrêtent à la signature du contrat.
- Les contrats n'obligent pas le prestataire à prévenir la mutuelle en cas d'incident.
- L'hébergeur cloud n'a pas été évalué par la mutuelle.
- L'inventaire des actifs ne couvre ni les prestataires ni les données qui leur sont confiées.
- La procédure d'incident ne prévoit rien pour un incident chez un prestataire.
- La coordination avec les prestataires lors d'un incident n'est pas testée.
- L'arrêt du tiers payant n'a jamais été testé dans le plan de continuité.

Le détail, exigence par exigence, est dans le document 05, [état initial de l'audit](05-audit-iso27001-etat-initial.md).

## Limites

- Les niveaux de risque sont des jugements d'auteure appliqués à une matrice, pas des calculs financiers.
- EBIOS RM ne définit pas de risque inhérent : le niveau actuel tient déjà compte des mesures existantes.
- Les mesures M1 à M9 ne sont pas encore déployées : il n'existe donc pas encore de preuve de leur efficacité.
- Le diagnostic de départ se limite à 20 mesures de l'Annexe A ; les 30 clauses du SMSI et 73 autres mesures de l'Annexe A ne sont pas évaluées.
