# Thème Littoral et mer

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Ce terrain appartient-il au Conservatoire du littoral ? | [Parcelles protégées du Conservatoire du littoral](#cdl_parcelles) | `patrinat_cdl:conservatoire_littoral` (814 sites, PatriNat/INPN), présent dans le WFS mais rattaché à aucun dataset |
| Où le Conservatoire peut-il intervenir ? | [Périmètres d'intervention du Conservatoire du littoral](#cdl_perimetres) | — |
| Limites de la mer territoriale, de la ZEE... | [Délimitations maritimes](#bdml_delmarxml) | **non publié sur la Géoplateforme** (WFS du Shom) |

Les deux datasets du Conservatoire du littoral sont complémentaires : les périmètres définissent la zone d'action, les parcelles ce qui est effectivement protégé. Ils partagent `pera_id` et `pera_nom`.

---

## BDML_DELMAR.xml

**Délimitations maritimes** — Shom, espaces maritimes français dans le monde, données ouvertes.

- **Résumé** : limites des espaces maritimes sous souveraineté ou juridiction française (ordonnance 2016-1687, convention de Montego Bay). Sept thèmes : lignes de base droites, mer territoriale (12 milles), zone contiguë (24 milles), ZEE (200 milles), délimitations avec accord, délimitations revendiquées, plateau continental étendu. Version de décembre 2022.
- **Collections WFS** : les 7 liens `wfs` de la fiche (`DELMAR_BDD_WFS:au_baseline`, `au_maritimeboundary_territorialsea`, `…_economicexclusivezone`...) pointent vers le **WFS du Shom** (`services.data.shom.fr/INSPIRE/wfs`). Le namespace `DELMAR_BDD_WFS` est inconnu de `data.geopf.fr/wfs` (`Unknown namespace`).
- **Cas d'usage geocontext** :
  - « Ce point en mer est-il dans les eaux territoriales françaises ? »
  - « Jusqu'où s'étend la ZEE française autour de la Polynésie ? »
- **Points d'attention** : **inutilisable par le MCP en l'état**, qui n'interroge que la Géoplateforme. Le classement serait plutôt `No WFS layers`, sauf si le Shom publie ces données sur la Géoplateforme.
- **Issue** : non demandée

## CDL_PARCELLES

**Parcelles protégées du Conservatoire du littoral** — Conservatoire du littoral, littoral et rivages des grands lacs (métropole et outre-mer).

- **Résumé** : parcelles cadastrales acquises ou affectées au Conservatoire (protection foncière), avec la date et le type de maîtrise.
- **Collections WFS** :
  - `CONSERVATOIRE_LITTORAL.PARCELLES:parcelles_protegees` (65 986 objets) : `id_parc`, `insee`, `prefixe`, `section`, `numero`, `com_nom`, `pera_id`, `pera_nom` (site), `nom_delg` (délégation), `prot_dat`, `surface_protegee`, `type_maitrise`
- **Cas d'usage geocontext** :
  - « Cette parcelle cadastrale appartient-elle au Conservatoire du littoral ? » (croisement avec PCI par `insee`, `section`, `numero`)
  - « Quelle surface le Conservatoire protège-t-il sur la commune de <commune> ? »
  - « Depuis quand ce site est-il protégé ? »
- **Points d'attention** : schéma riche et lisible, avec la référence cadastrale explicite : la jointure avec `CADASTRALPARCELS.PARCELLAIRE_EXPRESS` (déjà activé) est directe. Les attributs ne sont pas décrits dans le WFS : un overwrite léger suffit (`type_maitrise`).
- **Issue** : non demandée

## CDL_PERIMETRES

**Périmètres d'intervention du Conservatoire du littoral** — Conservatoire du littoral, littoral et rivages des grands lacs (métropole et outre-mer).

- **Résumé** : périmètres validés dans lesquels le Conservatoire est autorisé à acquérir des terrains.
- **Collections WFS** :
  - `CONSERVATOIRE_LITTORAL.PERIMETRES:perimetre_intervention` (941 objets) : `pera_id`, `pera_nom`, `id_delg`, `nom_delg`
- **Cas d'usage geocontext** :
  - « Ce terrain est-il dans un périmètre d'intervention du Conservatoire du littoral ? » (projet d'achat, préemption)
  - « Quels sites du Conservatoire existent autour de <lieu> ? »
- **Points d'attention** : il est peu utile seul (schéma minimal), mais forme un couple naturel avec [CDL_PARCELLES](#cdl_parcelles). Il est préférable d'activer les deux ensemble.
- **Issue** : non demandée
