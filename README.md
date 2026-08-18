# CognoDB Graph Database Cloud Benchmark

This repository is a reproducible benchmark harness for the Wexa AI take-home assignment.

## Scope

The assignment requires CognoDB Cloud plus at least four other graph databases, the same dataset and logical workloads, warm-up, repeated measurements, p50/p95 latency, ingest throughput, mixed read/write throughput, footprint information, and honest caveats.

This implementation uses the official Neo4j Python driver and a common Cypher workload for Bolt/Cypher-compatible platforms. It does **not** invent benchmark results: you must provide real connection details and run the benchmark yourself.

Assignment requirements used as the design basis are documented in the supplied brief: same dataset/resources, >=100,000 relationships, repeated measurements, percentiles, automated runs, README results, and no credentials in GitHub. 

## Supported connection profiles

The harness is configured for five platforms:

1. CognoDB Cloud
2. Neo4j Aura
3. Memgraph Cloud
4. FalkorDB Cloud
5. A fifth Cypher/Bolt-compatible managed platform of your choice

All five are configured through environment variables. The fifth profile is intentionally generic so you can choose a platform whose current free/entry tier you can document and compare fairly.

> Important: Do not claim that two platforms have equivalent resources unless you have verified their current advertised vCPU/RAM/storage limits. Record the exact tier and region in `results/environment.csv`.

## Repository layout

```text
CognoDB-Graph-Benchmark/
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
├── config/
│   ├── benchmark.yaml
│   └── platforms.yaml
├── data/
│   └── .gitkeep
├── results/
│   ├── .gitkeep
│   └── environment.csv
├── src/
│   ├── __init__.py
│   ├── cli.py
│   ├── config.py
│   ├── dataset.py
│   ├── db.py
│   ├── metrics.py
│   ├── workloads.py
│   ├── runner.py
│   └── report.py
└── scripts/
    ├── download_dataset.py
    ├── load_all.py
    └── run_benchmark.py
```

## 1. Create virtual environment

### Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Configure secrets

Copy `.env.example` to `.env`.

Never commit `.env`.

Each platform needs:

```text
*_URI
*_USER
*_PASSWORD
```

For CognoDB, the assignment specifies a Bolt URI such as `bolt+s://<instance-id>.databases.cognodb.cloud`, username `cognodb`, and a generated password. Keep those values only in `.env`.

## 3. Download the public dataset

The default source is the Stanford SNAP soc-Pokec relationship dataset.

```bash
python scripts/download_dataset.py --edges 200000
```

The script downloads the public source, deterministically keeps the first requested number of relationships, removes self-loops/duplicates, and creates a compact CSV under `data/`.

The default target is 200,000 relationships, which is inside the assignment's suggested 100k–500k range.

## 4. Prepare platform metadata

Edit:

```text
results/environment.csv
```

Record for every platform:

- platform name
- tier
- region
- vCPU
- RAM
- storage
- observable footprint
- client machine/region
- notes/caveats

Do not guess values.

## 5. Load data

```bash
python scripts/load_all.py
```

This creates the same logical graph on each configured platform.

The graph model is:

```text
(:Person {id: INTEGER})
(:Person)-[:KNOWS]->(:Person)
```

The loader creates the `Person.id` index and loads relationships in batches.

## 6. Run benchmark

```bash
python scripts/run_benchmark.py
```

Default read workloads use 100 measured iterations after warm-up, as requested by the assignment.

For a quick smoke test:

```bash
python scripts/run_benchmark.py --iterations 10 --warmup 2
```

For the final submission, use at least:

```bash
python scripts/run_benchmark.py --iterations 100 --warmup 20
```

The benchmark writes CSV files to `results/`.

## Required workloads

### Traversals

- 1-hop
- 2-hop
- 3-hop

Reports p50 and p95 latency in milliseconds.

### Lookups

- point lookup by indexed `Person.id`
- filtered lookup

### Aggregation

- relationship count/group-by by source node

### Mixed workload

Concurrent clients execute a read/write mix. Configure concurrency with:

```bash
python scripts/run_benchmark.py --concurrency 1 10 40
```

The mixed workload reports successful queries per second and failure count.

### Ingest

Loading reports:

- total load time
- nodes/second
- relationships/second

## Results

The benchmark produces:

```text
results/
├── load_results.csv
├── latency_results.csv
├── mixed_results.csv
└── environment.csv
```

Use the generated CSV values to build the final results matrix in this README.

Do not fill results with invented numbers.

## Fairness checklist

Before submitting:

- [ ] Same dataset on every platform.
- [ ] Same logical queries.
- [ ] Same client machine.
- [ ] Same client region where practical.
- [ ] Equivalent resource tier, documented.
- [ ] Indexes documented.
- [ ] Warm-up performed.
- [ ] >=100 measured iterations for final read workloads.
- [ ] p50 and p95 reported.
- [ ] Load throughput reported.
- [ ] Mixed workload concurrency and read/write ratio reported.
- [ ] Failed runs/timeouts recorded.
- [ ] Cold-start measurements separated if included.
- [ ] No passwords or connection URIs committed.
- [ ] Every result can be reproduced from this README.

## Important interpretation note

Latency from a cloud database includes network and service-side effects. It should not be presented as a pure database-engine CPU benchmark. The benchmark therefore uses the same client location and workload for each service and reports the methodology and caveats.

## Submission

Create a public GitHub repository, push this project, add your real benchmark results and analysis, and submit the repository URL according to the assignment instructions.

The assignment explicitly says AI coding assistants are allowed, but the candidate must be able to explain and defend every part of the submission.
