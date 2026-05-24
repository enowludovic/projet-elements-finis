# Projet — Fondements des méthodes numériques (U4MA306)

**Auteur :** ENOW NKWANYANG Ludovic  
**Sujet :** Sujet 1 — Méthode des éléments finis en dimension 1  
**Date :** Décembre 2025

---

## Description

Ce projet étudie numériquement la solution d'un problème de Poisson 1D par la **méthode des éléments finis** :

$$-u''(x) = \frac{3}{16}x^{-5/4}(7x+1), \quad x \in ]0,1[, \qquad u(0) = u(1) = 0$$

dont la solution exacte est $u(x) = x^{3/4}(1-x)$.

L'objectif est d'analyser la convergence de la solution numérique $u_h$ vers $u$ selon le type de maillage utilisé.

---

## Structure du dépôt

```
projet-elements-finis/
│
├── README.md
│
├── rapport/
│   ├── rapport.pdf                        
│   └── Figures/                          
│        └── approximation_elements_fini
│        └── conv maill_geo_alpha4
│        └── conv_maill_geo_alpha_diff
│        └── fonctions_chapeaux
│        └── graphes_solutions
│        └── norme_energie_maillage_uni1
│
├── notebooks/
│    └── main.ipynb
│
└── requirements.txt
```

---

## Méthode

### Discrétisation
On introduit l'espace des éléments finis $V_h$ (fonctions continues, affines par morceaux, nulles aux bords) et on résout la formulation variationnelle discrète :

$$\text{Trouver } u_h \in V_h \text{ tel que } \int_0^1 u_h'v_h' \, dx = \int_0^1 f v_h \, dx \quad \forall v_h \in V_h$$

Ce problème se ramène à un système linéaire $AX = b$ où $A$ est la matrice de rigidité et $b$ le vecteur des seconds membres.

### Maillages testés
- **Maillage uniforme** : $x_i = i/N$
- **Maillage géométrique** : $x_i = (i/N)^\alpha$, avec $\alpha > 1$ pour concentrer les nœuds près de 0

---

## Résultats principaux

| Maillage | Taux de convergence observé ($\|u - u_h\|_{H^1}^2$) |
|---|---|
| Uniforme ($\alpha = 1$) | $O(h^{1/3})$ |
| Géométrique $\alpha = 2$ | amélioration modérée |
| Géométrique $\alpha = 4$ | $\approx O(h^{7/10})$ |
| $\alpha$ très grand | dégradation (maillage trop déséquilibré) |

La lenteur de convergence sur maillage uniforme s'explique par la singularité de $u''$ en 0 : $u \notin H^2(]0,1[)$, ce qui empêche d'atteindre le taux optimal $O(h)$ prévu par la théorie.

---

## Installation

```bash
git clone https://github.com/<enowludovic>/projet-elements-finis.git
cd projet-elements-finis
pip install -r requirements.txt
```

---

## Utilisation

```bash
# Lancer l'étude complète et générer les figures
python src/main.py

# Ou explorer interactivement
jupyter notebook notebooks/exploration.ipynb
```

---

## Dépendances

```
numpy
matplotlib
jupyter
```

---

## Références

- Cours *Fondements des méthodes numériques*, U4MA306
