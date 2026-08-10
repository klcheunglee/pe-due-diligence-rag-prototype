# PE Due-Diligence RAG Prototype

A portfolio project that demonstrates the architecture and engineering foundations of a retrieval-augmented generation application for private-equity due-diligence workflows.

The project uses Python and FastAPI to provide API endpoints for document indexing and question answering. It includes document chunking, retrieval logic, source citation structures, Docker configuration and CI configuration.

All sample investment documents are synthetic and contain no confidential information.

## Project Status

This project is currently a working API prototype.

The FastAPI application and API endpoints have been implemented and tested locally. The architecture includes the components required for a RAG workflow, while the external LLM and embedding provider remains configurable.

The current implementation is designed so that Azure OpenAI, a local LLM, or another compatible provider can be connected as a future extension.

## Purpose

Private-equity and professional-services teams often need to review large volumes of fragmented information during due diligence.

This prototype explores how a RAG-based system could:

- structure investment-related documents
- retrieve relevant evidence for a user question
- provide evidence-backed responses
- preserve traceability through source references
- expose AI functionality through a REST API

Example question:

> What are the main risks that an investment committee should investigate for Alpha Manufacturing?

## Architecture

```text
Synthetic investment documents
        |
        v
Document loading
        |
        v
Text chunking
        |
        v
Embedding layer
        |
        v
Similarity retrieval
        |
        v
Top-k relevant evidence
        |
        v
LLM response layer
        |
        v
Grounded answer + source citations
        |
        v
FastAPI JSON response

