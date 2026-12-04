# 🎬 Grand Angle — Le ciné à la carte

Réponse du **Groupe 3** à l'appel à projets du CNC : un cinéma de **6 salles** au cœur du **3e arrondissement de Paris**, où chaque salle correspond à **une émotion** (rire, frissonner, s'émouvoir, s'évader, réfléchir, vibrer). Le catalogue réunit de grands films de toutes les époques, et une **application de recommandation** aide chaque spectateur à choisir sa séance.

**Équipe :** Mariame, Hélène, Benjamin P., Benjamin F.
**Soutenance :** vendredi 4 décembre 2026
**Application en ligne :** _[lien Streamlit Community Cloud]_
**Tableau de bord :** _[lien de partage Power BI ou fichier .pbix]_

---

## 📁 Structure du dépôt

```
Projet-2-CNC/
├── .streamlit/
│   └── config.toml            # Thème sombre de l'application (identique sur Windows et Mac)
├── app/
│   ├── app.py                 # Application Streamlit (version finale)
│   └── assets/
│       └── logo_grand_angle.png
├── catalogue/
│   └── films.csv              # Catalogue final : 3 323 films (partagé, utilisé par l'app et le dashboard)
├── data/                      # Données brutes locales (NON versionnées, voir .gitignore)
├── notebooks/
│   ├── 01_preparation_donnees.ipynb   # Des fichiers bruts IMDb et TMDB au catalogue (filtres, titres FR, distribution, émotions)
│   └── 02_recommandation.ipynb        # Le modèle de recommandation : colonnes, préparation, NearestNeighbors, tests
├── .env                       # Clé d'API TMDB personnelle (NON versionnée, voir .gitignore)
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation et lancement

```bash
git clone https://github.com/Ben-DataHub/Projet-2-CNC.git
cd Projet-2-CNC
python -m venv .venv
```
Activer l'environnement :
- Windows (Git Bash) : `source .venv/Scripts/activate`
- Windows (PowerShell) : `.venv\Scripts\Activate.ps1`
- Mac / Linux : `source .venv/bin/activate`

```bash
pip install -r requirements.txt
streamlit run app/app.py
```
L'application s'ouvre sur http://localhost:8501. Le catalogue final est déjà dans le dépôt : **pas besoin de relancer les notebooks** pour utiliser l'application.

> Le notebook 01 relit IMDb en ligne : relancé aujourd'hui, il peut donner quelques films de différence (IMDb est mis à jour chaque jour). Il enregistre donc son résultat dans `data/films_regenere.csv` et n'écrase pas le catalogue officiel.

> **Catalogue modifié mais application inchangée ?** Streamlit garde les données en cache. Videz-le : menu ⋮ → *Clear cache* (en local), ou *Manage app* → *Reboot app* (en ligne).

### Relancer le complément API TMDB (facultatif)
La section 10 du notebook 01 interroge l'API TMDB. Elle nécessite une clé personnelle (gratuite, sur themoviedb.org → Paramètres → API → **Clé d'API**, pas le jeton d'accès en lecture) :
1. créer à la racine du projet un fichier `.env` contenant une seule ligne : `TMDB_API_KEY=votre_cle` ;
2. vérifier que `.env` figure dans `.gitignore` : **la clé ne doit jamais être publiée sur GitHub** ;
3. installer la bibliothèque qui lit ce fichier : `pip install python-dotenv`.

---

## 🗂️ Données sources

| Source | Fichiers | Usage |
|---|---|---|
| **IMDb** | `title.basics`, `title.ratings`, `title.akas`, `title.principals`, `name.basics` | Lus en ligne depuis [datasets.imdbws.com](https://datasets.imdbws.com/), jamais téléchargés |
| **TMDB** | `TMDB_movie_dataset_v11.csv` (fourni par la formation, à placer dans `data/`) | Langue, pays, résumé, affiche |
| **API TMDB** | Route `/find/{tconst}` (identifiant IMDb) | Affiche, résumé et langue des films récents absents du fichier TMDB |

**Date de référence des données IMDb : 19/11/2026.** IMDb se met à jour chaque jour : le catalogue est figé à cette date. Complément API TMDB effectué le 02/12/2026.

---

## 🧹 Du fichier brut au catalogue

### Entonnoir de filtrage

| Étape | Règle | Films restants |
|---|---|---|
| Point de départ | Titres IMDb notés (`basics` × `ratings`) | 1 734 008 |
| Type | `titleType == "movie"` : longs métrages | 352 019 |
| Notoriété | `numVotes >= 5 000` : une note fiable | 19 291 |
| Qualité | `averageRating >= 7.5` | 3 323 |
| Tout public | `isAdult == 0` | **3 323** |

Pas de filtre d'année ni de durée : le catalogue couvre toutes les époques (de 1916 à 2026).

### Enrichissements
- **Titres français** : `title.akas` filtré sur `region == "FR"` (et non `language == "fr"`, qui renvoie surtout des titres québécois). **2 705 films (≈ 81 %)** ont un titre France ; les autres gardent leur titre international.
- **TMDB** : jointure `tconst` = `imdb_id` en `left join` (aucun film perdu). Pour un film en double dans TMDB, on garde la ligne avec le plus de votes.
- **API TMDB (films récents)** : le fichier TMDB fourni s'arrête avant 2024. **143 films** n'avaient ni affiche, ni résumé, ni langue. Ils ont été complétés via l'API TMDB, en interrogeant chaque film par son identifiant IMDb (`tconst`) : un rapprochement par clé, sans risque d'homonymie. **140 affiches récupérées sur 143.** Seules les valeurs manquantes sont remplies : pas de nouvelle colonne, mêmes formats (CSV lu en texte), le tableau de bord n'est pas impacté. Une copie du catalogue d'avant l'API est gardée dans `data/films_avant_api.csv`.
- **Films français** : la France figure parmi les pays de production → **397 films (11,9 %)**. Limite : les coproductions comptent.
- **Distribution** : les 3 premiers acteurs ou actrices au générique, et le ou les réalisateurs (`title.principals` + `name.basics`).
- **Émotions** : chaque émotion regroupe des genres IMDb (ex. *rire* = Comedy, Animation, Family). Drama représente 71 % du catalogue : il ne compte pour *s'émouvoir* que s'il est le **seul** genre du film (318 films). Chaque film a au moins une émotion.

### Contrôles qualité
- Lecture : séparateur tabulation, `\N` converti en valeur manquante, types corrigés (`to_numeric`, puis `Int64`).
- 0 valeur manquante sur l'année et la durée, 0 doublon sur `tconst`.
- Valeurs cohérentes : notes de 7,5 à 9,8, de 5 000 à 3,3 M de votes, durées de 45 à 566 min.

### Note pondérée (classement des films)
Pour éviter qu'un film très bien noté par peu de votants passe devant les grands classiques, les rangées sont classées avec la **formule du Top 250 d'IMDb** :

`score = v / (v + m) × R + m / (v + m) × C`

avec R la note du film, v son nombre de votes, C la note moyenne du catalogue et m la médiane du nombre de votes.

---

## 🎯 La recommandation

**Le problème :** le cinéma n'a pas encore de clients, donc pas d'historique de goûts (démarrage à froid). On recommande à partir des **caractéristiques des films**.

**L'outil :** `NearestNeighbors` (scikit-learn), apprentissage **non supervisé** : il n'y a rien à prédire, on cherche « qui ressemble à qui ».

### Colonnes utilisées

| Colonne | Préparation | Pourquoi |
|---|---|---|
| `genres` | `str.get_dummies(sep=",")` : 23 colonnes de 0/1 | La nature du film |
| `original_language` | `pd.get_dummies` : une colonne par langue | La sensibilité culturelle |
| `annee_sortie` | `StandardScaler` | L'époque |
| `duree_min` | `StandardScaler` | Le format |

Année et durée sont faiblement corrélées (0,18) : pas de redondance.

### Colonnes écartées
- **note et votes** : ils mesurent la qualité, pas la ressemblance ;
- **émotions** : déjà déduites des genres (elles les compteraient deux fois) ;
- **pays de production et `film_francais`** : redondants avec la langue ;
- **réalisateurs et acteurs** : trop de valeurs uniques (une colonne par personne : malédiction de la dimension).

**Langue des films récents.** Avant le complément API, 98 films sans données TMDB avaient la langue `inconnue`, ce qui les rapprochait artificiellement (une colonne `langue_inconnue` commune). L'API a remplacé cette valeur par la vraie langue originale pour les films trouvés : le biais est quasiment supprimé.

### Dans l'application
1. Le spectateur choisit une **émotion** (sa salle), et une 2e en option ;
2. il choisit **un film qu'il a aimé** (dans tout le catalogue) ;
3. le modèle cherche ses **300 plus proches voisins** (distance euclidienne) ;
4. on garde ceux qui passent les filtres (émotion(s), années, note, genres, réalisateurs, acteurs, pays) et qui ont une affiche (seuls 3 films en sont encore privés ; ils restent trouvables par la recherche) ;
5. on affiche les **6 plus proches**. Le bouton **« Autres suggestions »** tire 6 films au hasard parmi les 20 plus proches (tirage reproductible : il ne change qu'au clic).

Un encadré **« Pourquoi ces recommandations ? »** explique la méthode au spectateur directement dans l'application.

---

## ⚠️ Limites et pistes d'amélioration

| Limite | Piste |
|---|---|
| Le modèle ne sait pas **de quoi parle** un film | Comparer les résumés (TF-IDF + distance cosinus) |
| Le genre n'est qu'une **approximation de l'émotion** (l'animation n'est pas toujours drôle) | Affiner le dictionnaire, ou analyser les résumés |
| Base TMDB **antérieure à 2024** : 143 films récents sans affiche ni résumé | ✅ **Résolu** via l'API TMDB : 140 / 143. Les 3 restants n'ont pas encore d'affiche, même sur TMDB |
| L'API `/find` ne renvoie **pas les pays** : les 140 films complétés n'ont pas de pays de production, donc une coproduction française récente n'est pas repérée | Appeler la route `/movie/{id}` de l'API pour récupérer les pays |
| Affiches et résumés en **anglais** | API TMDB avec `language=fr-FR` |
| Le seuil de 5 000 votes **défavorise les films anciens** | Un seuil de votes adapté à l'époque |
| Réalisateurs et acteurs absents du calcul | Ne garder que les personnes présentes dans plusieurs films |
| Le cinéma ne sait pas **ce que cherche son public** | Enregistrer les films recherchés (titre + date, aucune donnée personnelle) dans une base, les analyser dans Power BI par genre et décennie, et programmer des cycles (ex. « horreur des années 80 ») |

---

## 🛠️ Outils

Python · pandas · scikit-learn · requests (API TMDB) · Streamlit · Power BI · Git / GitHub
