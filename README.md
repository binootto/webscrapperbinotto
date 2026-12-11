# Web Scraper Binotto

API de extração web híbrida (**httpx + Playwright + BeautifulSoup4**) construída com **FastAPI**, com interface interativa (`/app`), paginação automática, extração estruturada por seletores CSS/atributos, exportação de dados (**CSV**, **XLSX** e **HTML**) e guia completo em `index.html`.

---

## Visão Geral e Casos de Uso

### Quando o Web Scraper Brilha
* Coleta estruturada de tabelas, catálogos, listagens e páginas com paginação (`next_page_selector` e `max_pages`).
* Páginas dinâmicas renderizadas via JavaScript, com espera de seletor (`wait_for_selector`) ou rolagem progressiva (`scroll_steps`).
* Modo híbrido rápido: tenta coleta leve via `httpx` primeiro e recorre ao **Playwright (Chromium headless)** quando necessário.
* Exportação direta para planilhas (`XLSX` com formatação e filtro automático, e `CSV` UTF-8 com BOM para Excel) ou captura do código-fonte `HTML`.

### Quando Não Vale a Pena ou Não Deve Ser Usado
* Sites protegidos por login, CAPTCHAs complexos ou bloqueios anti-bot severos sem permissão/fluxo autorizado.
* Coleta em massa sem respeito a `robots.txt`, termos de uso, limites de requisição ou normas de privacidade/direitos autorais.
* Tarefas simples onde uma API oficial pública já entrega os dados prontos em JSON.

### Perfis Profissionais que se Beneficiam
* **Analista de Compras e Suprimentos:** Monitoramento de fornecedores, catálogos públicos e especificações.
* **Analista de Dados e BI:** Coleta de tabelas e bases tabulares para consolidação, limpeza e análise.
* **Especialista de E-commerce e Pricing:** Acompanhamento de vitrines, categorias e atributos de produtos.
* **Marketing, SEO e Prospecção B2B:** Mapeamento de títulos, meta-informações, links e diretórios públicos.
* **Analista de RH e Recrutamento:** Levantamento de vagas públicas e perfis de mercado.
* **Desenvolvedor de Automação (RPA) e IA:** Coleta de conteúdo textual ou estruturado para pipelines e testes locais.

---

## Tecnologias Utilizadas

* **Python 3.12+ & `venv`:** Ambiente isolado para execução local (com atenção à compatibilidade de pacotes no WSL2).
* **FastAPI & Uvicorn:** Servidor ASGI, rotas REST (`/health`, `/`, `/app`, `/scrape`, `/export/csv`, `/export/xlsx`, `/export/html`) e documentação automática.
* **Pydantic:** Validação de parâmetros de requisição e limites de segurança (`max_pages`, `scroll_steps`, `max_items`, `timeout_ms`).
* **httpx & Playwright (Chromium):** Requisições HTTP assíncronas rápidas e renderização de navegador headless com bloqueio opcional de mídia (`block_media`).
* **BeautifulSoup4 & lxml:** Parsing de HTML e extração via seletores CSS (incluindo `::attr(nome)` e múltiplos valores com `[]`).
* **Jinja2, HTML5, CSS3 & JavaScript:** Renderização de `scraper.html` em `/app` e guia interativo em `index.html`.
* **openpyxl:** Geração de arquivos `.xlsx` com cabeçalho estilizado, congelamento de painel e auto-filtro.

---

## Arquitetura do Sistema

```text
[Frontend: /app (scraper.html) ou Guia (index.html)]
                       │
                       ▼  (HTTP POST /scrape, /export/*)
         [Backend FastAPI (app/main.py)]
                       │
                       ▼  (Validação SSRF + URL pública)
       [Motor Híbrido (app/scraper_engine.py)]
             ├──► httpx (coleta rápida em páginas estáticas)
             └──► Playwright Chromium (JS, scroll, wait_for_selector)
                       │
                       ▼  (BeautifulSoup4 + lxml)
       [Extração, Paginação e Exportação CSV/XLSX/HTML]