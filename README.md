<div align="center">

# ⚽ QA — Football-Data API

**Engenharia de Qualidade, Estratégia de Testes e Automação de API REST (Football-Data.org v4)**

[![ISTQB CTFL](https://img.shields.io/badge/ISTQB®-CTFL%20v4.0-00A859?style=flat-square)](https://www.linkedin.com/in/guilherme-nunes-santana-66b487219)
[![API](https://img.shields.io/badge/Target-Football--Data%20API%20v4-1E88E5?style=flat-square)](https://www.football-data.org/)
[![Stack](https://img.shields.io/badge/Stack-.NET%20%7C%20xUnit%20%7C%20Postman-512BD4?style=flat-square)](#)

</div>

---

## 🎯 Sobre o Projeto

Este repositório apresenta um ciclo completo de **Quality Assurance (QA)** aplicado à API pública **Football-Data.org (v4)**. O objetivo é demonstrar a atuação de ponta a ponta de um Analista de Testes: desde a análise de requisitos, levantamento de riscos e modelagem de cenários até a execução exploratória, documentação de defeitos e automação de testes de contrato e regras de negócio.

### Escopo Validado
* **Autenticação e Autorização:** Comportamento do header `X-Auth-Token` (chaves válidas, ausentes, inválidas e restrições de plano gratuito).
* **Integridade Matemática e Esportiva:** Consistência dos cálculos nas tabelas de classificação (pontos, vitórias, empates, derrotas, saldo de gols e critérios de ordenação).
* **Filtros e Parâmetros de Consulta:** Combinação de parâmetros como `status` (`SCHEDULED`, `LIVE`, `FINISHED`, `POSTPONED`), `matchday` e intervalos de datas (`dateFrom` / `dateTo`).
* **Contrato e Schema JSON:** Validação da estrutura, tipagem e obrigatoriedade de campos nos payloads de competições, partidas, classificações e artilharia.
* **Resiliência e Tratamento de Erros:** Respostas da API diante de recursos inexistentes (`404`), parâmetros malformados (`400`) e limite de requisições por minuto (`429 Too Many Requests`).

---

## 🧠 Regras de Negócio e Oráculos de Teste

Para garantir que os dados retornados pela API sejam confiáveis, foram definidos os seguintes oráculos matemáticos e de domínio:

| ID | Regra de Negócio Validada | Critério de Aprovação |
| :--- | :--- | :--- |
| **RN-01** | **Cálculo de Pontos** | `points == (won * 3) + (draw * 1)` para todos os clubes na tabela. |
| **RN-02** | **Total de Partidas** | `playedGames == won + draw + lost`. |
| **RN-03** | **Saldo de Gols** | `goalDifference == goalsFor - goalsAgainst`. |
| **RN-04** | **Coerência de Placar por Status** | Partidas `FINISHED` possuem placar numérico válido; partidas `SCHEDULED` retornam placar nulo (`null`). |
| **RN-05** | **Ordenação da Classificação** | Lista ordenada de forma estritamente crescente pelo atributo `position` (1º ao último colocado). |

---

## 📂 Estrutura do Repositório

```text
qa-football-data-api/
├── docs/
│   ├── 01-plano-de-testes.md       # Objetivo, escopo, estratégia e critérios de entrada/saída
│   ├── 02-matriz-de-risco.md       # Classificação de impacto x probabilidade (baseada em ISTQB)
│   ├── 03-casos-de-teste.md        # Cenários funcionais, negativos e de borda (BDD / Gherkin)
│   ├── 04-bug-reports.md           # Registro de defeitos, inconsistências e ambiguidades
│   └── 05-relatorio-release.md     # Métricas consolidadas e parecer final de qualidade
├── evidences/                      # Capturas do Postman, payloads reais e logs de execução
├── tests/                          # Suíte de testes automatizados de API (C# / .NET + xUnit)
├── .github/workflows/              # Pipeline de integração contínua (CI)
└── README.md
