# Tableau de Cadrage des besoins 

Le tableau ci-dessous reprend les détails essentiels nécessaires pour le tableau de bord.

Besoin utilisateurs : Décrit brièvement les interactions des utilisateurs avec les données pour cette exigence (par exemple, les filtres nécessaires, si une visualisation est fixe ou interactive).

Mesures spécifiques à utiliser : Il s'agit de la liste des paramètres et de tous les paramètres calculés qui seront utilisés pour cette exigence (par exemple, le coût réel). 

Visualisations : Le type de visualisation qui pourrait être utilisé pour cette exigence (par exemple, un diagramme à barres)

<table id="table1">
<tr>
<td>Besoin utilisateurs</td>
<td>Mesures spécifiques à utiliser</td>
<td>Visualisation</td>
<td>Vue</td>
</tr>
<tr>
<td>Identifier les pays qui rencontrent des difficultés d'accès à l'eau potable dans le monde</td>
<td>Part de la population sans accès aux services d'eau potable basiques (1 - % at least basic) et de qualité (1 - % safely managed)</td>
<td>Carte géographique (Carte du monde avec signet)</td>
<td>Vue mondiale</td>
</tr>
<tr>
<td>Visualiser les indicateurs clés globaux au niveau mondial (population, périmètre et répartition)</td>
<td>Population mondiale totale, nombre de pays et répartition des pays par seuil d'accès</td>
<td>Cards (Cartes KPI) et Stacked bar plot (Graphique à barre empilée)</td>
<td>Vue mondiale</td>
</tr>
<tr>
<td>Visualiser les indicateurs clés globaux au niveau mondial (mortalité liée à l'eau insalubre en 2016)</td>
<td>Nombre de décès liés à l’eau insalubre (WASH deaths) et taux de mortalité moyen pour 100 000 hab (Mortality rate )</td>
<td>Cards (Cartes KPI)</td>
<td>Vue mondiale</td>
</tr>
<tr>
<td>Suivre l'évolution de l'accès à l'eau potable dans le monde dans le temps (2000–2017)</td>
<td>Part de la population ayant accès aux services basiques (% at least basic) et Part de la population ayant accès aux services de qualité (% safely managed) </td>
<td>Line plot (Graphique en courbes)</td>
<td>Vue mondiale</td>
</tr>
<tr>
<td>Visualiser les indicateurs clés agrégés pour le continent sélectionné (via filtre Continent).</td>
<td>Population totale du continent, Part moyenne d'accès aux services basiques du continent (% at least basic), Taux de mortalité moyen du continent (Mortality rate) et nombre de décès (WASH deaths) </td>
<td>Cards (Cartes KPI)</td>
<td>Vue continentale</td>
</tr>
<tr>
<td>Comparer le niveau d'accès à l'eau entre les continents et entre les pays du continent sélectionné.</td>
<td>Part d'accès aux services basiques (% at least basic)dans le milieu rural vs urbain</td>
<td>Grouped barplot (Barres groupées horizontales)</td>
<td>Vue continentale</td>
</tr>
<tr>
<td>Comparer la répartition démographique (urbain/rural) des pays du continent sélectionné pour anticiper le type d'infrastructures.</td>
<td>Part de la population urbaine (% Urban) et Part de la population rurale (% Rural)</td>
<td>Percent stacked barplot (Barres empilées à 100 %)</td>
<td>Vue continentale</td>
</tr>
<tr>
<td>Comparer le taux de mortalité par sexe entre les continents et entre les pays du continent sélectionné.</td>
<td>Taux de mortalité par sexe (homme vs femme)</td>
<td>Grouped barplot (Barres groupées verticales)</td>
<td>Vue continentale</td>
</tr>
<tr>
<td>Visualiser les indicateurs clés agrégés pour le pays sélectionné (via filtre Pays).</td>
<td>Population totale, part moyenne d'accès aux services basiques (% at least basic), nombre de décès (WASH deaths) et taux de mortalité moyen (mortality rate) </td>
<td>Cards (Cartes KPI)</td>
<td>Vue nationale</td>
</tr>
<tr>
<td>Domaine 1 (Création de services) : Identifier les pays prioritaires selon leur contexte démographique (urbain vs rural) par rapport au niveau d'accès à l'eau</td>
<td>Part d'accès aux services basiques (% at least basic), taux de population urbaine (% Urban) et population totale (taille des bulles)</td>
<td>Scatter plot (Nuage de points)</td>
<td>Vue nationale</td>
</tr>
<tr>
<td>Domaine 2 (Modernisation) : Comparer l'accès aux services de qualité face aux services basiques par pays</td>
<td>Part d'accès aux services basiques (% at least basic), part d'accès aux services de qualité (% safely managed) et population totale (taille des bulles)</td>
<td>Scatter plot (Nuage de points)</td>
<td>Vue nationale</td>
</tr>
<tr>
<td>Domaine 3 (Consulting) : Évaluer l'efficacité des politiques d'accès à l'eau croisée avec à la stabilité du pays</td>
<td>Taux de mortalité (mortality rate), part d'accès aux services basiques (% at least basic), population totale (taille des bulles) et filtre Situation politique</td>
<td>Scatter plot (Nuage de points)</td>
<td>Vue nationale</td>
</tr>
</table>
