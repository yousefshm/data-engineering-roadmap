# 🛠️ Data Engineering Roadmap

![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg) ![Updated](https://img.shields.io/badge/updated-November%202026-blue) ![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A practical roadmap for anyone starting out in data engineering, from the fundamentals to your first job. I put it together for the students of the **ALAI Club (AI & Data Science)** after my talk *"Introduction to Data Engineering"*, and it's open to anyone who finds it useful.

> **Yousef Almotawea** — Data Analyst | Data Engineering | CDMP Associate | AWS Certified
> [LinkedIn](https://www.linkedin.com/in/yousef-almotawea-cdmp-730003238) · [GitHub](https://github.com/yousefshm) · [yousef.click](https://yousef.click)

---

## 📑 Contents

- [Before You Start](#-before-you-start)
- [Stage 0: The Fundamentals](#stage-0-the-fundamentals)
- [Stage 1: Databases & Data Modeling](#stage-1-databases--data-modeling)
- [Stage 2: ETL/ELT & Orchestration](#stage-2-etlelt--orchestration)
- [Stage 3: Data Warehouses & dbt](#stage-3-data-warehouses--dbt)
- [Stage 4: Big Data Processing](#stage-4-big-data-processing)
- [Stage 5: Cloud](#stage-5-cloud)
- [Stage 6: Streaming](#stage-6-advanced--optional-streaming)
- [Stage 7: Quality, Governance & Engineering Practices](#stage-7-quality-governance--engineering-practices)
- [Free All-in-One Courses](#-free-all-in-one-courses)
- [Recommended Books](#-recommended-books)
- [Key Professional Certifications](#-key-professional-certifications)
- [Portfolio Project Ideas](#-portfolio-project-ideas)
- [Final Advice](#-final-advice)

---

## 🧭 How I Followed This Path

I'm a Computer Science graduate who moved from data analysis toward data engineering. Here's where this roadmap comes from:

- **Stages 1–4:** Through the IBM Data Engineering Professional Certificate, I built a PostgreSQL star-schema warehouse, an Airflow ETL pipeline, and a PySpark workflow on Parquet.
- **Stage 7:** As a CDMP Associate, I bring data quality and governance principles into what I build.
- **Stage 5:** I hold the AWS Cloud Practitioner certification and I'm now building hands-on projects on AWS.
- **Day to day:** As a Data Analyst, I work with search, web and campaign data for public-sector and retail clients.

---

## 📌 Before You Start

**What is data engineering?** Data engineers build the "pipes" that move data from its sources (apps, databases, files, APIs) into a reliable, well-organized home, such as a data warehouse or a data lake, so analysts, data scientists and AI models can use it.

**How to use this roadmap**
- Follow the stages in order; each one builds on the last.
- **Build a small project after every stage.** Doing beats watching.
- Expected time: **6 to 9 months** at 8–10 hours a week.
- Most resources here are **free**. Books and certifications are paid and optional.

```
Fundamentals → Databases & Modeling → ETL & Orchestration → Warehouses & dbt
     → Big Data Processing → Cloud → (Streaming) → Quality & Governance
```

---

## Stage 0: The Fundamentals

| Skill | Why | Resources |
|---|---|---|
| **SQL** | The single most important data engineering skill | [SQLBolt](https://sqlbolt.com/) · [PostgreSQL Exercises](https://pgexercises.com/) · [DataLemur](https://datalemur.com/) |
| **Python** | For scripts and pipelines | [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/) · [Official Python Tutorial](https://docs.python.org/3/tutorial/) |
| **Linux, the terminal & Git** | Every data tool runs on them | [The Missing Semester (MIT)](https://missing.csail.mit.edu/) |
| **Docker** | Run any tool locally with one command | [Docker – Get Started](https://docs.docker.com/get-started/) |

✅ **Mini project:** A Python script that reads a CSV file, cleans the data, and loads it into PostgreSQL.

---

## Stage 1: Databases & Data Modeling

- **Learn:** relational databases, normalization, OLTP vs OLAP, star schema, fact and dimension tables, slowly changing dimensions.
- **Resources:**
  - [CMU Intro to Database Systems (YouTube)](https://www.youtube.com/@CMUDatabaseGroup) — a free, university-grade course.
  - *The Data Warehouse Toolkit* — Ralph Kimball (the classic reference on dimensional modeling).

✅ **Mini project:** Design a star schema for an online store (orders, customers, products, dates) and build it in PostgreSQL.

---

## Stage 2: ETL/ELT & Orchestration

- **Learn:** ETL vs ELT, batch processing, building DAGs, scheduling, retries and monitoring.
- **Most popular tool:** Apache Airflow.
- **Resources:**
  - [Apache Airflow Documentation](https://airflow.apache.org/docs/)
  - [Astronomer Academy](https://academy.astronomer.io/) — free Airflow courses.

✅ **Mini project:** An Airflow DAG that pulls data from a public API every day and loads it into your database.

---

## Stage 3: Data Warehouses & dbt

- **Learn:** cloud data warehouses (Snowflake, BigQuery, Redshift), in-warehouse transformation, data testing and documentation.
- **Resources:**
  - [dbt Learn](https://learn.getdbt.com/) — official dbt courses, starting with the free *dbt Fundamentals*.
  - [Snowflake free trial](https://signup.snowflake.com/) to practice what you learn.

✅ **Mini project:** Turn your Stage 2 data into dbt models (staging → marts) with tests and documentation.

---

## Stage 4: Big Data Processing

- **Learn:** Apache Spark & PySpark, columnar file formats (Parquet), the lakehouse (Delta Lake / Apache Iceberg), partitioning.
- **Resources:**
  - [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
  - [Databricks Free Edition](https://www.databricks.com/learn/free-edition) — a free environment to practice Spark.

✅ **Mini project:** Process a large dataset (millions of rows) with PySpark and save it as Parquet, partitioned by date.

---

## Stage 5: Cloud

**Pick one platform and master it.** The concepts carry over, and switching later takes weeks, not months.

| Platform | Official learning (free) | Key data services |
|---|---|---|
| **AWS** | [AWS Skill Builder](https://skillbuilder.aws/) | S3, Glue, Redshift, Athena, Lambda |
| **Microsoft Azure / Fabric** | [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | Microsoft Fabric, Data Factory, Azure Databricks |
| **Google Cloud** | [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) | BigQuery, Dataflow, Cloud Storage |

✅ **Mini project:** Move your previous project to the cloud: object storage (S3 or equivalent), processing, and a warehouse.

---

## Stage 6 (Advanced / Optional): Streaming

- **Learn:** Apache Kafka, batch vs streaming, windowing.
- **Resources:** [Confluent Developer](https://developer.confluent.io/) — free Kafka courses.

---

## Stage 7: Quality, Governance & Engineering Practices

- **Learn:** data quality testing, CI/CD for pipelines, infrastructure as code (Terraform), data governance and security.
- **Resources:**
  - [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)
  - [Great Expectations](https://greatexpectations.io/) — data quality testing.
  - The DAMA-DMBOK data management framework (the basis of the CDMP certification).

---

## 🎓 Free All-in-One Courses

- **[Data Engineering Zoomcamp — DataTalks.Club](https://github.com/DataTalksClub/data-engineering-zoomcamp):** one of the best free courses in the field. A 9-week program covering Docker, Terraform, orchestration, data warehousing, dbt, Spark and streaming, ending with a capstone project. Study it self-paced anytime, or join a live cohort when one runs.
- **[Data Engineer Handbook](https://github.com/DataExpert-io/data-engineer-handbook):** a GitHub repo collecting resources, books and projects for data engineers.

## 📚 Recommended Books

1. *Fundamentals of Data Engineering* — Joe Reis & Matt Housley (the best starting point for the big picture).
2. *The Data Warehouse Toolkit* — Ralph Kimball (dimensional modeling).
3. *Designing Data-Intensive Applications* — Martin Kleppmann (advanced).

---

## 🏅 Key Professional Certifications

> ⚠️ **A certification is no substitute for projects.** Build skills and projects first, then pick one certification that matches the platform you're learning. Exam content changes often, so check the official page before you start studying.

### Foundational (optional for beginners)
| Certification | Provider |
|---|---|
| AWS Certified Cloud Practitioner | Amazon Web Services |
| Microsoft Azure Data Fundamentals (DP-900) | Microsoft |
| IBM Data Engineering Professional Certificate (on Coursera) | IBM |

### Data Engineering (what the job market asks for)
| Certification | Provider | Choose it if… |
|---|---|---|
| [AWS Certified Data Engineer – Associate (DEA-C01)](https://aws.amazon.com/certification/certified-data-engineer-associate/) | AWS | you chose AWS |
| [Microsoft Certified: Fabric Data Engineer Associate (DP-700)](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) | Microsoft | you chose Azure/Fabric (replaces the retired DP-203) |
| Google Cloud Professional Data Engineer | Google Cloud | you chose Google Cloud |
| Databricks Certified Data Engineer Associate | Databricks | you go deep on Spark and the lakehouse |
| [SnowPro Core (COF-C03)](https://learn.snowflake.com/en/certifications/snowpro-core-c03) | Snowflake | you work with Snowflake |
| dbt Analytics Engineering Certification | dbt Labs | you focus on transformation and modeling |

### Data Management
| Certification | Provider |
|---|---|
| CDMP (Certified Data Management Professional) | DAMA International |

---

## 💼 Portfolio Project Ideas

1. **E-commerce data warehouse:** PostgreSQL + star schema + dbt + a dashboard (Power BI or Looker Studio).
2. **Daily pipeline from a public API:** Airflow + Docker + cloud storage + a warehouse.
3. **End-to-end cloud project:** real data (e.g. from the Saudi Open Data Portal) → Spark processing → warehouse → report, with a README that explains the architecture with a diagram.

**Tip:** One complete, well-documented project on GitHub beats ten unfinished ones.

---

## 💡 Final Advice

- **Don't collect certifications.** Companies hire people who master the fundamentals and can build, not those with the most badges.
- **Pick one cloud platform** and stick with it until you master it.
- **Share what you learn** on GitHub and LinkedIn; it builds your name before you ever start job hunting.
- **SQL, SQL, SQL.** You'll be asked about it in almost every interview.

---

## 🤝 Contributing

Found a broken link, an outdated certification, or a great resource that's missing? Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

This roadmap is licensed under [CC BY 4.0](LICENSE). You're free to share and adapt it with attribution.

---

If you find this roadmap useful, give the repo a ⭐ and share it with your classmates. Questions? Reach me on [LinkedIn](https://www.linkedin.com/in/yousef-almotawea-cdmp-730003238).
