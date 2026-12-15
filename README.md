# Data architecture for a data-intensive ML application: Kafka + Spark

A containerised data pipeline that ingests 1.45 million New York City taxi trips through **Apache Kafka** and
processes them with **Apache Spark**, as the foundation of a machine-learning application on trip durations.

```mermaid
flowchart LR
    CSV[(NYC taxi trips<br/>CSV)] --> P[producer.py<br/>Kafka producer]
    P --> K{{Kafka topic<br/>nyc-taxi-data}}
    K --> C[consumer.py<br/>Kafka consumer]
    K --> S[spark.py<br/>Spark Structured Streaming]
    S --> O[(Processed data<br/>for the ML application)]
    subgraph Docker Compose
      Z[ZooKeeper] --- K
      M[Spark master] --- W[Spark worker]
    end
```

## Why this design

Organisations deal with large volumes of data that need efficient, reliable processing before any model can use
them. The architecture separates the concerns:

| Layer | Technology | Role |
|---|---|---|
| Data source | NYC Taxi Trip Duration (Kaggle) | 1.45 million trips with pickup and drop-off times and locations, passenger counts and durations |
| Ingestion | Apache Kafka (with ZooKeeper) | Fault-tolerant, scalable queue that decouples producers from consumers |
| Processing | Apache Spark (master + worker) | Distributed processing of the stream and of large batches |
| Deployment | Docker Compose | The whole stack starts with one command and runs the same everywhere |

The timestamps and trip durations make the data well suited to studying taxi demand, traffic patterns by time of
day, and trip-duration prediction - useful for urban planning and ride-hailing optimisation.

## Run it

Prerequisites: Docker with Docker Compose, Python 3, and `train.csv` from the
[NYC Taxi Trip Duration](https://www.kaggle.com/c/nyc-taxi-trip-duration/data) competition saved as
`nyc-taxi-data.csv` in this folder.

```bash
git clone https://github.com/IgahCharles/Data-Engineering-project.git
cd Data-Engineering-project
pip install -r requirements.txt

docker-compose up -d          # ZooKeeper, Kafka, Spark master and worker
python producer.py            # sends every trip to the Kafka topic nyc-taxi-data
python consumer.py            # optional: prints the messages as they arrive

# process the stream with Spark (use the Kafka package that matches your Spark version)
spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.12:<spark-version> spark.py
```

Spark's web interface is at http://localhost:8080 while the stack is running. Stop everything with
`docker-compose down`.

## Files

| File | |
|---|---|
| `docker-compose.yml` | ZooKeeper, Kafka, Spark master and Spark worker |
| `producer.py` | Reads the CSV and produces one Kafka message per trip |
| `consumer.py` | A simple Kafka consumer that prints the messages |
| `spark.py` | Spark Structured Streaming job that reads the topic and writes the stream |

## Next steps

- Parse the messages into typed columns and aggregate trips per hour and area in Spark.
- Write the processed data to Parquet for the ML application.
- Add a model that predicts trip duration from the processed features.

## Author

**Charles Igah** - Ph.D. candidate in computer vision and robotics (Universidad de Navarra), research engineer at
CEIT and Lecturer at Pan-Atlantic University.
[Portfolio](https://igahcharles.github.io) · [LinkedIn](https://www.linkedin.com/in/charles-igah-887a8ba9/) · [Google Scholar](https://scholar.google.com/citations?user=KdwtNi0AAAAJ&hl=en)
