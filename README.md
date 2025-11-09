Bibliothèque de Géométrie 2D

Description
Bibliothèque C++ pour manipuler des points et des vecteurs 2D.

Fonctions
Point2f
- MakeP2f(float x, float y) : Crée un point à partir de ses coordonnées x et y
- MakeNullPoint() : Crée un point nul (origine, coordonnées (0, 0))
- Translate(const Point2f& p, float dx, float dy) : Translate un point p de dx et dy
- Translate(const Point2f& p, const Vector2f& v) : Translate un point p en utilisant un vecteur v
- Scale(const Point2f& p, float sx, float sy) : Met à l'échelle un point p en utilisant des facteurs sx et sy
- Scale(const Point2f& p, const Vector2f& s) : Met à l'échelle un point p en utilisant un vecteur s
- Rotate(const Point2f& p, float angleDegree) : Fait pivoter un point p d'un angle en degrés

Vector2f
- MakeV2f(float x, float y) : Crée un vecteur à partir de ses coordonnées x et y
- MakeNullVector() : Crée un vecteur nul (origine, coordonnées (0, 0))
- MakeV2f(const Point2f& a, const Point2f& b) : Crée un vecteur à partir de deux points a et b
- Add(const Vector2f& a, const Vector2f& b) : Additionne deux vecteurs a et b
- Scale(const Vector2f& v, float s) : Met à l'échelle un vecteur v en utilisant un facteur s
- Dot(const Vector2f& a, const Vector2f& b) : Calcule le produit scalaire de deux vecteurs a et b
- Length(const Vector2f& v) : Calcule la longueur (magnitude) d'un vecteur v
- Normalize(const Vector2f& v) : Normalise un vecteur v (le rend de longueur 1)

Utilisation
1. Inclure les fichiers d'en-tête (point.h, vector.h)
2. Utiliser les fonctions pour manipuler des points et des vecteurs
3. Compiler avec les fichiers objets (point.o, vector.o)

Exemple
#include "point.h"
#include "vector.h"

int main() {
    Point2f p = MakeP2f(1, 2);
    Vector2f v = MakeV2f(3, 4);
    // ...
    return 0;
}

Ce que j'apprends
- Les structures de données pour les points et les vecteurs 2D
- Les opérations de base sur les points et les vecteurs (translation, mise à l'échelle, rotation, addition, produit scalaire, etc.)
- L'utilisation de ces opérations pour résoudre des problèmes de géométrie 2D
