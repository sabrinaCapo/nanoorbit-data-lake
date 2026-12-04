# NanoOrbit : un data lake Big Data de bout en bout

Projet réalisé dans le cadre du module **Big Data Frameworks** (EFREI, M1 PEX), novembre 2026.

NanoOrbit exploite 48 nanosatellites en orbite basse et vend des services de données à ses clients. Avec le passage de 24 à 48 satellites, les scripts pandas sur un poste ne suffisent plus : mémoire dépassée, indicateurs contradictoires, télémétrie manquante non mesurée. Ce projet construit un pipeline Big Data qui centralise les données et produit des indicateurs fiables.

## Architecture

Les données traversent trois zones sur **HDFS**, traitées avec **Spark** et stockées en **Parquet** :

| Zone | Contenu |
|------|---------|
| `raw` | Sources telles que livrées (CSV gzip, JSON Lines), jamais modifiées |
| `curated` | Données corrigées, schémas explicites, Parquet partitionné par date, rejets isolés |
| `analytics` | Schéma en étoile (4 dimensions, 3 tables de faits), Parquet partitionné |

La cartographie détaillée (format, codec, partitionnement par zone) est dans [`docs/Cartographie_data_lake.pdf`](docs/Cartographie_data_lake.pdf).

Cluster : HDFS (1 NameNode, 3 DataNodes), Spark (1 master, 2 workers), développement sous JupyterLab, le tout sous Docker.

## Les quatre étapes (notebooks)

| Notebook | Étape | Contenu |
|----------|-------|---------|
| `BDF_Projet_E1` | Intégrer | Lecture des sources brutes, correction de 6 familles d'anomalies (doublons, valeurs manquantes, kelvins, mesures tardives, identifiants mal formés, événements orphelins), rapport de qualité |
| `BDF_Projet_E2` | Modéliser | Schéma en étoile, jointure des passages aux affectations sur la période de validité, indicateurs de santé et d'incidents |
| `BDF_Projet_E3` | Optimiser | Compaction des petits fichiers, passage du CSV gzip au Parquet partitionné, rééquilibrage d'un satellite surreprésenté |
| `BDF_Projet_E4` | Fiabiliser | Quarantaine des valeurs impossibles, retraitement idempotent, montée en charge, test de panne de DataNodes |

## Résultats principaux

- Une jointure naïve des passages aux affectations gonfle le volume livré de **46,8 %** ; la jointure sur la période de validité corrige l'écart.
- Sur 10,2 M de lignes : compaction des petits fichiers **× 34,9**, CSV gzip vers Parquet **× 16,3**.
- 10 105 lignes impossibles mises en quarantaine ; rejeu idempotent d'une journée (84 960 lignes au rejeu contre 168 221 en ajout naïf).
- Volume × 10, temps × 3,7 seulement ; lecture maintenue malgré l'arrêt de DataNodes.

Le détail et les justifications sont dans le rapport : [`docs/NanoOrbit_Rapport_complet.pdf`](docs/NanoOrbit_Rapport_complet.pdf).

## Contenu du dépôt

```
notebooks/Projet/   Notebooks E1 à E4 et rapport qualité (CSV)
docs/               Rapport de projet (PDF) et cartographie du data lake (PDF)
```

## Ce qui n'est pas inclus

L'énoncé, les jeux de données et l'environnement Docker (cluster HDFS/Spark) ont été fournis par l'enseignant et ne sont pas republiés ici. Les notebooks supposent un cluster HDFS et Spark opérationnel avec les données chargées dans HDFS.

## Stack

HDFS · Spark 3.5 (PySpark, Spark SQL) · Parquet · JupyterLab · Docker · Python

## Auteure

Sabrina Capo, projet individuel.
