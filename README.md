<!--
  Profile README · dev-rakeshshaw
  Assets: commit the /assets folder to the default branch of dev-rakeshshaw/dev-rakeshshaw.
  Raw base: https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/
  Stats cards use public community endpoints. If one stops rendering, self-host it and swap the host.
  Last reviewed: 2026-12-06
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/header-dark.svg">
  <img alt="Rakesh Shaw, Full Stack GenAI Engineer. Animated header: documents flow into vectors, which ground an answer." src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/header-light.svg" width="100%">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Cormorant+Garamond&size=22&color=D4B07A&vCenter=true&width=720&height=50&pause=1200&lines=Generative+AI+systems+that+work.;Retrieval-Augmented+Generation%2C+engineered+for+production.;Agentic+workflows+with+LangGraph.;Evaluation%2C+observability%2C+and+reliable+deployment.">
  <img alt="Typing animation: Generative AI systems that work" src="https://readme-typing-svg.demolab.com?font=Cormorant+Garamond&size=22&color=8A6B3E&vCenter=true&width=720&height=50&pause=1200&lines=Generative+AI+systems+that+work.;Retrieval-Augmented+Generation%2C+engineered+for+production.;Agentic+workflows+with+LangGraph.;Evaluation%2C+observability%2C+and+reliable+deployment.">
</picture>

</div>

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

## 01 · About

I build AI systems that answer from evidence rather than guesswork: retrieval pipelines that find the right passage, agents that know when to call a tool, and the backend services that keep both dependable in production.

**Currently**

- **Hybrid retrieval tuning** over a large annual-report corpus, comparing RRF, DBSF, and formula-based fusion against a near-perfect retrieval bar.
- **Agentic workflows on LangGraph**, including a healthcare follow-up prototype built on ReAct-style tool use with explicit error handling.
- **Multi-provider LLM routing** through a LiteLLM proxy, so quotas, cost, and failover live in one place.

**How I build**

- **Evaluate before shipping.** Retrieval and generation get measured, not just demoed.
- **Ground every answer.** Source scoping, citations, and guardrails are part of the design.
- **Observable by default.** Logs, traces, and cost visibility from the first deploy.
- **Boring infrastructure, interesting models.** Containers, CI/CD, and clean interfaces around the AI.

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

## 02 · Selected work

