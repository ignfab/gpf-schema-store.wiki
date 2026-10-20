# Datasets activés

> Retour à [[Datasets analysis|Datasets-Analysis]] — état du 2026-10-21 (`config/datasets.yaml`, `data/csw`, `data/catalog` sur `main`).

Les datasets ci-dessous ont `ignored: false` dans [config/datasets.yaml](https://github.com/ignfab/gpf-schema-store/blob/main/config/datasets.yaml). Ils sont décrits avec le même gabarit que les candidats, plus deux lignes :

- **Configuration** : `product`, `excludes` et `links` définis dans `config/datasets.yaml` ;
- **Schémas** : nombre de propriétés décrites dans `data/catalog`, et overwrites présents dans `data/overwrites`.

## Vue d'ensemble

| Dataset | Product | Namespaces | Collections | Propriétés décrites |
|---|---|---|---|---|
| [BD TOPO](#ignf_bd-topo) | `BDTOPO_V3` | 1 | 54 | 948 / 999 (overwrites) |
| [BD HAIE](#ignf_bd-haie) | `BDTOPO_V3` | 1 (partagé) | 1 (`BDTOPO_V3:haie`) | comptée dans la BD TOPO |
| [ADMIN EXPRESS](#ignf_admin-express) | `ADMINEXPRESS` | 14 (millésimes) | 171 | 0 / 1 396 |
| [Parcellaire Express (PCI)](#ignf_parcellaire-express-pci) | `CADASTRE` | 1 | 9 | 0 / 62 |
| [Contours IRIS](#ignf_contours-iris) | `IRIS` | 2 | 2 | 0 / 16 |
| [IRIS GE](#ignf_iris-ge) | `IRIS` | 1 | 1 | 0 / 8 |
| [INSEE (Filosofi)](#insee_donnees) | `FILOSOFI` | 1 | 2 | 0 / 98 |
| [Géoportail de l'Urbanisme](#gpu) | `GPU` | 3 | 31 | 0 / 540 |

Point général : **seule la BD TOPO a des propriétés décrites**. Pour tous les autres datasets activés, le MCP ne voit que des noms d'attributs : ce sont les premiers candidats aux overwrites, avant même de nouvelles activations.

---

## IGNF_BD-TOPO

**BD TOPO®** — IGN, France (métropole + DROM), données ouvertes.

- **Résumé** : description vectorielle 3D des éléments du territoire, de précision métrique (version 3.5). Thèmes : administratif, bâti, hydrographie, lieux nommés, occupation du sol, services et activités, transport, zones réglementées.
- **Collections WFS** : `BDTOPO_V3:*`, 54 collections (ex. `batiment`, `troncon_de_route`, `zone_de_vegetation`, `plan_d_eau`, `foret_publique`, `adresse_ban`)
- **Configuration** : `product: BDTOPO_V3` ; `excludes` : `BDTOPO_V3_DIFF:*` (historique) et `BDTOPO_V3:erp` (cf. #56)
- **Schémas** : 948 propriétés décrites sur 999 et 239 listes de valeurs, grâce aux overwrites de `data/overwrites/BDTOPO_V3` (source : bdtopoexplorer). Il manque encore des descriptions pour quelques collections (#73).
- **Cas d'usage geocontext** :
  - « Quelle est la hauteur et l'usage de ce bâtiment ? »
  - « Quelles routes départementales traversent cette commune ? »
  - « Y a-t-il un cours d'eau à moins de 100 m de cette parcelle ? »
- **Points d'attention** : c'est le référentiel pivot (`cleabs`). Plusieurs candidats en sont des sous-ensembles ou des doublons (Voirie DGF, Forêts publiques ONF) ou s'y rattachent (potentiel solaire des toitures, transports exceptionnels).
- **Issue** : —

## IGNF_BD-HAIE

**BD HAIE** — IGN / OFB (dispositif de suivi des bocages), France métropolitaine, données ouvertes.

- **Résumé** : couche nationale de référence des haies linéaires.
- **Collections WFS** : `BDTOPO_V3:haie`
- **Configuration** : `product: BDTOPO_V3`, sans `excludes`. La fiche ne pointe que vers `BDTOPO_V3:haie`, mais la sélection se fait par namespace : elle sélectionne donc tout `BDTOPO_V3`, sans les `excludes` de la BD TOPO.
- **Schémas** : décrits avec la BD TOPO.
- **Cas d'usage geocontext** :
  - « Quel linéaire de haies sur cette exploitation ou cette commune ? »
- **Points d'attention** : l'absence d'`excludes` sur ce dataset ne réintroduit pas `BDTOPO_V3:erp`, car les exclusions d'un candidat l'emportent toujours (`selectCollection` dans `src/helpers/datasets.ts`). Le dataset est redondant avec la BD TOPO pour la sélection, mais il documente l'origine de `BDTOPO_V3:haie`.
- **Issue** : —

## IGNF_ADMIN-EXPRESS

**ADMIN EXPRESS** (COG, COG CARTO, COG CARTO PE, COG CARTO PLUS PE) — IGN, France (métropole + DROM), données ouvertes.

- **Résumé** : découpage administratif (régions, départements, arrondissements, cantons, EPCI, communes, chefs-lieux), conforme au Code officiel géographique de l'INSEE.
- **Collections WFS** :
  - `ADMINEXPRESS-COG.{2017…2026,LATEST}:*` (de 6 à 16 collections selon le millésime)
  - `ADMINEXPRESS-COG-CARTO-PE.{2025,2026,LATEST}:*` (16 collections chacun)
- **Configuration** : `product: ADMINEXPRESS` ; `excludes` : `ADMINEXPRESS-COG-CARTO.*` et `LIMITES_ADMINISTRATIVES_EXPRESS.*` (doublons de `ADMINEXPRESS-COG` et `ADMINEXPRESS-COG-CARTO-PE`)
- **Schémas** : aucune propriété décrite.
- **Cas d'usage geocontext** :
  - « Dans quelle commune et quel EPCI se trouve ce point ? »
  - « Quelle était la commune de rattachement en 2018 ? » (millésimes)
  - geocontext dispose aussi d'un outil dédié (`adminexpress`)
- **Points d'attention** :
  - **14 namespaces et 171 collections** pour un même besoin. Cela pèse sur la recherche : la question « commune » renvoie des dizaines de résultats.
  - Les millésimes ont-ils un cas d'usage ? Sinon, garder `LATEST` (+ `CARTO-PE.LATEST`) avec des `excludes`.
  - Aucune description : un overwrite est à prévoir (`insee_com`, `siren_epci`, `population`...).
- **Issue** : —

## IGNF_PARCELLAIRE-EXPRESS-PCI

**Parcellaire Express (PCI)** — IGN (d'après le PCI de la DGFiP), France, données ouvertes.

- **Résumé** : assemblage national du plan cadastral (parcelles, feuilles, bâtiments, bornes, localisants). Il ne se substitue pas au plan cadastral dématérialisé.
- **Collections WFS** : `CADASTRALPARCELS.PARCELLAIRE_EXPRESS:*`, 9 collections (`parcelle`, `batiment`, `feuille`, `commune`, `arrondissement`, `subdivision_fiscale`, `localisant`, `borne_parcelle`, `borne_limite_propriete`)
- **Configuration** : `product: CADASTRE`
- **Schémas** : 0 propriété décrite sur 62.
- **Cas d'usage geocontext** :
  - « Quelle est la référence cadastrale de cette adresse ? »
  - « Quelle est la contenance de la parcelle 000 AB 123 ? »
  - geocontext dispose aussi d'un outil dédié (`cadastre`)
- **Points d'attention** : c'est la clé de jointure de nombreux candidats (RPG, AOC viticoles, Conservatoire du littoral, BCAE). Un overwrite décrivant `idu`, `section`, `numero` et `contenance` serait utile.
- **Issue** : —

## IGNF_CONTOURS-IRIS

**Contours... IRIS®** — INSEE / IGN, France, données ouvertes.

- **Résumé** : contours des IRIS (îlots regroupés pour l'information statistique), la brique de base de la diffusion infracommunale de l'INSEE.
- **Collections WFS** : `STATISTICALUNITS.IRIS:contours_iris`, `STATISTICALUNITS.IRIS.PE:contours_iris_pe` (version « plus petite échelle »)
- **Configuration** : `product: IRIS`
- **Schémas** : 0 propriété décrite sur 16.
- **Cas d'usage geocontext** :
  - « Dans quel IRIS se trouve cette adresse ? » (puis données INSEE à l'IRIS)
- **Points d'attention** : fait doublon avec [IRIS GE](#ignf_iris-ge) pour la plupart des usages.
- **Issue** : —

## IGNF_IRIS-GE

**IRIS GE** — INSEE / IGN, France, données ouvertes.

- **Résumé** : IRIS à grande échelle, géométrie cohérente avec la BD TOPO et le cadastre.
- **Collections WFS** : `STATISTICALUNITS.IRISGE:iris_ge`
- **Configuration** : `product: IRIS`
- **Schémas** : 0 propriété décrite sur 8.
- **Cas d'usage geocontext** :
  - « Quel est le code IRIS de ce bâtiment ? »
- **Points d'attention** : comme les deux variantes IRIS sont activées, la recherche renvoie trois collections presque identiques. Il faudrait préciser dans la description laquelle utiliser.
- **Issue** : —

## INSEE_DONNEES

**INSEE — Filosofi** — INSEE, France métropolitaine, données ouvertes.

- **Résumé** : indicateurs carroyés de revenus, pauvreté et niveau de vie (dispositif Filosofi).
- **Collections WFS** : `INSEE.FILOSOFI.INDICATORS:carreaux_200m`, `INSEE.FILOSOFI.INDICATORS:carreaux_1km`
- **Configuration** : `product: FILOSOFI` ; `links: INSEE.FILOSOFI.INDICATORS:*`, car la fiche n'a pas de lien `wfs`
- **Schémas** : 0 propriété décrite sur 98, et les noms d'attributs sont codés (`ind`, `men_pauv`...). Un overwrite est prioritaire.
- **Cas d'usage geocontext** :
  - « Quel est le niveau de vie moyen autour de cette adresse ? »
  - « Combien de ménages pauvres dans ce quartier ? »
- **Points d'attention** : la fiche CSW est générique (« statistiques publiques ») et ne décrit pas Filosofi.
- **Issue** : —

## GPU

**Géoportail de l'Urbanisme** — DGALN / IGN, France, données publiques.

- **Résumé** : documents d'urbanisme (PLU, PLUi, cartes communales, SCoT) et servitudes d'utilité publique (SUP), au format des standards CNIG.
- **Collections WFS** : `wfs_du:*` (17), `wfs_scot:*` (4), `wfs_sup:*` (10)
- **Configuration** : `source: manual` (pas de fiche CSW) ; `links` : `wfs_du:*`, `wfs_scot:*`, `wfs_sup:*`
- **Schémas** : 0 propriété décrite sur 540. Une construction des schémas depuis les standards CNIG est envisagée (#14, milestone « Schemas from Reference Documentation »).
- **Cas d'usage geocontext** :
  - « Quelle est la zone du PLU de cette parcelle ? »
  - « Ce terrain est-il grevé d'une servitude d'utilité publique ? »
  - geocontext dispose aussi d'outils dédiés (`urbanisme`, `assiette_sup`)
- **Points d'attention** : le modèle est relationnel (`doc_urba`, `acte_sup`, `servitude`...), et les tables sans géométrie sont peu utiles au MCP.
- **Issue** : —
