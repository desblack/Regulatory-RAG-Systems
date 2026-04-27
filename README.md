# Regulatory RAG System

A retrieval-augmented generation system designed for regulated industries. Built to answer complex compliance questions with verifiable citations to actual regulatory documents — not the training data of a general-purpose model.

> **Implementation note:** This repository contains the project description, architecture overview, and capability summary. Source code, prompt templates, evaluation suite, exact retrieval parameters, and deployment configuration are maintained in a private repository. Available for technical review during interview processes under appropriate confidentiality.

---

## The Problem This Solves

Pharmaceutical, medical device, clinical research, and passenger rail organizations cannot deploy AI that hallucinates. A general-purpose LLM that confidently misstates 21 CFR Part 11, EU GMP Annex 11, or 49 CFR Part 213 creates real compliance exposure — 483 observations, warning letters, FRA violations, delayed approvals, or worse.

This system is built on a different premise. It is not permitted to answer from training data. Every response is generated only from passages retrieved from a curated regulatory corpus, and every passage is cited with the source document and page number. An auditor, quality reviewer, or trainmaster can verify each answer in seconds.

The distinction matters. In a regulated environment, the cost of a wrong answer is not a bad customer experience. It is a regulatory finding.

---

## What It Does

A user submits a natural-language question. The system retrieves the most relevant passages from a controlled document corpus, evaluates retrieval confidence, and either generates an answer grounded entirely in the retrieved passages — with citations — or returns "insufficient information in the provided documents" rather than guessing.

Sample queries the system handles across both domains:

**Pharmaceutical and Life Sciences:**
- "What does 21 CFR Part 11 require for electronic signatures on a master production record?"
- "What audit trail review frequency does FDA expect for chromatography data systems?"
- "How does ALCOA+ apply to electronic records under EU GMP Annex 11?"
- "When can an out-of-specification result be invalidated for batch release purposes?"

**Passenger Rail:**
- "What is the maximum authorized speed for Class 3 track operating under a slow order?"
- "What inspection frequency applies to Tier I passenger equipment?"
- "What constitutes adequate roadway worker protection under controlled track working limits?"
- "What hours-of-service limitations apply to passenger train crews?"

---

## Domains Covered

The corpus spans two regulated industries that share remarkably similar documentation patterns: hierarchical regulations, cross-referenced subsections, agency guidance documents that interpret the regulations, and industry-standard implementation frameworks.

**Pharmaceutical and Life Sciences** — Federal regulations governing current good manufacturing practice, electronic records, and good laboratory practice. FDA guidance documents covering data integrity, electronic systems, and computer software assurance. International guidance from the European Medicines Agency, the UK's Medicines and Healthcare products Regulatory Agency, the World Health Organization, and the Pharmaceutical Inspection Co-operation Scheme. ICH quality risk management guidelines.

**Passenger Rail** — Federal Railroad Administration regulations covering track safety standards, passenger equipment, roadway worker protection, locomotive safety, signal and train control systems, operating practices, hours of service, emergency preparedness, and engineer and conductor certification. FRA compliance manuals that show how field inspectors apply the regulations.

The same architecture serves both domains. Metadata filtering keeps responses scoped to the relevant regulatory framework, but the core retrieval and generation logic is domain-agnostic. This generalization is the actual portfolio piece — the system demonstrates that a single well-designed RAG architecture can serve any regulated industry where the institutional knowledge lives in controlled documents.

---

## Architecture (High Level)

The system uses the standard four-component RAG pattern with several upgrades that separate it from tutorial-grade implementations.

**Document ingestion.** Regulatory PDFs are processed through a chunking strategy specifically tuned to preserve the cross-references that pervade regulatory text. Generic chunking routinely splits a citation away from the rule it cites, producing useless retrieval results. The configuration used here is calibrated for the structural characteristics of regulatory documents and is not the off-the-shelf default any tutorial provides.

**Embedding.** Open-source embedding model running locally on Apple Silicon GPU. No per-query API cost during ingestion or query time. Embedding dimensionality and model selection were chosen after benchmarking several candidates against a held-out evaluation set.

**Hybrid retrieval.** Dense semantic search runs alongside BM25 keyword search, and results are combined through reciprocal rank fusion. This single change improves recall measurably on queries that contain exact regulatory citations, specialized terminology, or part numbers — exactly the queries regulated-industry users actually submit.

