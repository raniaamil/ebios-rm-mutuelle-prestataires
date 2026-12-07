# Registre des risques

Version 1.0 · novembre 2026

## Objet

Ce document présente les huit scénarios de risque de l'étude EBIOS RM menée pour la mutuelle Mamori. Il donne, pour chaque scénario, le niveau de risque actuel, les mesures existantes, les mesures additionnelles et le niveau de risque résiduel.

La mutuelle Mamori, ses prestataires et toutes les données de cette étude sont entièrement inventés.

## Périmètre

L'étude couvre la gestion des adhérents, les remboursements et le tiers payant, avec les prestataires qui y participent.

## Méthode

- Méthode : EBIOS Risk Manager, conduite dans l'outil CISO Assistant. Analyse de risque : « Mamori : risques prestataires et tiers payant (état initial) », version 1.0.
- Matrice 4 x 4 : gravité (Mineur, Significatif, Important, Critique) croisée avec la vraisemblance (Peu vraisemblable, Vraisemblable, Très vraisemblable, Certain).
- Niveaux de risque : Faible (acceptable en l'état), Moyen (tolérable sous contrôle, avec suivi et actions d'amélioration), Élevé (inacceptable, réduction à court terme).
- Seuil de tolérance : Moyen. Un scénario est tolérable si son niveau actuel est Faible ou Moyen. Au niveau Moyen, la direction peut accepter le risque, sous réserve du suivi et des actions d'amélioration prévus.
- Traitement retenu : Atténuer, pour les huit scénarios.

## Synthèse

| ID | Intitulé | Niveau actuel | Niveau résiduel | Mesures existantes | Mesures additionnelles | Traitement |
|---|---|---|---|---|---|---|
| R.01 | S1 : Vol et revente de données de santé - S1-1 : Accès aux dossiers adhérents détourné via le gestionnaire délégué | Élevé | Moyen | E1, E2, E5, E6, E9, E10, E11, E12 | M1, M2, M3, M4, M5 | Atténuer |
| R.02 | S1 : Vol et revente de données de santé - S1-2 : Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Moyen | Moyen | E1, E3, E4, E5, E6, E10 | M1, M2, M7 | Atténuer |
| R.03 | S1 : Vol et revente de données de santé - S1-3 : Extraction en masse avec des comptes de professionnels de santé compromis | Élevé | Moyen | E1, E2, E5, E9, E10, E11 | M3, M4, M5 | Atténuer |
| R.04 | S2 : Blocage du tiers payant contre rançon - S2-1 : Ransomware sur la plateforme de l'opérateur de tiers payant | Élevé | Faible | E3, E4, E6, E7, E8 | M1, M2, M3, M8 | Atténuer |
| R.05 | S2 : Blocage du tiers payant contre rançon - S2-2 : Ransomware sur l'infrastructure de l'hébergeur | Moyen | Faible | E3, E4, E6, E7, E8 | M1, M2, M8 | Atténuer |
| R.06 | S3 : Détournement de remboursements - S3-1 : Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Moyen | Faible | E1, E2, E9, E10, E11 | M3, M4, M6 | Atténuer |
| R.07 | S3 : Détournement de remboursements - S3-2 : Modification de coordonnées bancaires via le gestionnaire délégué | Élevé | Moyen | E1, E2, E6, E10, E11 | M1, M2, M3, M4, M6 | Atténuer |
| R.08 | Notification tardive ou incomplète à la CNIL ou à l'ACPR après un incident chez un prestataire | Moyen | Faible | E3, E4, E6, E12 | M1, M9 | Atténuer |

## Fiches des scénarios

### R.01 – S1 : Vol et revente de données de santé - S1-1 : Accès aux dossiers adhérents détourné via le gestionnaire délégué

Menaces retenues :

- Utilisation abusive de moyens d'accès légitimes au système d'information
- Mails d'hameçonnage (phishing) ou de harponnage (spearphishing)
- Cartographie des services, bases de données et biens supports d'intérêt pour l'attaque
- Reconnaissance externe de la cible
- Espionnage : exfiltration de données

