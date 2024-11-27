Tout les axes d'optimisation et de les méthode misent en place ce trouve dans cette section.

## Initial valgrind schema

![image](./images/opt_mt.png)

## After bounding box valgrind schema

L'ajout du multithreading n'a pas changé grand chose sur la répartition du temps passé sur chaque méthode mais on peut voir les trois thread se construire au début du programme.

![image](./images/opt_mt.png)

## Optimisation engaged and linked time

| Optimisation | BB & MT OFF | MT ON    | BB ON    | BB & MT ON |
| ------------ | ----------- | -------- | -------- | ---------- |
| Triangles    | 1.521s      | 0.793s   | 1.126s   | 0.279s     |
| Sphere       | 1.830s      | 1.133s   | 1.868s   | 0.492s     |
| Galaxy       | 29.759s     | 6.654s   | 35.606s  | 7.850s     |
| Mesh         | 24.540s     | 9.012s   | 9.433 s  | 9.012s     |
| Monkey       | 340.643s    | 87.349s  | 95.453s  | 27.564s    |
| All          | 624.273s    | 194.701s | 200.344s | 56.584s    |

## Conclusion

Il n'est pas nécéssaire d'appliquer le principe de boundingBox sur les sphères et les plans, car cela augmente le temps de rendu. Deplus Nous somme obligé de rejouter une marge d'erreur lors de la création de la box autour des triangle. Cela garantit que la bounding box englobe un peu plus que les points calculés, ce qui peut être utile pour éviter des problèmes d'arrondi ou des erreurs numériques
