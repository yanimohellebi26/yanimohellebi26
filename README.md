# Yani Mohellebi

AI engineer, Paris and Lyon. I build LLM agents and measure how well they work.

I am an apprentice AI R&D engineer at Siemens Digital Industries Software in Lyon and a Master 2 IASD student at Université Paris Dauphine-PSL.

**Available from September 2027.**

[Website](https://www.yanimohellebi.tech) · [LinkedIn](https://www.linkedin.com/in/yani-m/) · [yanimohellebi@gmail.com](mailto:yanimohellebi@gmail.com)

## Projects

### [RAG course assistant](https://github.com/yanimohellebi26/RAG-Master1)

Answers questions on Master 1 computer science courses and cites its sources. On 60 benchmark questions with a known source passage, hybrid search beat BM25 but ranked the right passage lower than semantic search alone (MRR@10 of 0.79 against 0.91).

[Live demo](https://rag-master1.vercel.app/?lang=en) · Python, LangChain, ChromaDB, React

### [Aiguilleur](https://github.com/yanimohellebi26/aiguilleur)

An LLM gateway with an OpenAI-compatible API: quotas, team budgets, caching, and a backup model when a provider fails. With one client and simulated providers, it adds a median of 6.9 ms to an uncached call ([load tests](https://github.com/yanimohellebi26/aiguilleur/blob/main/docs/partie2.md), in French).

[Live demo](https://aiguilleur-indol.vercel.app), replaying a recorded run · Python, Redis, Cassandra

### [CypherTune](https://github.com/yanimohellebi26/verified-cypher-rewriting)

A language model rewrites slow Neo4j queries, and a checker looks for a small graph that proves the rewrite wrong. Comparing results on the target database let through 44 to 55% of the wrong rewrites; graphs proposed by a model and confirmed by execution caught all 18 held out for the test.

[Live demo](https://verified-cypher-rewriting.vercel.app) · Python, Neo4j, Vertex AI, MCP

### [Lyon Night Guide](https://github.com/yanimohellebi26/LyonByNight)

A guide to Lyon by day and by night: about 3,200 places, a map, an events calendar, group plans that friends join without an account, and an LLM assistant. On 31 held-out questions, 92% of the places it returned met every criterion.

[Live site](https://lyon-inky.vercel.app/en) · Next.js, Supabase, MapLibre, Gemini

### [3D street segmentation](https://github.com/yanimohellebi26/segmentation-semantique)

Labels every point of a street LiDAR scan. Trained on three scans of Lille and tested on a whole street in Paris, a pretrained Point Transformer V3 reaches 89.1% mIoU (mean of three runs), against 58.4% for PointNet++.

[Live demo](https://segmentation-semantique.vercel.app) · PyTorch, Point Transformer V3

### [Explainability on graphs](https://github.com/yanimohellebi26/xai-graph-neo4j)

Can a link prediction be explained by the paths of the graph? It depends on redundancy: for the transparent model, three paths explain almost everything below 30 effective paths between user and film, and almost nothing above.

[Live demo](https://xai-graph-neo4j.vercel.app/en/) · [Report (PDF, in French)](https://github.com/yanimohellebi26/xai-graph-neo4j/blob/main/rapport/rapport.pdf) · Neo4j, Cypher, scikit-learn

### [Hémicycle 12](https://github.com/yanimohellebi26/hemicycle-12)

Twelve LLM agents from seven providers debate and vote on French presidential bills, citing public reports found by RAG. In the session recorded on 22 December 2026, 56 of their 57 quotations match the retrieved text word for word.

[Live demo](https://hemicycle-12.vercel.app) · Python, LiteLLM, FastAPI, Qdrant

The other projects and my research are on [my website](https://www.yanimohellebi.tech).
