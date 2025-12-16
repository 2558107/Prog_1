FEUILLE DE NOTES – PROGRAMMATION 1 (PYTHON)

===========================
0. VARIABLES ET CONSTANTES
===========================

Variable
Une variable sert à stocker une valeur qui peut changer pendant l’exécution du programme.

Exemple :

```
age = 18
age = age + 1
print(age)
```

Sortie : 19

Bonne pratique :

* nom clair et descriptif
* lettres minuscules avec _ (snake_case)

---

Constante
Une constante est une valeur qui ne devrait PAS changer.
En Python, on utilise des MAJUSCULES par convention.

Exemple :

```
TAUX_TAXE = 0.15
prix = 100
print(prix * TAUX_TAXE)
```

Sortie : 15.0

==================================================

1. TYPES DE DONNÉES
   ===============================================

int
Nombre entier.
Exemple :

```
x = 5
```

float
Nombre décimal.

```
y = 3.14
```

bool
Valeur logique : True ou False.

```
vrai = True
```

tuple
Collection ordonnée et IMMUTABLE.

```
t = (1, 2, 3)
```

=========================================
2. FONCTIONS NATIVES 
=========================================

capitalize()
Met la première lettre en majuscule.

```
"python".capitalize()
```

Sortie : Python

lower() / upper()
Change la casse.

```
"PyThOn".lower()
```

Sortie : python

```
"python".upper()
```

Sortie : PYTHON

count()
Compte les occurrences.

```
"banana".count("a")
```

Sortie : 3

isdigit()
Vérifie si la chaîne contient seulement des chiffres.

```
"123".isdigit()
```

Sortie : True

replace()
Remplace une partie du texte.

```
"chat noir".replace("noir", "blanc")
```

Sortie : chat blanc

len()
Retourne la longueur.

```
len("Python")
```

Sortie : 6

round()
Arrondit un nombre.

```
round(3.14159, 2)
```

Sortie : 3.14

random()
Nombre aléatoire entre 0 et 1.

```
import random
random.random()
```

Sortie : nombre aléatoire

randint()
Nombre aléatoire entier.

```
from random import randint
randint(1, 6)
```

Sortie : nombre entre 1 et 6

choice()
Choisit un élément au hasard.

```
from random import choice
choice(["A", "B", "C"])
```

Sortie : A ou B ou C

reverse (liste)
Inverse une liste.

```
l = [1, 2, 3]
l.reverse()
print(l)
```

Sortie : [3, 2, 1]

==================================================
3. STRUCTURES ET LOGIQUE
=================================================

if / elif / else
Permet de choisir un comportement selon plusieurs cas.

Exemple (validation de note) :

```
note = int(input("Note : "))

if note >= 60:
    resultat = "Réussi"
elif note >= 50:
    resultat = "Reprise"
else:
    resultat = "Échec"

print(resultat)
```

Sortie possible (si note = 72) : Réussi

---

f-strings et string slicing
Les f-strings servent à afficher clairement des résultats.
Le slicing permet d’extraire une partie d’une chaîne.

Exemple (traitement d’un code) :

```
code = "ABC12345"
prefixe = code[0:3]
numero = code[3:]

print(f"Préfixe : {prefixe}, Numéro : {numero}")
```

Sortie : Préfixe : ABC, Numéro : 12345

---

for
Utilisé quand le nombre de répétitions est connu.

Exemple (somme de valeurs) :

```
nombres = [2, 4, 6, 8]
somme = 0

for n in nombres:
    somme += n

print(somme)
```

Sortie : 20

---

while True
Utilisé pour la validation des entrées utilisateur.

Exemple (validation d’un nombre positif) :

```
while True:
    x = int(input("Entrez un nombre positif : "))
    if x > 0:
        break
    print("Invalide")

print(f"Nombre accepté : {x}")
```

Sortie possible : Nombre accepté : 5

---

and / or / not
Permettent de combiner des conditions.

Exemple (validation multiple) :

```
age = 20
permis = True

if age >= 18 and permis:
    print("Autorisé à conduire")
else:
    print("Non autorisé")
```

Sortie : Autorisé à conduire

---

def (fonctions)
Permet de regrouper une logique réutilisable.

Exemple (fonction avec traitement) :

```
def moyenne(a, b, c):
    return (a + b + c) / 3

resultat = moyenne(70, 80, 90)
print(round(resultat, 2))
```

Sortie : 80.0