| Project | What it does | Built with |
| :--- | :--- | :--- |
| **[Papeer](https://dev-rakeshshaw.pages.dev/#case-study-papeer)**, research assistant | Loads PDFs, web pages, and arXiv papers into a session. A LangGraph router decides whether to retrieve, answer directly, or verify a claim. [Source ↗](https://github.com/dev-rakeshshaw/Advanced_Rag_Codes/tree/main/15_rag_papeer_project) | LangGraph · Qdrant · Streamlit · DeepEval |
| **Conversational document retrieval** | Grounded chat over large enterprise document repositories, with multi-step retrieval and conversational memory. | Qdrant · LangGraph · Azure OpenAI · Django REST |
| **Natural-language-to-SQL agent** | Schema-aware SQL generation, validation, and refinement, surfaced in a results dashboard with follow-up questions. | Azure OpenAI · Gemini · Structured outputs |
| **Automated QA agent** | LLM-based parameter extraction from lab reports, checked against rule-based thresholds to flag discrepancies. | LLM parsing · Rule validation |

[Full case studies on the portfolio ↗](https://dev-rakeshshaw.pages.dev/#work)

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

## 03 · Stack & certifications

<p align="center"><sub><b>AI &amp; RETRIEVAL</b></sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-1E1F1C?style=flat-square&logo=python&logoColor=D4B07A" alt="Python" />
  <img src="https://img.shields.io/badge/LangChain-1E1F1C?style=flat-square&logo=langchain&logoColor=D4B07A" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-1E1F1C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Qdrant-1E1F1C?style=flat-square&logo=qdrant&logoColor=D4B07A" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Azure_OpenAI-1E1F1C?style=flat-square&logo=microsoftazure&logoColor=D4B07A" alt="Azure OpenAI" />
  <img src="https://img.shields.io/badge/Google_Gemini-1E1F1C?style=flat-square&logo=googlegemini&logoColor=D4B07A" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Hugging_Face-1E1F1C?style=flat-square&logo=huggingface&logoColor=D4B07A" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Ollama-1E1F1C?style=flat-square&logo=ollama&logoColor=D4B07A" alt="Ollama" />
  <img src="https://img.shields.io/badge/Streamlit-1E1F1C?style=flat-square&logo=streamlit&logoColor=D4B07A" alt="Streamlit" />
</p>

<p align="center"><sub><b>BACKEND &amp; DATA</b></sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-1E1F1C?style=flat-square&logo=fastapi&logoColor=D4B07A" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Django-1E1F1C?style=flat-square&logo=django&logoColor=D4B07A" alt="Django" />
  <img src="https://img.shields.io/badge/Django_REST-1E1F1C?style=flat-square&logo=django&logoColor=D4B07A" alt="Django REST Framework" />
  <img src="https://img.shields.io/badge/PostgreSQL-1E1F1C?style=flat-square&logo=postgresql&logoColor=D4B07A" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MongoDB-1E1F1C?style=flat-square&logo=mongodb&logoColor=D4B07A" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-1E1F1C?style=flat-square&logo=redis&logoColor=D4B07A" alt="Redis" />
  <img src="https://img.shields.io/badge/Apache_Kafka-1E1F1C?style=flat-square&logo=apachekafka&logoColor=D4B07A" alt="Apache Kafka" />
</p>

<p align="center"><sub><b>DELIVERY &amp; PLATFORMS</b></sub></p>
<p align="center">
  <img src="https://img.shields.io/badge/Docker-1E1F1C?style=flat-square&logo=docker&logoColor=D4B07A" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-1E1F1C?style=flat-square&logo=kubernetes&logoColor=D4B07A" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitHub_Actions-1E1F1C?style=flat-square&logo=githubactions&logoColor=D4B07A" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Google_Cloud-1E1F1C?style=flat-square&logo=googlecloud&logoColor=D4B07A" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/Git-1E1F1C?style=flat-square&logo=git&logoColor=D4B07A" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-1E1F1C?style=flat-square&logo=linux&logoColor=D4B07A" alt="Linux" />
</p>

<p align="center"><sub><b>CERTIFICATIONS</b></sub></p>
<p align="center">
  <a href="https://train.qdrant.dev/certificate/QDRANT-82D0E685"><img src="https://img.shields.io/badge/Qdrant_Essentials-1E1F1C?style=flat-square&logo=qdrant&logoColor=D4B07A" alt="Qdrant Essentials certification, March 2026" /></a>
  <a href="https://train.qdrant.dev/certificate/QDRANT-C30EA579"><img src="https://img.shields.io/badge/Qdrant_Multi--Vector_Search-1E1F1C?style=flat-square&logo=qdrant&logoColor=D4B07A" alt="Qdrant Multi-Vector Search certification, April 2026" /></a>
  <a href="https://drive.google.com/file/d/1lyrrHiuLM8Jh6EEJfIKXj1ol48d3DD6y/view?usp=sharing"><img src="https://img.shields.io/badge/Advanced_RAG_CampusX-1E1F1C?style=flat-square" alt="Advanced RAG certificate, CampusX, October 2026" /></a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

## 04 · Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=dev-rakeshshaw&background=15161A&ring=D4B07A&fire=D4B07A&currStreakLabel=9AAA8E&sideLabels=A7A08F&currStreakNum=EDE6D6&sideNums=EDE6D6&dates=8A8778&hide_border=true">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com/?user=dev-rakeshshaw&background=F5F2EB&ring=B08D57&fire=B08D57&currStreakLabel=8A6B3E&sideLabels=5E5F57&currStreakNum=1E1F1C&sideNums=1E1F1C&dates=7A7A70&hide_border=true" width="92%">
  </picture>
</div>

<br>

<!-- Stats cards: public endpoint is best-effort. For reliable cards, self-host github-readme-stats and replace the host below. -->
<table align="center">
  <tr>
    <td width="50%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=dev-rakeshshaw&show_icons=true&hide_border=true&rank_icon=github&bg_color=15161A&title_color=EDE6D6&text_color=C9C2B0&icon_color=D4B07A&include_all_commits=true">
        <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=dev-rakeshshaw&show_icons=true&hide_border=true&rank_icon=github&bg_color=F5F2EB&title_color=1E1F1C&text_color=3A3A36&icon_color=8A6B3E&include_all_commits=true" />
      </picture>
    </td>
    <td width="50%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=dev-rakeshshaw&layout=compact&hide_border=true&bg_color=15161A&title_color=EDE6D6&text_color=C9C2B0&langs_count=8">
        <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dev-rakeshshaw&layout=compact&hide_border=true&bg_color=F5F2EB&title_color=1E1F1C&text_color=3A3A36&langs_count=8" />
      </picture>
    </td>
  </tr>
</table>

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

## 05 · Connect

Happy to talk about RAG architecture, agent design, and evaluation. Email or LinkedIn is the quickest way in.

<p align="center">
  <a href="https://dev-rakeshshaw.pages.dev"><img src="https://img.shields.io/badge/Portfolio-1E1F1C?style=for-the-badge&logo=googlechrome&logoColor=D4B07A" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/dev-rakeshshaw/"><img src="https://img.shields.io/badge/LinkedIn-1E1F1C?style=for-the-badge&logo=linkedin&logoColor=D4B07A" alt="LinkedIn" /></a>
  <a href="mailto:rakesh.shaw018@gmail.com"><img src="https://img.shields.io/badge/Email-1E1F1C?style=for-the-badge&logo=gmail&logoColor=D4B07A" alt="Email" /></a>
  <a href="https://github.com/dev-rakeshshaw"><img src="https://img.shields.io/badge/GitHub-1E1F1C?style=for-the-badge&logo=github&logoColor=D4B07A" alt="GitHub" /></a>
</p>

<p align="center"><img src="https://raw.githubusercontent.com/dev-rakeshshaw/dev-rakeshshaw/main/assets/divider.svg" width="100%" alt=""></p>

<p align="center">
  <sub><i>Thoughtful systems. Engineered to last.</i></sub>
  <br>
  <img src="https://komarev.com/ghpvc/?username=dev-rakeshshaw&label=PROFILE+VIEWS&color=8A6B3E&style=flat-square" alt="Profile views" />
</p>
