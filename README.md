# CoP CT&I-PE — Community of Practice in Science, Technology & Innovation (Pernambuco)

**Live site:** https://gerorsch.github.io/site-teste-/

Static website for a Community of Practice on Science, Technology & Innovation in Pernambuco, Brazil. It presents dashboards and infographics built from **CAPES** (graduate faculty) and **Scopus** (scientific output) data for faculty at UFRPE, UFPE and UPE.

## Features

- **Dashboards** of faculty and publication metrics per institution (Chart.js), with expandable charts on fixed scales
- **Compare institutions** side by side
- **Ask in natural language**: NL → SPARQL queries run fully in the browser over an RDF knowledge graph (`data/grafo.ttl`), using Oxigraph compiled to WebAssembly
- No backend: everything is served as static files from GitHub Pages

## Data

| File | Content |
|---|---|
| `data/grafo.ttl` | RDF knowledge graph (faculty, institutions, Scopus metrics) |
| `data/dados_*.json` | Aggregated metrics per institution (UFRPE, UFPE, UPE) |
| `data/resumo.json` | Summary indicators |

The data pipeline (CAPES + Scopus → OML ontology → RDF) lives in [gerorsch/gic](https://github.com/gerorsch/gic).

## Stack

HTML · CSS · JavaScript · Chart.js · RDF/Turtle · SPARQL · Oxigraph (WASM) · GitHub Pages

## Context

Developed in the *Information and Knowledge Management* course of the B.Sc. in Computer Science at the Federal Rural University of Pernambuco (UFRPE).
