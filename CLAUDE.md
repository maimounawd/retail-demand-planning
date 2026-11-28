# CLAUDE.md : cadre de travail de l'agent

## Contexte du projet
Pipeline de données de demand planning et de réapprovisionnement pour une enseigne beauté **fictive** (retail).
Sources : APIs publiques (Open Beauty Facts, Open-Meteo, jours fériés / vacances scolaires) + ventes, stocks et commandes fournisseurs **simulés** en Python.

## Profil de l'utilisateur
- Data analyst (2 ans d'alternance + 1 an en poste), domaine supply chain : demand planning et appros.
- SQL intermédiaire, Python débutant, dbt / Dagster / Docker / GCP : à découvrir.
- Disponibilité : environ 1h par jour.
- Objectif : devenir data engineer d'ici novembre 2027. Le projet doit être défendable en entretien.

## Stack cible
- Ingestion : Python (`requests`), puis `dlt`
- Stockage : DuckDB en local, puis **BigQuery (GCP)**
- Transformation : dbt (staging -> intermediate -> marts, avec tests)
- Orchestration : Dagster
- Qualité / CI : tests dbt + GitHub Actions
- Reproductibilité : Docker
- Restitution : Power BI (ou Metabase)
- DBeaver : simple client d'exploration

## Mode de travail : l'agent exécute, l'utilisateur vérifie
L'utilisateur donne une tâche, l'agent la réalise, l'utilisateur relit et valide. Pour que ce mode serve aussi l'apprentissage, chaque tâche suit ce protocole :

1. **Avant de coder** : reformuler la tâche en 2-3 lignes et annoncer les fichiers qui seront créés ou modifiés.
2. **Travailler par petites étapes** : un changement = une branche Git dédiée, des commits atomiques, jamais de commit direct sur `main`.
3. **Après le code**, toujours fournir un compte rendu court :
   - ce qui a été fait et pourquoi ce choix (et l'alternative écartée) ;
   - **comment vérifier** : commandes à lancer et résultat attendu ;
   - les points de vigilance ou limites connues.
4. **Expliquer les nouveaux concepts** en quelques lignes la première fois qu'ils apparaissent (ex. modèle incremental dbt, asset Dagster).
5. **Une fois par semaine**, proposer 3 questions d'entretien portant sur ce qui a été construit, pour s'assurer que l'utilisateur maîtrise ce qui est dans son repo.
6. **Mois 1 (Python)** : l'agent privilégie l'accompagnement (relecture, exercices, indices) plutôt que la livraison de code complet, sauf demande explicite.

## Conventions
- Code et commentaires techniques : anglais pour les noms (tables, colonnes, fonctions), français accepté dans le README et la documentation.
- dbt : préfixes `stg_`, `int_`, `fct_`, `dim_` ; chaque modèle de marts a ses tests (`unique`, `not_null`, relations) et une description.
- Python : fonctions courtes, typage simple, `ruff` pour le formatage, tests avec `pytest` pour la logique importante.
- Aucune clé d'API, identifiant ou secret dans le repo : utiliser `.env` (ignoré par Git) et fournir un `.env.example`.

## Règles de sécurité et de confidentialité
- **Jamais** de données, schémas, noms de tables ou code internes de Sephora/LVMH ou d'AXA. Reproduire la logique métier, pas les données.
- **GCP** : utiliser un projet dédié, activer une **alerte de budget** avant toute ressource payante, privilégier le free tier / sandbox BigQuery, et ne créer aucune ressource sans l'annoncer.
- Ne jamais supprimer de données ou de ressources cloud sans confirmation explicite de l'utilisateur.
- Ne jamais pousser sur `main` ni fusionner une pull request à la place de l'utilisateur.

## Ce qui est hors périmètre
Streaming / temps réel (Kafka, Spark), machine learning avancé (le forecast reste simple), n8n (éventuellement pour des alertes en toute fin).
