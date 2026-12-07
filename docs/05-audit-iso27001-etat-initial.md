# Audit ISO/IEC 27001:2022 : état initial

Version 1.0 · novembre 2026

Le diagnostic initial porte sur 20 mesures de l'Annexe A de la norme ISO/IEC 27001:2022, choisies pour le périmètre de l'étude (prestataires, incidents, sauvegardes, accès et protection des données). L'outil compte 123 entrées évaluables dans son référentiel (30 clauses du SMSI et 93 mesures de l'Annexe A) ; 103 ne sont pas évaluées (les 30 clauses et 73 mesures de l'Annexe A).
Le texte de la norme n'est pas reproduit : seuls les références, les intitulés, les résultats et les observations figurent ici.
Les résultats sont le jugement de l'auteure, à partir des observations saisies dans l'outil.

## Décompte

| Résultat | Nombre |
|---|---|
| Conforme | 5 |
| Partiellement conforme | 13 |
| Non conforme | 2 |
| Non applicable | 0 |
| Non évaluée | 103 |
| Total | 123 |

Progression de l'audit : l'outil affiche une progression de 16,26 % (20 entrées évaluées sur 123, clauses du SMSI comprises).

## Exigences évaluées (20)

| Référence | Intitulé | Résultat | Observation | Mesures additionnelles liées | Mesure existante |
|---|---|---|---|---|---|
| A.5.5 | Contact avec les autorités | partiellement conforme | Les contacts avec la CNIL et l'ACPR sont connus, mais la procédure de notification n'est pas écrite. | M9 : Procédure écrite de notification à la CNIL et à l'ACPR, testée chaque année | – |
| A.5.9 | Inventaire des informations et autres actifs associés | partiellement conforme | L'inventaire des biens internes existe, mais il n'inclut ni les prestataires ni les données qui leur sont confiées. | – | – |
| A.5.15 | Contrôle d'accès | conforme | Les accès aux applications sont accordés par profil métier, selon le besoin de chaque service. | M4 : Droits d'accès minimaux et revue régulière des comptes prestataires | E1 : Accès aux applications accordé par profil métier |
| A.5.18 | Droits d'accès | partiellement conforme | Les droits d'accès sont revus une fois par an, sans suivi systématique des départs et des changements de poste. | M4 : Droits d'accès minimaux et revue régulière des comptes prestataires | E2 : Revue annuelle des droits d'accès |
| A.5.19 | Sécurité de l'information dans les relations avec les fournisseurs | partiellement conforme | Des vérifications de sécurité sont faites à la signature du contrat avec un prestataire, mais il n'y a ni suivi régulier ni exigences adaptées au niveau de risque de chaque prestataire. | M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires ; M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année | E3 : Vérifications de sécurité à la signature du contrat prestataire |
| A.5.20 | La sécurité de l'information dans les accords conclus avec les fournisseurs | partiellement conforme | Les contrats contiennent des clauses de sécurité générales, mais pas d'obligation de prévenir la mutuelle en cas d'incident ni de droit d'audit. | M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires | E4 : Clauses de sécurité générales dans les contrats prestataires |
| A.5.21 | Gestion de la sécurité de l'information dans la chaîne d'approvisionnement des technologies de l'information et de la communication (TIC) | non conforme | Les sous-traitants des prestataires ne sont ni identifiés ni suivis : la mutuelle ne sait pas qui traite réellement ses données. | M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires ; M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année ; M7 : Validation des mises à jour de l'éditeur avant déploiement | – |
| A.5.22 | Surveillance, révision et gestion des changements des services fournisseurs | non conforme | Aucune revue régulière des prestataires (niveau de service, incidents, changements) : le suivi se fait seulement en cas de problème. | M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année | – |
| A.5.23 | Sécurité de l'information dans l'utilisation de services en nuage | partiellement conforme | Les données hébergées dans le cloud sont chiffrées, mais le prestataire d'hébergement n'a pas été évalué par la mutuelle. | M2 : Évaluation de sécurité du prestataire avant contrat puis chaque année | E5 : Chiffrement des données sensibles et des données hébergées dans le cloud |
| A.5.24 | Planification et préparation de la gestion des incidents de sécurité de l'information | partiellement conforme | Une procédure de gestion des incidents existe en interne, mais elle ne prévoit rien pour un incident survenant chez un prestataire. | M1 : Clauses de sécurité et de notification d'incident dans les contrats prestataires ; M9 : Procédure écrite de notification à la CNIL et à l'ACPR, testée chaque année | E6 : Procédure interne de gestion des incidents et canal de signalement |
| A.5.26 | Réponse aux incidents de sécurité de l'information | partiellement conforme | Les rôles sont définis pour répondre aux incidents, mais les exercices sont rares et la coordination avec les prestataires n'est pas testée. | – | E6 : Procédure interne de gestion des incidents et canal de signalement |
| A.5.30 | Préparation des TIC pour la continuité d'activité | partiellement conforme | Un plan de continuité existe, mais le scénario d'un arrêt du tiers payant n'a jamais été testé. | M8 : Sauvegardes testées et plan de repli du tiers payant | E8 : Plan de continuité d'activité existant |
| A.5.31 | Exigences légales, statutaires, réglementaires et contractuelles | partiellement conforme | La veille sur les textes applicables (RGPD, DORA) est informelle, sans responsable désigné. | – | – |
| A.5.34 | Protection de la vie privée et des données à caractère personnel (DCP) | conforme | Un délégué à la protection des données est en place, avec un registre des traitements tenu à jour. | – | E12 : Délégué à la protection des données et registre des traitements |
| A.6.3 | Sensibilisation, enseignement et formation en sécurité de l'information | partiellement conforme | Une formation de sensibilisation est organisée chaque année, sans test pour vérifier ce que les équipes ont retenu. | – | E11 : Formation annuelle de sensibilisation du personnel |
| A.6.8 | Déclaration des événements de sécurité de l'information | conforme | Un canal interne permet de signaler un événement de sécurité, et le personnel le connaît. | – | E6 : Procédure interne de gestion des incidents et canal de signalement |
| A.8.5 | Authentification sécurisée | partiellement conforme | La double authentification est exigée pour les administrateurs, mais pas encore pour tous les utilisateurs. | M3 : Authentification forte obligatoire sur tous les accès aux données Mamori | E9 : Double authentification exigée pour les administrateurs |
| A.8.13 | Sauvegarde des informations | conforme | Les sauvegardes sont régulières et leur restauration est testée. | M8 : Sauvegardes testées et plan de repli du tiers payant | E7 : Sauvegardes régulières avec restauration testée |
| A.8.15 | Journalisation | partiellement conforme | Les journaux d'activité sont conservés, mais peu exploités pour détecter les anomalies. | M5 : Journalisation et alerte sur les extractions en masse de données adhérents | E10 : Conservation des journaux d'activité |
| A.8.24 | Utilisation de la cryptographie | conforme | Les données sensibles sont chiffrées au repos et pendant les transferts. | – | E5 : Chiffrement des données sensibles et des données hébergées dans le cloud |

Quatre des quinze faiblesses (partiellement conformes ou non conformes) n'ont aucune mesure additionnelle liée dans ce plan : A.5.9, A.5.26, A.5.31 et A.6.3. Deux d'entre elles sont rattachées à une mesure existante (A.5.26 à E6, A.6.3 à E11), qui décrit ce qui fonctionne déjà, pas l'écart relevé. Les deux autres, A.5.9 et A.5.31, n'ont aucune mesure, ni additionnelle ni existante. L'étude traite des scénarios de risque, pas de l'ensemble des écarts de conformité ; ces écarts relèvent du projet suivant (mini-SMSI).

Les 103 autres exigences ne sont pas évaluées : elles sont hors de la sélection de départ.
