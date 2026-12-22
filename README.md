<div align="center">

# Yani Mohellebi

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=4F9BD9&center=true&vCenter=true&width=620&lines=AI+R%26D+apprentice+%40+Siemens;M2+IASD+%40+Paris+Dauphine-PSL;LLM+agents+%7C+RAG+%7C+Graph+explainability" alt="Typing SVG" />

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
        self.role = "AI R&D engineer, apprentice @ Siemens Digital Industries Software, Lyon"
        self.education = "M2 IASD @ Université Paris Dauphine-PSL (2026-2027)"
        self.research = "Former research intern @ LE2I lab, Dijon (3D point clouds)"
        self.focus = ["LLM agents", "RAG", "Evaluation", "Graph explainability"]
        self.looking_for = "Full-time AI engineer role from September 2027"

    def get_stack(self):
        return {
            "languages":  ["Python", "JavaScript/TypeScript", "C", "C++", "Java", "SQL", "Cypher"],
            "ai_ml":      ["PyTorch", "LangChain", "LangGraph", "Hugging Face", "Scikit-learn", "OpenCV"],
            "backend":    ["FastAPI", "REST APIs", "Node.js"],
            "frontend":   ["React", "SvelteKit", "Tailwind CSS"],
            "databases":  ["PostgreSQL", "Neo4j", "SQLite"],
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
Explains link predictions on graphs and verifies with the model that each explanation is necessary and sufficient. Studied on 3 graphs and 4 predictors, including R-GCN and LightGCN. The code (Python library, Neo4j plugin, MCP server) stays private until the preprint.
<br/><sub>Python &bull; PyTorch &bull; Neo4j GDS &bull; Java &bull; MCP</sub>
<br/><sub><i>Paper in preparation.</i></sub>

### [Hémicycle 12](https://github.com/yanimohellebi26/hemicycle-12)
Twelve AI commissioners, served by seven LLM providers and grounded by RAG in French institutional reports, debate and vote on the bills of the presidential race. Opinion dynamics are measured round by round: DeGroot convergence, Shannon entropy, polarisation, influence graph (PageRank, Louvain). Part of my master's research thesis.
<br/><sub>Python &bull; LiteLLM &bull; FastAPI &bull; Qdrant &bull; PostgreSQL &bull; NetworkX &bull; D3.js</sub>
<br/><sub>[Live demo](https://hemicycle-12.vercel.app) &bull; first version: [12 Angry Agents](https://github.com/yanimohellebi26/12_angry_man_geopol)</sub>

### [Aiguilleur](https://github.com/yanimohellebi26/aiguilleur)
LLM gateway with an OpenAI-compatible API, placed between applications and model providers. For each call it checks the API key and the quota, routes to the cheapest model for the task unless the application names one, and reuses a cached answer when it can. Otherwise it reserves the cost on the team budget and fails over to a backup model when a provider is down. Accepted calls are logged, and agent sessions get a full trace. Redis holds what every call reads; Cassandra keeps the reference data and the logs. Load-tested on a laptop with simulated providers: up to 2,037 cached requests per second. Started as a NoSQL course project at Paris Dauphine-PSL.
<br/><sub>Python &bull; Starlette &bull; Redis &bull; Cassandra &bull; Docker &bull; Streamlit</sub>
<br/><sub>[Live demo](https://aiguilleur-indol.vercel.app) (replay of a recorded run) &bull; [Report (PDF, in French)](https://github.com/yanimohellebi26/aiguilleur/blob/main/rapport/rapport.pdf)</sub>

</td>
<td width="50%" valign="top">

### [Explainability on Graphs (Neo4j)](https://github.com/yanimohellebi26/xai-graph-neo4j)
Can a prediction be explained from the graph itself? Link prediction on a Neo4j property graph (enriched MovieLens) with a temporal protocol and leakage checks, a transparent path model in Cypher and a black box (FastRP + logistic regression). Seven explanation strategies (neighbours, paths, path bundles, meta-paths, occlusion, counterfactual) are scored on necessity, sufficiency, stability, size and cost.
<br/><sub>Python &bull; Neo4j 5 + GDS &bull; Cypher &bull; scikit-learn &bull; Docker</sub>
<br/><sub>[Report (PDF)](https://github.com/yanimohellebi26/xai-graph-neo4j/blob/main/rapport/rapport.pdf) &bull; [Executed notebook](https://github.com/yanimohellebi26/xai-graph-neo4j/blob/main/notebooks/XAI_Graph_Colab_execute.ipynb)</sub>
<br/><sub>[Live demo](https://xai-graph-neo4j.vercel.app)</sub> [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yanimohellebi26/xai-graph-neo4j/blob/main/notebooks/XAI_Graph_Colab.ipynb)

### [RAG-Master1](https://github.com/yanimohellebi26/RAG-Master1)
RAG teaching assistant for Master 1 computer-science courses: query rewriting, hybrid search (BM25 + embeddings), re-ranking, cited sources and an automatic evaluation pipeline. Study tools (quizzes, flashcards, mind maps) and MCP servers to pull in external content.
<br/><sub>Python &bull; LangChain &bull; ChromaDB &bull; OpenAI &bull; Flask &bull; React</sub>
<br/><sub>[Live demo](https://rag-master1.vercel.app)</sub>

</td>
</tr>
</table>

### More projects

- [**CineAgent**](https://github.com/yanimohellebi26/cineAgent): five LLM agents rewrite the ending of a film from a "what if", then a critic scores it. [Live demo](https://cineagent-sigma.vercel.app). <sub>Python &bull; LangGraph &bull; Gemini</sub>
- [**Sea Sight**](https://github.com/yanimohellebi26/ais): team master's project (9 contributors) that loads NOAA AIS ship data into PostGIS and serves a traffic map, dashboards and an ETL control panel. [Live demo](https://sea-sight-delta.vercel.app). <sub>Python &bull; Spring Boot &bull; React &bull; MapLibre &bull; PostGIS</sub>
- [**3D Semantic Segmentation**](https://github.com/yanimohellebi26/segmentation-semantique): labels every point of street LiDAR scans (Paris-Lille-3D, 9 classes). Point Transformer V3, fine-tuned from the pretrained Utonia weights on three Lille scans, reaches 91.2% mIoU on the whole Paris street, against 58.1% for PointNet++ trained on the same scans. [Live demo](https://segmentation-semantique.vercel.app). <sub>PyTorch &bull; Point Transformer V3 &bull; PointNet++ &bull; NumPy</sub>
- [**Exam Cheating Detection**](https://github.com/yanimohellebi26/detection_triche): lists the passages of an exam video a proctor should check: candidate out of frame, several faces, face too close, head turned. <sub>OpenCV (YuNet) &bull; FastAPI &bull; React</sub>
- [**The Mind**](https://github.com/yanimohellebi26/the_mind): networked multiplayer card game with an AI player trained with XGBoost on simulated games; TCP sockets with mutex synchronisation. <sub>C &bull; Python &bull; XGBoost &bull; SDL2</sub>

> See all my projects on my [portfolio](https://www.yanimohellebi.tech).

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=yanimohellebi26&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f0b22&title_color=4F9BD9&icon_color=4F9BD9&text_color=f4f4ff" height="170" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=yanimohellebi26&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f0b22&title_color=4F9BD9&text_color=f4f4ff&langs_count=8" height="170" alt="Top Languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=yanimohellebi26&theme=tokyonight&hide_border=true&background=0f0b22&ring=4F9BD9&fire=4F9BD9&currStreakLabel=4F9BD9" alt="GitHub Streak" />

</div>

---

## What I'm Working On

<table>
<tr>
<td width="50%">

**@ Siemens Digital Industries Software** (Oct 2025 - Sep 2027)
- Lead developer of a multi-agent merge-request reviewer (LangGraph) used by 14 teams
- GitLab MCP server and an offline benchmark of the reviewer
- A team assistant that answers from meetings, tickets and code, citing its sources

</td>
<td width="50%">

**@ Université Paris Dauphine-PSL** (M2 IASD, 2026-2027)
- Deep learning, reinforcement learning, generative AI
- NLP and computer vision
- Agentic AI, large-scale ML

</td>
</tr>
</table>

---

<div align="center">

> *"Artificial intelligence is not an end in itself, but a means to solve tomorrow's challenges."*

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-4F9BD9?style=for-the-badge&logo=vercel&logoColor=white)](https://www.yanimohellebi.tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yani-m/)

![Profile Views](https://komarev.com/ghpvc/?username=yanimohellebi26&color=4F9BD9&style=for-the-badge)

</div>
