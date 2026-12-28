**English** · [Русский](README.ru.md)

# Early technology signals

Where is research picking up, and where are investors putting money? Our technology radar lets analysts compare publication trends and early funding across **37 industries**.

![The world map shows publication growth by country and funding activity by region. A table lists the counts for each technology.](docs/preview/research-map.png)

**How to read the map.** Blue means publications are growing, orange means they are declining. Taller purple markers indicate more funding events. In the [test data shown here](frontend/tests/fixtures/trend-live-world.json), the first row pairs **13 publications** on long-duration energy storage with **2 funding events**.

**Finalist, Leaders of Digital Transformation 2026** · Gazprombank.Tech challenge  
[Team Kvadriceps, slide 14](https://github.com/gulldan/lct2026-kvadriceps-signals/blob/401396c2554e98bb6a83a188ac4502ea7444e330/docs/presentation.pdf#page=14) — Maksim Kleshchenok (MLOps architecture), Rustam Sakhabutdinov (ML engineering) and Roman Gromov (product and ML engineering).

[Short demo · WebM](docs/demo-adhd.webm?raw=1) · [Full demo · WebM](docs/demo-full.webm?raw=1) · [Slides · PDF, Russian](docs/presentation.pdf) · [Architecture diagram](docs/architecture.png)

## Check a signal

1. Search a field such as energy storage to get up to **15 technology cards**. Open one and find the passage cited for its main claim.
2. Follow the source link. Compare the wording, publication date and scope with the claim. Check whether a second source is an independent study or another version of the same paper.
3. Review the score and coverage warnings. Missing source data and a search that found zero papers have different meanings. If the available evidence is weak, flag the idea for follow-up.

Analysts can follow a topic, search uploaded documents and export a briefing. The score helps prioritize review. It can mistake publicity for an emerging trend, and the team did not have independent expert labels for negative examples.

## How it works

The Go services collect papers, preprints, patents and news, then remove duplicate records before counting publications. A [logistic regression model](scripts/weak-signal/train.py) combines publication history, research activity, discussion and technology maturity. A separate check evaluates the citations. The [source coverage tests](backend/main-service/internal/application/trend_live_source_coverage_test.go) cover cases where one catalog misses research indexed elsewhere.

## Run the radar without a local GPU

Use Git, Make, Python 3, Docker 24+ and Docker Compose 2.24.4+. This mode still needs an OpenAI-compatible text generation endpoint to write cards and internet access to collect sources. From the repository root, prepare the configuration.

```bash
make env
```

In `infra/.env`, set `VLLM_URL` to the server base URL without `/v1`, set `VLLM_MODEL` and supply `VLLM_API_KEY` if required. Keep this file private. Then run the following.

```bash
make laptop
make ps
```

Open [the dashboard](http://localhost:5173) using the local account configured in `infra/.env`. On a fresh installation, search can return HTTP 503 while collectors build the first snapshot. Use `make logs` to check their progress and `make down` to stop the services. For the full document-processing stack, follow the deployment guide. The GPU configuration requires NVIDIA Container Toolkit.

<a id="документация"></a>

## Documentation

The guides and slides are in Russian.

- [User guide · PDF](docs/user_guide.pdf) · [Deployment guide · PDF](docs/deployment_guide.pdf)
- [Architecture and model limitations](docs/ARCHITECTURE.md) · [Dependencies](docs/DEPENDENCIES.md)
- [Build and launch commands](Makefile) · [Docker Compose](infra/docker-compose.yml) · [Laptop configuration](infra/docker-compose.laptop.yml)
- [All project documents](docs/) · [Additional materials on Yandex Disk](https://disk.yandex.ru/d/cPSGvaNNZf0CeA)
