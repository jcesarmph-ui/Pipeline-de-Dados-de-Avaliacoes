<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.pt-BR.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

# Data Analytics | Data Engineering, Big Data and Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge&logo=python&logoColor=white" alt="NLTK"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/status-initial_version_completed-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/Airflow-3.3.1-017CEE?style=flat-square" alt="Airflow 3.3.1"/>
  <img src="https://img.shields.io/badge/Kafka-4.3.1_KRaft-231F20?style=flat-square" alt="Kafka 4.3.1 KRaft"/>
  <img src="https://img.shields.io/badge/execution-local-informational?style=flat-square" alt="Local execution"/>
</p>

<p align="center">
  Data pipeline for processing product reviews, classifying sentiment, storing information and building
  analytical indicators.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-project-map">Map</a> •
  <a href="#-pipeline-architecture">Architecture</a> •
  <a href="#-processing-stages">Stages</a> •
  <a href="#-analytics-dashboard">Dashboard</a> •
  <a href="#-technologies-and-tools">Technologies</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 📌 Overview

**Data Analytics** is a Data Engineering and Data Science project that integrates the different stages of an
analytical flow, from generating and processing information to delivering indicators in a dashboard.

The project uses **product reviews** as its data source to demonstrate the integration of messaging, Python
processing, NoSQL storage, task orchestration and Business Intelligence.

The solution combines data processing and Machine Learning to turn text reviews into structured information
that can be explored through indicators and filters.

> [!NOTE]
> The review data and the comments are in Portuguese, so the NLP steps (tokenization and TF-IDF) work on
> Portuguese text.

<details>
<summary><b>🧩 Problem addressed</b> (click to expand)</summary>

Customer reviews contain **structured** information, such as ratings and categories, and **text** information,
such as comments. The project brings this information together in a processing flow to make sentiment analysis
and indicator tracking easier.

Each review has the format:

| Field | Example |
|---|---|
| `id` | `1` |
| `cliente` (customer) | `Cliente_001` |
| `data` (date) | `2026-09-01` |
| `avaliacao` (rating) | `5` (rating from 1 to 5) |
| `comentario` (comment) | `Atendimento excelente e produto chegou antes do prazo` ("Excellent service and the product arrived early") |
| `categoria` (category) | `produto` (product), `entrega` (delivery) or `atendimento` (service) |

</details>

### 🎯 Goals

- Build a data processing pipeline.
- Demonstrate message streaming with **Apache Kafka**.
- Apply **Natural Language Processing** techniques to sentiment analysis.
- Store the processed data in **MongoDB**.
- Automate the ETL flow with **Apache Airflow**.
- Prepare datasets for analysis and visualization.
- Build an analytics dashboard in **Power BI**.

## 🧠 Project map

```mermaid
mindmap
  root((Data Analytics))
    Ingestion
      Kafka producer
      reviews topic
      Kafka consumer
    Machine Learning
      Data cleaning
      NLTK tokenization
      TF-IDF
      Logistic Regression
    Storage
      MongoDB
      data_analytics database
      reviews_processed collection
    ETL
      Python and Pandas
      CSV export
      Airflow on Docker
      Daily run
    Analyses
      Local Spark
      TF-IDF terms
      Sentiment by rating
    Visualization
      Power BI
      Indicators
      Interactive filters
```

## 🧱 Pipeline Architecture

The flow integrates messaging, processing, storage, transformation and visualization components.

```mermaid
flowchart LR
    subgraph FONTE["Source"]
        P["Producer<br/>kafka_producer.py"]
    end
    subgraph INGESTAO["Ingestion"]
        K["Apache Kafka<br/>reviews topic"]
        C["Consumer<br/>kafka_consumer.py"]
    end
    subgraph PROC["Processing"]
        M["Sentiment model<br/>TF-IDF + Logistic Regression"]
    end
    subgraph ARMAZEM["Storage"]
        DB[("MongoDB<br/>data_analytics.reviews_processed")]
    end
    subgraph ETL["Orchestrated ETL"]
        AF["Apache Airflow<br/>on Docker"]
        E["mongo_to_csv.py"]
        CSV[("reviews_analytics.csv")]
    end
    subgraph CONSUMO["Consumption"]
        BI["Power BI<br/>DataAnalytics_Dashboard.pbix"]
    end

    P -->|"JSON events"| K --> C
    C -->|"comment"| M -->|"sentiment"| C
    C -->|"insert_one"| DB
    AF -->|"daily DAG"| E
    DB --> E --> CSV --> BI
```

> [!NOTE]
> **Apache Airflow** orchestrates the ETL process and **Docker** runs the orchestration environment.

