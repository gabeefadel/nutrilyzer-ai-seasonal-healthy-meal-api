
```markdown
# 🥗 Nutrilyzer AI: Seasonal Healthy Meal API

[English Version](#-nutrilyzer-ai-seasonal-healthy-meal-api) | [Versão em Português](#-nutrilyzer-ai-api-de-planejamento-alimentar-sazonal)

---

# 🥗 Nutrilyzer AI: Seasonal Healthy Meal API

**Nutrilyzer AI** is a robust backend service developed with **Python** and **FastAPI** that leverages Artificial Intelligence to generate personalized meal plans. The technical standout of this project is the integration with the **Model Context Protocol (MCP)**, allowing the system to adapt recommendations based on **user location** and **food seasonality**, ensuring accessible and sustainable recipes[cite: 1, 2, 3].

## 🚀 Overview
This API was designed to serve as the intelligence engine for a desktop interface. It processes biometric data, fitness goals, and preferences to deliver a complete nutritional guide, including detailed recipes and an intelligent shopping list[cite: 1, 2, 3].

## 🏆 MCP & Context Certification
This project implements the **Model Context Protocol (MCP)** to enhance LLM recommendations:
*   **Regional Intelligence**: MCP provides data on typical ingredients from the user's specific region[cite: 1, 2, 3].
*   **Seasonal Awareness**: Filters recipes based on harvest cycles, reducing costs and increasing nutritional quality[cite: 1, 2, 3].
*   **Agent Protocol**: Demonstrates the use of MCP to connect LLMs to external data sources in a structured manner[cite: 1, 2, 3].

## 🛠️ Tech Stack
*   **Language**: Python 3.10+[cite: 1, 2, 3]
*   **Framework**: FastAPI (Async & High Performance)[cite: 1, 2, 3]
*   **Database**: MongoDB (NoSQL for profiles and history)[cite: 1, 2, 3]
*   **AI/LLM**: OpenAI GPT-4 / LangChain (Menu generation engine)[cite: 1, 2, 3]
*   **Context Layer**: Model Context Protocol (MCP)[cite: 1, 2, 3]
*   **Validation**: Pydantic v2[cite: 1, 2, 3]

## 🏗️ MVP Structure (API Only)
```text
nutrilyzer-api/
├── app/
│   ├── api/v1/endpoints/  # Generation and User routes
│   ├── core/              # Config, Security, and MCP Client
│   ├── models/            # MongoDB Schemas (Motor/Beanie)
│   ├── schemas/           # Pydantic Models (Request/Response)
│   ├── services/          # Business logic and LLM integration
│   └── main.py            # Application entry point
├── .env                   # Environment variables
└── requirements.txt       # Project dependencies
```

## 🔄 System Flowchart
```mermaid
graph TD
    A[User Form] -->|POST /generate| B{FastAPI}
    B --> C[MCP Service: Regional Context]
    C -->|Seasonal Ingredients| D[LLM Service: Menu Generation]
    D --> E[Calorie Calculation & Recipes]
    E --> F[Shopping List Generator]
    F --> G[(MongoDB: Persistence)]
    G --> H[Structured JSON Return]