Mesures existantes :

- E1 : Accès aux applications accordé par profil métier (A.5.15)
- E2 : Revue annuelle des droits d'accès (A.5.18)
- E5 : Chiffrement des données sensibles et des données hébergées dans le cloud (A.8.24, A.5.23)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E9 : Double authentification exigée pour les administrateurs (A.8.5)
- E10 : Conservation des journaux d'activité (A.8.15)
- E11 : Formation annuelle de sensibilisation du personnel (A.6.3)
- E12 : Délégué à la protection des données et registre des traitements (A.5.34)

Niveau actuel : Élevé (gravité Critique, vraisemblance Très vraisemblable).

Tolérable : non.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année
- M3 : Authentification forte obligatoire sur tous les accès aux données Mamori
- M4 : Droits d'accès minimaux et revue régulière des comptes prestataires
- M5 : Journalisation et alerte sur les extractions en masse de données adhérents

Niveau résiduel : Moyen (gravité Critique, vraisemblance Vraisemblable).

Traitement : Atténuer.

### R.02 – S1 : Vol et revente de données de santé - S1-2 : Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion

Menaces retenues :

- Cartographie des services, bases de données et biens supports d'intérêt pour l'attaque
- Reconnaissance externe de la cible
- Intrusion depuis Internet ou des réseaux informatiques tiers
- Latéralisation et élévation de privilèges
- Espionnage : exfiltration de données

Mesures existantes :

- E1 : Accès aux applications accordé par profil métier (A.5.15)
- E3 : Vérifications de sécurité à la signature du contrat prestataire (A.5.19)
- E4 : Clauses de sécurité générales dans les contrats prestataires (A.5.20)
- E5 : Chiffrement des données sensibles et des données hébergées dans le cloud (A.8.24, A.5.23)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E10 : Conservation des journaux d'activité (A.8.15)

Niveau actuel : Moyen (gravité Critique, vraisemblance Vraisemblable).

Tolérable : oui.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année
- M7 : Validation des mises à jour de l'éditeur avant déploiement

Niveau résiduel : Moyen (gravité Critique, vraisemblance Peu vraisemblable).

Traitement : Atténuer.

Piste de l'auteure, non évaluée ni planifiée : si la Direction refuse que R.02 reste au niveau Moyen, la voie la plus directe est de réduire la gravité plutôt que la vraisemblance. Pour réduire la gravité, étudier une limitation des données auxquelles le logiciel de l'éditeur peut accéder.

### R.03 – S1 : Vol et revente de données de santé - S1-3 : Extraction en masse avec des comptes de professionnels de santé compromis

Menaces retenues :

- Utilisation abusive de moyens d'accès légitimes au système d'information
- Mails d'hameçonnage (phishing) ou de harponnage (spearphishing)
- Reconnaissance externe de la cible
- Espionnage : exfiltration de données

Mesures existantes :

- E1 : Accès aux applications accordé par profil métier (A.5.15)
- E2 : Revue annuelle des droits d'accès (A.5.18)
- E5 : Chiffrement des données sensibles et des données hébergées dans le cloud (A.8.24, A.5.23)
- E9 : Double authentification exigée pour les administrateurs (A.8.5)
- E10 : Conservation des journaux d'activité (A.8.15)
- E11 : Formation annuelle de sensibilisation du personnel (A.6.3)

Niveau actuel : Élevé (gravité Critique, vraisemblance Très vraisemblable).

Tolérable : non.

Mesures additionnelles :

- M3 : Authentification forte obligatoire sur tous les accès aux données Mamori
- M4 : Droits d'accès minimaux et revue régulière des comptes prestataires
- M5 : Journalisation et alerte sur les extractions en masse de données adhérents

Niveau résiduel : Moyen (gravité Critique, vraisemblance Vraisemblable).

Traitement : Atténuer.

### R.04 – S2 : Blocage du tiers payant contre rançon - S2-1 : Ransomware sur la plateforme de l'opérateur de tiers payant

