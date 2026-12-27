# AGENTS.md — Delta do Projeto (`TCE-GO-2027`)

> **Hub Central:** `C:\Users\thiag\agent-hub` (regras globais, skill `markdown-pdf-pipeline`, workflow `workflows/rag-audit-loop.md` e regras `python-fastapi.md`).

## Pastas e Arquivos Ignorados (Obrigatório)
- **NÃO ler, listar, modificar, processar ou incluir** em buscas, análises ou comandos as pastas arquivadas:
  - `resources/`
  - `resources/old-pdf/`
  - `resources/old-html/`
  - `_legacy_agent_backup/`
- Exceto quando houver solicitação explícita do usuário.

## Stack e Estrutura
- **Conteúdo:** Cadernos de estudo em Markdown (`docs/conhecimentos_gerais/`, `docs/conhecimentos_especificos_b02_ti/`, `docs/conhecimentos_especificos_a01_tecnico_administrativo/`) publicados via GitHub Pages (`.github/workflows/pages.yml`).
- **Build & Extração:** Python 3.12 (`src/build/`, `src/extraction/`, `src/injection/`, `src/utils/`) + Node `puppeteer-core` com Edge headless para PDFs (`templates/`).
- **Auditoria RAG 1:1:** Usar o workflow global `workflows/rag-audit-loop.md` com:
  - `<DOCS_DIR>`: `docs/conhecimentos_especificos_b02_ti/`
  - `<RAG_DB>`: `data/banco_vetorial_rag.db`
  - `<SOURCE_JSON>`: `data/banco_questoes_v3.json`
  - `<REPORT_FILE>`: `docs/relatorios/relatorio_auditoria_cadernos_rag.md`
  - `<DOMAIN_FILTER_SQL>`: filtro de cargos de TI (`tecnologia`, `informática`, `sistemas`, `computação`, `infraestrutura`, `desenvolvimento`, `dados`, `ti`).
