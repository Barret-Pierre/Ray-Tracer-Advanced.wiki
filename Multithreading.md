Tout les axes d'optimisation et de les méthode misent en place ce trouve dans cette section.

## Initial valgrind schema

![image](./images/opt4.png)

## After multithreading valgrind schema

L'ajout du multithreading n'a pas changé grand chose sur la répartition du temps passé sur chaque méthode mais on peut voir les trois thread se construire au début du programme.

![image](./images/opt_mt.png)

## Optimisation engaged and linked time

| Optimisation | MT OFF   | MT ON    |
| ------------ | -------- | -------- |
| Triangles    | 1.521s   | 0.793s   |
| Sphere       | 1.830s   | 1.133s   |
| Galaxy       | 29.759s  | 6.654s   |
| Mesh         | 24.540s  | 9.012s   |
| Monkey       | 340.643s | 87.349s  |
| All          | 624.273s | 194.701s |
