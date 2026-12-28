# Gulsher Assad
**CS student at UBC Okanagan** (BSc, expected August 2027) · Kelowna, BC

I build Python backends with a model doing something non-trivial behind them,
things like statistical forecasting, constrained optimization, and LLM-powered
systems, plus the API and frontend work that makes them usable by someone other
than me.

The part I care about most is evaluation. It's easy to build a model that looks
good on the data it was trained on, and easy to write code that passes the tests
you thought to write. Most of my time goes into the other half: walk-forward
backtests instead of in-sample accuracy, comparisons against a real baseline
rather than a flattering one, and coverage over the paths that fail quietly.

---

## Projects

### 🔍 [scout](https://github.com/gulsherassad/scout)
Type in an attacker and it finds the players across Europe's top 5 leagues who
play most like them, filterable by age, market value and contract.

| | |
|---|---|
| **Recall@10** | 0.258 on a split-half self-retrieval benchmark, over 12x a random baseline |
| **Data** | ~2,000 matches and 44,000+ shots across the Premier League, La Liga, Bundesliga, Serie A and Ligue 1 |
| **Market join** | Every player matched to Transfermarkt, with a 50-pair sample verified against season goals and minutes |

Each player is described by per-90 output, how their chances are created, and
where they shoot from, using shot-location zones learned with NMF. There are no
labels for "similar players", so I built the evaluation myself: split each
player's season in half and check whether the two halves find each other. That
benchmark decided what stayed in. Shot zones raised recall@10 from 0.205 to 0.258
and helped on all 20 test splits, while two other ideas measured worse and were
dropped. Validation checks in the ingestion pipeline caught two errors in the
source data, own goals logged as shots and duplicated matches. Every result comes
with a short explanation of which traits made the two players similar.

`Python` · `scikit-learn` · `pandas` · `FastAPI` · `React` · `TypeScript` · `pytest` · `Vitest`

### 🚢 [darkwater](https://github.com/gulsherassad/darkwater)
Live map of ship traffic around Denmark that flags vessels whose tracking signal
goes silent, positions that look spoofed, and ships meeting at sea.

| | |
|---|---|
| **False alarms** | 0.69 per 100 ship-hours at the 60-minute watch threshold, measured on 6,410 real feed gaps |
| **Trajectory model** | GRU cuts 90th-percentile position error 15% vs dead reckoning at 60 minutes, on a day it wasn't trained on |
| **Data** | Live AIS feed checked against Danish shore-station records, about 16M rows per day |

The hard part is that most silences come from the feed, not the ship. The free
feed passes on only a fraction of what ships transmit, so I used the Danish
records to check whether a quiet ship was still broadcasting. My first detector
modelled reception in each area of the map, and every live alert I could check
against those records was a false alarm. I then tested it and a second
statistical model on simulated switch-offs. A plain timer beat both at similar
false alarm rates, so the timer is what runs now. The GRU is evaluated offline
and isn't wired into the live map yet.

`Go` · `TypeScript` · `PyTorch` · `ONNX Runtime` · `deck.gl` · `MapLibre` · `H3` · `WebSockets`

### ✅ [task-manager-api](https://github.com/gulsherassad/task-manager-api)
A RESTful task-management API built with Java and Spring Boot, with full CRUD,
filtering, request validation, and a layered controller-service-repository architecture.

| | |
|---|---|
| **Stack** | Java, Spring Boot, Maven, Spring Data JPA, H2, JUnit |
| **Features** | Create, read, update, delete tasks; filter by status and priority; sort by due date |
| **Engineering** | Bean Validation at the API boundary, layered architecture, JUnit and MockMvc integration tests |

Built as a clean, production-shaped REST service to demonstrate backend
fundamentals in the Java and Spring ecosystem, endpoint design, JPA persistence,
input validation, and automated testing.

### 🐦 [querybird](https://github.com/gulsherassad/querybird)
Ask a database a question in plain English and it writes the SQL, runs it, and
gives you back both the query and the answer.

| | |
|---|---|
| **Execution accuracy** | 64.2% on the full 500-question BIRD Mini-Dev benchmark |
| **Scoring** | BIRD's official evaluator, not a comparison I wrote myself |
| **By difficulty** | 76% simple, 63% moderate, 50% challenging |

An LLM generates the SQL from the question and the database schema, and the query
runs against a read-only, SELECT-only connection with timeouts and row caps so
nothing it writes can modify data. The accuracy came from looking at failures
rather than guessing. A harness categorized all 500 outputs and found that around
99% of the failures were queries that ran fine but returned the wrong answer,
not queries that errored out, which told me the fix was better prompting rather
than retry logic. The README has the full experiment log, including a change I
tried, measured as worse, and reverted.

`Python` · `FastAPI` · `SQLite` · `LLM (Anthropic)` · `JavaScript` · `pytest`

### ⚽ [epl-predictor](https://github.com/gulsherassad/epl-predictor) — [live demo](https://epl-predictor-xmqs.onrender.com)

Premier League match forecaster combining an Elo rating system with a Poisson goals model, blended and served through a FastAPI backend.