<details>
<summary><b>🔁 Sequence: producer → Kafka → consumer → MongoDB</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant K as Kafka
    participant C as Consumer
    participant M as Sentiment model
    participant DB as MongoDB

    Note over C,M: On startup, loads the model and vectorizer saved in data/models
    P->>K: sends reviews to the reviews topic
    K->>C: delivers each event
    C->>M: turns the comment into TF-IDF
    M-->>C: predicted sentiment
    C->>DB: saves id, category, rating, comment and sentiment
    C->>C: shows the result in the terminal
```

</details>

<details>
<summary><b>🔁 Sequence: scheduled ETL run</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant AF as Airflow
    participant E as mongo_to_csv.py
    participant DB as MongoDB
    participant F as CSV file
    participant BI as Power BI

    AF->>E: DAG etl_reviews_mongodb_csv, every day at 8 a.m. Brasília time
    E->>DB: ping and read the reviews_processed collection
    DB-->>E: documents
    E->>E: converts id and rating to numbers
    E->>F: writes data/processed/reviews_analytics.csv
    BI->>F: reads the prepared data
```

</details>

## 🔧 Processing Stages

| # | Stage | Description |
|---|---|---|
| 1 | **Generation and streaming** | The producer generates review messages and uses Apache Kafka to stream them to the consumer. |
| 2 | **Processing and sentiment** | The texts are processed to identify the sentiment associated with each review. |
| 3 | **NoSQL storage** | MongoDB stores the processed documents and makes them available for later extraction. |
| 4 | **Extract, transform and load** | A Python ETL extracts the documents, organizes the relevant fields and exports a CSV; Airflow orchestrates the run and Docker sets up the environment. |
| 5 | **Visualization and analysis** | Power BI uses the prepared data to build indicators and analytical filters. |

<details>
<summary><b>🤖 Machine Learning approach</b></summary>

- **Pre-processing** of the reviews (removal of duplicates, empty comments and invalid ratings).
- **TF-IDF** for the numerical representation of the text.
- **Logistic Regression** for classification.
- Generation of **structured results** for the following stages.

The label used in training comes from the review rating:

| Rating | Sentiment |
|---|---|
| 4 or 5 | positive |
| 3 | neutral |
| 1 or 2 | negative |

Training (`sentiment_model.py`) holds out 30% of the data for testing, shows the accuracy and the classification
report, and saves the model and the vectorizer in `data/models/`.

</details>

<details>
<summary><b>🔬 Complementary analyses</b></summary>

Scripts that explore the data in batch, starting from `data/raw/reviews.csv`:

```mermaid
flowchart TD
    R[("data/raw/reviews.csv")] --> PR["process_reviews.py<br/>cleaning and initial sentiment"]
    PR --> RP[("reviews_processed.csv")]
    RP --> NLP["nlp_reviews.py<br/>NLTK tokenization"]
    NLP --> TF["tfidf_reviews.py<br/>TF-IDF matrix"]
    TF --> AN["analyze_tfidf.py<br/>top 10 terms"]
    TF --> PL["plot_tfidf.py<br/>PNG chart"]
    RP --> SA["sentiment_analysis.py<br/>count by sentiment"]
    RP --> SM["sentiment_model.py<br/>trains the model"]
    RP --> SP["spark_analysis.py<br/>aggregations with Spark"]
    RP --> MI["mongodb_insert.py<br/>load into the reviews collection"]
    SP --> AC[("data/analytics/*.csv")]
```

| Script | Output |
|---|---|
| `process_reviews.py` | `data/processed/reviews_processed.csv` |
| `nlp_reviews.py` | `data/processed/reviews_nlp.csv` |
| `tfidf_reviews.py` | `data/processed/reviews_tfidf.csv` |
| `analyze_tfidf.py` | 10 terms with the highest mean TF-IDF (terminal) |
| `plot_tfidf.py` | `data/processed/tfidf_top_terms.png` |
| `sentiment_analysis.py` | `data/processed/sentiment_analysis.csv` |
| `spark_analysis.py` | `data/analytics/sentimento.csv`, `categorias.csv`, `avaliacao_categoria.csv` |
| `mongodb_insert.py` | Documents in MongoDB's `reviews` collection |

<p align="center">
  <img src="data/processed/tfidf_top_terms.png" alt="Top 10 terms by mean TF-IDF relevance" width="600"/>
</p>

</details>

## 📊 Analytics Dashboard

The file [`DataAnalytics_Dashboard.pbix`](DataAnalytics_Dashboard.pbix) contains the dashboard built to explore the
results. It shows the distribution of reviews and compares results across product categories.

| Indicator | Type |
|---|---|
| Total reviews | 🔢 Card |
| Average rating | 🔢 Card |
| Percentages and distribution of classified sentiments | 📈 Distribution |
| Number of reviews per category | 📊 Comparison |
| Average rating per category | 📊 Comparison |
| Filters by category, rating and sentiment | 🎛️ Interactive |

## ⏱️ Orchestration

