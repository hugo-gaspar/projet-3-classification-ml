# Projet 3 — Classification du statut d’activité (INSEE, 2024)

## 🎯 Objectif
Ce projet vise à prédire le **statut d’activité** d’un individu  
(*Inactif / Chômeur / En emploi*) à partir de caractéristiques
sociodémographiques simples, en utilisant les micro-données
de l’Enquête Emploi 2024 (INSEE).

---

## 🧩 Données
- Source : Enquête Emploi (INSEE), micro-données 2024
- Format : Parquet
- Taille : ~350 000 observations, 80+ variables

⚠️ Les données ne sont **pas incluses** dans ce dépôt pour des raisons
de volume et de conditions de diffusion.

Pour exécuter le notebook localement, le fichier doit être placé dans :
```
data/FD_EEC_2024.parquet
```

---

## 🛠️ Méthodologie
- Sélection de variables explicatives simples :
  - Âge (`AGE6`)
  - Sexe (`SEXE`)
  - Diplôme (`DIP7`)
  - Trimestre (`TRIM`)
- Modèle : **régression logistique multinomiale**
- Standardisation des variables
- Correction du déséquilibre des classes (`class_weight="balanced"`)

---

## 📊 Résultats
- Accuracy globale : ~56 %
- Bonne reconnaissance du statut *emploi*
- Difficultés plus marquées pour la classe *chômeur*, minoritaire

Les résultats sont interprétés à partir :
- du **classification report**
- de la **matrice de confusion**

---

## 🚀 Exécution
1. Installer les dépendances :
```bash
pip install -r requirements.txt
```
2. Ouvrir le Notebook
```
03_ml_statut_activite.ipynb
```
