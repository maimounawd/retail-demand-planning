# Retail Demand Planning Pipeline

Projet personnel de data engineering : un pipeline de données de demand planning et de réapprovisionnement pour une enseigne beauté fictive, construit avec une modern data stack.

> Les données sont issues d'APIs publiques et de simulations. Aucune donnée d'entreprise n'est utilisée.

## Objectifs

### Carrière
Être capable, d'ici novembre 2027, de passer des entretiens de data engineer junior et de défendre un projet maîtrisé de bout en bout.

### Compétences visées (par priorité)
1. Python : appels API, manipulation de données, structure de projet, tests simples
2. dbt : couches staging / intermediate / marts, tests, documentation
3. Orchestration avec Dagster
4. Git/GitHub (branches, PR), CI/CD, Docker
5. Cloud : BigQuery (GCP)
6. Travail avec un agent IA : cadrer, relire, valider

### Ce que le projet démontre
- Ingestion automatisée et incrémentale depuis des APIs
- Entrepôt avec couches claires (raw -> staging -> marts)
- Indicateurs métier : taux de rupture, couverture de stock (en jours), précision des prévisions (MAPE, biais), suggestion de point de commande et de quantité de réappro
- Pipeline planifié, testé, reproductible (une commande pour tout lancer), versionné
- Tableau de bord final alimenté par les marts

## Critères de réussite
- [ ] Repo GitHub propre, commits réguliers, README avec schéma d'architecture et choix justifiés
- [ ] Pipeline exécuté automatiquement chaque jour
- [ ] Tests dbt verts en CI (GitHub Actions)
- [ ] Données migrées et exploitées dans BigQuery
- [ ] Dashboard exploitant les marts
- [ ] Je peux expliquer chaque brique et chaque choix sans aide

## Architecture cible

```
APIs publiques + données simulées
        |
   Python / dlt (ingestion)
        |
 DuckDB (local) -> BigQuery (GCP)   [raw]
        |
   dbt : staging -> intermediate -> marts (+ tests)
        |
   Dagster (orchestration)  +  Docker  +  GitHub Actions
        |
   Power BI / Metabase
```

## Sources de données
- Open Beauty Facts : catalogue produits cosmétiques
- Open-Meteo : météo historique et prévisionnelle
- Jours fériés / vacances scolaires (Nager.Date ou data.gouv.fr)
- Ventes, stocks, commandes fournisseurs : générés avec Python (Faker + numpy)

## Planning (environ 1h/jour)
| Mois | Thème |
|---|---|
| 1 | Python et fondations : repo, premiers appels API |
| 2 | Ingestion, données simulées, chargement DuckDB |
| 3 | dbt : staging, intermediate, marts, tests |
| 4 | Orchestration avec Dagster |
| 5 | Qualité, CI/CD, Docker |
| 6 | Migration BigQuery, dashboard, finalisation du README |

Fin visée : environ mai 2027, puis candidatures.

## Hors périmètre
Streaming / temps réel, machine learning avancé, n8n (hors alertes éventuelles).

## Journal de bord
_Une entrée par semaine : ce que j'ai fait, ce que j'ai appris, ce que j'ai dû corriger._

| Semaine | Livrable | Appris / corrigé |
|---|---|---|
| 1 | | |