Menaces retenues :

- Lucratif : détournement ou extorsion d'argent (ransomware), modification de données, usurpation d'identité
- Mails d'hameçonnage (phishing) ou de harponnage (spearphishing)
- Reconnaissance externe de la cible
- Latéralisation et élévation de privilèges

Mesures existantes :

- E3 : Vérifications de sécurité à la signature du contrat prestataire (A.5.19)
- E4 : Clauses de sécurité générales dans les contrats prestataires (A.5.20)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E7 : Sauvegardes régulières avec restauration testée (A.8.13)
- E8 : Plan de continuité d'activité existant (A.5.30)

Niveau actuel : Élevé (gravité Important, vraisemblance Très vraisemblable).

Tolérable : non.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année
- M3 : Authentification forte obligatoire sur tous les accès aux données Mamori
- M8 : Sauvegardes testées et plan de repli du tiers payant

Niveau résiduel : Faible (gravité Significatif, vraisemblance Vraisemblable).

Traitement : Atténuer.

Justification (texte de l'analyse de risque dans l'outil) :

**Vraisemblance actuelle : très vraisemblable (3 sur 4).** Le tiers payant dépend d'un opérateur externe. L'audit ISO 27001 relève : vérifications de sécurité à la signature sans suivi régulier (E3), contrat sans obligation de prévenir ni droit d'audit (E4), plan de continuité jamais testé sur l'arrêt du tiers payant (E8). Les mesures internes de Mamori (double authentification des administrateurs, formation du personnel) ne protègent pas la plateforme de l'opérateur : elles ne sont pas comptées.

**Gravité : importante.** Un arrêt de plusieurs jours oblige les adhérents à avancer les frais et laisse les professionnels de santé impayés. Le second événement redouté (dossiers inaccessibles ou corrompus) est jugé significatif ; on retient le plus grave.

**Après les mesures prévues (M1, M2, M3 et M8) : vraisemblable (2 sur 4), gravité significative.** L'évaluation de l'opérateur (M2) permet de repérer un opérateur fragile. L'authentification forte (M3), étendue aux accès concernés chez l'opérateur par les clauses contractuelles (M1), rend plus difficile la compromission d'un compte : la baisse de vraisemblance suppose que M3 protège effectivement l'accès utilisé chez l'opérateur. Les clauses de notification (M1) permettent à Mamori d'être alertée plus tôt. Les sauvegardes testées et le plan de repli du tiers payant (M8) réduisent la durée de l'arrêt, donc la gravité. Niveau résiduel : faible. C'est un objectif, car les mesures sont encore « à faire ».

**Force des connaissances : moyenne.** Le niveau s'appuie sur des constats de l'audit ISO 27001, sans donnée d'incident propre à Mamori. Jugement de l'auteur.

### R.05 – S2 : Blocage du tiers payant contre rançon - S2-2 : Ransomware sur l'infrastructure de l'hébergeur

Menaces retenues :

- Lucratif : détournement ou extorsion d'argent (ransomware), modification de données, usurpation d'identité
- Reconnaissance externe de la cible
- Latéralisation et élévation de privilèges
- Attaques directes à l'encontre des services exposés sur Internet

Mesures existantes :

- E3 : Vérifications de sécurité à la signature du contrat prestataire (A.5.19)
- E4 : Clauses de sécurité générales dans les contrats prestataires (A.5.20)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E7 : Sauvegardes régulières avec restauration testée (A.8.13)
- E8 : Plan de continuité d'activité existant (A.5.30)

Niveau actuel : Moyen (gravité Important, vraisemblance Vraisemblable).

Tolérable : oui.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année
- M8 : Sauvegardes testées et plan de repli du tiers payant

Niveau résiduel : Faible (gravité Significatif, vraisemblance Vraisemblable).

Traitement : Atténuer.

Justification (texte de l'analyse de risque dans l'outil) :

