Ce projet contient deux exercices d’algorithmique sur les tableaux et les vecteurs.
L’objectif est de pratiquer la manipulation des tableaux, les boucles et le passage de paramètres dans les procédures.
Problème 1 : Somme des éléments distincts
📘 Description

On dispose de deux ensembles (ou tableaux) d’éléments.
On doit calculer la somme de tous les éléments distincts des deux ensembles.

Un élément est distinct s’il apparaît dans un seul des deux tableaux.

💡 Exemple
Ensemble 1 : [3, 1, 7, 9]
Ensemble 2 : [2, 4, 1, 9, 3]
Résultat attendu : 13
(les éléments distincts sont 7, 2 et 4)

🔧 Étapes de l’algorithme

Initialiser somme ← 0.

Parcourir le premier tableau :

Si un élément n’est pas présent dans le deuxième tableau → l’ajouter à somme.

Parcourir le deuxième tableau :

Si un élément n’est pas présent dans le premier tableau → l’ajouter à somme.

Afficher la somme finale.

🔹 Problème 2 : Produit scalaire et orthogonalité
📘 Description

On écrit une procédure dot_product qui calcule le produit scalaire de deux vecteurs réels.
Ensuite, on détermine si deux vecteurs sont orthogonaux (leur produit scalaire = 0).

⚙️ Étapes

Créer la procédure dot_product(var ps, v1, v2) :

ps ← 0

Pour chaque position i, faire ps ← ps + v1[i] * v2[i]

Dans le programme principal :

Lire les deux vecteurs

Appeler la procédure dot_product

Si ps = 0 → afficher “Les vecteurs sont orthogonaux”

Sinon → afficher “Les vecteurs ne sont pas orthogonaux”

📈 Exemple
v1 = [1, 2, -3]
v2 = [3, -1, 1]
dot_product = (1×3) + (2×-1) + (-3×1) = -2
→ Les vecteurs ne sont pas orthogonaux

✍️ Auteur

Nom : Ghada Khmissy
Classe : (à compléter)
Date : (à compléter)
