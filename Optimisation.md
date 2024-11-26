Tout les axes d'optimisation et de les méthode misent en place ce trouve dans cette section.

## Initial valgrind schema

![image](./images/initial.png)

## Optimisation 1

Suppression de la fonction junk

![image](./images/opt1.png)

## Optimisation 2

Utilisation de lengthSquared

![image](./images/opt2.png)

## Optimisation 3

Optimisation de l'intersection d'une sphere

![image](./images/opt3.png)

## Optimisation 4

Optimisation du normalize

![image](./images/opt4.png)

## Optimisation engaged and linked time

### Sphere

| Optimisation                                | Avant  | Après  |
| ------------------------------------------- | ------ | ------ |
| Suppression de la fonction junk             | 4.223s | 1.874s |
| Utilisation de lengthSquared                | 1.890s | 1.770s |
| Optimisation de l'intersection d'une sphere | 1.800s | 1.534s |
| Optimisation du normalize                   | 1.545s | 1.781s |

### Galaxy

| Optimisation                                | Avant   | Après   |
| ------------------------------------------- | ------- | ------- |
| Suppression de la fonction junk             | 36.240s | 33.340s |
| Utilisation de lengthSquared                | 33.133s | 31.356s |
| Optimisation de l'intersection d'une sphere | 31.580s | 29.588s |
| Optimisation du normalize                   | 29.602s | 29.609s |
