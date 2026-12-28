# Etude sur l'accès à l'eau potable dans le monde

## Contexte

- Dans le cadre d'une mission pour une ONG fictive - **Drinking Water For All (DWFA)**, créer un tableau de bord (dashboard) interactif avec 3 vues dans Power BI pour visualiser les données relatives à l'accès à l'eau potable dans le monde. 
<br>
<div align="center">
    <img src="/src/logo_max.png" width="40%" alt="Logo">
</div>
<br>

<br>

## Objectifs

1. Obtenir une vision globale de l'accès à l'eau potable dans le monde (2000-2017).
2. Identifier les pays les plus en difficulté pour cibler les interventions prioritaires.
3. Orienter l'action selon les 3 domaines d'expertise de **DWFA** : Création de services, Modernisation, Consulting.

<br>

## Besoins métier

Consulter : [Tableau de cadrage des besoins](/documentation/project_scope.md)

<br>

## Données

5 tables disponibles depuis la base de données publique de la FAO :

<table>
    <tr>
        <th>Table</th>
        <th>Périmètre</th>
        <th>Dimensions</th>
    </tr>
    <tr>
        <td>BasicAndSafelyManagedDrinkingWaterServices</td>
        <td>2000 - 2017</td>
        <td>10476 lignes, 5 colonnes</td>
    </tr>
    <tr>
        <td>MortalityRateAttributedToWater</td>
        <td>2016</td>
        <td>549 lignes, 5 colonnes</td>
    </tr>
    <tr>
        <td>PoliticalStability</td>
        <td>2000 - 2017 (les données pour l'année 2001 ne sont pas disponibles)</td>
        <td>3526 lignes, 4 colonnes</td>
    </tr>
    <tr>
        <td>Population (en milliers)</td>
        <td>2000 - 2018</td>
        <td>20914 lignes, 4 colonnes</td>
    </tr>
    <tr>
        <td>RegionCountry</td>
        <td>Référentiel</td>
        <td>194 lignes, 2 colonnes</td>
    </tr>
</table>

<br>

### Préparation dans Power Query

- Première ligne promue en en-tête quand nécessaire
- Changement des types des données quand nécessaire
- Présence des valeurs manquantes dans les métriques (laissées telles quelles)
- Harmonisation du nom de pays suite à une vérification entre les tables (fusionner une requête depuis la table `RegionCountry`)
- Exclusion des régions administratives de la Chine (Hong Kong, Macao, Taïwan) pour éviter le double comptage avec la Chine continentale (China, mainland)

<br>

### Modélisation

- Création de tables dimension `Dim_Year` et `Dim_Granularity` en complément de `RegionCountry`
- Relation entre les tables fact et les tables dimension (N-1)
<br>
<div align="center">
    <img src="/src/schema.png" width="70%" alt="Schéma relationnel">
</div>
<br>

<br>

## Dashboard (structure)

* Page 1 - Vue Mondiale : Montrer l'ampleur du problème à l'échelle mondiale et identifier géographiquement où se trouvent les difficultés.

* Page 2 - Vue Continentale : Comparer les régions et repérer les zones critiques.

* Page 3 - Vue Nationale (et Domaines d'expertise) : Choisir le pays cible et le bon domaine d'intervention (où et comment concentrer les efforts).
    * Domaine 1 (création de services) : identifier les pays où il est le plus nécessaire de développer des infrastructures basiques.

    * Domaine 2 (modernisation des services) : identifier les pays qui ont un gros besoin d’améliorer la qualité de leurs services.

    * Domaine 3 (consulting) : identifier les pays qui, malgré une situation politique favorable, présentent encore des retards d'infrastructures ou un niveau élevé de décès, et peuvent ainsi bénéficier d'un consulting auprès de leur administration.

<br>

## Indicateurs

Les 3 indicateurs de base (agrégés en fonction de la granularité de la vue) :

1. **La population** - donne l'échelle globale (contexte démographique).
2. **La part moyenne d’habitants ayant accès au moins aux services basiques** - montre directement le niveau d'accès à l'eau potable (cœur de la mission de l'ONG).
3. **Le taux de mortalité et nombre de morts dus à l’eau insalubre** - montrent l'urgence sanitaire et les conséquences du manque d'eau potable.

<br>

## Résultats (storytelling)

### 1. Vue Mondiale

Entre 2000 et 2017, l'accès à l'eau potable s'est progressivement étendu dans le monde.

La moyenne pondérée est passée de 80,5 % à 90 % pour les services basiques* et 63 % à 69 % pour les services de qualité* (graphique à courbes), alors que la population mondiale a augmenté de 6 Md à 8 Md d'habitants sur la même période.

Néanmoins, le manque d'accès aux services basiques touche encore 40 % à 60 % de la population dans plusieurs pays, principalement situés dans l'hémisphère Sud (Afrique subsaharienne notamment). Ce chiffre est encore plus marqué pour les services de qualité, où le manque d'accès atteint jusqu'à 90 % dans ces mêmes régions. À l'inverse, l'hémisphère Nord présente les taux d'accès les plus élevés pour les deux types de services.

En 2017, sur les 185 pays renseignés (parmi les 190 disponibles), 16 ont un accès basique inférieur ou égal à 60 %, 29 se situent entre 60 % et 80 %, et 140 dépassent les 80 %.

<br>
<div align="center">
    <img src="/src/dashboard_views/1_monde.png" width="60%" alt="Première vue du tableau de bord (Mondiale)">
</div>
<br>

Si l'on regarde maintenant les pays dont la situation politique est considérée comme instable, toujours en 2017, ils sont au nombre de 95 et représentent près des trois quarts de la population mondiale. 

14 de ces pays se trouvent dans le seuil inférieur ou égal à 60 % d'accès à l'eau potable. On observe aussi que le taux de mortalité grimpe de 11,65 à 13,98 décès pour 100 000 habitants, et que ces pays concentrent la quasi-totalité des décès mondiaux, avec 849 000 décès sur les 870 000 recensés en 2016, soit 97,6 %.

L'instabilité politique joue donc un rôle important, surtout sur la mortalité due à l'insalubrité, mais on ne peut pas affirmer que ce soit l'unique facteur : la prise en charge médicale et l'accès aux soins sont également des enjeux majeurs.

<br>
<div align="center">
    <img src="/src/dashboard_views/1_monde_instable.png" width="60%" alt="Première vue du tableau de bord (Mondiale) filtrée sur les pays en situation politique instable">
</div>
<br>

---
### 2. Vue Continentale

L'Afrique est le continent où l'on retrouve les pays les plus en difficulté, et où l'accessibilité à l'eau potable est encore largement à développer et à généraliser, surtout dans les milieux ruraux. 

<br>
<div align="center">
    <img src="/src/dashboard_views/2_continental.png" width="60%" alt="Deuxième vue du tableau de bord (Continentale)">
</div>
<br>

Avec un accès moyen aux services basiques de 62 % en 2017, on aperçoit cependant un écart très marqué entre la campagne et la ville : 46 % contre 85 %, pour une population totale d'un milliard d'habitants qui est majoritairement rurale, de l'ordre de 59 %. 

Dans ce contexte, l'insalubrité tue en Afrique environ la moitié du total mondial dans cette période (468 000 décès sur 870 000), et le taux de mortalité moyen atteint des seuils très élevés, autour de 46 pour 100 000 habitants. Les hommes sont les plus touchés, avec en moyenne 48,3 décès pour 100 000 hommes, contre 43,6 chez les femmes.

<br>
<div align="center">
    <img src="/src/dashboard_views/2_continental_africa.png" width="60%" alt="Deuxième vue du tableau de bord (Continental) filtrée sur le continent Africain">
</div>
<br>

Sur les 47 pays disponibles pour ce continent, 36 sont en situation d'instabilité politique, ce qui reflète pratiquement les mêmes chiffres qu'à l'échelle du continent, avec une légère hausse des indicateurs. 

La stabilité politique, toutefois, ne garantit pas des infrastructures plus répandues, avec 71 % d'accès moyen aux services basiques contre 62 %, et un taux de mortalité moyen de 38,5 pour 100 000. Le nombre de décès y est néanmoins environ 35 fois moindre, avec 13 000 décès contre 454 000 dans les pays instables. 

<br>
<div align="center">
    <img src="/src/dashboard_views/2_continental_africa_instable.png" width="60%" alt="Deuxième vue du tableau de bord (Continentale) filtrée sur les pays d'Afrique en situation politique instable">
</div>
<br>

Ces résultats mettent en évidence l'urgence de créer des infrastructures d'accès basiques, en priorité dans les zones rurales des régions les plus en difficulté - ce qui sera abordé plus en détail à l'échelle nationale. 

---
### 3. Vue Nationale

On passe maintenant à l'échelle nationale pour identifier les pays prioritaires selon les trois domaines d'expertise de **DWFA** : la création de services, la modernisation des infrastructures et le consulting auprès des administrations publiques. 

Sur le graphique de création de services, on observe que la majorité des pays urbanisés bénéficient déjà d'un bon accès à l'eau potable. 

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d1_creation_service.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 1: Création de services - tendances globales">
</div>
<br>

En revanche, en zoomant sur la zone critique en bas à gauche, où se trouvent les pays peu urbanisés avec un accès basique autour de 40 %, quatre pays ressortent en priorité en 2017 : le Tchad, le Soudan du Sud, l'Ethiopie et la Papouasie-Nouvelle-Guinée. Parmi eux, l'Ethiopie est le pays le peuplé avec 106,4 millions d'habitants, soit près de trois fois la population des trois autres pays réunis.  

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d1_creation_service_zoom.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 1: Pays qui ont nécessitent la création de services en priorité">
</div>
<br>

Sur le graphique de modernisation des infrastructures, on remarque que la majorité des pays ont déjà un bon accès basique, mais quelques-uns restent un peu en retard sur la qualité. Plus à l'extrême, en haut à droite, se trouvent les pays avec les meilleurs niveaux d'accès en bleu. 

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d2_modernisation.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 2: Modernisation des infrastructures - tendances globales">
</div>
<br>

En ciblant les pays où l'accès aux services de qualité est le plus faible en 2017, l'Ouganda, la Sierra Leone et L'Ethiopie ressortent en priorité, avec moins de 12 % de qualité et en dessous de 60 % d'accès basique. Le Nigéria représente également une cible importante à moderniser au vu de sa large population (plus que les trois autres combinés), avec seulement 20 % d'accès de qualité malgré un accès basique établi à 70 %.

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d2_modernisation_zoom.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 2: Pays qui ont besoin moderniser ses infrastructures en priorité">
</div>
<br>

Sur le graphique d'efficacité des politiques d'accès à l'eau, la plupart des pays se situent dans la zone où la politique gouvernementale a été la plus efficace (en haut à gauche), c'est-à-dire un bon accès basique supérieur à 80 % et un taux de mortalité très faible, de moins de 5 décès pour 100 000 habitants.

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d3_consulting.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 3: Consulting - tendances globales">
</div>
<br>

En filtrant sur les pays stables, le Bénin et la Zambie présentent des taux de mortalité encore trop élevés, d'environ 60 et 35 décès pour 100 000 habitants, avec un accès à l'eau potable en dessous de 70 %. Les Comores affichent quant à eux 80 % d'accès, mais comptent encore 50 décès pour 100 000 habitants.

<br>
<div align="center">
    <img src="/src/dashboard_views/3_national_d3_consulting_stable_zoom.png" width="60%" alt="Troisième vue du tableau de bord (Nationale) - Domaine 3: Pays en situation politique stable qui peuvent bénéficer d'un consulting auprès de la DWFA">
</div>
<br>

Ces trois pays sont les cibles prioritaires où **DWFA** doit intervenir en consulting pour corriger cette mortalité trop élevée et améliorer l'accessibilité à l'eau potable. 

\* **Définitions** :

- Services basiques (at least basic) = Eau potable accessible en moins de 30 minutes (aller-retour).
- Services de qualité (safely managed) = Sous-ensemble des services basiques où l'eau est disponible à domicile, à tout moment et exempte de contamination.

<br>

## Contraintes/limites 

- Couverture temporelle inégale : Les données de mortalité (MortalityRateAttributedToWater) ne sont disponibles que pour l'année 2016, et l'indice de stabilité politique est absent pour l'année 2001.
- Valeurs manquantes sur les services de qualité : L'indicateur *Safely managed* est nettement moins renseigné que les services basiques, ce qui limite l'analyse détaillée de la qualité pour certains pays.
- Agrégation des métriques : L'utilisation de moyennes pondérées par la population a été nécessaire pour éviter qu'un petit pays ait le même poids qu'un pays très peuplé dans les vues mondiale et continentale. 

<br>

## Conclusion

Ce tableau de bord permet à **DFWA** de passer d'un constat global à un ciblage opérationnel précis par domaine d'expertise :
- **Création de services** : Prioriser les pays fortement ruraux avec un accès basique critique (ex. Tchad, Soudan du Sud, Ethiopie, Papouasie-Nouvelle-Guinée).
- **Modernisation des infrastructures** : Accompagner les pays disposant déjà d'un réseau basique, mais en retard sur la qualité (ex. Ouganda, Sierra Leone, Ethiopie, Nigéria).
- **Consulting** : Cibler les pays politiquement stables où les politiques publiques manquent encore d'efficacité sanitaire (ex. Bénin, Zambie, Comores).

<br>

## Compétences mobilisées 

- Créer un tableau de bord interactif avec Power BI.
- Construire des visualisations adaptées au public cible.
- Présenter les résultats sous forme de storytelling.
- Rendre les données accessibles et compréhensibles. 

<br>

## Environnement de travail
- VS Code (analyse exploratoire - EDA/Python)
- Power BI (dashboard)
- Power Query (transformations)
- Git/GitHub (dépôt et publication)