**Vraisemblance actuelle : vraisemblable (2 sur 4).** L'attaque vise un service exposé de l'hébergeur, sans passer par l'hameçonnage : elle est jugée un cran moins probable que R.04. Côté Mamori, l'audit ISO 27001 relève : vérifications de sécurité à la signature sans suivi régulier (E3), contrat sans obligation de prévenir ni droit d'audit (E4). Les mesures internes de Mamori (double authentification des administrateurs, journaux) ne protègent pas l'infrastructure de l'hébergeur : elles ne sont pas comptées. Les sauvegardes testées (E7) limitent déjà la perte de données.

**Gravité : importante** (même événement redouté que R.04 : tiers payant à l'arrêt plusieurs jours).

**Après les mesures prévues (M1, M2 et M8) : vraisemblable (2 sur 4), gravité significative.** Aucune des mesures prévues ne bloque l'attaque d'un service exposé de l'hébergeur : la vraisemblance reste donc inchangée. L'évaluation de l'hébergeur (M2) et les clauses de sécurité et de notification (M1) permettent de repérer une faiblesse et d'être prévenu plus tôt, mais n'empêchent pas l'attaque. Les sauvegardes testées et le plan de repli du tiers payant (M8) réduisent la durée de l'arrêt, donc la gravité. Niveau résiduel : faible, grâce à la baisse de la gravité. C'est un objectif, car les mesures sont encore « à faire ».

**Force des connaissances : moyenne.** Le niveau s'appuie sur des constats de l'audit ISO 27001, sans donnée d'incident propre à Mamori. Jugement de l'auteur.

### R.06 – S3 : Détournement de remboursements - S3-1 : Fausses demandes de remboursement via des comptes de professionnels de santé compromis

Menaces retenues :

- Utilisation abusive de moyens d'accès légitimes au système d'information
- Lucratif : détournement ou extorsion d'argent (ransomware), modification de données, usurpation d'identité
- Mails d'hameçonnage (phishing) ou de harponnage (spearphishing)
- Reconnaissance externe de la cible

Mesures existantes :

- E1 : Accès aux applications accordé par profil métier (A.5.15)
- E2 : Revue annuelle des droits d'accès (A.5.18)
- E9 : Double authentification exigée pour les administrateurs (A.8.5)
- E10 : Conservation des journaux d'activité (A.8.15)
- E11 : Formation annuelle de sensibilisation du personnel (A.6.3)

Niveau actuel : Moyen (gravité Important, vraisemblance Vraisemblable).

Tolérable : oui.

Mesures additionnelles :

- M3 : Authentification forte obligatoire sur tous les accès aux données Mamori
- M4 : Droits d'accès minimaux et revue régulière des comptes prestataires
- M6 : Double validation de tout changement de coordonnées bancaires

Niveau résiduel : Faible (gravité Important, vraisemblance Peu vraisemblable).

Traitement : Atténuer.

### R.07 – S3 : Détournement de remboursements - S3-2 : Modification de coordonnées bancaires via le gestionnaire délégué

Menaces retenues :

- Lucratif : détournement ou extorsion d'argent (ransomware), modification de données, usurpation d'identité
- Reconnaissance externe de la cible
- Faux client, faux journaliste, etc.

Mesures existantes :

- E1 : Accès aux applications accordé par profil métier (A.5.15)
- E2 : Revue annuelle des droits d'accès (A.5.18)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E10 : Conservation des journaux d'activité (A.8.15)
- E11 : Formation annuelle de sensibilisation du personnel (A.6.3)

Niveau actuel : Élevé (gravité Important, vraisemblance Très vraisemblable).

Tolérable : non.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année
- M3 : Authentification forte obligatoire sur tous les accès aux données Mamori
- M4 : Droits d'accès minimaux et revue régulière des comptes prestataires
- M6 : Double validation de tout changement de coordonnées bancaires

Niveau résiduel : Moyen (gravité Important, vraisemblance Vraisemblable).

Traitement : Atténuer.

### R.08 – Notification tardive ou incomplète à la CNIL ou à l'ACPR après un incident chez un prestataire

Menaces retenues :

- Aucune menace opérationnelle associée (risque de gouvernance et de conformité).

Mesures existantes :

- E3 : Vérifications de sécurité à la signature du contrat prestataire (A.5.19)
- E4 : Clauses de sécurité générales dans les contrats prestataires (A.5.20)
- E6 : Procédure interne de gestion des incidents et canal de signalement (A.5.24, A.5.26, A.6.8)
- E12 : Délégué à la protection des données et registre des traitements (A.5.34)

Niveau actuel : Moyen (gravité Important, vraisemblance Vraisemblable).

Tolérable : oui.

Mesures additionnelles :

- M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires
- M9 : Procédure écrite de notification à la CNIL et à l'ACPR, testée chaque année

Niveau résiduel : Faible (gravité Important, vraisemblance Peu vraisemblable).

Traitement : Atténuer.

Justification (texte de l'analyse de risque dans l'outil) :

**Vraisemblance actuelle : Vraisemblable.** Ce scénario n'est pas une attaque mais une défaillance de gestion d'incident : quand un prestataire est touché, Mamori doit apprendre l'incident assez tôt pour notifier à temps la CNIL (violation de données) ou l'ACPR. Les mesures existantes couvrent le contrat à la signature (E3, E4) et la procédure interne d'incident (E6), mais l'audit n'a relevé aucune obligation de prévenir Mamori dans un délai court quand l'incident survient chez le prestataire. Le délégué à la protection des données et le registre (E12) permettent de qualifier une violation de données, pas de la détecter chez un tiers. Un retard est donc le déroulement normal en l'état.

**Gravité : Importante.** Une notification tardive ou incomplète expose Mamori à une sanction du régulateur et à une atteinte à sa réputation, sans arrêter l'activité ni exposer directement les données (la fuite elle-même relève de R.01 à R.03).

**Après mesures prévues (M1 et M9) : Peu vraisemblable.** M1 (clauses de sécurité et de notification d'incident dans les contrats prestataires) fixe un délai de prévenance au prestataire. M9 (procédure écrite de notification à la CNIL et à l'ACPR, testée chaque année) comble le manque relevé par l'audit : Mamori saura qui prévient qui, dans quels délais, dès que le prestataire l'informe. C'est un objectif, car ces deux mesures sont encore « à faire ». La gravité ne change pas : aucune mesure ne réduit la sanction encourue.

**Force des connaissances : Faible.** Il n'existe pas de scénario opérationnel pour ce risque (aucun chemin d'attaque à l'atelier 4) et le niveau repose sur le jugement de l'auteur, appuyé sur les constats de l'audit. Jugement de l'auteur.

## Risques résiduels à faire accepter

Les scénarios suivants gardent un niveau résiduel Moyen. Ils restent dans la tolérance de l'étude (seuil Moyen). Leur acceptation formelle est une décision de la Direction. Cette décision n'est pas enregistrée dans l'outil.

| ID | Niveau actuel | Niveau résiduel | Acceptation |
|---|---|---|---|
| R.01 | Élevé | Moyen | à valider par la Direction |
| R.02 | Moyen | Moyen | à valider par la Direction |
| R.03 | Élevé | Moyen | à valider par la Direction |
| R.07 | Élevé | Moyen | à valider par la Direction |

Pour R.02, le niveau actuel et le niveau résiduel sont identiques (Moyen) : les mesures additionnelles ne le font pas baisser d'un cran.

## Lecture et limites

1. EBIOS RM ne définit pas de risque inhérent. Le niveau actuel tient compte des mesures existantes. Le niveau résiduel suppose que les mesures additionnelles sont réalisées.
2. Les niveaux sont des jugements d'auteure appliqués à une matrice. Ce ne sont pas des calculs financiers.
3. R.08 est un risque de gouvernance et de conformité. Aucune menace opérationnelle ne lui est associée.
4. L'outil tronque les listes longues à l'écran. Les menaces et les mesures de ce registre ont été reprises en entier depuis les exports.
