# Thème Tourisme

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Labels touristiques d'une commune | [Commune touristique et station classée](#anett_commune-touristique-et-station-classee) | [Villages étapes](#ffve_villages-etapes) et [Stations vertes](#fsv_stations-vertes) : **même namespace** `LABELS.TOURISTIQUES`, même schéma |
| Hébergements et restaurants écolabellisés | [Clef Verte](#teragir_clef-verte) | — |
| Plages et ports labellisés | [Pavillon Bleu](#teragir_pavillon-bleu) | même namespace `TERAGIR` que Clef Verte |
| Randonnée hivernale (ski de randonnée, raquettes) | [PETZL Traces de randonnée hivernale](#petzl_traces-rando-hivernale) | `BDTOPO_V3:itineraire_autre` (**déjà activé**, itinéraires balisés, pas de traces hivernales) |

Point général : la sélection se fait **par namespace**. Activer l'un des 3 datasets `LABELS.TOURISTIQUES` sélectionne les 4 collections du namespace, et activer l'un des 2 datasets `TERAGIR` sélectionne les 2 collections. Il est donc plus simple de les activer ensemble (une issue par namespace), sinon il faut des `excludes`.

Les collections `LABELS.TOURISTIQUES` sont des **points** placés sur les zones d'habitation de la BD TOPO (`cleabs` `PAIHABIT…` = `BDTOPO_V3:zone_d_habitation`), avec le code INSEE de la commune. L'attribut `label_tour` est un **objet JSON sérialisé** qui cumule tous les labels de la commune.

---

## ANETT_COMMUNE-TOURISTIQUE-ET-STATION-CLASSEE

**Commune touristique et station classée** — ANETT (préfixe de la fiche ; producteur non détaillé), France (métropole, quelques communes à La Réunion et en Martinique).

- **Résumé** : les deux reconnaissances de l'État pour l'engagement touristique d'une commune, la dénomination « commune touristique » et le classement en « station de tourisme ».
- **Collections WFS** :
  - `LABELS.TOURISTIQUES:communes_touristiques` (1 429 objets, Point)
  - `LABELS.TOURISTIQUES:stations_classees` (500 objets, Point)
  - attributs : `cleabs`, `toponyme`, `insee_com`, `commune`, `territoire` (FXX, REU, MTQ), `label_tour`
  - `label_tour` contient aussi d'autres labels : station balnéaire (162), station de sports d'hiver (100), ville d'art (80), station thermale (59), Plus beaux villages de France (38), Petite cité de caractère (29), Unesco (27)...
- **Cas d'usage geocontext** :
  - « Annecy est-elle une station classée ? »
  - « Quelles stations thermales y a-t-il en Auvergne ? »
  - « Quelles communes touristiques à moins de 20 km de <lieu> ? »
- **Points d'attention** : données à la commune, représentées par un point (pas de contour : croiser avec ADMIN EXPRESS via `insee_com`). `label_tour` est une chaîne JSON, donc difficile à filtrer en CQL (`LIKE '%station_thermale": true%'`) : à décrire dans un overwrite. Le producteur n'est pas explicite dans la fiche.
- **Issue** : non demandée

## FFVE_VILLAGES-ETAPES

**VILLAGES ETAPES** — Fédération française des Villages étapes, France.

- **Résumé** : communes de moins de 5 000 habitants, à moins de 5 km d'un grand axe routier national, qui offrent une halte (commerces, équipements) en alternative aux aires de service. Label créé en 1995.
- **Collections WFS** :
  - `LABELS.TOURISTIQUES:villages_etape` (79 objets, Point) : même schéma que [Commune touristique](#anett_commune-touristique-et-station-classee)
- **Cas d'usage geocontext** :
  - « Où faire une pause agréable le long de l'A75 ? »
  - « Quels villages étapes en Bretagne ? »
- **Points d'attention** : très petit volume. À activer avec les autres collections du namespace `LABELS.TOURISTIQUES`.
- **Issue** : non demandée

## FSV_STATIONS-VERTES

**STATIONS VERTES** — Fédération des Stations Vertes, France (pas de `spatialScope` dans la fiche).

- **Résumé** : destinations labellisées pour l'écotourisme et le « slow tourisme ». Label créé en 1964.
- **Collections WFS** :
  - `LABELS.TOURISTIQUES:stations_vertes` (552 objets, Point) : même schéma que [Commune touristique](#anett_commune-touristique-et-station-classee)
- **Cas d'usage geocontext** :
  - « Quelles stations vertes dans le Massif central ? »
  - « <commune> est-elle labellisée Station verte ? »
- **Points d'attention** : il est incohérent que seulement 116 communes touristiques portent `station_verte` dans `label_tour`, contre 552 stations vertes. `label_tour` n'est donc fiable que dans la collection propre à chaque label. À activer avec le namespace `LABELS.TOURISTIQUES`.
- **Issue** : non demandée

## TERAGIR_CLEF-VERTE

**Clef Verte** — association Teragir (label international Green Key), France.

- **Résumé** : premier label de tourisme durable pour les hébergements touristiques et les restaurants, déployé en France depuis 1998.
- **Collections WFS** :
  - `TERAGIR:clef_verte` (2 404 objets, Point) : `categorie` (camping, hôtel...), `nom`, `adresse`, `code_postal`, `commune`, `numero_departement`, `texte_1` à `texte_4` (libellé, site web, lien)
- **Cas d'usage geocontext** :
  - « Trouve-moi un camping écolabellisé près de <lieu> »
  - « Quels hôtels Clef Verte à Lyon ? »
- **Points d'attention** : c'est une donnée d'établissements (POI), utile au grand public. Les champs `texte_*` sont génériques (dont un site web) : il faut les décrire dans un overwrite. Pas de code INSEE (seulement le code postal et le nom de la commune). Même namespace que Pavillon Bleu.
- **Issue** : non demandée

## TERAGIR_PAVILLON-BLEU

**PAVILLON BLEU** — association Teragir (label international Blue Flag), France.

- **Résumé** : label de tourisme durable pour les plages et les ports de plaisance (qualité de l'eau, gestion des déchets, éducation à l'environnement), déployé en France depuis 1985.
- **Collections WFS** :
  - `TERAGIR:pavillon_bleu` (493 objets, Point) : même schéma que [Clef Verte](#teragir_clef-verte), `categorie` = plage ou port
- **Cas d'usage geocontext** :
  - « Quelles plages Pavillon Bleu près de <lieu> ? »
  - « Le port de <commune> est-il labellisé Pavillon Bleu ? »
- **Points d'attention** : le `code_postal` n'est pas toujours un code postal standard (ex. `34306` pour Agde, dont le code postal est 34300) : à vérifier. Il n'y a pas de millésime, alors que le label est annuel. À activer avec Clef Verte (namespace `TERAGIR`).
- **Issue** : non demandée

## PETZL_TRACES-RANDO-HIVERNALE

**PETZL Traces de randonnée hivernale** — Fondation Petzl avec Skitourenguru.ch, massifs montagneux français (`spatialScope` : régional).

- **Résumé** : numérisation des principales traces de randonnée hivernale (ski de randonnée), optimisées pour réduire le risque d'avalanche et signaler les passages délicats.
- **Collections WFS** :
  - `TRACES.RANDO.HIVERNALE:traces_rando_hivernale` (33 821 objets, LineString) : `cleabs`, `nom_de_la_trace`, `passage_delicat` (booléen)
- **Cas d'usage geocontext** :
  - « Quelles traces de ski de randonnée partent du Fornet ? »
  - « Cet itinéraire comporte-t-il des passages délicats ? »
- **Points d'attention** : il faut rappeler l'avertissement de la fiche (pratique à risque, responsabilité de l'utilisateur). Le schéma est minimal : pas de dénivelé, de difficulté, d'exposition ni de massif. Le `cleabs` au format BD TOPO (`TRONRAND…`) laisse penser à une intégration IGN. Le GetCapabilities contient aussi une référence `TRACES-RANDO-HIVERNALE` (avec tirets) à vérifier. La couverture est limitée aux massifs, ce qui est cohérent avec l'usage et ne relève pas de `Local data`.
- **Issue** : non demandée
