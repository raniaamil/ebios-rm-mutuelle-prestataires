# Notes sur l'outil et les exports

Version 1.0 · décembre 2026

Ce document décrit les particularités de l'outil et des exports. L'étude a été réalisée avec CISO Assistant Community v4.3.3, installé en local avec Docker.

## Champs volontairement vides ou non utilisés

- Vulnérabilités : aucun inventaire technique n'a été fait. L'étude porte sur des scénarios, pas sur un scan des systèmes.
- Risque inhérent : EBIOS RM n'en définit pas. Les champs de risque inhérent restent vides (« -- ») dans l'outil.
- Étiquettes : champ de classement facultatif, non utilisé (colonne labels du CSV des mesures).
- Preuves des mesures M1 à M9 : les mesures ne sont pas encore déployées. Les mesures existantes E1 à E12 renvoient à l'audit ISO 27001 de l'état initial.
- Priorité, effort et échéance des mesures existantes E1 à E12 : ces mesures sont déjà en place, il n'y a rien à planifier.
- Échéance de l'analyse de risque : les échéances sont portées par chaque mesure (31/03/2027, 30/06/2027 et 30/09/2027).

## Particularités des exports CSV

- Coûts : les colonnes de coût du CSV des mesures contiennent les valeurs par défaut de l'outil (0 pour les montants et les jours-hommes, devise €, amortissement sur 1 an). Ce ne sont pas des coûts estimés.
- Force des connaissances : la colonne strength_of_knowledge du CSV des scénarios correspond au champ « Force des connaissances », le niveau de confiance de l'auteure dans son évaluation. Les valeurs présentes sont « Moyen » et « Faible ».
- Coquille du catalogue : le CSV de l'audit conserve l'intitulé de l'outil pour A.5.30, « Préparation des TIC la continuité d'activité », où le mot « pour » manque. Les documents l'ont corrigée ; l'export est livré tel que l'outil le produit.
- Gravité : les libellés Mineur, Significatif, Important et Critique sont ceux de l'outil, utilisés tels quels. Les scénarios n'utilisent que Significatif, Important et Critique.
- Adresses e-mail : les adresses en @mamori.example sont des adresses de rôle. Le domaine .example est réservé à la documentation ([IANA](https://www.iana.org/domains/root/db/example.html)).
- Audit : l'export public a une colonne de moins que l'export brut de l'outil. La colonne description, qui reprend le texte de la norme, est retirée.
- Mesures : le CSV exporté ne contient pas la colonne des biens supports. Les actifs reliés à chaque mesure sont donnés dans le [plan de traitement](03-plan-de-traitement.md).
- Valeurs codées : certaines valeurs des CSV sont en anglais (par exemple process, to_do, Medium, protect). C'est le format d'export de l'outil.

## Limites des PDF produits par l'outil

- Le modèle de PDF de l'outil affiche certaines qualifications en anglais (par exemple Confidentiality, Legal).
- Il ne rend pas la mise en forme Markdown : les astérisques restent visibles.
- Les PDF portent en pied de page la date d'export.
- Ce sont des limites de l'outil, pas du contenu de l'étude. Les PDF sont publiés tels que produits.
- Deux PDF ne sont pas publiés : le PDF de l'étude, remplacé par le [cadrage](01-cadrage-etude.md), et le PDF « état de conformité » de l'audit, qui reproduit le texte de la norme, remplacé par l'[état initial de l'audit](05-audit-iso27001-etat-initial.md).
- L'identifiant de l'étude (EBIOS-01) n'apparaît pas dans la vue « Rapport » de l'outil.

## Captures d'écran

- Les captures sont publiées sans métadonnées.
- Capture 06 : pour l'exigence A.5.19, l'onglet « Mesures appliquées » liste les trois mesures reliées (E3, M1, M2). Aucun texte de la norme n'apparaît sur cette capture.
- Les adresses en @mamori.example sont des adresses de rôle fictives (domaine réservé aux exemples).
- Les cellules longues sont tronquées par l'outil ; les listes complètes sont dans les exports CSV et PDF.
