Ce document décrit la convention de nommage utilisée dans le projet.

Le code est écrit en anglais pour faciliter la compréhension.

## Documentation du code 
### En-tête des fichiers
/**
 * Date de création : 13.05.2021
 * Groupe : AMT-D-Flip-Flop
 * Description :
 * Remarques :
 */

### En-tête des fonctions
La documentation se fait selon la norme javadoc

## Classes et interfaces
* Doivent être un nom(noun) ou adjectif pour les interfaces, avec la première lettre en majuscule.
* N’utilisent pas d'acronyme ou d’abréviation.

```
class Product { }
```
```
interface Seriazable {}
```

## Methodes
* Doivent être des verbes en "Camel Case" avec la première lettre minuscule et la première lettre de chaque mot interne en majuscule.

```
public static void main(String [] args)  {}
```
```
private String getName()  {}
```

## Variables
* Doivent être cours et commencer par une lettre minuscule ou un underscore (_) et la première lettre de chaque mot interne en majuscule.
* Son nom doit décrire ce qu'elle représente
* Les noms de variables temporaire (boucles) sont **i, j, k, m, n**

```
int numberInStock;
```
```
double productPrice;
```

## Constantes
* En majuscule avec chaque mot séparé par un underscore (_)

```
const String APP_NAME = "APP";
```