```

## 📡 API Specification
### Generate Personalized Menu
`POST /api/v1/meals/generate`

**Request Body (Input):**
```json
{
  "name": "Gabriella",
  "age": 28,
  "weight": 65,
  "height": 168,
  "goal": "muscle_gain",
  "preferences": ["vegan", "high_protein"],
  "location": "Curitiba, Brazil"
}
```

**API Output:**
*   Complete menu (Breakfast, lunch, dinner, snacks).
*   Detailed recipe for each dish.
*   Calorie count per meal.
*   Consolidated shopping list.
*   Seasonality note (Justification of ingredients chosen via MCP).

## 🎯 MVP Features
- [x] Ingestion of biometric data and fitness goals[cite: 1, 2, 3].
- [x] LLM integration for creative menu generation[cite: 1, 2, 3].
- [x] MCP connector for real-time regional data retrieval[cite: 1, 2, 3].
- [x] Generation history persistence in MongoDB[cite: 1, 2, 3].

---

# 🥗 Nutrilyzer AI: API de Planejamento Alimentar Sazonal

O **Nutrilyzer AI** é uma API robusta desenvolvida em **Python** e **FastAPI** que utiliza Inteligência Artificial para gerar planos alimentares personalizados. O diferencial técnico deste projeto é a integração com o **Model Context Protocol (MCP)**, que permite ao sistema adaptar as recomendações de acordo com a **localização do usuário** e a **sazonalidade dos alimentos**, garantindo receitas acessíveis e sustentáveis[cite: 1, 2, 3].

## 🚀 Visão Geral
Esta API foi projetada para servir como o motor de inteligência de uma interface desktop. Ela processa dados biométricos, objetivos e preferências para entregar um guia nutricional completo, incluindo receitas detalhadas e lista de compras inteligente[cite: 1, 2, 3].

## 🏆 MCP & Certificação de Contexto
Este projeto implementa o **Model Context Protocol (MCP)** para elevar o nível das recomendações do LLM:
*   **Inteligência Regional**: O MCP fornece dados sobre ingredientes típicos da região do usuário[cite: 1, 2, 3].
*   **Consciência Sazonal**: Filtra receitas baseadas no que está em época de colheita, reduzindo custos e aumentando a qualidade nutricional[cite: 1, 2, 3].
*   **Protocolo de Agente**: Demonstra o uso de MCP para conectar LLMs a fontes de dados externas de forma estruturada[cite: 1, 2, 3].

## 🛠️ Stack Tecnológica
*   **Linguagem**: Python 3.10+[cite: 1, 2, 3]
*   **Framework**: FastAPI (Assíncrono e de alta performance)[cite: 1, 2, 3]
*   **Banco de Dados**: MongoDB (Armazenamento NoSQL para perfis e históricos)[cite: 1, 2, 3]
*   **IA/LLM**: OpenAI GPT-4 / LangChain (Engine de geração de menus)[cite: 1, 2, 3]
*   **Contexto**: Model Context Protocol (MCP)[cite: 1, 2, 3]
*   **Validação**: Pydantic v2[cite: 1, 2, 3]

## 🏗️ Estrutura do MVP (API Only)
```text
nutrilyzer-api/
├── app/
│   ├── api/v1/endpoints/  # Rotas de geração e usuários
│   ├── core/              # Configurações, Segurança e Cliente MCP
│   ├── models/            # Esquemas do MongoDB (Motor/Beanie)
│   ├── schemas/           # Modelos Pydantic (Request/Response)
│   ├── services/          # Lógica de negócio e integração LLM
│   └── main.py            # Ponto de entrada da aplicação
├── .env                   # Variáveis de ambiente
└── requirements.txt       # Dependências do projeto
```

## 🔄 Fluxograma do Sistema
```mermaid
graph TD
    A[Formulário do Usuário] -->|POST /generate| B{FastAPI}
    B --> C[Serviço MCP: Contexto Regional]
    C -->|Ingredientes da Estação| D[Service LLM: Geração de Menu]
    D --> E[Cálculo Calórico e Receitas]
    E --> F[Gerador de Lista de Compras]
    F --> G[(MongoDB: Persistência)]
    G --> H[Retorno JSON estruturado]
```

## 📡 Especificação da API
### Gerar Menu Personalizado
`POST /api/v1/meals/generate`

**Corpo da Requisição (Input):**
```json
{
  "nome": "Gabriella",
  "idade": 28,
  "peso": 65,
  "altura": 168,
  "objetivo": "ganho_de_massa",
  "preferencias": ["vegano", "alto_teor_proteico"],
  "localizacao": "Curitiba, Brasil"
}
```

**Saída da API (Output):**
*   Menu completo (café, almoço, jantar, lanches).
*   Receita detalhada para cada prato.
*   Contagem calórica por refeição.
*   Lista de compras consolidada.
*   Nota de sazonalidade (Justificativa dos ingredientes escolhidos via MCP).

## 🎯 Funcionalidades MVP
- [x] Ingestão de dados biométricos e metas fitness[cite: 1, 2, 3].
- [x] Integração com LLM para criação de menus criativos[cite: 1, 2, 3].
- [x] Conector MCP para busca de dados regionais em tempo real[cite: 1, 2, 3].
- [x] Persistência de histórico de gerações no MongoDB[cite: 1, 2, 3].

---
*Developed with focus on AI Engineering and Clean Architecture.*
```