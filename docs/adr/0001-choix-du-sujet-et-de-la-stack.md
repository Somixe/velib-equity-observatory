# ADR 0001 : Choix du sujet et de la stack

- **Date** : 2026-12-03
- **Statut** : accepté

## Contexte
Je veux un projet de data engineering complet, sur des données réelles, pour mon portfolio.

## Décision
- **Sujet** : la qualité de service Vélib' entre Paris et la banlieue (données ouvertes, mises à jour chaque minute, sujet concret).
- **Stack** : Python 3.14 + uv, DuckDB, dbt, Airflow, Docker, GitHub Actions.

## Raisons
- Données temps réel : elles imposent de gérer l'incrémental et l'idempotence.
- Stack 100 % gratuite et locale, alignée avec les offres Data Engineer en France.
- Python 3.14 : compatibilité de dbt Core (≥ 1.12) et d'Airflow (≥ 3.2) vérifiée avant de choisir.

## Conséquences
- Pas de coûts cloud. Une migration vers BigQuery reste possible plus tard.
- À vérifier en phase 4 : l'installation de dbt-duckdb en 3.14.