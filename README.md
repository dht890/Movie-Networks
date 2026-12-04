# Actor Collaboration Network of Revenue-Earning Films

This project builds a network of actors from films with reported box-office revenue and analyzes it. Two actors are linked when they appeared in the same film. The notebook looks at the network's structure (degree distribution, core and communities) and compares several ways of ranking actors: degree, betweenness centrality and PageRank.

<!-- TODO: add 1–2 sentences on your research question and main finding -->

## Repository structure

```
.
├── final_graphs.ipynb   # main analysis notebook
├── requirements.txt                # pinned Python dependencies
├── data/
│   ├── revenue_set.pkl             # cleaned film set (cached; see below)
│   ├── bc_rev_k100_seed1_n61333_e594107.pkl   # approx. betweenness, seed 1
│   ├── bc_rev_k100_seed2_n61333_e594107.pkl   # approx. betweenness, seed 2
│   └── movies.csv                  # raw data (NOT included; optional)
└── figures/revenue_only/           # all figures produced by the notebook
    └── top_actors_table_revenue.csv
```

## Quick start

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook final_graphs.ipynb
```

Run the notebook from top to bottom. **You don't need the raw dataset.** The cleaned film set and the betweenness results are included as cached `.pkl` files in `data/`, and the notebook loads them automatically.

## Data

The raw data (`movies.csv`) isn't in the repository because of its size. <!-- TODO: or licensing --> You only need it to rebuild the cache from scratch.

- **Source:** <!-- TODO: dataset name + link, e.g. a Kaggle TMDB + IMDb dataset -->
- **To rebuild:** put the file at `data/movies.csv` and set `REBUILD = True` in the data-loading cell.

### Cleaning steps

Starting from the raw rows, the notebook:

1. Merges duplicate rows into one record per film (`tconst`).
2. Normalizes cast names (joins suffixes like "Jr." and merges spelling and punctuation variants).
3. Keeps films that meet **all** of these conditions:
   - reported revenue of at least $10,000
   - at least 2 credited cast members
   - status "Released"
   - known release year, released in 2022 or earlier
   - not a TV movie
   - not a short (runtime of 45 minutes or more)
   - not a wrestling event (WWE, AEW, etc.)

The notebook's `attrition` table shows how many films remain after each step.

## Method

- **Network:** a bipartite film–actor graph projected onto actors. Actors are connected if they share at least one film. The projected network has 61,333 actors and 594,107 edges.
- **Betweenness centrality:** approximated by sampling k = 100 source nodes. It was run with two random seeds (1 and 2) to check that the rankings are stable. Exact betweenness on a network this size is very slow, so the results are cached.
- **PageRank:** compared with degree to find actors whose influence differs from how many people they've worked with.

## Figures

| Figure | Description |
|---|---|
| `A_bipartite_to_projection` | How the film–actor graph becomes the actor network |
| `B_degree_distribution` | Distribution of co-star counts |
| `C_core_communities` | Communities in the network core |
| `D_ego_network` | Ego network of a selected actor |
| `E_top_centrality` | Top actors by centrality |
| `F_core_degree_betweenness` | Degree vs. betweenness in the core |
| `G_degree_vs_betweenness` | Degree vs. betweenness, all actors |
| `H_top_pagerank` | Top actors by PageRank |
| `I_degree_vs_pagerank_rank` | Degree rank vs. PageRank rank |
| `J_same_degree_different_…` | Actors with the same degree but different centrality |
| `K_core_pagerank` | PageRank in the network core |

`top_actors_table_revenue.csv` lists the top-ranked actors under each measure.
