# Thème Agriculture-Sols

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Quelle culture sur cette parcelle ? | [RPG](#ignf_rpg) (`RPG.LATEST`) | `LANDUSE.AGRICULTURE2025` (copie de la dernière édition), millésimes `RPG.2010` à `RPG.2024` |
| Prairies permanentes, bio, IAE | [RPG](#ignf_rpg) (bases thématiques 2024-2025) | sous-ensembles filtrés de `parcelles_graphiques`, qui porte déjà les booléens `pp`, `bio`, `iae`, `gcp` |
| Contraintes PAC (cours d'eau, zones humides, prairies sensibles) | [BCAE](#ignf_bcae) | — |
| Appellations viticoles | [AOC viticoles](#inao_aoc-viticoles) | — |
| Quel sol ? | [Sols dominants](#osfd95caa37-436b-431c-9391-643164f010bb) | `INRAE_CARTE-SOLS` (même contenu, dataset `INRAE_CARTE-DES-SOLS` obsolète) |
| Qualité / contamination des sols | [Vibrisses RMQS](#osf63e6c177-455e-5805-b70b-0894ee1c7174), [Cartogrammes RMQS](#osfde26f53e-5c29-5320-b53c-e38abea75fb5) | même réseau RMQS : seuils régionalisés vs mesures ponctuelles |
| Carbone des sols | [Stocks de carbone FAO](#osff858525a-9fea-5ae3-93ab-43afab78483f) | `STOCK_CARBONE_REG_2015` (par région, hors candidats) |
| Biomasse agricole | [ONRB](#pailles_cereales) | — (pas de WFS publié) |

Point général : le RPG publie **une vingtaine de namespaces** (millésimes, et bases thématiques depuis 2024). Les données sols de l'INRAE sont publiées dans des namespaces générés (`<nom>_gpkg_<date>_wfs`), dont le nom changera à chaque republication. L'activation devra cibler la dernière version via `excludes`, ou des `links` explicites.

---

## IGNF_RPG

**RPG — Registre Parcellaire Graphique** — IGN (d'après l'ASP), France entière, données ouvertes (HVD), édition annuelle anonymisée.

- **Résumé** : parcelles agricoles déclarées à la PAC avec leur culture principale. Depuis l'édition 2024, l'offre compte 8 bases : parcelles, îlots, grandes catégories (GCP), prairies permanentes (PP), BIO, IAE, surfaces non agricoles (SNA) et zones de densité homogène (ZDH).
- **Collections WFS** (38 liens dans la fiche) :
  - `RPG.LATEST:parcelles_graphiques` (9 776 227 objets) : `code_cultu`, `code_group`, `cat_cult_p`, `culture_d1`, `culture_d2`, `surf_parc`, booléens `gcp`, `pp`, `bio`, `iae`
  - `RPG.LATEST:ilots_anonymes` (5 821 651 objets) : `num_ilot`
  - `RPG.LATEST:codes_cultures` (144 objets, sans géométrie) : `code_culture` → `libelle_culture`, `libelle_groupe_culture`
  - `LANDUSE.AGRICULTURE2025:*` : même contenu que `RPG.LATEST` (9 776 227 parcelles)
  - bases 2025 `IGNF_RPG_{GRANDES-CATEGORIES-PARCELLES,PARCELLES-BIO,PRAIRIES-PERMANENTES,PARCELLES-ELIGIBLES-IAE,SURFACES-NON-AGRICOLES,ZONES-DENSITE-HOMOGENE}_2025:*` (ex. BIO : 1 115 927 ; PP : 3 361 816 ; ZDH : 4 728 578 avec `id_zdh`, `prorata`)
  - millésimes `RPG.2010` à `RPG.2024`, dont un schéma différent jusqu'en 2014 (`rpg_2014` : îlots avec `nom_cultu`)
- **Cas d'usage geocontext** :
  - « Qu'est-ce qui est cultivé sur cette parcelle cadastrale ? » (croisement avec PCI)
  - « Quelles cultures dominent autour de <commune> ? Y a-t-il des parcelles bio ? »
  - « Cette parcelle est-elle une prairie permanente ? »
- **Points d'attention** : il faut **garder `RPG.LATEST` seul** et exclure `LANDUSE.AGRICULTURE2025` (doublon), les millésimes `RPG.20*` et les bases thématiques (sous-ensembles, sauf SNA et ZDH à évaluer). `code_cultu` n'est lisible qu'avec `codes_cultures` : prévoir un overwrite qui décrit le code, ou documenter la jointure. Le volume est très important.
- **Issue** : non demandée

## IGNF_BCAE

**BCAE — Bonnes conditions agricoles et environnementales** — IGN, France métropolitaine, données ouvertes.

- **Résumé** : zonages servant au contrôle des conditions PAC : bandes tampons le long des cours d'eau (BCAE 4), zones humides et tourbières (BCAE 2), prairies sensibles en Natura 2000 (BCAE 9).
- **Collections WFS** :
  - `HYDROGRAPHY.BCAE.LATEST:bcae_cours_eau` (1 506 024 objets) : `type`, `bcae`, `origine1`, `origine2`, `millesim`, `dep`, plus des colonnes techniques parasites (`stylesld`, `f_table_name`, `owner`...)
  - `TOURBIERES_ZONES-HUMIDES.BCAE:bcae` (76 230 objets) : `type_zone`, `cog_commune`, `cog_departement`, `cog_region`
  - `PRAIRIES.SENSIBLES.BCAE:prairies_sensibles` (192 807 objets) : `num_prs`, `surf_graph`, `date_maj`
- **Cas d'usage geocontext** :
  - « Ce cours d'eau impose-t-il une bande tampon BCAE à cette parcelle ? »
  - « Cette parcelle est-elle une prairie sensible ou en zone humide BCAE ? »
- **Points d'attention** : public agricole spécialisé. Les colonnes de style QGIS dans `bcae_cours_eau` sont à masquer par un overwrite. Le thème recoupe Hydrographie et Environnement.
- **Issue** : non demandée

## INAO_AOC-VITICOLES

**Délimitations parcellaires AOC viticoles** — INAO, France métropolitaine.

- **Résumé** : aires parcellaires délimitées des appellations d'origine contrôlée viticoles.
- **Collections WFS** :
  - `AOC-VITICOLES:aire_parcellaire` (228 724 objets) : `denom` (appellation), `crinao` (code INAO)
- **Cas d'usage geocontext** :
  - « Cette parcelle est-elle dans l'aire AOC Saint-Émilion ? »
  - « Quelles appellations viticoles couvrent la commune de <commune> ? »
- **Points d'attention** : le schéma est minimal mais lisible, avec un type de géométrie générique (`Geometry`). La fiche est très courte (une phrase) et ne précise pas la licence. La valeur pour le grand public est bonne (foncier viticole, tourisme).
- **Issue** : non demandée

## pailles_cereales

**ONRB — Production de pailles de céréales** — producteur non indiqué (sans doute l'Observatoire national des ressources en biomasse, FranceAgriMer).

- **Résumé** : « Production de pailles de céréales » (fiche réduite au titre et à une phrase, sans mots-clés).
- **Collections WFS** :
  - le lien de la fiche `onrb_wfs:paille_cereales_with_geom` **n'existe pas** dans le WFS public (`Unknown namespace [onrb_wfs]`), et aucun autre namespace ONRB n'y figure
- **Cas d'usage geocontext** :
  - « Quel gisement de paille de céréales dans ce département ? » (si la donnée est publiée)
- **Points d'attention** : **inutilisable en l'état**. Il est à reclasser en `No WFS layers`, ou en doute. La fiche est trop pauvre pour un usage MCP.
- **Issue** : non demandée

## osfd95caa37-436b-431c-9391-643164f010bb

**Les sols dominants de France métropolitaine – Carte harmonisée** — INRAE / Gis Sol (Info&Sols), France métropolitaine.

- **Résumé** : harmonisation nationale des Référentiels Régionaux Pédologiques au 1/250 000. Chaque unité cartographique de sol (UCS) porte son sol dominant selon le Référentiel Pédologique français.
- **Collections WFS** :
  - `etude_34015_gpkg_04-09-2026_wfs:sols_dominants_france_metropolitaine` (168 718 objets) : `nom_ucs`, `code_sol_dominant`, `nom_sol_dominant`, `pourcent_sol_dominant`
  - `INRAE_CARTE-SOLS:sols_dominants_france_metropolitaine` (contenu identique, 168 718 objets), namespace du dataset `INRAE_CARTE-DES-SOLS` déclaré obsolète (dépublication prévue en 12/2026)
  - les noms de la fiche (`sols_dominants`) ne correspondent pas aux noms WFS réels, mais la sélection se fait par namespace
- **Cas d'usage geocontext** :
  - « Quel est le type de sol dominant à <lieu> ? »
  - « Les sols de cette commune sont-ils calcaires ou argileux ? »
- **Points d'attention** : il faut retenir `etude_34015_*` et exclure `INRAE_CARTE-SOLS`. Le nom du namespace contient une date et changera à chaque republication. L'échelle 1/250 000 ne permet pas de répondre à l'échelle d'une parcelle : il faut le rappeler dans la description.
- **Issue** : non demandée

## osf63e6c177-455e-5805-b70b-0894ee1c7174

**Vibrisses du RMQS : seuils de détection des anomalies pour différents éléments traces** — INRAE / Gis Sol (Info&Sols), France métropolitaine.

- **Résumé** : seuils régionalisés (rayon de 50 km) au-delà desquels une teneur en élément trace (As, Cd, Co, Cr, Cu, Hg, Mo, Ni, Pb, Zn) dans les sols de surface est anormale.
- **Collections WFS** :
  - `vibrisses_rmqs_gpkg_03-09-2026_wfs:vibrisses_RMQS` (2 323 cellules) : `no_cellule`, un seuil par élément et par horizon (`as_0_30`, `cd_0_30`, `cd_30_50`, `pb_0_30`...)
  - `vibrisses_RMQS_cd_0_30` et `vibrisses_RMQS_cd_30_50` (2 323 objets, cadmium seul : `valeur`), redondants avec la couche complète
- **Cas d'usage geocontext** :
  - « À partir de quelle teneur en plomb un sol est-il anormal autour de <lieu> ? »
- **Points d'attention** : usage expert (diagnostic de pollution des sols). Les codes d'attributs sont cryptiques : un overwrite est indispensable (élément, horizon, unité). Le namespace est daté. Il faut exclure les couches `cd_*`, qui sont redondantes.
- **Issue** : non demandée

## osfde26f53e-5c29-5320-b53c-e38abea75fb5

**Cartogrammes des teneurs ponctuelles des 49 variables mesurées sur la première campagne RMQS (2001-2009)** — INRAE / Gis Sol (Info&Sols), France métropolitaine.

- **Résumé** : teneurs mesurées sur les sites RMQS (grille de 16 km) pour 49 variables physico-chimiques : argile, carbone organique, pH, CEC, métaux...
- **Collections WFS** :
  - `cartogrammes_gpkg_11-09-2026_wfs:Teneurs_ponctuelles_49_variables_RMQS` (2 148 sites) : `id_site` et environ 150 colonnes codées `<variable>_<0|1|2>` (ex. `c_orga_0`, `argile_1`, `cd_tot_2`)
  - le nom de la fiche (`all`) ne correspond pas au nom WFS réel
- **Cas d'usage geocontext** :
  - « Quelle teneur en carbone organique mesurée sur le site RMQS le plus proche ? »
- **Points d'attention** : il est mal adapté à un LLM (150 colonnes codées, sans description). Les mesures datent de 2001-2009. Il recoupe les Vibrisses (même réseau). Son intérêt pour le MCP est faible sans un overwrite conséquent.
- **Issue** : non demandée

## osff858525a-9fea-5ae3-93ab-43afab78483f

**Carte nationale des stocks de carbone des sols intégrée dans la carte mondiale de la FAO** — INRA / Gis Sol, France métropolitaine hors Corse.

- **Résumé** : stock de carbone organique sur 0-30 cm, estimé par modélisation sur une grille de 1 km (exercice FAO / Partenariat mondial sur les sols).
- **Collections WFS** :
  - `stock_carbone_fao_fr_gpkg_13-08-2026_wfs:stock_de_carbone_fao` (20 925 objets) : `stock_c`, `fusion`
- **Cas d'usage geocontext** :
  - « Quel est le stock de carbone des sols autour de <lieu> ? »
- **Points d'attention** : l'unité de `stock_c` (t/ha) et le sens de `fusion` ne sont pas décrits : il faut un overwrite. L'incertitude est forte en montagne. Le namespace est daté. Ce dataset relève aussi d'un thème Climat / Environnement.
- **Issue** : non demandée
