**English** · [Русский](README.ru.md)

# Early technology signals

Which emerging technologies deserve a closer look? Enter a topic to get up to **15 technology cards**. Each card links a claim to the material behind it so an analyst can assess the evidence before recommending further research.

[Short demo · WebM](docs/demo-adhd.webm?raw=1) · [Full demo · WebM](docs/demo-full.webm?raw=1) · [Slides · PDF, Russian](docs/presentation.pdf) · [Architecture diagram](docs/architecture.png)

**Finalist, Leaders of Digital Transformation 2026** · Gazprombank.Tech challenge  
Team Kvadriceps — Maksim Kleshchenok, Rustam Sakhabutdinov and Roman Gromov.

## Check a signal

1. Search a field such as energy storage. Open one technology card and find the passage cited for its main claim.
2. Follow the source link. Compare the wording, publication date and scope with the claim. Check whether a second source is an independent study or another version of the same paper.
3. Review the score and coverage warnings. Missing source data and a search that found zero papers have different meanings. If the available evidence is weak, flag the idea for follow-up.

The radar groups research across **37 industries**. The map shows research activity and early funding by country. Analysts can follow a topic, search uploaded documents and export a briefing. The score helps prioritize review. It can mistake publicity for an emerging trend, and the team did not have independent expert labels for negative examples.

## How it works

The Go services collect papers, preprints, patents and news, then remove duplicate records before counting publications. A [logistic regression model](scripts/weak-signal/train.py) combines publication history, research activity, discussion and technology maturity. A separate check evaluates the citations. The [source coverage tests](backend/main-service/internal/application/trend_live_source_coverage_test.go) cover cases where one catalog misses research indexed elsewhere.

[![How the React dashboard, collection services, models and data stores connect](docs/architecture.png)](docs/ARCHITECTURE.md)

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
