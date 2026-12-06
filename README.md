### Issues Found

1. **Stray code fences (`````) wrapping HTML badge blocks (5 places):** In the header and all four subsections of `02 / Technical toolkit`, backticks wrap the badge `<img>` tags and the closing `</p>` tags. This breaks the HTML structure and causes GitHub to render raw HTML code instead of badges (a common artifact from Pandoc/Markdown conversions).
2. **Unsupported Pandoc table syntax (`03 / Engineering interests`):** The dashed multiline table format is not supported by GitHub Flavored Markdown (GFM) and will render as broken text and horizontal rules. It needs to be converted to a standard pipe (`|`) table.
3. **Missing blank lines after `</p>` tags (`02 / Technical toolkit`):** In GFM/CommonMark, an HTML `<p>` block only ends at a blank line. Without a blank line after `</p>`, the following `**Bold heading**` lines remain inside the HTML block and render with literal asterisks instead of bold text.
4. **Hard line wraps and inconsistent list spacing:** Paragraphs, bullet items (`-   `), and the closing `<em>` tag contain mid-sentence line breaks and extra spaces after dashes. Cleaning these up makes the source easier to maintain.

---

### Fixed Markdown

```markdown
<div align="center">
  <img src="./assets/profile-banner.gif" width="100%" alt="Rakesh Shaw — Full Stack Generative AI Engineer" />

  <p>
    <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
      <img src="[https://img.shields.io/badge/GitHub-dev--rakeshshaw-30352F?style=flat-square&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-dev--rakeshshaw-30352F?style=flat-square&logo=github&logoColor=white)" alt="GitHub profile" />
    </a>
    <a href="[https://dev-rakeshshaw.pages.dev](https://dev-rakeshshaw.pages.dev)">
      <img src="[https://img.shields.io/badge/Portfolio-Visit-68745F?style=flat-square&logo=googlechrome&logoColor=white](https://img.shields.io/badge/Portfolio-Visit-68745F?style=flat-square&logo=googlechrome&logoColor=white)" alt="Portfolio" />
    </a>
    <img src="[https://komarev.com/ghpvc/?username=dev-rakeshshaw&style=flat-square&color=B66D52&label=PROFILE+VIEWS](https://komarev.com/ghpvc/?username=dev-rakeshshaw&style=flat-square&color=B66D52&label=PROFILE+VIEWS)" alt="Profile views" />
  </p>

  <img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3200&pause=1000&color=68745F&center=true&vCenter=true&width=680&lines=Generative+AI+%26+LLM+Applications;Retrieval-Augmented+Generation;Agentic+Workflows+%26+LangGraph;Python+%7C+FastAPI+%7C+Qdrant;Thoughtful+systems.+Meaningful+engineering](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3200&pause=1000&color=68745F&center=true&vCenter=true&width=680&lines=Generative+AI+%26+LLM+Applications;Retrieval-Augmented+Generation;Agentic+Workflows+%26+LangGraph;Python+%7C+FastAPI+%7C+Qdrant;Thoughtful+systems.+Meaningful+engineering)." alt="Animated introduction" />
</div>

---

## 01 / About

I'm a software developer focused on building **AI-powered applications and scalable backend systems**, with an emphasis on Generative AI, LLM integration, and intelligent information retrieval.

I enjoy connecting modern AI capabilities with practical software engineering: from document ingestion and retrieval pipelines to API services, agent workflows, and deployment.

- Building **Retrieval-Augmented Generation (RAG)** applications.
- Developing LLM-powered applications and exploring AI-agent orchestration.
- Working with vector databases, dense and sparse retrieval, and hybrid search.
- Designing backend services and API-driven architectures.
- Exploring evaluation, observability, CI/CD, and reliable deployment practices.

```python
class RakeshShaw:
    role = "Full Stack Generative AI Engineer"
    primary_language = "Python"
    focus = [
        "Generative AI",
        "RAG",
        "LLM Applications",
        "AI Agents",
        "Backend Engineering",
    ]
    currently_exploring = [
        "Agentic RAG",
        "Hybrid Retrieval",
        "LLM Evaluation",
        "AI Infrastructure",
    ]
    philosophy = "Build thoughtfully. Engineer reliably."
```

## 02 / Technical toolkit

**AI & Generative AI**

<p>
  <img src="[https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)" alt="Python" />
  <img src="[https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)" alt="LangChain" />
  <img src="[https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)" alt="LangGraph" />
  <img src="[https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)" alt="OpenAI" />
  <img src="[https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)" alt="Google Gemini" />
  <img src="[https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)" alt="Hugging Face" />
  <img src="[https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)" alt="Ollama" />
</p>

**Backend & application development**

<p>
  <img src="[https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)" alt="FastAPI" />
  <img src="[https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)" alt="Django" />
  <img src="[https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white](https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white)" alt="Django REST Framework" />
  <img src="[https://img.shields.io/badge/REST_APIs-005571?style=flat-square](https://img.shields.io/badge/REST_APIs-005571?style=flat-square)" alt="REST APIs" />
