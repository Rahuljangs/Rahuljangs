![Pink morning light on snow-covered peaks above a still mountain lake](assets/alpenglow.jpg)

I’m a data scientist at **IBM**, previously at **Red Hat**. I build search systems and AI agents in Python. Lately I’ve been exploring how to restart a language model without making it read the same prompt twice.

## <img src="assets/peaks.svg" width="32" height="32" align="absmiddle" alt=""> At work

**Sales Assistant** · I built search across 12+ sources for a LangGraph agent that helps sales teams research accounts. I connected reporting tools through MCP and kept Salesforce sessions separate by organization.

**Search infrastructure** · I cut refresh time for an index of 600,000+ document chunks from **4–5 hours to 3–4 minutes** by reusing embeddings for unchanged content. That’s **over 98% less time** and **about 95% lower daily processing costs**. I also tuned pgvector to bring mean search time from **3.4 s to 1.1 s** across 42 test queries, with about 97% agreement on the top six results.

**ADLC Agent** · I built a local coding agent that reads a Jira ticket, looks up past engineering decisions and proposes a plan. After approval, it writes and tests a patch in an isolated Docker workspace.

<details>
<summary>Earlier work and background</summary>

I started at Red Hat as a data science apprentice, where I built an assistant that helped security reviewers match known vulnerabilities to software components. Before that, I interned in AI research at SwitchOFF and software development at Bosch, and took on freelance data engineering projects.

I studied computer science and engineering with a focus on AI and machine learning at REVA University, graduating in 2024.

</details>

## <img src="assets/plane.svg" width="32" height="32" align="absmiddle" alt=""> Projects

**Retrieval and inference**

- [**ContextLoft**](https://github.com/Rahuljangs/contextloft) restores a model’s KV cache after a restart when the prompt prefix matches. [Demo](https://github.com/Rahuljangs/contextloft#install-and-try-it)
- [**QueryTessera**](https://github.com/Rahuljangs/querytessera) indexes passages by the questions they answer and returns the source text. [Notebook](https://github.com/Rahuljangs/querytessera/blob/main/examples/techqa/querytessera_public_demo.ipynb)
- [**AtomicRAG**](https://github.com/Rahuljangs/atomicrag) connects facts across documents through shared entities. [500-question comparison](https://github.com/Rahuljangs/agentic-graph-rag/blob/main/results/hotpotqa/evaluation_summary.json).
- [**WASP Runtime**](https://github.com/Rahuljangs/wasp-runtime) tests how converting dense layers to sparse ones affects GPT-2’s predictions.
- [**Reach Research**](https://github.com/Rahuljangs/reach-research) extracts text from web pages and PDFs while preserving its source.

**Beyond language models**

- [**Image Evidence 3D**](https://github.com/Rahuljangs/image-evidence-3d) measures objects in photos and reconstructs depth from two camera views.
- [**Qubience**](https://qubience.com/) lets you compare quantum circuit results before and after error mitigation.
- [**ReeKnee**](https://github.com/Rahuljangs/ReKnee) is a mobile prototype for tracking ACL recovery, exercises and reminders.

## <img src="assets/journal.svg" width="32" height="32" align="absmiddle" alt=""> Research, talks and writing

I co-authored [**Behavioral Memory for Tool Orchestration**](https://theioes.org/conference/ijcaci2026/page/ijcaci-2026-program-schedule#:~:text=Behavioral%20Memory%20for%20Tool%20Orchestration) with Mehvash Khan and Harsh Kumar. The paper, accepted at **IJCACI 2026**, explores how an agent can plan its next tool call using examples that worked before.

At [Data Science Summit AI 2026](https://ml.dssconf.pl/#agenda), I co-presented *Graph Meets Agent* and *The Self-Evolving Orchestrator*.

- [Can a RAG index find its own evidence?](https://medium.com/@rahuljangir2992/source-echo-audit-can-your-rag-index-find-its-own-evidence-d68ccf544537)
- [Merging noisy text chunks in a RAG pipeline](https://medium.com/@rahuljangir2992/semantic-chunk-merging-a-different-approach-to-handling-noisy-unordered-data-in-rag-pipelines-ed3bd38f4599)
- [Generating questions to improve semantic search](https://medium.com/@rahuljangir2992/enhancing-semantic-search-accuracy-with-synthetic-question-generation-dadd97c99553)
- [Extracting tables and text from PDFs with Docling and Unstructured](https://medium.com/@rahuljangir2992/docling-or-unstructured-choosing-the-right-ai-for-extracting-tables-and-text-from-pdfs-ec875aafb459)

---

[LinkedIn](https://www.linkedin.com/in/rahul-jangir-/) &nbsp; · &nbsp; [Medium](https://medium.com/@rahuljangir2992) &nbsp; · &nbsp; [All repositories](https://github.com/Rahuljangs?tab=repositories)
