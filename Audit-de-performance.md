Dans cette partie, nous allons comparer la performance de deux applications, [todolistme.net](http://todolistme.net/) et notre application [todoapp](https://quentin-aslan.github.io/P8/).

## Introduction
Le site [todolistme.net](http://todolistme.net/) étant hébergé nous allons faire de même avec notre application pour ne pas fausser les tests, notre application sera hébergée avec GitHub Page.

Nous allons faire **5 tests de performance sur les deux applications**, nous ferons par la suite la moyenne des 5 tests.

## Résultats des tests
### Tests réalisés avec l'outil _Network_ de Google Chrome
**Todolistme.net :**
|         todolistme.net        | 1      | 2      | 3      | 4      | 5      | TOTAL    |
|:-----------------------------:|--------|--------|--------|--------|--------|----------|
|            Requêtes           | 100    | 99     | 99     | 99     | 99     | 99       |
|           Ressources          | 3.2 mb | 3.2 mb | 3.2 mb | 3.2 mb | 3.2 mb | 3.2 mb   |
| Téléchargement des ressources | 3.95 s | 4.93 s | 3.62 s | 3.04 s | 3.28 s | 3.764 ms |
|       Chargement du DOM       | 727 ms | 1.08 s | 952 ms | 1.06 s | 806 ms | 925 ms   |
|     Chargement de la page     | 1.92 s | 3.82 s | 2.73 s | 2.57 s | 2.24 s | 2.66 s   |

**Notre application :**
|           todoapp             | 1       | 2       | 3       | 4       | 5       | TOTAL    |
|:-----------------------------:|---------|---------|---------|---------|---------|----------|
|            Requêtes           | 13      | 13      | 13      | 13      | 13      | 13       |
|           Ressources          | 59.7 kb | 59.7 kb | 59.7 kb | 59.7 kb | 59.7 kb | 59.7 kb  |
| Téléchargement des ressources | 537 ms  | 383 ms  | 347 ms  | 339 ms  | 416 ms  | 404.4 ms |
|       Chargement du DOM       | 259 ms  | 256 ms  | 226 ms  | 218 ms  | 255 ms  | 242.8 ms |
|     Chargement de la page     | 303 ms  | 304 ms  | 276 ms  | 261 ms  | 297 ms  | 288.2 ms |

### Tests réalisés avec l'outil _Lighthouse_ de Google Chrome
[Audit de notre application](https://quentin-aslan.github.io/P8/audit/quentin-aslan.github_audit.html)

[Audit de todomlistme.net](https://quentin-aslan.github.io/P8/audit/todolistme_audit.html)

## Conclusion
Les résultats ci-dessus nous montre que l’application todolistme.net est beaucoup moins performante que notre application, cela s’explique car plusieurs facteurs la ralentissent :

### Avantage
#### todolistme.net
- Le contenu: Todolistme.net propose d'avantage de fonctionnalités que notre application.
#### TodoApp (Notre application)
- Pas d'images, pas de publicité, DOM simple, application simple mais rapide.

### Désavantage
#### Todolistme.net
- La publicité: en effet cette application affiche de la pub le temps de chargement est donc ralenti.
- Les images: le site utilise de nombreuses images ce qui le pénalise par rapport à notre application.
- Le contenu: Todolistme.net propose davantage de fonctionnalités que notre application et leur IHM est beaucoup plus chargé, le DOM met donc fatalement plus de temps à charger.
- Sources Javascript et CSS non compressées.
#### TodoApp (Notre application)
- Sources Javascript et CSS non compressées.

## Amélioration
- Il faut faire attention à utiliser les bons formats d’image tel que _JPEG_ ou _PNG_ afin d’optimiser le chargement.
- En production il est essentiel de compresser les fichiers sources afin d’optimiser le chargement.

En plus des points évoqués plus haut, nous pourrions utiliser « Web Pack » c’est un gestionnaire de modules qui permettrait de compresser le Javascript et le CSS.