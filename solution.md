---
title: "3.4 Python - Functions - Helping Statisticians - Part 3 - Solution"
description: "Révise quelques notions de maths et code toi-même des fonctions statistiques en Python : carré, cube, valeur absolue, factorielle, mode, moyenne, minimum et maximum."
show_toc: true
parent: "3.4 Python - Functions - Helping Statisticians - Part 3"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-3-4-python-functions-helping-statisticians-part-3/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

Rappel de la contrainte : pas de fonction toute prête (`abs`, `max`, `min`, `sum`, `sorted`, modules `math` ou `statistics`…), seulement des boucles, des conditions, les structures de base, `len` et les opérations arithmétiques.

## Des fonctions mathématiques à coder

### Carré d'un nombre

> Crée une fonction qui retourne le carré d'un nombre.

```python
def square(number):
    return number ** 2

print(square(9))    # 81
print(square(-3))   # 9
```

### Cube d'un nombre

> Crée une fonction qui retourne le cube d'un nombre.

```python
def cube(number):
    return number ** 3

print(cube(5))    # 125
print(cube(-2))   # -8
```

### Valeur absolue

> Crée une fonction qui retourne la valeur absolue d'un nombre.

```python
def absolute_value(number):
    if number < 0:
        return -number
    return number

print(absolute_value(-78))   # 78
print(absolute_value(12))    # 12
print(absolute_value(0))     # 0
```

Un `return` fait sortir de la fonction : si le nombre est négatif, la dernière ligne n'est jamais atteinte. Le `else` n'est donc pas nécessaire.

### Factorielle d'un nombre

> Crée une fonction qui retourne la factorielle d'un nombre entier positif ou nul.

```python
def factorial(number):
    result = 1
    for i in range(1, number + 1):
        result *= i
    return result

print(factorial(4))   # 24
print(factorial(0))   # 1
```

Par convention, la factorielle de 0 vaut 1 : la boucle ne s'exécute pas et `result` garde sa valeur de départ.

### Mode d'une liste de nombres

> Crée une fonction qui retourne le mode d'une liste de nombres (la valeur qui apparaît le plus souvent). Par exemple, `[68, 99, 65, 44, 77, 44, 44]` → `44`. Si plusieurs valeurs apparaissent le même nombre de fois, retourne celle qui apparaît en premier dans la liste.

```python
def mode(numbers):
    best_value = numbers[0]
    best_count = 0
    for value in numbers:
        count = 0
        for other in numbers:
            if other == value:
                count += 1
        if count > best_count:
            best_value = value
            best_count = count
    return best_value

print(mode([68, 99, 65, 44, 77, 44, 44]))   # 44
print(mode([1, 2, 2, 3, 3, 3]))             # 3
```

Pour chaque valeur, la boucle intérieure compte combien de fois elle apparaît dans la liste. On ne remplace le meilleur candidat que si on trouve **strictement** plus d'apparitions : en cas d'égalité, c'est donc la première valeur rencontrée qui est gardée.

### Moyenne d'une liste de nombres

> Crée une fonction qui retourne la moyenne d'une liste (non vide) de nombres.

```python
def average(numbers):
    total = 0
    for number in numbers:
        total += number
    return total / len(numbers)

print(average([1, 6, 7, 8, 5, 10, 11]))   # 6.857142857142857
print(average([10, 20]))                  # 15.0
```

La moyenne est la somme des valeurs divisée par leur nombre. Avec une liste vide, `len(numbers)` vaudrait 0 et la division provoquerait une erreur.

### Minimum d'une liste de nombres

> Crée une fonction qui retourne le plus petit nombre d'une liste.

```python
def minimum(numbers):
    smallest = numbers[0]
    for number in numbers:
        if number < smallest:
            smallest = number
    return smallest

print(minimum([6, 8, 4, 6, 2, 5]))   # 2
print(minimum([-3, 0, -7, 4]))       # -7
```

On part du premier élément plutôt que de 0 : avec 0 comme valeur de départ, le minimum d'une liste de nombres tous positifs serait faux.

### Maximum d'une liste de nombres

> Crée une fonction qui retourne le plus grand nombre d'une liste.

```python
def maximum(numbers):
    largest = numbers[0]
    for number in numbers:
        if number > largest:
            largest = number
    return largest

print(maximum([6, 8, 4, 6, 2, 5, 10]))   # 10
print(maximum([-3, -1, -7]))             # -1
```

Même principe que pour le minimum : partir de 0 donnerait un résultat faux pour une liste de nombres tous négatifs, comme `[-3, -1, -7]`.

## Question facultative

> Crée une fonction qui retourne les modes d'une liste de nombres lorsque plusieurs valeurs sont les plus fréquentes, dans leur ordre d'apparition. Par exemple, `[68, 68, 68, 99, 65, 44, 77, 44, 44]` → `[68, 44]`.

```python
def multimode(numbers):
    # 1. On cherche le plus grand nombre d'apparitions
    best_count = 0
    for value in numbers:
        count = 0
        for other in numbers:
            if other == value:
                count += 1
        if count > best_count:
            best_count = count

    # 2. On garde chaque valeur qui apparaît best_count fois (une seule fois chacune)
    modes = []
    for value in numbers:
        count = 0
        for other in numbers:
            if other == value:
                count += 1
        if count == best_count and value not in modes:
            modes.append(value)
    return modes

print(multimode([68, 68, 68, 99, 65, 44, 77, 44, 44]))   # [68, 44]
print(multimode([68, 99, 65, 44, 77, 44, 44]))           # [44]
```

On fait deux passages : le premier trouve le nombre d'apparitions maximal, le second garde toutes les valeurs qui atteignent ce maximum. Le test `value not in modes` évite d'ajouter plusieurs fois la même valeur.

**Remarque :** le module `statistics` propose déjà `statistics.mode()` et `statistics.multimode()`, qu'on utiliserait en dehors de cet exercice.
