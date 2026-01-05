# EXAMEN 2

## Consignes

1.  Vos solutions doivent être rédigées dans le fichier R Markdown (Rmd) appelé exam-02.Rmd. Ce fichier doit inclure votre code et votre rédaction pour chaque question. Votre “soumission” sera ce qui se trouve dans votre dépôt d’examen à la date limite. Commitez et poussez les fichiers Rmd et md produits.

2.  Cet examen est à livre ouvert, internet ouvert, autres personnes fermées. Vous pouvez utiliser toutes les ressources en ligne ou basées sur des livres que vous souhaitez, mais vous devez inclure des références pour tout code que vous utilisez (directement ou indirectement). Vous ne pouvez pas consulter quelqu’un d’autre à propos de cet examen à part les encadrants du cours. Vous ne pouvez pas poser de questions directes sur internet. Vous pouvez guider vos camarades vers les bonnes ressources, mais ne pas leur donner de réponses directes.

3.  Vous avez jusqu’au **15.01.2026** pour compléter cet examen et le rendre via Github - les travaux en retard seront pénalisés. Les difficultés techniques ne sont pas une excuse pour les travaux en retard - n'attendez pas la dernière minute pour knitt / commit / push.

4.  Chaque question nécessite une (brève) narration ainsi qu’une (brève) description de votre approche. Vous pouvez utiliser des commentaires dans votre code, mais ne comptez pas exclusivement sur ceux-ci. Nous devrions pouvoir supprimer tout le code dans votre document et toujours pouvoir lire et comprendre vos réponses. Utilisez le texte entre les blocs de code pour cela.

5.  Même si la réponse semble évidente à partir de la sortie R, assurez-vous de l’énoncer également dans votre narration. Par exemple, si la question demande ce que fait 2 + 2, et que vous avez ce qui suit dans votre document, vous devriez également avoir une phrase qui dit “2 + 2 fait 4.”

``` r
2 + 2
# 4
```


## Déclaration d’intégrité académique

*JE, [VOTRE NOM], déclare que l'ensemble du travail produit est le mien et qu'il n'a pas été produit par une autre personne ou un logiciel.*

**Note sur la réutilisation de code:** Je suis bien conscient qu'un grand volume de code est disponible sur le web pour résoudre un certain nombre de problèmes. Pour cet examen, vous êtes autorisé à utiliser toutes les ressources en ligne (par exemple, StackOverflow), mais vous devez citer explicitement l'endroit où vous avez obtenu tout code que vous utilisez directement (ou utilisez comme inspiration). Vous n'êtes pas autorisé à poser une question sur un forum externe, vous ne pouvez utiliser que des réponses à des questions qui ont déjà été posées. Tout code recyclé qui est découvert et n'est pas explicitement cité sera traité comme du plagiat. Les communications avec des camarades de classe doit se limiter à résoudre des problèmes élémentaires: il n'est pas autoriser de reprendre le travail d'un camarade. L'utilisation d'IA générative est autorisée mais les prompts et l'IA utilisée doivent être mentionnés.

## Obtenir de l’aide
Vous pouvez poser des simples questions à vos camarades de classe, mais vous ne pouvez pas partager de code. Vous ne pouvez pas poser de questions sur Internet. Si vous avez des questions sur l’examen, vous pouvez également les poser au personnel encadrant.

## Évaluation
Le total des points pour les questions s’élève à 100 points.

## Logistique
Répondez aux questions dans le document appelé exam-02.Rmd. Ajoutez votre code et vos réponses dans les espaces sous chaque question. Ajoutez des blocs de code au besoin. Utilisez autant de lignes que nécessaire, mais gardez vos réponses concises. Avant de terminer, assurez-vous de supprimer le code non nécessaire et de relire vos réponses une fois de plus. Assurez vous de ce qui est présent sur votre repository github avant la date limite. Assurez vous qu'un fichier HTML ou MD est présent dans votre repository.

## Packages
Vous aurez besoin des packages `tidyverse`, `lubridate` et `tidymodels`. Si ce n'est pas déjà fait, installez-les avant de les charger.

# Exercice 1 - Regression (100 points)

## Les données
Pour cet exercice, nous utiliserons les données d'utilisation des vélos en libre circulation à Washington, D.C. pour 2011 et 2012, avec les données de météo correspondantes. Les données sont disponibles dans les fichiers `data/bikeshare_count.csv` et `data/weather.csv`.

