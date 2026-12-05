# Agentic RAG for Clinical Summarisation

This project answers questions about clinical summarisation using
academic papers and generates a Markdown report from web research.

## How to Explore the Project

1. Open `analysis.ipynb` and run the cells from top to bottom.
   It covers PDF retrieval with FAISS, PCA visualisation, and a
   comparison of embedding-based search with TF-IDF on 230 chunks.
2. Open `crewai_research.ipynb` with the `Python (CrewAI)` kernel.
   It uses Tavily to search the web and CrewAI with Groq to
   summarise the findings and generate a report.
3. Open `clinical_summarisation_report.md` to read the sample report.

Enter API keys only in the hidden prompts when the notebooks request them.