</p>

**Databases & retrieval**

<p>
  <img src="[https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)" alt="Qdrant" />
  <img src="[https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)" alt="PostgreSQL" />
  <img src="[https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)" alt="MySQL" />
  <img src="[https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)" alt="MongoDB" />
  <img src="[https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)" alt="Redis" />
</p>

**DevOps & engineering tools**

<p>
  <img src="[https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)" alt="Docker" />
  <img src="[https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)" alt="Kubernetes" />
  <img src="[https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)" alt="Git" />
  <img src="[https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)" alt="GitHub Actions" />
  <img src="[https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)" alt="Linux" />
  <img src="[https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)" alt="Visual Studio Code" />
</p>

## 03 / Engineering interests

| Domain | Areas of interest |
| :--- | :--- |
| **RAG systems** | Hybrid search, reranking, multimodal RAG, context engineering |
| **LLM applications** | Prompt engineering, structured outputs, tool/function calling |
| **AI agents** | LangGraph, agentic workflows, human-in-the-loop |
| **AI infrastructure** | Model serving, inference, LLM performance evaluation |
| **Backend engineering** | API design, asynchronous processing, distributed systems |
| **DevOps** | Containerization, CI/CD, Kubernetes, deployment strategies |

## 04 / GitHub analytics

<div align="center">
  <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
    <img height="165" src="[https://github-readme-stats.vercel.app/api?username=dev-rakeshshaw&show_icons=true&hide_border=true&rank_icon=github&theme=default&bg_color=F5F1E8&title_color=30352F&text_color=454C43&icon_color=68745F&include_all_commits=true](https://github-readme-stats.vercel.app/api?username=dev-rakeshshaw&show_icons=true&hide_border=true&rank_icon=github&theme=default&bg_color=F5F1E8&title_color=30352F&text_color=454C43&icon_color=68745F&include_all_commits=true)" alt="GitHub statistics" />
  </a>
  <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
    <img height="165" src="[https://github-readme-stats.vercel.app/api/top-langs/?username=dev-rakeshshaw&layout=compact&hide_border=true&theme=default&bg_color=F5F1E8&title_color=30352F&text_color=454C43&langs_count=8](https://github-readme-stats.vercel.app/api/top-langs/?username=dev-rakeshshaw&layout=compact&hide_border=true&theme=default&bg_color=F5F1E8&title_color=30352F&text_color=454C43&langs_count=8)" alt="Most used languages" />
  </a>
  <br />
  <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
    <img width="70%" src="[https://github-readme-streak-stats.herokuapp.com/?user=dev-rakeshshaw&hide_border=true&background=F5F1E8&ring=B66D52&fire=B66D52&currStreakLabel=68745F&sideLabels=454C43&currStreakNum=30352F&sideNums=30352F&dates=73796D](https://github-readme-streak-stats.herokuapp.com/?user=dev-rakeshshaw&hide_border=true&background=F5F1E8&ring=B66D52&fire=B66D52&currStreakLabel=68745F&sideLabels=454C43&currStreakNum=30352F&sideNums=30352F&dates=73796D)" alt="GitHub contribution streak" />
  </a>
  <br />
  <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
    <img width="95%" src="[https://github-readme-activity-graph.vercel.app/graph?username=dev-rakeshshaw&bg_color=F5F1E8&color=454C43&line=68745F&point=B66D52&area=true&hide_border=true](https://github-readme-activity-graph.vercel.app/graph?username=dev-rakeshshaw&bg_color=F5F1E8&color=454C43&line=68745F&point=B66D52&area=true&hide_border=true)" alt="GitHub contribution activity graph" />
  </a>
</div>

## 05 / Open source

I believe in learning by building, contributing, and collaborating with the developer community.

- Contributing to open-source projects.
- Exploring open-source AI infrastructure and developer tooling.
- Building and experimenting with practical Generative AI applications.

## 06 / Connect

Interested in Generative AI, RAG architectures, LLM applications, or engineering collaboration? Let's connect.

<div align="center">
  <a href="[https://github.com/dev-rakeshshaw](https://github.com/dev-rakeshshaw)">
    <img src="[https://img.shields.io/badge/GitHub-30352F?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-30352F?style=for-the-badge&logo=github&logoColor=white)" alt="GitHub" />
  </a>
  <a href="[https://dev-rakeshshaw.pages.dev](https://dev-rakeshshaw.pages.dev)">
    <img src="[https://img.shields.io/badge/Portfolio-68745F?style=for-the-badge&logo=googlechrome&logoColor=white](https://img.shields.io/badge/Portfolio-68745F?style=for-the-badge&logo=googlechrome&logoColor=white)" alt="Portfolio" />
  </a>
  <br /><br />
  <em>Thoughtful systems. Meaningful engineering. Continuous learning.</em>
</div>

```
