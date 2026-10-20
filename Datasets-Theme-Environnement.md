# Thème Environnement

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Quels habitats naturels ? | [CARHAB - Habitats](#inpn-carhab_habitats) | [CORINE Land Cover](#mtect_corine-land-cover) (bien plus grossier), Masque Forêt et BD Forêt (cf. [[Forêt\|Datasets-Theme-Foret]]) |
| Occupation du sol | [CORINE Land Cover](#mtect_corine-land-cover) (25 ha, 2018) | `BDTOPO_V3:zone_de_vegetation` (**déjà activé**, plus précis mais végétation seule), CARHAB |
| Plans d'eau | [INPE](#ignf_inpe) | `BDTOPO_V3:plan_d_eau` et `surface_hydrographique` (**déjà activés**, géométrie sans usages ni volumes) |
| Ressource en eau / irrigation | [Masses d'eau « moins que bon »](#mte_masses-eau) | — |
| Compensation écologique | [Mesures compensatoires](#cerema_mesures-compensatoires) | — (pas de recouvrement avec les SUP du GPU `wfs_sup`) |

Point général : ces datasets visent surtout des publics « aménagement / instruction » (bureaux d'études, collectivités, services de l'État). CORINE Land Cover publie de nombreux millésimes, il faudra ne garder que le dernier via `excludes`.

---

## INPN-CARHAB_HABITATS

**CARHAB - Habitats** — Ministère en charge de l'écologie / PatriNat (INPN), Hexagone, Corse et La Réunion, données ouvertes.

- **Résumé** : cartographie nationale des habitats naturels et semi-naturels terrestres au 1/25 000 (programme CarHab, achèvement visé en 2026). Elle donne le type d'habitat et les facteurs écologiques (étage de végétation, acidité, humidité...).
- **Collections WFS** :
  - `Carhab_habitat:habitats_carhab` (Hexagone et Corse, 16 231 096 objets) : `nom_complet_hab`, `nom_simplifie_hab`, `code_hab_carhab`, `code_biotope`, `nom_physio`, `etage_de_vegetation`, `humidite_edaphique`, `acidite_edaphique`, `milieu`, `surface`
  - `Carhab_habitat_Reunion:habitats_carhab` (La Réunion, 67 671 objets) : même schéma plus `nom_simplifie_hab_reunion`
- **Cas d'usage geocontext** :
  - « Quels habitats naturels se trouvent sur cette parcelle ? » (croisement avec PCI)
  - « Y a-t-il des milieux humides autour de <lieu> ? »
  - « Quel est l'étage de végétation à <lieu> ? »
- **Points d'attention** :
  - **Le lien `wfs` de la fiche pour l'Hexagone n'a pas de namespace** (`habitats_carhab`). La sélection par namespace ne retiendra donc que La Réunion : il faudra ajouter `links` vers `Carhab_habitat:habitats_carhab`.
  - Le volume est énorme (16 M objets) et le schéma très large (36 attributs, dont des colonnes techniques `layer` et `path` à masquer).
  - La couverture est encore partielle selon les départements.
  - Les codes (`code_biotope`, `code_physio`) ne sont pas décrits : un overwrite est à prévoir.
- **Issue** : non demandée

## IGNF_INPE

**INPE — Inventaire national des plans d'eau** — IGEDD / IGN / CNES pour le MTECT (DEB), métropole et DROM (sauf Guyane), données ouvertes. v1.0 édition 2023.

- **Résumé** : référentiel des plans d'eau (étendues d'eau stagnantes en eau plus de 2 mois par an) avec identifiant national, origine, volumes, usages et rattachements (masse d'eau, SAGE, barrage, zone humide...).
- **Collections WFS** :
  - `INPE:inpe` (845 965 objets) : `nom_p_eau`, `nature`, `origine`, `superficie`, `alt_pe`, `stock_inpe`, `insee_com`, `epci`, `sage`, `nom_barr`, `zh_id`..., soit plus de 50 attributs
- **Cas d'usage geocontext** :
  - « Combien de plans d'eau sur cette commune, et quel volume stocké ? »
  - « Ce plan d'eau est-il une retenue de barrage ? Est-il en contact avec une zone humide ? »
  - « Quels plans d'eau du SAGE <nom> dépassent 1 ha ? »
- **Points d'attention** :
  - Il recouvre la géométrie de `BDTOPO_V3:plan_d_eau` (déjà activé), mais l'INPE apporte les usages, les volumes et les rattachements hydrographiques.
  - Les noms d'attributs sont abrégés et peu explicites (`f_hy`, `rg_stralhe`, `tr_ceco`...) : un overwrite est indispensable pour qu'un LLM les exploite.
- **Issue** : non demandée

## CEREMA_MESURES-COMPENSATOIRES

**MESURES COMPENSATOIRES** — Cerema pour le ministère en charge de l'écologie (GéoMCE), métropole et DROM.

- **Résumé** : mesures compensatoires des atteintes à la biodiversité prescrites dans un acte administratif (art. L.163-5 du code de l'environnement). La carte n'est pas exhaustive : l'absence de mesure ne prouve rien.
- **Collections WFS** : `MESURES_COMPENSATOIRES:emprises_{polygones,lineaires,ponctuelles,commune}`, soit 4 collections au même schéma (8 086 polygones, 467 linéaires, 588 ponctuelles, 805 emprises communales) : `projet`, `maitre_ouvrage`, `type_procedure`, `date_decision`, `type_mesure`, `categorie`, `sous_categorie`, `duree`, `liste_communes`
- **Cas d'usage geocontext** :
  - « Ce terrain fait-il l'objet d'une mesure compensatoire ? Pour quel projet ? »
  - « Quelles mesures compensatoires ont été prescrites sur la commune <nom> ? »
- **Points d'attention** :
  - Le volume est faible et le schéma lisible, c'est un bon candidat technique.
  - La géométrie est de type générique (`Geometry`) : le type est à préciser par collection (cf. #80).
  - Il faut rappeler dans la description que la carte n'est pas exhaustive.
- **Issue** : non demandée

## MTE_MASSES-EAU

**Masses d'eau qualifiées en état « moins que bon » pour des raisons liées à la quantité d'eau** — Ministère en charge de l'écologie, métropole.

- **Résumé** : masses d'eau (surface et souterraines) en déficit quantitatif, qui conditionnent les aides publiques aux investissements d'irrigation (PSN, règlement UE 2021/2115).
- **Collections WFS** :
  - `MTE_MASSE-EAU:_surface_bassins-versants` (1 115 objets) : `nombvspemd`, `cdmassedea`, `bassin`
  - `MTE_MASSE-EAU:_souterraine` (90 objets) : `nom_me`, `type_nappe`, `cd_me`, `bassin`
  - `MTE_MASSE-EAU:_surface_canal` (3 objets)
- **Cas d'usage geocontext** :
  - « Mon exploitation est-elle située sur une masse d'eau en déficit quantitatif ? Puis-je prétendre à une aide pour l'irrigation ? »
- **Points d'attention** :
  - L'usage est très ciblé (aides à l'irrigation) : le dataset **relève plutôt du thème Agriculture-Sols**.
  - Les attributs sont des codes SANDRE abrégés (`cdmassedea`, `cdeumassed`...).
  - Les noms de collection commencent par `_`.
  - Il ne s'agit pas d'un référentiel des masses d'eau : seules les masses en état « moins que bon » y figurent.
- **Issue** : non demandée

## MTECT_CORINE-LAND-COVER

**CORINE Land Cover** — MTECT (SDES) / Copernicus, métropole et DROM, données ouvertes.

- **Résumé** : inventaire biophysique de l'occupation des sols, nomenclature européenne en 44 postes, unités ≥ 25 ha (5 ha pour les changements). Millésimes 1990, 2000, 2006, 2012 et 2018. La relève CLC+ est en cours.
- **Collections WFS** : 21 collections. Pour chaque millésime, état (`LANDCOVER.CLC{90,00,06,12,18}_{FR,DOM}`), versions révisées (`CLC*R_*`) et changements (`LANDCOVER.CHA{00,06,12,18}_{FR,DOM}`). Pour le dernier millésime :
  - `LANDCOVER.CLC18_FR:clc18_fr` (275 380 objets) : `code_18`, `area_ha`
  - `LANDCOVER.CLC18_DOM:clc18_dom` (3 596 objets)
  - `LANDCOVER.CHA18_FR:cha18_fr` (changements 2012-2018, 28 911 objets) : `code_12`, `code_18`, `change`
- **Cas d'usage geocontext** :
  - « Quelle est l'occupation du sol dominante autour de <lieu> ? »
  - « Quelles surfaces agricoles ont été artificialisées entre 2012 et 2018 sur cet EPCI ? »
- **Points d'attention** :
  - La nomenclature est uniquement codée (`code_18` = `112`...) : il faut un overwrite avec les libellés des 44 postes.
  - Il ne faut garder que CLC18 et CHA18 (`excludes` sur les autres millésimes et sur les versions révisées).
  - La résolution (25 ha) est grossière pour des questions à la parcelle : `BDTOPO_V3:zone_de_vegetation` ou CARHAB sont plus adaptés.
  - Le namespace `LANDCOVER.CLC0OR_FR` contient une coquille (`0O` au lieu de `00`).
- **Issue** : non demandée
