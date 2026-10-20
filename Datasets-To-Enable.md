# Datasets à activer ?

> Retour à [[Datasets analysis|Datasets-Analysis]]

> **Proposition** du 2026-10-21, à discuter. La décision se prend dans une issue « Enable dataset … ».

Critères : utilité pour le grand public via geocontext, coût de configuration (`excludes`, `links`, overwrites) et lisibilité du schéma.

## Vague 1 — activer tout de suite

Un namespace dédié, un schéma lisible et presque aucune configuration.

| Dataset | Namespace | Pourquoi |
|---|---|---|
| [Restrictions UAS](Datasets-Theme-Transport-Reglementation#dgac_restrictions-uas) | `TRANSPORTS.DRONES.RESTRICTIONS` | « Puis-je faire voler un drone ici ? », avec l'attribut `limite` lisible |
| [DEBROUSSAILLEMENT](Datasets-Theme-Foret#ignf_debroussaillement) | `DEBROUSSAILLEMENT` | « Ma maison est-elle soumise aux OLD ? » |
| [PRSF](Datasets-Theme-Foret#ignf_prsf) | `PROTECTEDAREAS.PRSF` (+ DROM) | Point de rencontre des secours le plus proche. Schéma DROM hétérogène : à exclure ou à garder |
| [Parcelles du Conservatoire du littoral](Datasets-Theme-Littoral-Mer#cdl_parcelles) | `CONSERVATOIRE_LITTORAL.PARCELLES` | Jointure directe avec le Parcellaire Express (`section`, `numero`) |
| [Périmètres du Conservatoire du littoral](Datasets-Theme-Littoral-Mer#cdl_perimetres) | `CONSERVATOIRE_LITTORAL.PERIMETRES` | 941 périmètres, complète les parcelles |
| [AOC viticoles](Datasets-Theme-Agriculture-Sols#inao_aoc-viticoles) | `AOC-VITICOLES` | « Cette parcelle est-elle en AOC ? » |
| [Mesures compensatoires](Datasets-Theme-Environnement#cerema_mesures-compensatoires) | `MESURES_COMPENSATOIRES` | Faible volume, schéma lisible. Géométrie générique, cf. #80 |

## Vague 2 — forte valeur, configuration à prévoir

| Dataset | À prévoir |
|---|---|
| [RPG](Datasets-Theme-Agriculture-Sols#ignf_rpg) | `excludes` pour ne garder que `RPG.LATEST`, overwrite des codes culture |
| [BD Forêt](Datasets-Theme-Foret#ignf_bd-foret) | `excludes` de la V1, overwrite de la nomenclature `tfv` |
| [ENR - Potentiel solaire des toitures](Datasets-Theme-Energie#enr_potentiel-solaire-batiment) | `links` (faute de frappe dans la fiche), jointure avec `BDTOPO_V3:batiment` par `cleabs` |
| [ENR - Zones d'accélération](Datasets-Theme-Energie#enr_zaer) | `links` (casse du namespace) |
| [Pavillon Bleu](Datasets-Theme-Tourisme#teragir_pavillon-bleu) + [Clef Verte](Datasets-Theme-Tourisme#teragir_clef-verte) | activés ensemble (namespace `TERAGIR` partagé), overwrite des champs `texte_*` |

## Pas pour l'instant

- **Doublons** de la BD TOPO ou d'un autre candidat : [Forêts publiques (ONF)](Datasets-Theme-Foret#fr-662043116-7d3dc709-e1eb-470b-9fd0-8abf8aafd8e4), [Voirie DGF](Datasets-Theme-Transport-Reglementation#ignf_voirie-dgf), [Masques Forêt DROM](Datasets-Theme-Foret#ignf_masque-foret-drom).
- **Pas de WFS sur la Géoplateforme**, à reclasser en `No WFS layers` : [Délimitations maritimes](Datasets-Theme-Littoral-Mer#bdml_delmarxml), [ONRB](Datasets-Theme-Agriculture-Sols#pailles_cereales).
- **Usage métier ou schéma cryptique** : Accessibilité physique des forêts, Zones à prospecter (forêts subnaturelles), cartogrammes et vibrisses RMQS, BD Carto État-Major, Transports exceptionnels.
- **`LABELS.TOURISTIQUES`** (communes touristiques, villages étapes, stations vertes) : `label_tour` est du JSON sérialisé et les données sont incohérentes.
- Les autres candidats restent à discuter au cas par cas.

## En parallèle : les datasets déjà activés

Les overwrites des [[datasets activés|Datasets-Enabled]] sont prioritaires. Hors BD TOPO, le MCP ne voit que des noms d'attributs :

- **PCI** : clé de jointure de la vague 1 ;
- **Filosofi** : attributs codés ;
- **ADMIN EXPRESS** : il faut aussi décider du sort des millésimes 2017-2025.
