# Finding hidden gems in proteomics data: AI-powered dataset discovery through the PRIDE MCP server

Short communication manuscript for the journal **Proteomics**.

## Abstract

The PRIDE database is the world's largest repository for mass spectrometry-based proteomics data, hosting over 35,000 public datasets. Here we present the PRIDE MCP (Model Context Protocol) server, an open-source tool that enables Large Language Models (LLMs) to programmatically access and cross-reference proteomics data from PRIDE, ProteomeXchange, Europe PMC, and the Ontology Lookup Service (OLS). Built on Anthropic's MCP standard, the server exposes 13 specialized tools that allow AI assistants to perform multi-source searches, resolve ontology terms, retrieve dataset metadata, and correlate datasets with scientific literature -- all through natural language conversations.

## Repository contents

| File | Description |
|------|-------------|
| `main.tex` | Main manuscript (LaTeX) |
| `main.pdf` | Compiled manuscript |
| `supplementary.tex` | Supplementary information (LaTeX) |
| `supplementary.pdf` | Compiled supplementary |
| `references.bib` | Bibliography |
| `proteomics.bst` | Proteomics journal bibliography style |

## Building

```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main

pdflatex supplementary
```

## Related resources

- **PRIDE MCP server**: https://github.com/PRIDE-Archive/pride-mcp-server
- **Hosted service**: https://www.ebi.ac.uk/pride/services/pride-mcp
- **PRIDE database**: https://www.ebi.ac.uk/pride/

## Authors

Selvakumar Kamatchinathan, Suresh Hewapathirana, Asier Larrea, Chakradhar Bandla, Boma Brown-Harry, Jingwen Bai, Deepti J Kundu, Nithu Sara John, Juan Antonio Vizcaíno, Yasset Perez-Riverol

European Molecular Biology Laboratory, European Bioinformatics Institute (EMBL-EBI), Wellcome Trust Genome Campus, Hinxton, Cambridge CB10 1SD, UK
