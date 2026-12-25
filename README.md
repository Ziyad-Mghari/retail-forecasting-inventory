# Prévision des ventes et optimisation des stocks

**Une meilleure prévision des ventes permet-elle de mieux réapprovisionner un magasin ?** Pour le vérifier, chaque modèle servira à estimer les ventes quotidiennes par produit, puis à déterminer les quantités à commander. À délai de livraison et coûts identiques, le modèle le plus précis sera-t-il aussi celui qui limite le mieux les ruptures et les excédents ?

**État du projet :** préparation des données terminée pour CA_1 · analyse exploratoire en cours.

[Préparation des données](notebooks/01_decouverte_donnees.ipynb) · [Analyse exploratoire](notebooks/02_analyse_exploratoire.ipynb) · [Reproduire la préparation](#reproduire-la-préparation)

## Ce que les données permettent de mesurer

Les données de la compétition [M5 Forecasting – Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data) décrivent les ventes de produits Walmart. Le périmètre initial se limite au magasin californien **CA_1** pour étudier un assortiment complet sur une machine personnelle. Chaque ligne de la table préparée représente **un produit à une date**. La cible `sales` est le nombre d’unités vendues ce jour-là.

| Période observée | Produits | Jours distincts | Unités vendues |
| :--- | ---: | ---: | ---: |
| 29 janvier 2011 – 24 avril 2016 | 3 049 | 1 913 | 7 698 216 |

### Quels zéros conserver ?

![Sur 5 832 737 observations initiales, 1 129 842 précèdent le premier prix. Les 4 702 895 observations retenues comprennent 2 600 038 journées sans vente et 2 102 857 avec vente.](docs/figures/perimetre_ca_1.png)

La jointure avec les prix hebdomadaires laisse **19,37 %** des lignes sans prix. Pour chaque produit, ces lignes précèdent toutes son premier prix observé et aucune ne contient de vente positive. Le premier prix sert donc de repère pour le début de l’historique étudié. Il ne prouve pas la date exacte de mise en rayon.

Après filtrage, **55,29 % des observations retenues correspondent encore à zéro vente**. La moyenne sur les 4 702 895 couples produit–jour est de **1,64 unité**. Si l’on supprimait aussi les zéros avec prix, on obtiendrait **3,66 unités** : ce serait la moyenne des seuls jours où le produit se vend. Pour préparer les commandes, les jours sans vente comptent aussi.

> **Limite pour la gestion des stocks.** Les trois fichiers utilisés ne donnent pas les stocks disponibles. Un zéro peut correspondre à une absence de demande ou à une indisponibilité. Les ruptures et les coûts seront donc des résultats de simulation sous hypothèses explicites.

## De trois fichiers à une table quotidienne

| Fichier source | Contenu et utilisation |
| :--- | :--- |
| `sales_train_validation.csv` | Quantités quotidiennes. Filtrage sur CA_1, puis transformation des colonnes `d_1` à `d_1913` en lignes. |
| `calendar.csv` | Correspondance entre jour, date et semaine M5. Ajout du jour de semaine, du mois, de l’année, des événements et de l’indicateur SNAP de Californie. |
| `sell_prices.csv` | Prix hebdomadaire joint sur `store_id`, `item_id` et `wm_yr_wk`. |

Le [notebook 01](notebooks/01_decouverte_donnees.ipynb) vérifie les identifiants, les quantités entières et non négatives, l’unicité des clés et la continuité des dates par produit. Les jointures conservent le nombre de lignes et le volume vendu. Le calendrier contient **154 jours avec événement**, **548 jours de week-end** et **630 jours SNAP** sur la période de vente. Ces catégories peuvent se recouper.

## Reproduire la préparation

Environnement utilisé : Python 3.13.14, VS Code avec les extensions Python et Jupyter. Les versions des dépendances directes sont indiquées dans [requirements.txt](requirements.txt).

**1. Créer un environnement isolé** depuis une nouvelle copie du dépôt. Sous Windows avec Git Bash :

```bash
git clone https://github.com/Ziyad-Mghari/retail-forecasting-inventory.git
cd retail-forecasting-inventory
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
```

Sous macOS ou Linux, utiliser `python3.13 -m venv .venv` puis `source .venv/bin/activate` pour la création et l’activation.

**2. Récupérer les données.** Télécharger les trois fichiers du tableau depuis [Kaggle – M5](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data), les décompresser et les placer directement dans `data/raw/`. Utiliser la version **validation** des ventes pour retrouver les chiffres ci-dessus.

**3. Exécuter les notebooks.** Ouvrir le dossier du dépôt dans VS Code, sélectionner le noyau `.venv` puis lancer **Run All** dans le [notebook 01](notebooks/01_decouverte_donnees.ipynb). Le fichier généré localement est `data/processed/sales_CA_1.parquet`. Le [notebook 02](notebooks/02_analyse_exploratoire.ipynb) charge ce fichier sans dépendre des variables du premier noyau.

**Contrôle attendu :** après relecture du Parquet, la table doit être identique à celle préparée en mémoire, avec **4 702 895 lignes et 20 colonnes**. L’export de référence occupe 18,30 Mio avec la compression Snappy. Les données brutes et le Parquet restent en local.

## Protocole prévu

1. **Exploration.** Réserver une période de test chronologique avant d’étudier la saisonnalité et la fréquence des ventes nulles sur l’historique d’entraînement.
2. **Prévision.** Comparer une référence saisonnière hebdomadaire, une régression régularisée et un modèle de gradient boosting sur des fenêtres chronologiques successives. À chaque date de prévision, n’utiliser que les informations disponibles à cette date, notamment pour les prix.
3. **Analyse des erreurs.** Mesurer les écarts par produit et par catégorie, puis comparer les modèles avec et sans variables calendaires sur les mêmes périodes.
4. **Réapprovisionnement.** Simuler les commandes à délai de livraison et coûts fixés. Comparer les ventes perdues, le stock moyen, le stock restant en fin de période et le coût total.
5. **Application Streamlit.** Permettre de choisir un produit et de comparer les prévisions ainsi que les conséquences des politiques de commande.

---

Ziyad M’GHARI · M1 Mathématiques et apprentissages statistiques · Université Paris-Saclay
