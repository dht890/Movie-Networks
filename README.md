# Actor Collaboration Network and Movie Success

This project builds a network of actors from films with reported box-office revenue and asks whether movies with highly connected, influential casts are more successful than movies with less-connected casts. Two actors are linked when they appeared in the same film. The first notebook describes the network's structure (degree distribution, core, communities, clustering) and compares ways of ranking actors: degree, betweenness centrality, PageRank and clustering coefficient. The second notebook scores every film by the connectedness of its cast and relates that score to revenue and IMDb rating.

**Research question:** do movies with highly connected and influential actors earn more than movies with less-connected actors, and does network position add anything to traditional measures such as a cast's experience and past box office?

**Main findings**

- Connected casts earn far more. The top connectedness quartile has a median revenue of about $38.3M, against about $1.0M for the bottom quartile.
- Most of that gap is explained by budget. Among films that report a budget, one standard deviation of connectedness goes with about +195% revenue when budget is not controlled, and about +33% once it is. With a score built only from earlier films, the effect falls from about +154% to about +7%.
- The link to IMDb rating is much weaker (about 0.11 rating points per standard deviation with budget controlled, about 0.01 with earlier films only, where the interval includes zero).
- The network adds almost no explained variance beyond a cast's past experience and past box office.
- These are associations, not causal effects. Network position is best read as a marker of large commercial productions.

## Repository structure