**Apache Airflow** schedules the ETL: the DAG `etl_reviews_mongodb_csv` runs `src/mongo_to_csv.py`, which extracts the reviews from MongoDB and generates the CSV used by Power BI.

| DAG | Schedule | Purpose |
|---|---|---|
| `etl_reviews_mongodb_csv` | Daily, at 8 a.m. Brasília time (`0 11 * * *` in UTC) | Extracts from MongoDB and generates `data/processed/reviews_analytics.csv` |
| `primeira_dag_big_data` | Manual | Test flow for the Airflow environment |

## 🧰 Technologies and Tools

| Technology | Use in the project |
|---|---|
| Python | Data generation, processing and transformation. |
| Apache Kafka (4.3.1, KRaft) | Message streaming between producer and consumer. |
| Scikit-learn | Implementation of the sentiment classifier. |
| TF-IDF | Vector representation of the texts. |
| Logistic Regression | Sentiment classification. |
| NLTK | Tokenization of the Portuguese comments. |
| MongoDB + PyMongo | Storage of the processed documents. |
| Pandas | Manipulation and export of tabular data. |
| Apache Spark (PySpark) | Aggregations by sentiment and category in local mode. |
| Matplotlib | Chart of the most relevant TF-IDF terms. |
| Apache Airflow (3.3.1) | Orchestration of the ETL process. |
| Docker Compose | Running the Airflow environment. |
| Power BI | Building the dashboard and indicators. |
| CSV | Data exchange between the ETL and the visualization tool. |
| Git and GitHub | Version control and project documentation. |

## 📁 Repository Structure

```text
DataAnalytics/
├── airflow/
│   ├── dags/                       # DAGs: daily ETL and test DAG
│   ├── Dockerfile                  # apache/airflow:3.3.1 image + pandas and pymongo
│   ├── requirements.txt
│   └── docker-compose.yaml         # standalone Airflow on port 8080
├── data/
│   ├── raw/reviews.csv             # source reviews
│   ├── processed/                  # cleaned data, TF-IDF and reviews_analytics.csv
│   ├── analytics/                  # aggregations generated with Spark
│   └── models/                     # trained model, generated locally and NOT versioned
├── docs/
│   ├── architecture.md             # architecture, ETL run and security
│   └── project_overview.md         # goal, solution and project status
├── src/
│   ├── kafka_producer.py           # sends reviews to Kafka
│   ├── kafka_consumer.py           # classifies and writes to MongoDB
│   ├── sentiment_model.py          # trains TF-IDF + Logistic Regression
│   ├── mongo_to_csv.py             # MongoDB → CSV ETL
│   └── ...                         # cleaning, NLP, TF-IDF, Spark and loading
├── DataAnalytics_Dashboard.pbix    # Power BI dashboard
├── README.md                       # this page (English)
└── README.pt-BR.md                 # this page (Portuguese)
```

Additional documentation: [Architecture](docs/architecture.md) • [Project overview](docs/project_overview.md)

## 🏅 Skills Demonstrated

| Area | Skills |
|---|---|
| 🛠️ Data Engineering | Component integration; data processing and ETL pipelines |
| 📡 Streaming | Messaging and event processing |
| 🗄️ Storage | NoSQL databases |
| 🤖 Data Science | Natural Language Processing; Machine Learning applied to text classification |
| ⏱️ Operations | Task orchestration; environment containerization |
| 📊 Business Intelligence | Indicator visualization |

## 🧭 Roadmap

```mermaid
timeline
    title Project stages
    section Initial version completed
        Ingestion : Kafka producer and consumer
        Machine Learning : Pre-processing and TF-IDF
                         : Logistic Regression
        Storage : MongoDB
        ETL : Python and Pandas
            : Airflow DAG on Docker
        Visualization : Power BI dashboard
    section Possible improvements
        Evolution : Classifier quality
                  : Monitoring
                  : Automated tests
                  : Infrastructure
```

The local implementation of the main components is **completed in its initial version**. The DAG
`etl_reviews_mongodb_csv` ran successfully in the local environment, generating the CSV used by the dashboard.

- [x] Data ingestion with Apache Kafka
- [x] Comment processing with NLP and Machine Learning
- [x] Persistence in MongoDB
- [x] Transformation and export with Python and Pandas
- [x] ETL orchestration with Apache Airflow
- [x] Indicator visualization in Power BI
- [ ] Improve classifier quality
- [ ] Monitoring
- [ ] Automated tests
- [ ] Infrastructure evolution

> [!WARNING]
> The quality of the classifications depends on the trained model and the data used. Before real-world use, the
> classifier's performance, data integrity and failure handling should be validated.

---

<p align="center">
  <b>Integration project across Data Engineering, Machine Learning and Business Intelligence, focused on turning
  text reviews into structured information for analysis.</b>
</p>

<p align="center">
  🌐 <a href="README.pt-BR.md">Ler esta página em português</a>
</p>
