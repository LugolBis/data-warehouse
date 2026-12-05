# data-warehouse

Most data warehouses measure the business. This one measures *itself*. **data-warehouse** is an end‑to‑end ETL pipeline - orchestrated with **Airflow** - that ingests heterogeneous operational sources into a mediation system, then treats **Data Quality as a first‑class fact table**. Every join, projection and aggregation is specified in relational algebra, so the warehouse is not just built : it is *provably* built, from source mappings down to the last quality metric.

Where a classic warehouse stops at delivering KPIs, this project delivers **a quality of data KPI for every KPI**. Nine historical metric tables capture the 5 canonical facets - **Completeness**, **Uniqueness**, **Conformity**, **Heterogeneity of scales** and **Coherence**. All of them are formalised as a measurable $\phi \in [0,1]$ score, versioned by timestamp, and consolidated through a view that a **Superset** dashboard consumes. These features turn your warehouse into a self-auditing system : you don't just know what your data says, you know how much you can trust it - and, crucially, you know *where* to fix it.

## Measure : the quality meta‑model and BI layer

This is the observability half of the warehouse.

- **Five facets, nine metrics, one formalism.** Conformity (regex formats, closed label sets, interval validity, cross‑source foreign keys), Heterogeneity of scales (inter‑source relative dispersion, intra‑source position ratio), Completeness, Uniqueness, and Coherence (grouped‑column distribution analysis with the `EncodeProjRel` / `AnalyzeGroupedDistribution` pipeline and an _SLM_‑based embedding variant). Each metric comes with its concept, its formal definition, and a worked example.
- **A proper quality star schema.** Nine Parquet files under `/data/data_quality/`, append‑only, timestamped - no physical constraints, only logical foreign keys, exactly like a slowly‑changing measurement store.
- **A clean BI aggregation algebra.** Normalisation ($\uplus$ over $\rho_m$), last‑version resolution ($\kappa$, $\tau^\ast$, `last` flag), city attribution derived from source, and a single unweighted‑mean formula $\bar\phi_G$ that scales from rule‑level (Level 1) to metric‑over‑source (Level 2) to global metric (Level 3) - just by changing the `Group By`.
- **A live dashboard.** Built with Superset, shipped using **Docker**, refreshed by the **Airflow** DAGs, and blank‑by‑design until the pipeline runs.

## Improve: imputation, orchestration and side effects

This is the remediation half - the one most quality frameworks forget.

- **One remediation operator per facet.** Format conformance via targeted rewrite ($\mathcal{K}_{fmt}$), closed‑label conformance via Levenshtein plus a constrained SLM, interval validity via permutation and rounding ($\mathcal{K}_{interval}$), foreign‑key validity via fuzzy join ($\mathcal{K}_{fk}$), scale reconciliation via Theil–Sen quantile regression ($\mathcal{K}_{disp}$), position‑ratio repair by voting on $(\times/\div, z)$ candidates ($\mathcal{K}_{RP}$), completeness via **MICE** for numerics and a **GAN** for categoricals, and uniqueness via **approximate functional dependencies discovered by TANE** - optimized using an error registry, pruned anti‑monotonically, merged by connected components.
- **A dependency‑aware execution order.** Conformity and Heterogeneity → Uniqueness → Coherence → Completeness, because fixing formats changes statistics, removing duplicates de‑biases group statistics, coherence surfaces the business rules that drive imputation, and un‑imputable invalid values can safely fall back to _null_.
- **Empirically validated side effects.** The orchestration order is not folklore: an experimental run on a small dataset confirms the knock‑on gains (see [results](./doc/img/evolution_amelioration.png)).

> [!NOTE]
> We go futher in these concepts in the following documentation :
> [French documentation](./doc/fr/Documentation.md)

## Getting started

### Prerequisites

- Docker & the Docker Compose plugin
- Git

### Installation

```bash
git clone https://github.com/LugolBis/data-warehouse.git
cd data-warehouse
cp .env.example .env
```

### Configure the `.env` file

Edit the `.env` file you just created. It's grouped into four sections; here's what to fill in and, for secrets, how to generate them.

| Variable | Purpose | How to obtain / generate it |
|---|---|---|
| `AIRFLOW_UID` | Host UID that owns the files Airflow writes to mounted volumes (avoids permission issues). | Linux/macOS:<br>`id-u`<br>On Windows, leave the default. |
| `AIRFLOW__API_AUTH__JWT_SECRET` | Signs the JWTs issued by Airflow's internal execution API. | Generate a key :<br>`openssl rand -hex 32`|
| `AIRFLOW__API__SECRET_KEY` | Secret key for the Airflow API server (sessions/CSRF). | `openssl rand -hex 32`|
| `FERNET_KEY` | Used as `AIRFLOW__CORE__FERNET_KEY` to encrypt connections/variables stored in the metadata database. | `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` |
| `DOCKER_GID` | GID of the host's `docker` group, added to the `airflow-worker` container so it can reach the Docker socket and drive the dbt-runner container. | Linux:<br>`getent group docker \| cut -d: -f3` |
| `SUPERSET_SECRET_KEY` | Secret key for Superset. | Linux:<br>`openssl rand -base64 42` |

### Build and run

```bash
docker compose up -d --build
```

This builds the custom image `data-warehouse`, starts Postgres and Redis and starts every Airflow service.

Once everything is healthy, open the Airflow UI at **http://localhost:8080** (default credentials `airflow` / `airflow`, unless you overrode `_AIRFLOW_WWW_USER_USERNAME` / `_AIRFLOW_WWW_USER_PASSWORD`), unpause a DAG and trigger it.

> [!WARNING]
> The Python code of Airflow Dags need to be in the folder `src/orchestration/dags/`.

## Slides

Execute the following command to compile the slides :

```bash
typst compile --root doc --font-path doc/fonts --ignore-system-fonts doc/fr/slides.typ doc/fr/slides.pdf
```
