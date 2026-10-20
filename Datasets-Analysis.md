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

## Synthèse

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
| Agriculture-Sols | RPG (`IGNF_RPG`) | IGN | | | *à analyser* | |
| Agriculture-Sols | BCAE (`IGNF_BCAE`) | IGN | | | *à analyser* | |
| Agriculture-Sols | Délimitations parcellaires AOC viticoles (`INAO_AOC-VITICOLES`) | INAO | | | *à analyser* | |
| Agriculture-Sols | ONRB (`pailles_cereales`) | | | | *à analyser* | |
| Agriculture-Sols | Sols dominants de France métropolitaine (`osfd95caa37-…`) | | | | *à analyser* | |
| Agriculture-Sols | Vibrisses du RMQS (`osf63e6c177-…`) | | | | *à analyser* | |
| Agriculture-Sols | Cartogrammes RMQS 2001-2009 (`osfde26f53e-…`) | | | | *à analyser* | |
| Agriculture-Sols | Stocks de carbone des sols (`osff858525a-…`) | | | | *à analyser* | |
| Environnement | CARHAB - Habitats (`INPN-CARHAB_HABITATS`) | | | | *à analyser* | |
| Environnement | INPE (`IGNF_INPE`) | IGN | | | *à analyser* | |
| Environnement | Mesures compensatoires (`CEREMA_MESURES-COMPENSATOIRES`) | Cerema | | | *à analyser* | |
| Environnement | Masses d'eau « moins que bon » (`MTE_MASSES-EAU`) | MTE | | | *à analyser* | |
| Environnement | CORINE Land Cover (`MTECT_CORINE-LAND-COVER`) | MTECT | | | *à analyser* | |
| Littoral-Mer | Délimitations maritimes (`BDML_DELMAR.xml`) | | | | *à analyser* | |
| Littoral-Mer | Parcelles du Conservatoire du littoral (`CDL_PARCELLES`) | CDL | | | *à analyser* | |
| Littoral-Mer | Périmètres du Conservatoire du littoral (`CDL_PERIMETRES`) | CDL | | | *à analyser* | |
| Energie | ENR - Interdiction ZAER sauf toiture (`ENR_INTERDICTION-ZAER-SAUF-TOITURES`) | | | | *à analyser* | |
| Energie | ENR - Potentiel solaire des toitures (`ENR_POTENTIEL-SOLAIRE-BATIMENT`) | | | | *à analyser* | |
| Energie | ENR - Zones d'accélération (`ENR_ZAER`) | | | | *à analyser* | |
| Tourisme | Communes touristiques et stations classées (`ANETT_COMMUNE-TOURISTIQUE-ET-STATION-CLASSEE`) | ANETT | | | *à analyser* | |
| Tourisme | Villages étapes (`FFVE_VILLAGES-ETAPES`) | FFVE | | | *à analyser* | |
| Tourisme | Stations vertes (`FSV_STATIONS-VERTES`) | FSV | | | *à analyser* | |
| Tourisme | Clef Verte (`TERAGIR_CLEF-VERTE`) | Teragir | | | *à analyser* | |
| Tourisme | Pavillon Bleu (`TERAGIR_PAVILLON-BLEU`) | Teragir | | | *à analyser* | |
| Tourisme | Traces de randonnée hivernale (`PETZL_TRACES-RANDO-HIVERNALE`) | Petzl | | | *à analyser* | |
| Transport-Reglementation | Transports exceptionnels (`IGNF_BD-TRANSPORTS-EXCEPTIONNELS`) | IGN | | | *à analyser* | |
| Transport-Reglementation | Restrictions UAS (`DGAC_RESTRICTIONS-UAS`) | DGAC | | | *à analyser* | |
| Transport-Reglementation | Voirie DGF (`IGNF_VOIRIE-DGF`) | IGN / DGCL | | | *à analyser* | |
| Referentiels | Géodésie et nivellement (`IGNF_GEODESIE-ET-NIVELLEMENT`) | IGN | | | *à analyser* | |
| Referentiels | BD Carto État-Major (`IGNF_BD-CARTO-EM`) | IGN | | | *à analyser* | |

Les 4 datasets ENR encore en `New dataset, review required` (parkings > 500 m², potentiel éolien terrestre, méthanisation, solaire au sol) seront ajoutés au thème Énergie s'ils passent en `Waiting for MCP use case definition`.
