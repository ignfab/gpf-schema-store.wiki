# Datasets analysis

## Objectif

Documenter les datasets de la Géoplateforme candidats à une activation dans [config/datasets.yaml](https://github.com/ignfab/gpf-schema-store/blob/main/config/datasets.yaml), c'est-à-dire ceux en `ignoredReason: Waiting for MCP use case definition` (classés par la skill [datasets-review](https://github.com/ignfab/gpf-schema-store/blob/main/.claude/skills/datasets-review/SKILL.md)).

Pour chaque dataset, le wiki **présente les informations** utiles et des **exemples de cas d'usage** que le MCP [geocontext](https://github.com/ignfab/geocontext) pourrait cibler. Il ne porte pas de décision :

1. le wiki présente le dataset (ce qui est publié et à quoi il servirait) ;
2. une **issue** « Enable dataset <titre> (`<id>`) » est créée pour demander l'activation (milestone en cours). Elle reprend le lien vers la section du wiki, les collections, les cas d'usage visés et le changement prévu dans `config/datasets.yaml` (`ignored: false`, `product`, `excludes`, `links`) ;
3. une **PR** applique le changement, puis le lien vers l'issue est reporté dans le wiki.

## Méthode

Pour chaque dataset :

1. **Fiche** : `npm run build`, puis `npm run -s csw:dump -- <id>` (format pivot : titre, résumé, mots-clés, liens typés).
2. **Collections WFS** : les liens `wfs` de la fiche, à confronter au [GetCapabilities](https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities). La sélection se fait **par namespace**, donc toutes les collections du namespace sont concernées.
   - attributs : `DescribeFeatureType&TYPENAMES=<typename>&OUTPUTFORMAT=application/json`
   - volume : `GetFeature&TYPENAMES=<typename>&RESULTTYPE=hits` (`numberMatched`)
3. **Cas d'usage geocontext** : 2 ou 3 questions réalistes posées au MCP, si possible croisées avec un produit déjà activé (adresse, parcelle PCI, commune ADMIN EXPRESS, bâtiment BD TOPO).
4. **Points d'attention** :
   - recouvrement avec un produit activé ou un autre candidat ;
   - millésimes ou territoires multiples (prévoir des `excludes`) ;
   - attributs non décrits (prévoir un overwrite) ;
   - volumétrie ;
   - incohérences entre la fiche et le WFS (prévoir des `links`).

### Gabarit d'une section

```markdown
## <id>

**<Titre>** — <producteur>, <couverture>, <licence>.

- **Résumé** : 1-2 phrases.
- **Collections WFS** : `NAMESPACE:typename` (nb d'objets) : attributs clés
- **Cas d'usage geocontext** :
  - « question ... »
- **Points d'attention** : ...
- **Issue** : #NN ou « non demandée »
```

Le titre de section est l'identifiant du dataset, ce qui donne une ancre stable (ex. `Datasets-Theme-Foret#ignf_bd-foret`).

## Datasets activés

Les 8 datasets déjà activés (BD TOPO, BD HAIE, ADMIN EXPRESS, Parcellaire Express, Contours IRIS, IRIS GE, INSEE Filosofi, Géoportail de l'Urbanisme) sont décrits avec le même gabarit dans [[Datasets activés|Datasets-Enabled]], avec en plus leur configuration et l'état de leurs schémas.

## Datasets à activer ?

> **Proposition** du 2026-10-21, à discuter. La décision se prend dans une issue « Enable dataset … ».

Critères : utilité pour le grand public via geocontext, coût de configuration (`excludes`, `links`, overwrites) et lisibilité du schéma.

### Vague 1 — activer tout de suite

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

### Vague 2 — forte valeur, configuration à prévoir

| Dataset | À prévoir |
|---|---|
| [RPG](Datasets-Theme-Agriculture-Sols#ignf_rpg) | `excludes` pour ne garder que `RPG.LATEST`, overwrite des codes culture |
| [BD Forêt](Datasets-Theme-Foret#ignf_bd-foret) | `excludes` de la V1, overwrite de la nomenclature `tfv` |
| [ENR - Potentiel solaire des toitures](Datasets-Theme-Energie#enr_potentiel-solaire-batiment) | `links` (faute de frappe dans la fiche), jointure avec `BDTOPO_V3:batiment` par `cleabs` |
| [ENR - Zones d'accélération](Datasets-Theme-Energie#enr_zaer) | `links` (casse du namespace) |
| [Pavillon Bleu](Datasets-Theme-Tourisme#teragir_pavillon-bleu) + [Clef Verte](Datasets-Theme-Tourisme#teragir_clef-verte) | activés ensemble (namespace `TERAGIR` partagé), overwrite des champs `texte_*` |

### Pas pour l'instant

- **Doublons** de la BD TOPO ou d'un autre candidat : [Forêts publiques (ONF)](Datasets-Theme-Foret#fr-662043116-7d3dc709-e1eb-470b-9fd0-8abf8aafd8e4), [Voirie DGF](Datasets-Theme-Transport-Reglementation#ignf_voirie-dgf), [Masques Forêt DROM](Datasets-Theme-Foret#ignf_masque-foret-drom).
- **Pas de WFS sur la Géoplateforme**, à reclasser en `No WFS layers` : [Délimitations maritimes](Datasets-Theme-Littoral-Mer#bdml_delmarxml), [ONRB](Datasets-Theme-Agriculture-Sols#pailles_cereales).
- **Usage métier ou schéma cryptique** : Accessibilité physique des forêts, Zones à prospecter (forêts subnaturelles), cartogrammes et vibrisses RMQS, BD Carto État-Major, Transports exceptionnels.
- **`LABELS.TOURISTIQUES`** (communes touristiques, villages étapes, stations vertes) : `label_tour` est du JSON sérialisé et les données sont incohérentes.
- Les autres candidats restent à discuter au cas par cas.

### En parallèle : les datasets déjà activés

Les overwrites des [[datasets activés|Datasets-Enabled]] sont prioritaires. Hors BD TOPO, le MCP ne voit que des noms d'attributs :

- **PCI** : clé de jointure de la vague 1 ;
- **Filosofi** : attributs codés ;
- **ADMIN EXPRESS** : il faut aussi décider du sort des millésimes 2017-2025.

## Synthèse des candidats

| Thème | Dataset | Producteur | Couverture | Collections WFS | Exemple de cas d'usage | Issue |
|---|---|---|---|---|---|---|
| [[Forêt\|Datasets-Theme-Foret]] | [BD Forêt](Datasets-Theme-Foret#ignf_bd-foret) | IGN | Métropole | 2 (V1 à exclure) | Essence de la forêt autour d'un lieu | — |
| [[Forêt\|Datasets-Theme-Foret]] | [Masque Forêt](Datasets-Theme-Foret#ignf_masque-foret) | IGN | Métropole | 1 | Ce terrain est-il boisé ? | — |
| [[Forêt\|Datasets-Theme-Foret]] | [Masques Forêt DROM](Datasets-Theme-Foret#ignf_masque-foret-drom) | IGN | 971, 972, 976 | 7 (millésimes) | Surface boisée d'un DROM | — |
| [[Forêt\|Datasets-Theme-Foret]] | [CARTO VEGETATION DROM](Datasets-Theme-Foret#ignf_carto-vegetation) | IGN | 971, 972, 976 | 7 (millésimes) | Végétation autour d'un lieu en DROM | — |
| [[Forêt\|Datasets-Theme-Foret]] | [Forêts publiques](Datasets-Theme-Foret#fr-662043116-7d3dc709-e1eb-470b-9fd0-8abf8aafd8e4) | ONF | Métropole | 1 (doublon BD TOPO) | Est-ce une forêt domaniale ? | — |
| [[Forêt\|Datasets-Theme-Foret]] | [Accessibilité physique des forêts](Datasets-Theme-Foret#ignf_accessibilite-physique-des-forets) | IGN / INRAE | Métropole | 4 (2 variantes) | Parcelle accessible à un porteur ? | — |
| [[Forêt\|Datasets-Theme-Foret]] | [Zones à prospecter (forêts subnaturelles)](Datasets-Theme-Foret#ignf_pna-zones-a-prospecter) | IGN | Métropole | 1 (absente de la fiche) | Forêts anciennes sur une commune | — |
| [[Forêt\|Datasets-Theme-Foret]] | [DEBROUSSAILLEMENT](Datasets-Theme-Foret#ignf_debroussaillement) | IGN | 45 départements | 1 | Ma maison est-elle soumise aux OLD ? | — |
| [[Forêt\|Datasets-Theme-Foret]] | [PRSF](Datasets-Theme-Foret#ignf_prsf) | IGN & partenaires | Métropole + DROM | 4 | Point de rencontre des secours le plus proche | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [RPG](Datasets-Theme-Agriculture-Sols#ignf_rpg) | IGN (ASP) | France | ~38 (garder `RPG.LATEST`) | Quelle culture sur cette parcelle ? | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [BCAE](Datasets-Theme-Agriculture-Sols#ignf_bcae) | IGN | Métropole | 3 | Bande tampon BCAE sur cette parcelle ? | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [AOC viticoles](Datasets-Theme-Agriculture-Sols#inao_aoc-viticoles) | INAO | Métropole | 1 | Cette parcelle est-elle en AOC ? | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [ONRB - pailles de céréales](Datasets-Theme-Agriculture-Sols#pailles_cereales) | ONRB (?) | ? | 0 (namespace absent du WFS) | Gisement de paille d'un département | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [Sols dominants](Datasets-Theme-Agriculture-Sols#osfd95caa37-436b-431c-9391-643164f010bb) | INRAE / Gis Sol | Métropole | 2 namespaces (doublon `INRAE_CARTE-SOLS`) | Type de sol dominant à un lieu | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [Vibrisses RMQS](Datasets-Theme-Agriculture-Sols#osf63e6c177-455e-5805-b70b-0894ee1c7174) | INRAE / Gis Sol | Métropole | 3 (1 utile) | Seuil d'anomalie en plomb autour d'un lieu | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [Cartogrammes RMQS 2001-2009](Datasets-Theme-Agriculture-Sols#osfde26f53e-5c29-5320-b53c-e38abea75fb5) | INRAE / Gis Sol | Métropole | 1 (~150 colonnes codées) | Carbone organique au site RMQS le plus proche | — |
| [[Agriculture-Sols\|Datasets-Theme-Agriculture-Sols]] | [Stocks de carbone des sols (FAO)](Datasets-Theme-Agriculture-Sols#osff858525a-9fea-5ae3-93ab-43afab78483f) | INRA / Gis Sol | Métropole hors Corse | 1 | Stock de carbone des sols autour d'un lieu | — |
| [[Environnement\|Datasets-Theme-Environnement]] | [CARHAB - Habitats](Datasets-Theme-Environnement#inpn-carhab_habitats) | MTE / PatriNat (INPN) | Hexagone, Corse, La Réunion | 2 (Hexagone absente de la fiche) | Quels habitats naturels sur cette parcelle ? | — |
| [[Environnement\|Datasets-Theme-Environnement]] | [INPE](Datasets-Theme-Environnement#ignf_inpe) | IGEDD / IGN / CNES | Métropole + DROM (sauf Guyane) | 1 | Plans d'eau d'une commune et volume stocké | — |
| [[Environnement\|Datasets-Theme-Environnement]] | [Mesures compensatoires](Datasets-Theme-Environnement#cerema_mesures-compensatoires) | Cerema | Métropole + DROM | 4 | Ce terrain fait-il l'objet d'une mesure compensatoire ? | — |
| [[Environnement\|Datasets-Theme-Environnement]] | [Masses d'eau « moins que bon »](Datasets-Theme-Environnement#mte_masses-eau) | MTE | Métropole | 3 | Mon exploitation est-elle sur une masse d'eau en déficit ? | — |
| [[Environnement\|Datasets-Theme-Environnement]] | [CORINE Land Cover](Datasets-Theme-Environnement#mtect_corine-land-cover) | MTECT / Copernicus | Métropole + DROM | 21 (millésimes, garder CLC18/CHA18) | Occupation du sol dominante autour d'un lieu | — |
| [[Littoral-Mer\|Datasets-Theme-Littoral-Mer]] | [Délimitations maritimes](Datasets-Theme-Littoral-Mer#bdml_delmarxml) | Shom | Espaces maritimes français (monde) | 0 sur la Géoplateforme (WFS du Shom) | Ce point est-il dans les eaux territoriales ? | — |
| [[Littoral-Mer\|Datasets-Theme-Littoral-Mer]] | [Parcelles du Conservatoire du littoral](Datasets-Theme-Littoral-Mer#cdl_parcelles) | Conservatoire du littoral | Littoral métropole + outre-mer | 1 | Cette parcelle appartient-elle au Conservatoire ? | — |
| [[Littoral-Mer\|Datasets-Theme-Littoral-Mer]] | [Périmètres du Conservatoire du littoral](Datasets-Theme-Littoral-Mer#cdl_perimetres) | Conservatoire du littoral | Littoral métropole + outre-mer | 1 | Ce terrain est-il dans un périmètre d'intervention ? | — |
| [[Énergie\|Datasets-Theme-Energie]] | [ENR - Interdiction ZAER sauf toiture](Datasets-Theme-Energie#enr_interdiction-zaer-sauf-toitures) | OFB | France | 1 (+1 doublon hors fiche) | Solaire au sol possible ou toiture seulement ? | — |
| [[Énergie\|Datasets-Theme-Energie]] | [ENR - Potentiel solaire des toitures](Datasets-Theme-Energie#enr_potentiel-solaire-batiment) | Cerema | France | 1 (lien de la fiche erroné) | Potentiel solaire du toit de mon bâtiment | — |
| [[Énergie\|Datasets-Theme-Energie]] | [ENR - Zones d'accélération arrêtées](Datasets-Theme-Energie#enr_zaer) | IGN | France | 1 (casse du namespace) | Zones d'accélération PV de ma commune | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Commune touristique et station classée](Datasets-Theme-Tourisme#anett_commune-touristique-et-station-classee) | ANETT | France (quasi tout en métropole) | 2 (namespace partagé `LABELS.TOURISTIQUES`) | Annecy est-elle une station classée ? | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Villages étapes](Datasets-Theme-Tourisme#ffve_villages-etapes) | FFVE | France | 1 (namespace partagé `LABELS.TOURISTIQUES`) | Où faire une pause le long de l'A75 ? | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Stations vertes](Datasets-Theme-Tourisme#fsv_stations-vertes) | Fédération des Stations Vertes | France | 1 (namespace partagé `LABELS.TOURISTIQUES`) | Stations vertes dans le Massif central | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Clef Verte](Datasets-Theme-Tourisme#teragir_clef-verte) | Teragir | France | 1 (namespace partagé `TERAGIR`) | Camping écolabellisé près d'un lieu | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Pavillon Bleu](Datasets-Theme-Tourisme#teragir_pavillon-bleu) | Teragir | France (littoral, ports) | 1 (namespace partagé `TERAGIR`) | Plages Pavillon Bleu près d'un lieu | — |
| [[Tourisme\|Datasets-Theme-Tourisme]] | [Traces de randonnée hivernale](Datasets-Theme-Tourisme#petzl_traces-rando-hivernale) | Fondation Petzl / Skitourenguru | Massifs montagneux | 1 | Traces de ski de rando au départ du Fornet | — |
| [[Transport-Réglementation\|Datasets-Theme-Transport-Reglementation]] | [Transports exceptionnels](Datasets-Theme-Transport-Reglementation#ignf_bd-transports-exceptionnels) | IGN / Cerema | Métropole | 5 (dont 2 tables de liaison) | Cette route fait-elle partie d'un réseau TE ? | — |
| [[Transport-Réglementation\|Datasets-Theme-Transport-Reglementation]] | [Restrictions UAS](Datasets-Theme-Transport-Reglementation#dgac_restrictions-uas) | DGAC / DSNA | National | 1 | Puis-je faire voler un drone ici, à quelle hauteur ? | — |
| [[Transport-Réglementation\|Datasets-Theme-Transport-Reglementation]] | [Voirie DGF](Datasets-Theme-Transport-Reglementation#ignf_voirie-dgf) | IGN / DGCL | National | 4 (2 millésimes, sous-ensemble BD TOPO) | Cette route est-elle comptée dans la DGF ? | — |
| [[Référentiels\|Datasets-Theme-Referentiels]] | [Géodésie et nivellement](Datasets-Theme-Referentiels#ignf_geodesie-et-nivellement) | IGN | National | 7 (dont 2 hors fiche) | Repère de nivellement le plus proche et son altitude | — |
| [[Référentiels\|Datasets-Theme-Referentiels]] | [BD Carto État-Major](Datasets-Theme-Referentiels#ignf_bd-carto-em) | IGN | Métropole (partielle) | 22 (N3 + N4) | Ce terrain était-il boisé vers 1850 ? | — |

Les 4 datasets ENR encore en `New dataset, review required` (parkings > 500 m², potentiel éolien terrestre, méthanisation, solaire au sol) seront ajoutés au thème Énergie s'ils passent en `Waiting for MCP use case definition`.