```
.
├── final_graphs.ipynb              # network structure, centrality, PageRank, clustering
├── 13_success_revenue_only.ipynb   # relating the score to revenue and rating (S1–S8)
├── requirements.txt                # pinned Python dependencies
├── data/
│   ├── revenue_set.pkl             # cleaned film set (cached; see below)
│   ├── revenue_scores.pkl          # cached film-level network scores (created by the success notebook)
│   ├── bc_rev_k100_seed1_n61333_e594107.pkl   # approx. betweenness, seed 1
│   ├── bc_rev_k100_seed2_n61333_e594107.pkl   # approx. betweenness, seed 2
│   └── movies.csv                  # raw data (NOT included; optional)
└── figures/revenue_only/           # all figures produced by the notebooks
    ├── top_actors_table_revenue.csv
    ├── top15_four_measures.csv
    └── success/                    # figures S1–S8 and success_summary.csv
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

Run the notebooks from top to bottom, network notebook first and then the success notebook. **You don't need the raw dataset.** The cleaned film set and the betweenness results are included as cached files in `data/`, and the notebooks load them automatically. The success notebook builds `revenue_scores.pkl` on its first run and reuses it afterwards.

## Data

The raw data (`movies.csv`, 443,897 rows and 29 columns) isn't in the repository because of its size. You only need it to rebuild the cache from scratch.

- **Source:** the Kaggle TMDB–IMDb merged movies dataset <!-- TODO: add the dataset link -->. TMDB supplies revenue, budget, genres and runtime. IMDb supplies ratings and vote counts.
- **To rebuild:** put the file at `data/movies.csv` and set `REBUILD = True` in the data-loading cell.

### Cleaning steps

Starting from the raw rows, the notebooks:

1. Merge duplicate rows into one record per film (`tconst`).
2. Normalize cast names (join suffixes like "Jr." and merge spelling and punctuation variants).
3. Keep films that meet **all** of these conditions:
   - reported revenue of at least $10,000
   - at least 2 credited cast members
   - status "Released"
   - known release year, released in 2022 or earlier
   - not a TV movie
   - not a short (runtime of 45 minutes or more)
   - not a wrestling event (WWE, AEW, etc.)

This leaves about 14,590 revenue-reporting films, of which about 9,408 also report a budget. The notebooks' `attrition` table shows how many films remain after each step.

## Method

### Network and actor measures

- **Network:** a bipartite film–actor graph projected onto actors. Each cast is a complete group, and the edge weight is the number of films two actors share. The revenue network has 61,333 actors and 594,107 edges. For comparison, a larger pool of films gives 384,148 actors and 5,001,715 edges.
- **Degree:** the number of distinct co-stars.
- **Betweenness centrality:** approximated by sampling k = 100 source nodes. It was run with two random seeds (1 and 2) to check that the rankings are stable. Exact betweenness on a network this size is very slow, so the results are cached. It is used descriptively only.
- **PageRank:** weighted, with damping 0.85. It is compared with degree to find actors whose influence differs from how many people they've worked with.
- **Clustering coefficient:** the share of an actor's co-stars who have also worked with each other, compared with a configuration-model baseline of the same degree. Because it equals 1.0 for actors with a single film, rankings use only actors above a minimum degree. At the film level, *cast cohesion* is the share of cast pairs who had already worked together in an earlier year.

### Scoring films and relating the score to success

- **Film score:** the mean over the cast of the log of each actor's score, with the film's own contribution removed so a successful film cannot raise its own score. Degree uses an exact leave-one-film-out calculation, and PageRank uses five-fold held-out scoring.
- **Two score sets:** *Set B* uses the revenue network with the film's own contribution removed. *Set C* uses only films released in the five years before the film, so it cannot reflect the film's own success.
- **Regression:** log revenue on the standardized score, with decade, genre and cast-size controls, fit on films that report a budget, first without and then with log budget. Standard errors are HC3-robust, and effects are reported as percent change in revenue per standard deviation.
- **Quartiles:** films are ranked by score and split into four equal groups to show the raw gap before any controls.
- **Traditional benchmark:** the same films scored by the cast's past experience and past box office (earlier films only), to test whether the network adds explained variance.
- **Robustness:** five alternative samples (for example films with full ten-name casts, and excluding suspect revenue or budget entries).

## Figures

### Network notebook (`final_graphs.ipynb`)

| Figure | Description |
|---|---|
| `A_bipartite_to_projection` | How the film–actor graph becomes the actor network |
| `B_degree_distribution` | Distribution of co-star counts |
| `C_core_communities` | Communities in the network core |
| `D_ego_network` | Ego network of a selected actor |
| `E_top_centrality` | Top actors by degree and betweenness |
| `E_top_15_four_measures` | Top 15 actors by degree, betweenness, PageRank and clustering |
| `F_core_degree_betweenness` | Degree vs. betweenness in the core |
| `G_degree_vs_betweenness` | Degree vs. betweenness, all actors |
| `H_top_pagerank` | Top actors by PageRank |
| `I_degree_vs_pagerank_rank` | Degree rank vs. PageRank rank |
| `J_same_degree_different_…` | Actors with the same degree but different centrality |
| `K_core_pagerank` | PageRank in the network core |
| `L_clustering_vs_degree` | Clustering coefficient against degree |
| `M_core_clustering` | Network core coloured by clustering |
| `N_cast_cohesion_quartiles` | Revenue by cast-cohesion quartile |

`top_actors_table_revenue.csv` lists the top-ranked actors under each measure, and `top15_four_measures.csv` holds the top 15 for the four-panel figure.

### Success notebook (`13_success_revenue_only.ipynb`)

| Figure | Description |
|---|---|
| `S_01` | Revenue by connectedness quartile |
| `S_02` | Revenue by score decile |
| `S_03` | Effect on revenue with budget not controlled vs. controlled |
| `S_04` | All regression coefficients (forest plot) |
| `S_05` | Effect on IMDb rating |
| `S_06` | Network score vs. traditional measures (experience and past box office) |
| `S_07` | Partial plots of revenue against the score after controls |
| `S_08` | Robustness across alternative samples |

`success_summary.csv` collects the numbers behind these figures.

## Caveats

- Results are associations, not causal effects. Casting is not random, and franchise, marketing, director, release timing and distribution are not in the data.
- The sample contains only films that report revenue, so connectedness partly reflects how often an actor appears in such films.
- Budget is both a confounder and a possible part of how connectedness works: connected actors may help a film secure a bigger budget. The budget-not-controlled and budget-controlled estimates therefore bracket the true effect.
- The earlier-films estimate is fragile. Its interval reaches or crosses zero for some alternative samples (see S8).
- Some revenue and budget entries in the raw data are placeholders or errors. The robustness checks flag and exclude the most suspect ones, but the filters are approximate.
- Betweenness is sampled, so lower ranks can shift slightly between seeds.