Les colonnes du jeu de données sont les suivantes:

  - `dteday`: Date
  - `casual`: Nombre d'utilisateurs casuels
  - `registered`: Nombre d'utilisateurs enregistrés (abonnement annuel)

  - `weathersit`: Météo
    - 1: Temps clair, peu de nuages, partiellement couvert
    - 2: Brouillard et nuageux, brouillard et partiellement nuageux, brouillard
    - 3: Faible neige, faible pluie et orage, faible pluie et nuageux
    - 4: Grosse pluie, grèle, tempête, neige et brouillard
  - `temp`: Température normalisée en degrés Celsius ($t_{min} = -8$ et $t_{max} = +39$)
  - `atemp`: Température ressentie normalisée en degrés Celsius ($t_{min} = -16$ et $t_{max} = +50$)
  - `hum`: Humidité normalisée (avec comme valeur maximale 100)
  - `windspeed`: Vitesse du vent normalisée en km/h (avec comme valeur maximale 67)


## Questions

### Préparation des données

1.  **Question 1 (5 points)** - Chargez les données et fusionnez les deux jeux de données en utilisant la variable `dteday` comme clé de jointure. Affichez les premières lignes du jeu de données fusionné.

2.  **Question 2 (5 points)** - Utilisez le package `lubridate` pour transformer la variable `dteday` en une variable de type `date`.

3.  **Question 3 (5 points)** - Calculez les valeurs absolues pour les variables `temp`, `atemp`, `hum` et `windspeed`, en utilisant les valeurs normalisées et leurs valeurs minimales et maximales. Recodez la variable `weathersit` en `factor` avec les niveaux suivants: 1 - "Temps clair", 2 - "Brouillard", 3 - "Légères précipitations", et 4 - "Fortes précipitations".

4.  **Question 4 (5 points)** - Créez une nouvelle variable `count` qui correspond au nombre total de locations de vélos (la somme des variables `casual` et `registered`).

5.  **Question 5 (10 points)** - Considérez le graphique ci-dessous. Indiquez pour chaque principe de visualisation s'il est respecté ou non. Recréez cette visualisation en la corrigeant.

![](figs/rentals.png)


## Modélisation

6.  **Question 6 (5 points)** - Commencez par séparer les données en un ensemble d'entraînement et un ensemble de test. Utilisez 80% des données pour l'entraînement et 20% pour le test. Séparez le jeu d'entrainement en 5 plis de validation croisée.

### Modèle simple

7.  **Question 7 (10 points)** - Créez un modèle linéaire prédisant le nombre total de locations de vélos à partir de la température quotidienne. Interprétez la pente et l'ordonnée à l'origine, et déterminez et interprétez le $R^2$ (utilisez les données d'entrainement en validation croisée).

8.  **Question 8 (10 points)** - Créez un autre modèle linéaire prédisant le nombre total de locations de vélos à partir de la température ressentie quotidienne. Interprétez la pente et l'ordonnée à l'origine, et déterminez et interprétez le $R^2$ (utilisez les données d'entrainement en validation croisée). Comparez les deux modèles.

### Feature engineering et modèle multiple

9. **Question 9 (15 points)** - Créez une recette dans laquelle :

- Créez une variable `saison`  qui indique si la journée considérée est au `"Printemps"`, `"Été"`, `"Automne"` ou `"Hivers"`.
- Créez une variable `month` qui indique le mois de l'année.
- Créez une variable `weekend` qui indique si le jour tombe une fin de semaine ou non. Pour cela, vous pouvez déterminez le jour de la semaine à l'aide des fonctions du package `lubridate`.
- Déterminez les jours fériés à l'aide de `step_holiday()`.
- Conservez les variables suivantes : saison, mois de l'année, jour de fin de semaine ou non, jour de vacances, météo (`weathersit`), les valeurs absolues de la température, de la température ressentie, de l'humidité et de la vitesse du vent. Pour cela, supprimez les variables inutiles.
- Transformez les prédicteurs catégoriels en *dummy variables*.

10. **Question 10 (10 points)** - Créez un modèle prédisant le nombre total de locations de vélos en utilisant la recette précédente. Interprétez le $R^2$ ajusté du modèle (utilisez les données d'entrainement en validation croisée). 


11. **Question 11 (10 points)** - Quel est le meilleur des 3 modèles ? Testez sa performance sur les données de test. Représentez, pour les données de test, les valeurs prédites par le modèle en fonction des valeurs observées.

12. **Question 12 (10 points)** - À l'aide d'un test d'hypothèse, déterminez s'il y a une différence significative dans le nombre moyen de locations de vélos entre les jours de semaine et les jours de fin de semaine. Utilisez un test t pour comparer les deux groupes avec un niveau de signification de 5%.
