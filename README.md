# Smart Local Guide: Large-Scale Google Local Reviews Recommender

**System Specification:** [rushikeshgholap.com/projects/smart-local-guide/](https://rushikeshgholap.com/projects/smart-local-guide/)

Hybrid venue recommendation and review-denoising system built over **1M+ Google Local Reviews** ([UCSD McAuley Group corpus](https://cseweb.ucsd.edu/~jmcauley/datasets.html)) persisted in **PostgreSQL**, combining 3-stage SQL bot and rating-burst filtering, Transformer aspect-sentiment star calibration, and **SVD++** implicit-explicit collaborative ranking evaluated via chronological user-holdout **NDCG@K** and **MAP@K** benchmarks.

---

## Architecture & Pipeline Stages

1. **PostgreSQL Relational & Interaction Graph ETL (`SQL/`):**
   - Ingests and partitions `1M+` raw user-venue review records, timestamps, category taxonomies, and geographic metadata into indexed PostgreSQL tables (`SQL/users.sql`, `SQL/user_custom.sql`, `SQL/metadata_custom.sql`, `SQL/updatemain.sql`).
2. **3-Stage SQL & Statistical Bot / Noise Filtering (`MaliciousNoiseDetection.ipynb`, `Submission/NaturalNoiseDetection.ipynb`):**
   - Eliminates automated spam accounts, zero-variance single-burst reviewers, dormant/inactive business listings, and extreme K-core sparsity outliers before matrix factorization so collaborative factors do not fit synthetic rating bursts.
3. **Aspect-Sentiment Star Calibration & Feature Engineering (`Submission/Final Data Cleaning.ipynb`, `Submission/pyspark.ipynb`):**
   - Bridges raw 1–5 star integers with unstructured review text polarity using NLP aspect-sentiment scoring and Truncated SVD / categorical feature projections to correct sentiment-rating divergence (for example, 5-star clicks paired with negative wait-time or hygiene text).
4. **SVD++ Collaborative Ranking & Stratified Holdout Evaluation (`Lenskit-BiasMFScorer.ipynb`, PyTorch / Surprise Ranking Harness):**
   - Models user/item biases alongside explicit latent factors and implicit interaction histories (`SVD++` and biased matrix factorization), benchmarked under per-user chronological train/test splits on `NDCG@K`, `MAP@K`, and `RMSE`.

---

## Repository Layout

- `SQL/`: PostgreSQL table DDL, user/venue aggregation queries, and sparsity/bot filtering scripts (`basis analysis.sql`, `metadata_custom.sql`, `updatemain.sql`, `user analysis.sql`, `user_custom.sql`, `users.sql`).
- `MaliciousNoiseDetection.ipynb` & `Submission/NaturalNoiseDetection.ipynb`: Malicious rating-burst and natural noise detection workflows.
- `Main_Cleaning_dumping_&_EDA_merged.ipynb` & `Submission/RG_main_eda.ipynb`: End-to-end PostgreSQL ingestion, schema cleaning, and exploratory statistical diagnostics.
- `Lenskit-BiasMFScorer.ipynb` & `Submission/pyspark.ipynb`: Collaborative filtering baselines, biased matrix factorization, and distributed PySpark preprocessing experiments.
- `Presentation&Reports/`: Drexel University `DSCI 591` Capstone EDA report ([Exploratory Data Analysis Report G9-The Eagles.pdf](./Presentation%26Reports/Exploratory%20Data%20Analysis%20Report%20G9-The%20Eagles.pdf)) and presentation slides.

---

## Drexel M.S. Data Science Capstone Team (`Group 9`)

- **Rushikesh Gholap**: Data Architecture, PostgreSQL Ingestion & Filtering Flow, Ranking Evaluation Design & EDA
- **Jelitta James**: Data Cleaning, Preprocessing, Business EDA & Noise Analysis
- **Hassaan Alvi**: Project Coordination, Data Cleaning, Reporting & EDA
- **Priyanka Choudhary**: Data Pipelines, Preprocessing, Feature Engineering & Documentation
- **Krish Balar**: Recommendation Modeling Experiments, Feature Engineering & EDA

---

## License

Licensed under the [MIT License](./LICENSE).
