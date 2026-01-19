
![Docs Status](https://img.shields.io/badge/Docs-Active-green?style=for-the-badge&logo=gitbook)
![Stack](https://img.shields.io/badge/Tech-Laravel%20%7C%20Vue%20%7C%20n8n-blue?style=for-the-badge)
![Maintainer](https://img.shields.io/badge/Maintainer-William%20Wendling%20Veiga-black?style=for-the-badge)

> **Single Source of Truth (SSOT):** Centralização da documentação técnica, regras de negócio e fluxos de automação da nossa infraestrutura.

---

## 🚀 Acesso Rápido à Documentação

Toda a documentação detalhada vive na **Wiki** deste repositório. O README serve apenas como índice.

### [👉 CLIQUE AQUI PARA ACESSAR A WIKI 👈](../../wiki)

---

## 🗺️ Mapa da Documentação

Abaixo está a estrutura macro de como nosso conhecimento está organizado.

```mermaid
graph LR
    %% --- Nó Central (Círculo Duplo) ---
    root((🧠 Docs Hub))
    style root fill:#2d3436,stroke:#fff,stroke-width:4px,color:#fff

    %% --- Nível 1: Categorias (Arredondadas) ---
    root --- Projects(🏗️ Big Projects)
    root --- Auto(⚡ Automação n8n)
    root --- Standards(📏 Padrões)

    %% Cores do Nível 1
    style Projects fill:#0984e3,stroke-width:0px,color:#fff
    style Auto fill:#FF0000,stroke-width:0px,color:#fff
    style Standards fill:#fdcb6e,stroke-width:0px,color:#000

    %% --- Nível 2: Itens (Círculos Menores) ---
    %% Projetos
    Projects --- P1(Laravel + Vue)
    Projects --- P2(Python Data)
    Projects --- P3(Setup Local)
    
    style P1 fill:#74b9ff,stroke-width:0px,color:#000
    style P2 fill:#74b9ff,stroke-width:0px,color:#000
    style P3 fill:#74b9ff,stroke-width:0px,color:#000

    %% Automação
    Auto --- A1(Workflows JSON)
    Auto --- A2(Webhooks)
    Auto --- A3(Credenciais)

    style A1 fill:#ff7675,stroke-width:0px,color:#000
    style A2 fill:#ff7675,stroke-width:0px,color:#000
    style A3 fill:#ff7675,stroke-width:0px,color:#000

    %% Padrões
    Standards --- S1(Git Flow)
    Standards --- S2(Code Style)

    style S1 fill:#ffeaa7,stroke-width:0px,color:#000
    style S2 fill:#ffeaa7,stroke-width:0px,color:#000
