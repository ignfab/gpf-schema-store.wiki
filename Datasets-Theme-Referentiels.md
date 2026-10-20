# Thème Référentiels

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Repères géodésiques et de nivellement | [GEODESIE ET NIVELLEMENT](#ignf_geodesie-et-nivellement) | `GEODESIE:data_geod` (même producteur, schéma détaillé, hors fiche) |
| Occupation du sol historique (XIXᵉ siècle) | [BD Carto État-Major](#ignf_bd-carto-em) | `BDTOPO_V3` (**déjà activé**) pour l'état actuel |

Ces deux datasets n'ont pas de recouvrement entre eux ni avec un produit activé. Ce sont des référentiels de niche : métrologie pour l'un, histoire et environnement pour l'autre.

---

## IGNF_GEODESIE-ET-NIVELLEMENT

**GEODESIE ET NIVELLEMENT** — IGN, France, données ouvertes.

- **Résumé** : repères de référence légaux (points géodésiques, repères de nivellement, stations GNSS permanentes), avec un lien vers la fiche signalétique de chaque point. Le flux est mis à jour quotidiennement.
- **Collections WFS** (namespace `IGNF_GEODESIE`) :
  - `IGNF_GEODESIE:rn` (387 342 objets) : repères de nivellement, `nom`, `altitude`, `insee`, `etat`, `url` (fiche)
  - `IGNF_GEODESIE:point-rdf` (129 255 objets) et `IGNF_GEODESIE:point-rbf` (2 996 objets) : réseaux de détail et de base, `nom`, `no`, `reseau`, `etat`, `url`
  - `IGNF_GEODESIE:rgp` (512 objets) : réseau GNSS permanent, `nom`, `cadence`, `url`
  - `IGNF_GEODESIE:triplet` (12 416 objets) : `id` seul
  - `IGNF_GEODESIE:site-rbf` (2 141 objets) et `IGNF_GEODESIE:site-rdf` : présents dans le namespace mais absents de la fiche
- **Cas d'usage geocontext** :
  - « Quel est le repère de nivellement le plus proche de <adresse>, et quelle est son altitude ? »
  - « Où est la station GNSS permanente (RGP) la plus proche pour du post-traitement ? »
- **Points d'attention** : usage de géomètres et topographes. La géométrie est déclarée `Geometry` (générique) : la préciser par overwrite (Point). `triplet` n'a aucun attribut, donc on peut l'exclure. Un namespace voisin, `GEODESIE:data_geod` (542 806 objets, schéma très détaillé : coordonnées, accès, dates de visite), n'est rattaché à aucun dataset de `config/datasets.yaml`.
- **Issue** : non demandée

## IGNF_BD-CARTO-EM

**BD Carto® État-Major** — IGN, France métropolitaine (couverture variable selon les départements), données ouvertes.

- **Résumé** : occupation du sol historique numérisée à partir des cartes d'État-major (1820-1866, 1:40 000). Version multi-thèmes (forêt, bâti, prairie, hydrographie, routes, vignes...) ou mono-thème (forêt seule) selon les départements.
- **Collections WFS** : 11 collections pour chacun des 2 namespaces (`BDCARTO_ETAT-MAJOR.NIVEAU3`, `BDCARTO_ETAT-MAJOR.NIVEAU4`), soit 22 au total :
  - `…NIVEAU4:c_1_1_ocs_ancien` (1 684 104 objets ; 1 456 167 en NIVEAU3) : `theme` (code, ex. `EM9.1`), `code_insee`
  - `…NIVEAU4:c_2_1_batiment` (965 291 objets) : `theme`, `code_insee`
  - `…NIVEAU4:b_1_troncon_de_route` (10 225 objets) : `type`, `niveau`, `urbain`, `incertain`, `code_insee`
  - plus : limites et surfaces administratives, voies ferrées, cours d'eau, zone urbaine, bâtiment hors zone urbaine, chantier
- **Cas d'usage geocontext** :
  - « Ce terrain était-il boisé au milieu du XIXᵉ siècle ? » (forêt ancienne, en lien avec les [forêts subnaturelles](Datasets-Theme-Foret#ignf_pna-zones-a-prospecter))
  - « Quelle était l'occupation du sol de <commune> vers 1850 ? »
- **Points d'attention** : deux niveaux de produit (N3 et N4) avec le même schéma : il n'en faut retenir qu'un (sans doute N4). Le code `theme` (`EM9.1`...) n'est pas décrit : un overwrite avec la nomenclature est indispensable. Les noms de collections sont préfixés d'un code (`c_1_1_`...). Collections volumineuses.
- **Issue** : non demandée