**Cross-encoder re-ranking.** Initial retrieval returns a candidate set that is then re-scored by a cross-encoder model before being passed to the LLM. The re-ranker evaluates each candidate against the query in a more computationally expensive but substantially more precise way than the initial vector similarity score allows.

**Confidence-gated generation.** The system evaluates retrieval similarity and re-ranker scores against calibrated thresholds. Below threshold, the system refuses to answer. This refusal behavior is the single most important capability in a regulated environment, and it is the behavior most portfolio RAG projects fail to implement. An LLM that gracefully says "I do not have sufficient information in the provided documents to answer this" is far more valuable than an LLM that always produces an answer.

**Generation.** Pluggable backend supporting both local models for routine queries and cloud LLMs for queries that require deeper reasoning. The application makes the routing decision based on query characteristics rather than asking the user to choose.

---

## Evaluation

The system is evaluated continuously against a held-out question set using an industry-standard RAG evaluation framework that measures three dimensions:

| Metric | What It Measures |
|---|---|
| **Faithfulness** | Does the generated answer match what the retrieved passages actually say? |
| **Answer relevance** | Did the response actually address the question that was asked? |
| **Context precision** | Were the retrieved passages actually relevant to the question? |

Performance targets and current scores are tracked privately and are available for discussion during interview processes. The evaluation methodology is more interesting than the raw scores: a RAG system that scores 0.85 on faithfulness with a properly constructed evaluation set is more trustworthy than one that scores 0.95 on a poorly constructed one.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Vector database | ChromaDB (local persistence) |
| Local model serving | Ollama on Apple Silicon |
| Embedding model | Local open-source model |
| Re-ranking model | Cross-encoder |
| Cloud LLM API | Anthropic Claude |
| Backend API | FastAPI with rate limiting and per-tenant cost ceilings |
| Frontend | Streamlit |
| Evaluation framework | Ragas |
| Deployment target | Containerized for cloud platform deployment |

---

## Skills Demonstrated

- End-to-end RAG architecture design and implementation
- Domain-specific corpus curation across two regulated industries
- Hybrid retrieval combining semantic and lexical search components
- Cross-encoder re-ranking for precision optimization
- Confidence calibration and graceful refusal behavior
- LLM evaluation methodology and continuous assessment
- Local-and-cloud hybrid model serving for cost optimization
- Production deployment with rate limiting, cost controls, and observability
- Regulatory subject matter expertise applied directly to AI system design

The last item matters. Most engineers who can build a RAG system cannot tell you why a chunk that splits a regulatory citation across a boundary will fail. Most regulatory professionals who understand that problem cannot build the system. The intersection is rare, and it is what regulated employers are willing to pay for.

---

## Why I Built This

I have spent years working in regulated environments — teaching 49 CFR Part 213, NORAC operating rules, MW-1000 track safety standards, and Roadway Worker Protection to track foremen, and applying GxP data integrity principles in pharmaceutical data work. Every regulated organization I have worked with has the same problem: the rules exist, they are written down, and they are clear, but the gap between knowing the rule exists and having the rule in your hand at the moment you need it is where incidents happen and findings get written.

This system closes that gap. It is the proof of concept I would deploy first at any regulated organization that wants to give its workforce trustworthy AI assistance without compromising compliance.

---

## Status

In active development. Core retrieval pipeline operational across both domains. Evaluation suite in progress. Public deployment planned with appropriate rate limiting and access controls.

---

## Roles This Project Speaks To

This project demonstrates the capabilities required for AI Solution Architect, Technical Architect, Enterprise Architect, and AI Engineering roles in regulated industries — pharmaceutical, life sciences, medical device, clinical research, transportation, and financial services. It also demonstrates readiness for technical training and consulting engagements where AI systems must operate within regulatory constraints.

---

## Contact

Available for interview discussions, technical deep-dives, and consulting engagements.

- **LinkedIn:** https://www.linkedin.com/in/desarael-black/
- **Email:** desaraelblack@yahoo.com
- **Portfolio:** https://www.astrosynthai.com/

---

*This README describes a portfolio project. The implementation is proprietary and not published publicly. Recruiters and hiring managers requesting a technical walkthrough are welcome to schedule a session.*