| | |
|---|---|
| **1X2 accuracy** | 53.9% across a 1,711-match walk-forward backtest |
| **Baseline** | ~9 points above always-picking-home, approaching betting-market accuracy |
| **Outputs** | Win/draw/loss probabilities, per-fixture expected goals, full scoreline distributions |

Elo ratings update sequentially through five seasons of results while a Poisson model estimates attack and defence strength per team, and the two are blended and renormalized. Backtesting is strictly walk-forward, so each prediction uses only matches played before it and the reported accuracy isn't inflated by leakage.

The README publishes the full model comparison, Elo-only and Poisson-only included, along with where the model loses to the market.

`Python` · `FastAPI` · `scikit-learn` · `pandas` · `pytest` · `Render`

### 🕸️ [cosc421-passing-networks](https://github.com/gulsherassad/cosc421-passing-networks)
How does a football team's passing change when it goes a goal up or down? Built
for COSC 421 (Network Science) at UBCO by a team of three.

| | |
|---|---|
| **Networks** | 1,566 directed, weighted passing networks, one per team per scoreline |
| **Data** | All 380 matches and 282,379 completed passes of the 2015/16 Premier League (StatsBomb) |
| **Validation** | Score tagging checked against official results: 380/380 matches agree |

Most passing-network studies build one network per match, which mixes the minutes
a team spent winning, drawing and losing. Splitting every match by scoreline showed
that teams route the ball through fewer players and fewer passing links whenever
the score isn't level, and that winning and losing look almost the same. Across the
league, centre-backs' share of passing rose about 30% when trailing. Louvain
community detection found weak groups for every team, but champions Leicester City
organized by flank more than anyone else (0.80 match score vs a 0.55 league average).
Drawing segments run longer than the others, which inflates density, so the main
comparison uses only length-matched segments. The results are averages without
significance tests, and the report says so.

`R` · `igraph` · `StatsBombR`

### 🥗 [macro_optimizer](https://github.com/gulsherassad/macro_optimizer)
Meal planning as a constrained optimization problem: minimize calories subject
to a protein floor, a calorie ceiling, and optional carb and fat ranges.

- Solver formulated with **PuLP** and kept entirely separate from the API layer,
  so optimization logic can be tested without touching HTTP
- **Infeasible targets are a real outcome, not an error.** The API returns a
  structured explanation of which constraints conflict instead of failing
- Extends to full-day planning by solving each meal independently, so one
  impossible meal doesn't sink the whole day
- **75 tests** across solver correctness, API integration, and UI behaviour, at
  98% statement coverage on backend source modules
- Schema changes managed through Alembic migrations, and saved plans persist as
  solved snapshots so past results stay accurate when food data changes

`Python` · `FastAPI` · `PuLP` · `PostgreSQL` · `Alembic` · `React` · `Docker` · `pytest` · `Vitest`

### 📅 [Bayesian-study-planning-system](https://github.com/gulsherassad/Bayesian-study-planning-system)
Enter your exam dates and how hard each topic is for you, and it picks a study
action for every day until the closest exam and books it in Google Calendar. Solo
final project for COSC 329 (Learning Analytics) at UBCO.

| | |
|---|---|
| **Model** | 10-variable Bayesian network covering topic difficulty, mastery, study need and stress |
| **Decision** | Picks the highest expected utility of four actions: a 5-hour block, 2-hour practice, 1-hour review or rest |
| **Calendar** | Books into its own separate calendar, and rerunning it replaces the old plan |

Belief propagation estimates how much studying you need and how stressed you're
likely to be, and a utility function weighs exam success against stress. A
struggling student with three hard topics gets practice sessions early and 5-hour
blocks in the last three days, while an advanced student with easy topics gets
rest days. The probabilities are set by hand with the reasoning written up in the
repo, not learned from data, so this shows decision-making under uncertainty
rather than a validated study method.

`Python` · `pgmpy` · `Google Calendar API` · `NetworkX` · `Matplotlib`

### 🎬 [movie-review-platform](https://github.com/gulsherassad/movie-review-platform)
Full-stack movie review platform built by a team of four for COSC 310
(Software Engineering) at UBCO.

I owned the review and comment modules end to end, covering creation, editing,
deletion, and threaded comments, building the REST endpoints in FastAPI with
Pydantic models enforcing validation at the boundary. The service runs as two
containers orchestrated with Docker Compose.

`Python` · `FastAPI` · `Next.js` · `TypeScript` · `Docker`

---

## Working with

| | |
|---|---|
| **Languages** | Python, Go, JavaScript, TypeScript, Java, SQL, R |
| **Backend** | FastAPI, Pydantic, PostgreSQL, Alembic, Uvicorn |
| **Data & ML** | pandas, NumPy, scikit-learn, PuLP, PyTorch, igraph, LLMs (Anthropic API) |
| **Frontend** | React, Next.js |
| **Tooling** | Git, Docker, pytest, Vitest, Render |

---

## Background
Currently working through the IBM AI Engineering Professional Certificate, mostly
for the PyTorch and Keras material. Interested in roles where the work involves
modelling something real and being honest about how well it worked.

## Reach me
[Email](mailto:gulsherassad1@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/gulshera/)
