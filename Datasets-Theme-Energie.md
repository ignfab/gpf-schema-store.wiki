# Thème Énergie

> Retour à [[Datasets analysis|Datasets-Analysis]] — analyse du 2026-10-21 (fiches `npm run -s csw:dump`, schémas et volumes via https://data.geopf.fr/wfs).

## Vue d'ensemble et recouvrements

Ces datasets proviennent du portail cartographique des énergies renouvelables (loi APER du 10 mars 2023).

| Besoin | Dataset de référence | Alternatives / recouvrements |
|---|---|---|
| Ma commune a-t-elle des zones d'accélération ? | [ENR - Zones d'accélération arrêtées](#enr_zaer) | `projets_zones_acceleration_energies_renouvelables_zaer_wfs:fus_epci_ddt_portail_publication` (827 projets), présent dans le WFS mais rattaché à aucun dataset |
| Où les EnR sont-elles exclues des zones d'accélération ? | [ENR - Interdiction ZAER sauf toiture](#enr_interdiction-zaer-sauf-toitures) | 2 namespaces quasi identiques dans le WFS (373 et 1 631 objets) ; `OFB.ZONES.EXCLUES` (éolien terrestre) rattaché à aucun dataset |
| Potentiel solaire de mon toit | [ENR - Potentiel solaire des toitures](#enr_potentiel-solaire-batiment) | s'appuie sur `BDTOPO_V3:batiment` (**déjà activé**), jointure par `cleabs` |

Point général : **les liens `wfs` des fiches ENR sont peu fiables** (faute de frappe, casse, liens absents). Plusieurs activations demanderont des `links` dans `config/datasets.yaml`.

---

## ENR_INTERDICTION-ZAER-SAUF-TOITURES

**ENR - Interdiction ZAER toutes EnR sauf toiture (loi APER)** — OFB, France, millésime 2023, données ouvertes.

- **Résumé** : zonages environnementaux (sites classés, zones humides, cours d'eau, littoral...) excluant toutes les EnR des zones d'accélération, sauf les installations en toiture.
- **Collections WFS** :
  - `OFB_ZONES.EXCLUES.SAUF.TOITURE:zones_exclues_aires_acceleration_sauf_toiture` (lien de la fiche, 373 objets) : `nom_zone`, `type_zone`, `zonage`, `code`, `gest_site`, `jeu_donnee`, `url_fiche`
  - `OFB_INTERDICTION-ZAER-SAUF-TOITURE:zones_exclues_aires_acceleration_sauf_toiture` (même schéma, avec en plus `shape_leng` et `shape_area` ; 1 631 objets), absent de la fiche
- **Cas d'usage geocontext** :
  - « Peut-on installer des panneaux solaires au sol sur ce terrain, ou seulement en toiture ? »
  - « Quelles zones protégées excluent les EnR sur la commune de <commune> ? »
- **Points d'attention** : il faut **déterminer lequel des deux namespaces est à jour** (le second a 4 fois plus d'objets) avant d'activer. Le zonage est informatif.
- **Issue** : non demandée

## ENR_POTENTIEL-SOLAIRE-BATIMENT

**ENR - Potentiel solaire photovoltaïque des toitures** — Cerema (sur la BD TOPO 2022 de l'IGN), France, millésime 2023, données ouvertes.

- **Résumé** : estimation simplifiée, pour chaque emprise de bâtiment, de l'énergie solaire reçue par des panneaux en toiture (sans les masques proches). Valeur indicative.
- **Collections WFS** :
  - `POTENTIEL.SOLAIRE.BATIMENT:bati` (49 053 505 objets) : `cleabs` (bâtiment BD TOPO), `code_insee`, `dep`, `puissance`, `presume_public`
- **Cas d'usage geocontext** :
  - « Quel est le potentiel solaire du toit de mon bâtiment au <adresse> ? » (géocodage, puis bâtiment)
  - « Quels bâtiments publics de la commune ont le meilleur potentiel photovoltaïque ? »
- **Points d'attention** : la fiche pointe vers `PPOTENTIEL.SOLAIRE.BATIMENT:bati` (**faute de frappe**, double P), donc **la collection ne serait pas sélectionnée** : il faut un `links`. L'unité de `puissance` est à préciser par un overwrite. Le volume est énorme (un objet par bâtiment). La source BD TOPO date de 2022, alors que la BD TOPO activée est plus récente : certains `cleabs` peuvent ne plus correspondre.
- **Issue** : non demandée

## ENR_ZAER

**ENR - Zones d'accélérations arrêtées** — IGN (portail des EnR), France, mise à jour en continu, données ouvertes.

- **Résumé** : zones d'accélération des EnR proposées par les communes, avec le statut « arrêtées » dans le portail. Elles ne sont valides administrativement qu'après un arrêté préfectoral (article L. 141-5-3 du code de l'énergie).
- **Collections WFS** :
  - `zaer:zaer` (1 106 760 objets) : `nom`, `filiere`, `detail_filiere1..3`, `cog`, `epci`, `dep`, `reg`, `productible`, `puissance`, `usage_sol`, `create_date`, `valid_date`
- **Cas d'usage geocontext** :
  - « Quelles zones d'accélération pour le photovoltaïque a définies la commune de <commune> ? »
  - « Ce terrain est-il en zone d'accélération éolienne ? »
- **Points d'attention** : la fiche pointe vers `ZAER:zaer` alors que le namespace WFS est `zaer`. La sélection compare les namespaces **en tenant compte de la casse** (`selectCollection` dans `src/helpers/datasets.ts`), donc il faut un `links`. Le schéma est riche. Il faut rappeler dans la description que la zone n'a de valeur qu'après un arrêté préfectoral.
- **Issue** : non demandée

---

## Datasets ENR encore en review

Ces datasets sont en `New dataset, review required`. Aucune de leurs fiches n'a de lien `wfs`, mais leurs collections existent dans le WFS de la Géoplateforme : elles seraient activables via `links`.

- `ENR_PARKING-500` (Cerema, 2026) : `PARKING.SUP.500:parkings_sup500m2` (214 649 objets). Pertinent pour l'obligation d'ombrières sur les parkings de plus de 500 m² et le croisement avec la commune.
- `ENR_POTENTIEL-EOLIEN-TERRESTRE` (services de l'État) : `POTENTIEL.EOLIEN.REGLEMENTAIRE:cartepotentieleolien_2023_enjeu_{0..4}_*`, 6 collections par niveau d'enjeu. Utile, mais c'est une aide à la décision sans valeur juridique, et la structure par couche d'enjeu est peu lisible.
- `ENR_POTENTIEL-METHANISATION-CANTON` (Solagro / GRTgaz, données de 2017) : `REPARTITION.POTENTIEL.METHANISATION.2050:potentiel_methanisation_2050` (3 690 cantons). Usage de niche (prospective 2050).
- `ENR_POTENTIEL-SOLAIRE-SOL` : `POTENTIEL.SOLAIRE.SOL:pv_sol_metropole_guadeloupe_martinique` (2 117 477 objets, attribut `classe`). Pertinent (« ce terrain est-il favorable au solaire au sol ? »), en complément de l'interdiction ZAER.
