# Aya Bouagga

**Data Engineer · Data Security · Python · SQL · Spark · Cloud**
Tunis, Tunisia · open to relocation

I build data pipelines and the cloud infrastructure they run on, batch and streaming, from ingestion to tested, analysis-ready data. Security is part of how I build: encrypted storage, least-privilege access, pseudonymised personal data and secret scanning in CI. My Master's research is on authenticated encryption and post-quantum key exchange for autonomous-vehicle data.

### 🤝 Open to
- **Data engineering** roles
- **Data security and privacy engineering** roles: securing pipelines, protecting personal data, cloud data security
- **Security research collaborations**, especially applied cryptography, lightweight and post-quantum encryption, and securing data in motion

### 📊 Featured work
- **[bookstore-lakehouse](https://github.com/AyaBouagga/bookstore-lakehouse)**: streaming lakehouse. Bookstore events flow through Kafka into Delta Lake tables built with PySpark Structured Streaming (bronze → silver → gold), with deduplication via MERGE and pseudonymisation of customer data.
- **[weather-batch-pipeline](https://github.com/AyaBouagga/weather-batch-pipeline)**: daily batch ETL. Open-Meteo API → PostgreSQL → dbt models with data tests → orchestrated by Airflow, with Docker Compose and CI running a real dbt build.
- **[AV-SecureBench](https://github.com/AyaBouagga/AV-SecureBenchP)** (Master's thesis): reproducible benchmark of 7 authenticated-encryption algorithms (AES-GCM, ChaCha20-Poly1305, Ascon, Xoodyak, Schwaemm) and post-quantum key exchange (ML-KEM, ML-DSA, HQC) on real autonomous-vehicle camera and LiDAR streams, validated against official NIST test vectors.
- **[Terraform-aws](https://github.com/AyaBouagga/Terraform-aws)**: event ingestion on AWS (Lambda → OpenSearch), with the infrastructure defined as Terraform modules.

### 🛠️ Stack
**Data:** Python, SQL, PySpark, Spark Structured Streaming, Delta Lake, Kafka, dbt, Apache Airflow, PostgreSQL
**Security:** authenticated encryption (AEAD), post-quantum cryptography (liboqs), data pseudonymisation, IAM least privilege, secret scanning
**Cloud & infrastructure:** AWS, Terraform, Docker, GitHub Actions, Linux, Git

### 🚧 Currently building
A cloud data lake on AWS: S3 + Glue + Athena, provisioned with Terraform, with encryption, least-privilege IAM and security scanning in CI

📫 bouagga.eya@gmail.com · [LinkedIn](https://www.linkedin.com/in/aya-bouagga/)
![Profile views](https://komarev.com/ghpvc/?username=AyaBouagga&label=Profile%20views&color=0e75b6&style=flat)

