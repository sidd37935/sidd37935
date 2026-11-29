<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,100:7dd3fc&height=200&section=header&text=Siddharth%20Pandey&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=AI%20%2F%20ML%20Engineer%20%7C%20GenAI%20%26%20RAG%20%7C%20Backend%20%26%20DevOps&descAlignY=60&descSize=18" width="100%" alt="Siddharth Pandey - AI/ML Engineer"/>

<a href="https://github.com/sidd37935">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=0EA5E9&center=true&vCenter=true&width=720&lines=AI%2FML+Engineer+%7C+GenAI+%26+RAG;Building+RAG+Pipelines+with+LangChain+%2B+FAISS+%2B+Groq;Backend+APIs+%26+OAuth+Integrations;CI%2FCD+%26+DevSecOps+Automation+on+Azure+DevOps;Turning+Raw+Data+into+Shipped+Decisions" alt="Typing animation"/>
</a>

<br/>

[![Resume](https://img.shields.io/badge/Resume-View-0ea5e9?style=for-the-badge&logo=readdotcv&logoColor=white)](https://drive.google.com/file/d/1zrOl7wk8oWyAY9NNudGc-gy-WgEbYbC2/view?usp=drivesdk)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0ea5e9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddharth-pandey-a97b772a3/)
[![Email](https://img.shields.io/badge/Email-Contact-0ea5e9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:siddharthpandey8888@gmail.com)
[![Open to Work](https://img.shields.io/badge/Open%20to-Entry--Level%20Roles-0ea5e9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sidd37935)

</div>

---

## 🧠 About Me

I'm a final-year **B.Tech (Artificial Intelligence & Machine Learning)** student with a strong foundation in **Python, Machine Learning, Deep Learning and Generative AI**. I enjoy building applications that actually ship, from RAG-based document Q&A systems to data-driven analytics dashboards.

Alongside my AI/ML work, I'm gaining real industry experience as a **Junior DevOps Engineer Intern at 9USRCRAFT**, where I work on backend APIs, GitHub and Azure DevOps integrations, OAuth, CI/CD workflows and cloud cost-monitoring tooling. This gives me an engineering view of how AI/ML systems get built, integrated, secured and deployed.

I'm looking for an entry-level **AI/ML Engineer** role (or a Cloud/DevOps role with AI exposure) where I can build scalable, production-ready solutions.


---

## 💼 Experience

### Junior DevOps Engineer Intern · 9USRCRAFT
*Jun 2026 – Present*

**DevSecOps360**
- Contributing to backend API development for a DevSecOps platform.
- Working on **GitHub** and **Azure DevOps** integrations.
- Implementing **OAuth**-based authentication flows for these integrations.
- Building and testing **CI/CD workflows** and security automation.

**FinOps Copilot (Azure → AWS)**
- Extending an Azure-based FinOps Copilot to AWS with resource discovery and monitoring across **EC2, RDS, EBS, ELB and EKS**.
- Building and testing Python-based AWS integrations, monitoring workflows and cost-optimization logic using **Git, Azure DevOps, Docker and CI/CD**.

### Python Developer (Web) Intern · VinraTech
*Jun 2025 – Aug 2025*

- Built **ETL and data-processing workflows** with Pandas and NumPy for multi-source datasets.
- Trained baseline ML models with Scikit-learn.
- Created Matplotlib/Seaborn visualizations to communicate business insights.

---

## 🚀 Featured Projects

### 1. 📄 RAG-Based Document Q&A System

An end-to-end RAG pipeline for PDF question answering. Uploaded documents are chunked, embedded with transformer encoders and indexed in **FAISS** for fast semantic retrieval. Retrieved context is passed to a **Groq-hosted LLaMA** model through **LangChain**, giving low-latency, grounded answers over any document instead of relying on the model's raw context window.

**Architecture**
```
PDF upload → Chunking → Transformer embeddings → FAISS index
                                                     ↓
   Streamlit UI ← Groq-hosted LLaMA ← LangChain ← Top-k retrieval
```

| Layer | Technology |
|---|---|
| Chunking & Embeddings | Transformer embeddings, custom chunking strategy |
| Vector Search | FAISS |
| Orchestration | LangChain |
| LLM Inference | Groq API (LLaMA) |
| Interface | Streamlit |

**My contribution:** Designed and built the full pipeline end to end: document ingestion, chunking, embedding, retrieval, LLM integration and the Streamlit interface.

[🌐 Live Demo](https://sidd37935-rag-document-q-a-app-x4jhfn.streamlit.app/) · [🔗 Code](https://github.com/sidd37935/RAG-datasurgeonBOT)

---

### 2. 🔐 DevSecOps360 *(Internship project · 9USRCRAFT)*

A DevSecOps platform I contribute to as an intern. Details are kept high-level because this is company work.

**High-level architecture**
```
GitHub / Azure DevOps  →  OAuth-secured integrations  →  Backend APIs
                                                            ↓
                                          CI/CD workflows & security automation
```

<!-- TODO: add the exact backend stack here (language/framework) once you confirm it is okay to share publicly. -->

| Area | Details |
|---|---|
| Backend | API development |
| Integrations | GitHub, Azure DevOps |
| Auth | OAuth |
| Automation | CI/CD workflows, security automation |

**My contribution:** Backend API development, GitHub and Azure DevOps integrations, OAuth flows, and CI/CD and security workflow automation.

*Source code is private (company project).*

---

### 3. 🛒 Intelligent E-Commerce Analytics Suite

A cloud-deployed analytics dashboard for exploratory data analysis, sales trends and product performance insights. Includes a **Scikit-learn Linear Regression** pipeline for demand forecasting, built with feature engineering on pricing and historical sales data, so stakeholders get a self-serve view of trends without opening a notebook.

**Architecture**
```
Raw sales data → Pandas/NumPy cleaning → Feature engineering
                                              ↓
          Streamlit dashboard ← Linear Regression forecast + EDA visuals
```

| Layer | Technology |
|---|---|
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Modeling | Scikit-learn (Linear Regression) |
| Interface | Streamlit |

**My contribution:** Data cleaning, feature engineering, forecasting model, visualizations and dashboard.

[🔗 Code](https://github.com/sidd37935/ecomm-project)

---

## 🛠️ Tech Stack

<!-- NOTE: Security tools under "Familiar With" are listed conservatively. Move to Hands-on only if you have actually used them. -->

| Category | ✅ Hands-on | 👀 Familiar With |
|---|---|---|
| **Programming Languages** | Python (OOP), SQL | JavaScript |
| **Data Science & Analysis** | NumPy, Pandas, Matplotlib, Seaborn, Feature Engineering | Data Preprocessing at scale |
| **Machine Learning** | Scikit-learn, Linear/Logistic Regression, ML Pipelines | K-Means, PCA |
| **Deep Learning** | – | PyTorch, TensorFlow, CNN, RNN, LSTM, Transformers |
| **Generative AI & LLMs** | LangChain, Groq API, Prompt Engineering, RAG Pipelines | OpenAI API, Gemini API |
| **NLP & Vector Databases** | FAISS, Transformer embeddings | – |
| **Backend & API Development** | FastAPI, REST APIs, OAuth, Streamlit, Postman | – |
| **Frontend Development** | – | HTML, CSS, JavaScript, React, Next.js |
| **Cloud Platforms** | AWS (EC2, RDS, EBS, ELB, EKS), Azure | AWS (S3, IAM, CloudWatch) |
| **DevOps & CI/CD** | Docker, CI/CD, Azure DevOps, Linux | Kubernetes |
| **DevSecOps & Security** | Security automation workflows | SAST, SCA, SBOM, IaC Security, Checkov, OWASP ZAP |
| **Developer Tools** | Git, GitHub, VS Code | – |

---

## 📚 Currently Learning

- **MLOps**: model deployment, monitoring and pipelines
- **Vector Databases**: beyond FAISS
- **LLM Fine-tuning**
- **Kubernetes**

## 🔬 Technical Interests

Generative AI & LLM Applications · Retrieval-Augmented Generation · Machine Learning Engineering & MLOps · Natural Language Processing · Data Science & Predictive Analytics · Backend & API Systems · Cloud & DevSecOps

## ⭐ Professional Highlights

- Currently interning on a **DevSecOps platform** (backend APIs, GitHub and Azure DevOps integrations, OAuth, CI/CD) at 9USRCRAFT.
- Built and **deployed a live RAG application** (FAISS + LangChain + Groq-hosted LLaMA).
- Built **ETL and ML workflows** during a Python developer internship at VinraTech.
- Selected for **Samsung Innovation Campus Hackathon 2024** to present an AI-based solution.

---

## 📦 Featured Repositories

<div align="center">

<a href="https://github.com/sidd37935/RAG-datasurgeonBOT">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=sidd37935&repo=RAG-datasurgeonBOT&theme=nord&border_color=7dd3fc&title_color=7dd3fc&text_color=c0caf5&icon_color=7dd3fc" alt="RAG-Based Document Q&A System"/>
</a>
<a href="https://github.com/sidd37935/ecomm-project">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=sidd37935&repo=ecomm-project&theme=nord&border_color=7dd3fc&title_color=7dd3fc&text_color=c0caf5&icon_color=7dd3fc" alt="Intelligent E-Commerce Analytics Suite"/>
</a>

</div>

---

## 🏅 Achievements

- 🏆 **Samsung Innovation Campus Hackathon 2024**: selected among the top student teams to present an AI-based solution at a national-level campus event.
- 🛰️ **ISRO Defence Training Program**: completed specialised training in AI and cybersecurity applications.

## 📜 Certifications

| Certification | Issuer |
|---|---|
| IBM AI & ML Professional Certificate | IBM (Coursera) |
| Deep Learning Specialization | Udemy |
| GenAI Powered Data Analytics | Forage |
| Data Science & Data Visualization | Udemy |
| Python for Everybody | Coursera |
| SQL Bootcamp | Udemy |
| Cloud Architecture: Agent Skills, MCP & Cloud | Anthropic |

---

## 📊 GitHub Statistics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=sidd37935&show_icons=true&theme=nord&border_color=7dd3fc&title_color=7dd3fc&text_color=c0caf5&icon_color=7dd3fc" width="48%" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sidd37935&layout=compact&theme=nord&border_color=7dd3fc&title_color=7dd3fc&text_color=c0caf5" width="48%" alt="Top languages"/>

<br/><br/>

<img src="https://github-profile-trophy.vercel.app/?username=sidd37935&theme=nord&no-frame=true&no-bg=true&row=1&column=7" width="100%" alt="GitHub trophies"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=sidd37935&theme=nord&color=7dd3fc&line=7dd3fc&point=ffffff&area=true&hide_border=true" width="100%" alt="Contribution graph"/>

</div>

---

## 🤝 Let's Connect

Open to entry-level AI/ML and Cloud/DevOps roles, GenAI projects and MLOps collaborations.

<div align="center">

[![Resume](https://img.shields.io/badge/Resume-View-0ea5e9?style=for-the-badge&logo=readdotcv&logoColor=white)](https://drive.google.com/file/d/1zrOl7wk8oWyAY9NNudGc-gy-WgEbYbC2/view?usp=drivesdk)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0ea5e9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddharth-pandey-a97b772a3/)
[![Email](https://img.shields.io/badge/Email-Contact-0ea5e9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:siddharthpandey8888@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7dd3fc,100:0ea5e9&height=100&section=footer" width="100%" alt=""/>
