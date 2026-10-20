# Thème Forêt

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Où est la forêt ? (métropole) | [Masque Forêt](#ignf_masque-foret) (IA, 2021-2023) | [BD Forêt](#ignf_bd-foret) V2 (2007-2018, plus ancienne), `BDTOPO_V3:zone_de_vegetation` (**déjà activé**) |
| Quelles essences ? | [BD Forêt](#ignf_bd-foret) V2 | — (V1 obsolète, à exclure) |
| Où est la forêt ? (DROM) | [Masques Forêt DROM](#ignf_masque-foret-drom) | [CARTO VEGETATION DROM](#ignf_carto-vegetation) (plus riche : toutes les formations végétales) |
| Forêts publiques | [Forêts publiques (ONF)](#fr-662043116-7d3dc709-e1eb-470b-9fd0-8abf8aafd8e4) | `BDTOPO_V3:foret_publique` (**déjà activé**, 17 249 objets avec toponyme) |
| Exploitation forestière | [Accessibilité physique des forêts](#ignf_accessibilite-physique-des-forets) | — |
| Biodiversité | [Zones à prospecter (forêts subnaturelles)](#ignf_pna-zones-a-prospecter) | — |
| Risque incendie / réglementation | [DEBROUSSAILLEMENT](#ignf_debroussaillement) | — |
| Secours | [PRSF](#ignf_prsf) | — |

Point général : ces datasets sont publiés en **millésimes ou en territoires** (un namespace par année ou par DROM). Pour éviter de polluer la recherche, l'activation devra cibler la dernière version via `excludes`.

---

## IGNF_BD-FORET

**BD Forêt®** — IGN, France métropolitaine, données ouvertes (HVD).

- **Résumé** : référentiel des essences forestières, nomenclature nationale de 32 postes, plages ≥ 5 000 m², cohérent géométriquement avec la végétation de la BD TOPO. V2 produite entre 2007 et 2018 (millésime variable selon le département).
- **Collections WFS** :
  - `LANDCOVER.FORESTINVENTORY.V2:formation_vegetale` (2 035 951 objets) : `code_tfv`, `tfv` (type de formation végétale), `tfv_g11`, `essence`
  - `LANDCOVER.FORESTINVENTORY.V1:resu_bdv1_shape` (721 133 objets) : V1 1987-2004, nomenclature départementale
- **Cas d'usage geocontext** :
  - « Quelles sont les essences dominantes dans la forêt autour de <lieu> ? »
  - « Cette parcelle cadastrale est-elle boisée, et en quelle essence ? » (croisement avec PCI)
  - « Quelle part de la commune est couverte par des feuillus ou des résineux ? »
- **Points d'attention** : exclure la V1 (`LANDCOVER.FORESTINVENTORY.V1:*`). Le millésime n'est pas un attribut. Les attributs ne sont pas décrits dans le WFS : prévoir un overwrite pour la nomenclature `tfv`.
- **Issue** : non demandée

## IGNF_MASQUE-FORET

**Masque Forêt** — IGN, France métropolitaine, données ouvertes.

- **Résumé** : surfaces de forêt détectées par IA sur la BD ORTHO 2021-2023 (V1, remplace la version bêta). Distingue les usages : forêt à usage agricole déclaré, forêt urbaine.
- **Collections WFS** :
  - `IGNF_MASQUE-FORET.2021-2023:masque_foret` (1 258 765 objets) : `nature`, `usage`, `code_dpt`, `millesime`, `modele_ia`
- **Cas d'usage geocontext** :
  - « Y a-t-il de la forêt à moins de 50 m de cette adresse ? »
  - « Ce terrain est-il considéré comme forestier ? »
- **Points d'attention** : il ne donne pas d'essence (c'est la BD Forêt qui la donne). Il est plus récent que la BD Forêt V2. Il recouvre en partie `BDTOPO_V3:zone_de_vegetation`. Le namespace porte la période (`.2021-2023`) et changera avec la V2.
- **Issue** : non demandée

## IGNF_MASQUE-FORET-DROM

**Masques Forêt DROM** — IGN, Guadeloupe, Martinique, Mayotte, données ouvertes.

- **Résumé** : polygones « Forêt » extraits des cartographies des formations végétales DROM ([CARTO VEGETATION](#ignf_carto-vegetation)).
- **Collections WFS** : `IGNF_MASQUE-CARTO-FORMATIONS-VEGETALES:masque-foret_{2004,2010,2016,2017,2022,2023,2024}`, une collection par millésime et territoire (ex. `masque-foret_2024` : 2 716 objets ; attributs `code_dpt`, `libel_dpt`, `millesime`, `nature`)
- **Cas d'usage geocontext** :
  - « Quelle est la surface boisée de la Martinique ? »
- **Points d'attention** : le nom de la collection ne contient que l'année, il faut la description pour connaître le territoire. Il est **redondant avec CARTO VEGETATION** (sous-ensemble). Si CARTO VEGETATION est activé, ce dataset devient inutile.
- **Issue** : non demandée

## IGNF_CARTO-VEGETATION

**CARTO VEGETATION DROM** — IGN, Guadeloupe, Martinique, Mayotte (Guyane et La Réunion à venir), données ouvertes.

- **Résumé** : peuplements forestiers, formations arbustives et herbacées naturelles, avec une nomenclature propre à chaque DROM. Seuil de 0,5 ha, production par photo-interprétation ou IA.
- **Collections WFS** : `IGNF_CARTO-FORMATIONS-VEGETALES_{année}:formations_vegetales_d{971,972,976}_{année}`, 7 collections (ex. Guadeloupe 2024 : 7 758 objets ; attributs `code_tfv`, `libel_tfv`, `nature`, `millesime`, `code_dpt`)
- **Cas d'usage geocontext** :
  - « Quels types de végétation autour de <lieu> en Guadeloupe ? »
- **Points d'attention** : c'est l'équivalent BD Forêt pour les DROM. Il ne faut garder que le dernier millésime par territoire (2024 pour 971, 2022 pour 972, 2023 pour 976).
- **Issue** : non demandée

## fr-662043116-7D3DC709-E1EB-470B-9FD0-8ABF8AAFD8E4

**Forêts publiques** — ONF, licence ouverte Etalab 2.0.

- **Résumé** : contours des forêts publiques relevant du régime forestier (domaniales et communales), y compris les terrains non boisés.
- **Collections WFS** :
  - `ONF.FORETS_PUBLIQUES:ONF_FORETS_PUBLIQUES` (17 445 objets) : `iidtn_frt` (identifiant), `llib_frt` (nom), `cdom_frt` (domaniale ou non), `cinse_dep`
  - le lien de la fiche (`for_publ_wld`) ne correspond pas au nom WFS réel, mais la sélection se fait par namespace
- **Cas d'usage geocontext** :
  - « Ce lieu est-il en forêt domaniale ? Laquelle ? »
- **Points d'attention** : **doublon** de `BDTOPO_V3:foret_publique` (déjà activé, 17 249 objets, avec `toponyme` et `nature`). L'intérêt est faible, sauf pour le code ONF.
- **Issue** : non demandée

## IGNF_ACCESSIBILITE-PHYSIQUE-DES-FORETS

**Accessibilité physique des forêts** — IGN / INRAE (projet ACCESFOR, Sylvaccess), France métropolitaine, données ouvertes.

- **Résumé** : accessibilité des massifs aux engins d'exploitation (skidder, porteur), selon la topographie, la desserte et les obstacles.
- **Collections WFS** : 2 namespaces selon la couverture forestière d'entrée :
  - `IGNF_ACCESSIBILITE-PHYSIQUE-FORETS-:acces_{porteur,skidder}` (BD Forêt V2, 22 274 089 objets pour le porteur)
  - `IGNF_ACCESSIBILITE-PHYSIQUE-FORETS-MASQUE-FORETV3:acces_{porteur,skidder}` (Masque Forêt, 21 450 819 objets)
  - attributs : `class`, `cat`, `dep`
- **Cas d'usage geocontext** :
  - « Cette parcelle forestière est-elle accessible à un porteur ? »
- **Points d'attention** : usage très métier (exploitants forestiers). Le volume est énorme. Les attributs `class` et `cat` ne sont pas décrits : un overwrite est indispensable. Il ne faut retenir qu'un seul des deux namespaces.
- **Issue** : non demandée

## IGNF_PNA-ZONES-A-PROSPECTER

**Zones à prospecter pour les forêts subnaturelles** — IGN, PNA « Vieux bois et forêts subnaturelles », France métropolitaine, données ouvertes.

- **Résumé** : zones forestières anciennes à prospecter pour identifier les forêts subnaturelles, dans l'objectif SNB 2030 de protection forte.
- **Collections WFS** :
  - `ZONES-A-PROSPECTER-FORETS-SUBNATURELLES:zones_a_prospecter_forets_subnaturelles` (15 753 331 objets) : `anciennete`, `zone_a_prospecter`, `bdv1_libelle`, `bdv2_libelle`, `surface_m2`, `dep`
- **Cas d'usage geocontext** :
  - « Y a-t-il des forêts anciennes à fort potentiel de naturalité sur cette commune ? »
- **Points d'attention** : **la fiche CSW n'a pas de lien `wfs`**, alors que la collection existe dans le WFS. Il faudra ajouter `links` dans `config/datasets.yaml` (le statut `Waiting for MCP use case definition` est donc à revoir, cf. `No WFS layers` dans la skill). Le volume est énorme.
- **Issue** : non demandée

## IGNF_DEBROUSSAILLEMENT

**DEBROUSSAILLEMENT** — IGN (d'après les arrêtés préfectoraux et l'instruction technique DGPE 2019), 45 départements concernés, données ouvertes.

- **Résumé** : zonage informatif des obligations légales de débroussaillement (OLD), massifs et buffers de 200 m.
- **Collections WFS** :
  - `DEBROUSSAILLEMENT:debroussaillement` (247 248 objets) : `dept`, `nature`, `zonage`, `source`, `millesime`, `url` (arrêté), `dat_ap_old`
- **Cas d'usage geocontext** :
  - « Ma maison est-elle soumise à l'obligation de débroussaillement ? » (croisement avec l'adresse et le bâtiment BD TOPO)
  - « Quelles communes de l'Hérault sont concernées par les OLD ? »
- **Points d'attention** : forte valeur pour le grand public (réglementation, risque incendie). Le zonage est informatif et ne précise pas les règles à appliquer : il faut le rappeler dans la description.
- **Issue** : non demandée

## IGNF_PRSF

**PRSF — Points de rencontre des secours en forêt** — IGN avec FNEDT, ONF, FNCOFOR..., métropole et DROM, données ouvertes.

- **Résumé** : points numérotés matérialisés sur le terrain, à communiquer au 112 pour localiser un blessé en forêt.
- **Collections WFS** :
  - `PROTECTEDAREAS.PRSF:prsf` (métropole, 25 243 objets) : `code_prsf`, `desc_prsf`, `nom_com`, `insee_com`, `coord_dfci`, `panneau`, `accessible`, `reseau_tel`, `risque_tel`
  - `PRSF_BDD_{GLP,GUF,REU}_2023:prs_*` (DROM, ex. La Réunion : 189 objets ; schéma différent : `iidtn_prs`, `llib_prs`...)
- **Cas d'usage geocontext** :
  - « Quel est le point de rencontre des secours le plus proche de <lieu> ? »
  - « Où se trouve le PRSF 57-0123 ? »
- **Points d'attention** : le schéma est riche et lisible. Le schéma DROM est hétérogène. Le lien de la fiche (`prs_fr`) ne correspond pas au nom WFS (`prsf`), mais la sélection se fait par namespace.
- **Issue** : non demandée
