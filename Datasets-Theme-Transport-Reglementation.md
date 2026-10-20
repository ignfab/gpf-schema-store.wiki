# Thème Transport et réglementation

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Où peut-on faire voler un drone ? | [Restrictions UAS](#dgac_restrictions-uas) | — |
| Itinéraires des convois exceptionnels | [TRANSPORTS EXCEPTIONNELS](#ignf_bd-transports-exceptionnels) | `BDTOPO_V3:troncon_de_route` (**déjà activé**) : les tronçons TE référencent la BD TOPO (`identifiant_source_te`) |
| Voirie retenue pour la DGF | [VOIRIE DGF](#ignf_voirie-dgf) | `BDTOPO_V3:troncon_de_route` (**déjà activé**) : c'est un **sous-ensemble filtré** de la BD TOPO (même `cleabs`, mêmes attributs) |

Les deux datasets IGN de ce thème sont **dérivés de la BD TOPO**. Leur intérêt tient à la sélection réglementaire qu'ils encodent (réseau TE, voirie comptabilisée DGF), pas à la géométrie.

---

## DGAC_RESTRICTIONS-UAS

**Restrictions UAS catégorie Ouverte et aéromodélisme** — DGAC / DSNA, France (national).

- **Résumé** : zones d'interdiction ou de restriction de vol des drones (catégorie Ouverte) et des aéromodèles, selon l'arrêté « Espace » du 3 décembre 2020. Ne couvre pas les interdictions temporaires ni toutes les interdictions hors AIP. Le vol en agglomération reste interdit, quelle que soit la zone.
- **Collections WFS** :
  - `TRANSPORTS.DRONES.RESTRICTIONS:carte_restriction_drones_lf` (89 737 objets) : `limite` (« Vol interdit * », « Hauteur maximale de vol de 30 / 50 / 60 / 100 m * »), `remarque`
- **Cas d'usage geocontext** :
  - « Puis-je faire voler mon drone à <adresse> ? À quelle hauteur maximale ? »
  - « Quelles zones sont interdites aux drones autour de <aéroport / commune> ? »
- **Points d'attention** : forte valeur pour le grand public. Le schéma est simple et lisible. La donnée est indicative et n'engage pas la responsabilité du producteur : la description devra rappeler les limites (agglomération, interdictions temporaires, zones de protection des biotopes).
- **Issue** : non demandée

## IGNF_BD-TRANSPORTS-EXCEPTIONNELS

**TRANSPORTS EXCEPTIONNELS** — IGN et Cerema pour la Délégation à la sécurité routière, France métropolitaine.

- **Résumé** : cartographie unique des cinq réseaux routiers de transports exceptionnels (TE), des franchissements (ouvrages d'art, passages à niveau) et des prescriptions de circulation des gestionnaires.
- **Collections WFS** :
  - `SECUROUT.TE:troncon_te` (608 123 objets) : `reseau_te` (ex. `TE120`), `categorie_te`, `cpx_numero`, `cpx_gestionnaire`, `largeur_de_chaussee`, `identifiant_source_te` (cleabs BD TOPO)
  - `SECUROUT.TE:franchissement_te` (5 969 objets) : `nom_du_franchissement`, `type_de_franchissement`, `restriction_de_{tonnage,largeur,longueur,hauteur}_te`, `vigilance`, `passage_a_niveau_difficile`
  - `SECUROUT.TE:prescritpion_te` (4 528 objets) : `type_de_prescription`, `prescription`, `largeur_prescription`, `hauteur_prescription`, dates de validité
  - `SECUROUT.TE:troncon_te_lien_prescription` (1 008 289 objets) et `SECUROUT.TE:franchissement_te_lien_prescription` : tables de liaison
- **Cas d'usage geocontext** :
  - « Cette route départementale fait-elle partie d'un réseau de transport exceptionnel ? De quelle catégorie ? »
  - « Quels ouvrages d'art limitent le tonnage ou la hauteur sur le réseau TE autour de <commune> ? »
- **Points d'attention** : usage professionnel (transporteurs, gestionnaires). Le modèle est relationnel (tables de liaison), donc difficile à exploiter par un LLM via `gpf_wfs_get_features` : on peut exclure les tables `*_lien_prescription`. **Coquille dans le nom WFS** : `prescritpion_te`, alors que la fiche indique `prescription_te`. La sélection par namespace l'inclut quand même.
- **Issue** : non demandée

## IGNF_VOIRIE-DGF

**VOIRIE DGF** — IGN pour la DGCL, France (communes et départements).

- **Résumé** : linéaires de voirie retenus pour la Dotation de solidarité rurale (communes) et la Dotation de fonctionnement minimale (départements), calculés depuis 2025 à partir de la BD TOPO selon l'article R. 2334-8-1 du CGCT : routes à une ou deux chaussées, bretelles et ronds-points, sans les chemins, sentiers ni routes empierrées.
- **Collections WFS** : une paire de collections par millésime (`DGF_2025_`, `DGF_2026_`) :
  - `DGF_2026_:_voirie-retenue-communes` (8 374 509 objets) : `cleabs`, `nature`, `nature_de_la_restriction`, `importance`, `cpx_classement_administratif`
  - `DGF_2026_:_voirie-retenue-departements` (2 649 645 objets) : mêmes attributs
- **Cas d'usage geocontext** :
  - « Cette route est-elle comptabilisée dans la voirie DGF de la commune ? »
  - « Quel linéaire de voirie communale est retenu pour la DSR de <commune> ? » (agrégation côté client, difficile)
- **Points d'attention** : **sous-ensemble de `BDTOPO_V3:troncon_de_route`** (déjà activé, 20,5 M objets). Un `cleabs` de la DGF se retrouve tel quel dans la BD TOPO, avec les mêmes valeurs d'attributs. La seule information ajoutée est l'appartenance à la sélection. Les namespaces sont millésimés et le nom des collections commence par `_` : il faudrait exclure les millésimes antérieurs. L'intérêt pour le MCP est faible, sauf pour les questions de finances locales. Le linéaire agrégé par commune, qui serait la donnée utile, n'est pas publié.
- **Issue** : non demandée
