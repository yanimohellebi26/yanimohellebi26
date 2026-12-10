<div align="center">

# Yani Mohellebi

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=C770F0&center=true&vCenter=true&width=620&lines=AI+R%26D+Engineer+%40+Siemens+DISW;Master's+in+AI+%E2%80%94+Universit%C3%A9+de+Bourgogne;NLP+%7C+Computer+Vision+%7C+Intelligent+Agents;From+Research+to+Production" alt="Typing SVG" />

**Building AI systems that bridge academic research and industrial applications**

[![Portfolio](https://img.shields.io/badge/Portfolio-0f0b22?style=for-the-badge&logo=vercel&logoColor=white)](https://www.yanimohellebi.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yani-m/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yanimohellebi@gmail.com)

</div>

---

## About Me

```python
class YaniMohellebi:
    def __init__(self):
        self.role = "AI R&D Engineer Apprentice @ Siemens DISW, Lyon"
        self.education = "Master's in AI — Université de Bourgogne, Dijon"
        self.research = "Former intern @ LE2I Lab (3D semantic segmentation)"
        self.focus = ["NLP", "Computer Vision", "Intelligent Agents", "LLM Systems"]

    def get_stack(self):
        return {
            "languages":  ["Python", "JavaScript/TypeScript", "C", "C++", "Java", "SQL", "Cypher", "OCaml"],
            "ai_ml":      ["PyTorch", "TensorFlow", "LangChain", "LangGraph", "Hugging Face", "Scikit-learn", "OpenCV"],
            "backend":    ["FastAPI", "REST APIs", "Node.js"],
            "frontend":   ["React", "SvelteKit", "Tailwind CSS"],
            "databases":  ["PostgreSQL", "MongoDB", "Neo4j", "SQLite"],
            "devops":     ["Docker", "Git", "Linux", "Postman", "Flyway"],
        }
```

---

## Tech Stack

<div align="center">

#### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

#### AI / ML
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

#### Frameworks & Tools
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### WhyPath
Redundancy-aware, model-verified explanations for link predictions in property graphs (Neo4j). Measures how many paths really support a prediction (effective number of paths), picks the granularity of the explanation (single paths, path bundles or meta-paths), and checks with the model that it is necessary and sufficient. Studied on 3 real graphs, 4 predictors (incl. R-GCN and LightGCN) and 13 explainers (incl. GNNExplainer and PGExplainer). Companion tooling: a Neo4j plugin (Java procedures) and an MCP server that exposes the explanations to LLM agents.
<br/><sub>Python &bull; PyTorch &bull; Neo4j / Cypher &bull; Java &bull; MCP</sub>
<br/><sub><i>Research in progress — repository private until the first preprint.</i></sub>

### Hémicycle 12
Multi-agent LLM simulation of French legislative deliberation: 12 AI commissioners running on 7 different LLM providers debate and vote in structured rounds on presidential bills, grounded by retrieval (RAG) over French institutional and economic reports. Opinion and coalition dynamics are analysed with DeGroot convergence, Shannon entropy, Sarle's bimodality and an influence graph (PageRank, Louvain).
<br/><sub>Python &bull; LiteLLM &bull; FastAPI &bull; Qdrant &bull; PostgreSQL &bull; NetworkX &bull; Docker</sub>
<br/><sub><i>Research master's thesis — repository private for now.</i></sub>

</td>
<td width="50%" valign="top">

### [Explainability on Graphs (Neo4j)](https://github.com/yanimohellebi26/xai-graph-neo4j)
Can a prediction be explained from the graph itself? Link prediction on a Neo4j property graph (enriched MovieLens) with a temporal protocol and leakage checks, a transparent path model in Cypher and a black box (FastRP + logistic regression). Seven explanation strategies (neighbours, paths, path bundles, meta-paths, occlusion, counterfactual) are scored on necessity, sufficiency, stability, size and cost.
<br/><sub>Python &bull; Neo4j 5 + GDS &bull; Cypher &bull; scikit-learn &bull; Docker</sub>
<br/><sub>[Report (PDF)](https://github.com/yanimohellebi26/xai-graph-neo4j/blob/main/rapport/rapport.pdf) &bull; [Executed notebook](https://github.com/yanimohellebi26/xai-graph-neo4j/blob/main/notebooks/XAI_Graph_Colab_execute.ipynb)</sub>
<br/>[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yanimohellebi26/xai-graph-neo4j/blob/main/notebooks/XAI_Graph_Colab.ipynb)

### [RAG-Master1](https://github.com/yanimohellebi26/RAG-Master1)
RAG teaching assistant for Master 1 computer-science courses: query rewriting, hybrid search (BM25 + embeddings), re-ranking, cited sources and an automatic evaluation pipeline. Study tools (quizzes, flashcards, mind maps) and MCP servers to pull in external content.
<br/><sub>Python &bull; LangChain &bull; ChromaDB &bull; OpenAI &bull; Flask &bull; React</sub>

</td>
</tr>
</table>

### More projects

- [**3D Semantic Segmentation**](https://github.com/yanimohellebi26/segmentation-semantique) — semantic segmentation of urban scenes (Dijon, Paris, Lille) from annotated point clouds with PointNet and PointNet++. <sub>PyTorch &bull; CloudCompare</sub>
- [**Exam Cheating Detection**](https://github.com/yanimohellebi26/detection_triche) — flags suspicious behaviour from video (face detection) and audio analysis, with a web interface. <sub>OpenCV &bull; MediaPipe &bull; FastAPI &bull; React</sub>
- [**The Mind**](https://github.com/yanimohellebi26/the_mind) — networked multiplayer card game with an AI player trained with XGBoost on 10,000 simulated games; TCP sockets with mutex synchronisation. <sub>C &bull; Python &bull; XGBoost &bull; SDL2</sub>

> See all my projects on my [portfolio](https://www.yanimohellebi.tech).

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=yanimohellebi26&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f0b22&title_color=C770F0&icon_color=C770F0&text_color=f4f4ff" height="170" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=yanimohellebi26&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f0b22&title_color=C770F0&text_color=f4f4ff&langs_count=8" height="170" alt="Top Languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=yanimohellebi26&theme=tokyonight&hide_border=true&background=0f0b22&ring=C770F0&fire=C770F0&currStreakLabel=C770F0" alt="GitHub Streak" />

</div>

---

## What I'm Working On

<table>
<tr>
<td width="50%">

**@ Siemens DISW** (Oct 2025 - Oct 2027)
- Intelligent agent architectures with LangChain & LangGraph
- NLP & Computer Vision for industrial applications
- REST APIs and system integrations
- Graph databases (Neo4j / Cypher)

</td>
<td width="50%">

**@ Universite de Bourgogne**
- Advanced Machine Learning & Deep Learning
- Natural Language Processing
- Computer Vision
- AI research and applied projects

</td>
</tr>
</table>

---

<div align="center">

> *"Artificial intelligence is not an end in itself, but a means to solve tomorrow's challenges."*

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-C770F0?style=for-the-badge&logo=vercel&logoColor=white)](https://www.yanimohellebi.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yani-m/)

![Profile Views](https://komarev.com/ghpvc/?username=yanimohellebi26&color=C770F0&style=for-the-badge)

</div>
