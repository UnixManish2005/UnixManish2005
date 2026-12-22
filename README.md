<h1 align="center">Hi, I'm Manishankar Dey 👋</h1>
<h3 align="center">AI/ML Engineer · Generative AI · LLMs & RAG · MLOps</h3>

<p align="center">
  <a href="mailto:manishankardey2005@gmail.com"><img src="https://img.shields.io/badge/Email-manishankardey2005%40gmail.com-0046A0?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-Pune%2C%20India-0046A0?style=flat&logo=googlemaps&logoColor=white" alt="Location"/>
  <a href="https://github.com/UnixManish2005"><img src="https://img.shields.io/badge/GitHub-UnixManish2005-181717?style=flat&logo=github" alt="GitHub"/></a>
</p>

---

## 🚀 About Me

I design, build and deploy end-to-end machine learning and generative AI systems — from data and models to APIs, containers and the cloud.

- 🤖 Building **LLM applications and RAG pipelines** with hybrid search, reranking and evaluation (RAGAS, LLM-as-judge)
- ⚙️ Shipping models to production with **FastAPI, Docker, CI/CD, Terraform and AWS**
- 📊 Making models explainable and observable with **SHAP, MLflow and Evidently**
- 👨‍🏫 Teaching and mentoring students and working professionals in AI/ML

---

## 🛠️ Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Machine Learning & Deep Learning**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1F6FB2?style=flat)
![LightGBM](https://img.shields.io/badge/LightGBM-3A9D23?style=flat)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**Generative AI & LLMs**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-6B46C1?style=flat)
![RAGAS](https://img.shields.io/badge/RAGAS-4B5563?style=flat)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat)

**MLOps & Deployment**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Evidently](https://img.shields.io/badge/Evidently%20AI-ED0400?style=flat)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Cloud (AWS)**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat&logo=amazonec2&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=flat&logo=amazons3&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat&logo=awslambda&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazondynamodb&logoColor=white)
![Transcribe](https://img.shields.io/badge/Amazon%20Transcribe-01A88D?style=flat)
![EventBridge](https://img.shields.io/badge/EventBridge-FF4F8B?style=flat)

**Data & Visualization**
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

---

## 📌 Featured Projects

### 🛡️ FraudShield — End-to-End MLOps Pipeline for Real-Time Fraud Detection
Real-time fraud detection system with a FastAPI inference service and a Streamlit frontend that talks to the model only through the API.
- Decoupled serving and UI, each independently deployable
- Dockerized services on AWS EC2, provisioned with Terraform and `user_data` bootstrap scripts
- Solved real deployment issues: dynamic IPs and container networking

`Python` `Scikit-learn` `FastAPI` `Streamlit` `Docker` `Terraform` `AWS EC2`

### 🎙️ VoiceIQ — Serverless Call Transcription Platform on AWS
Event-driven pipeline: an audio upload to S3 triggers Lambda to start Amazon Transcribe jobs, with EventBridge routing completion events.
- Transcripts and call metadata stored in DynamoDB
- Streamlit frontend to upload calls and view results
- Infrastructure automated with boto3

`Python` `S3` `Lambda` `Amazon Transcribe` `EventBridge` `DynamoDB` `boto3` `Streamlit`

### 📉 Customer Churn Prediction & Retention System
Churn framed as a business problem — target the top 10% highest-risk customers — on the IBM Telco dataset.
- Logistic regression baseline vs. XGBoost and LightGBM with class-imbalance handling and tuning
- **78% recall** in the top-10% risk segment; SHAP-based churn drivers for business users
- FastAPI + Docker + CI/CD deployment, MLflow tracking, Evidently drift monitoring, Streamlit risk dashboard

`Python` `SQL` `XGBoost` `LightGBM` `SHAP` `MLflow` `Evidently` `FastAPI` `Docker`

### 💬 Enterprise Support Assistant — RAG with Evaluation & Monitoring
RAG assistant over 200+ pages of public documentation.
- Hybrid search (BM25 + embeddings) with a reranker: **retrieval hit rate 70% → 90%** on a 100-question eval set
- RAGAS evaluation of correctness and hallucination; source citations and an "I don't know" fallback
- FastAPI + Docker serving with caching; latency, token and cost-per-query logging; feedback dashboard

`Python` `LangChain` `FAISS` `ChromaDB` `Qdrant` `BM25` `RAGAS` `FastAPI` `Docker`

### 🛟 Women's Safety — Sexual Violence Risk Prediction (ML App + Research Paper)
🏆 **Project competition winner.** ML application and research paper on predicting sexual violence risk to support women's safety.

`Python` `Machine Learning` `Data Analysis`

---

## 🎓 Education & Certifications

- **B.Sc. Computer Science**, Gondwana University, Chandrapur (2024) · CGPA 8.0/10
- NPTEL: *Data Analysis and Decision Making – I* (2026), *AI for Management* (2026)
- Microsoft & EY AI Skills Passport

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=UnixManish2005&show_icons=true&theme=default&hide_border=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=UnixManish2005&layout=compact&hide_border=true" alt="Top languages"/>
</p>

---

<p align="center">🗣️ English · Hindi · Marathi · Bengali &nbsp;|&nbsp; 💡 Open to AI/ML Engineer roles — let's connect!</p>
