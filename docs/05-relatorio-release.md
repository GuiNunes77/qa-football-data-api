# 📊 Relatório Final de Qualidade e Parecer (Go / No-Go)

| Metadado | Detalhe |
| :--- | :--- |
| **Projeto** | QA — Football-Data API (`qa-football-data-api`) |
| **Alvo do Teste** | Football-Data.org REST API (`https://api.football-data.org/v4`) |
| **Ciclo / Versão** | Ciclo 1 — Validação de Endpoints de Consulta v4 |
| **Responsável** | Guilherme Nunes Santana (ISTQB® CTFL) |
| **Data de Emissão** | *Em andamento* |

---

## 1. Resumo Executivo

Este documento apresenta o consolidado da execução de testes manuais exploratórios, validações de regras de negócio (`RN-01` a `RN-05`) e testes automatizados sobre os endpoints de leitura da **Football-Data.org API (v4)** (`competitions`, `standings`, `matches` e `scorers`), conforme definido em `01-plano-de-testes.md` e priorizado em `02-matriz-de-risco.md`.

---

## 2. Métricas de Execução por Risco

| ID do Risco | Área / Escopo | Casos Vinculados | Executados | Aprovados | Falharam | Bloqueados |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **RSK-01** *(Crítico)* | Classificação e Integridade Matemática (`RN-01`–`RN-03`, `RN-05`) | `CT-01`, `CT-02`, `CT-03` | *3* | *3* | *0* | *0* |
| **RSK-02** *(Alto)* | Autenticação (`X-Auth-Token`) e Plano Gratuito | `CT-04`, `CT-05`, `CT-06` | *3* | *3* | *0* | *0* |
| **RSK-03** *(Alto)* | Coerência de Partidas e Placares (`RN-04`) | `CT-07`, `CT-08` | *(x)* | *(x)* | *(x)* | *(x)* |
| **RSK-04** *(Alto)* | Filtros de Consulta (`status`, `matchday`, datas) | `CT-09`, `CT-10`, `CT-11` | *(x)* | *(x)* | *(x)* | *(x)* |
| **RSK-05** *(Alto)* | Contrato e Schema JSON | `CT-12` | *(x)* | *(x)* | *(x)* | *(x)* |
| **RSK-06** *(Médio)* | Controle de Taxa (`Rate Limit` / `HTTP 429`) | `CT-13` | *(x)* | *(x)* | *(x)* | *(x)* |
| **RSK-07** *(Baixo)* | Artilharia (`scorers`) e Recursos Inexistentes (`404`) | `CT-14` | *(x)* | *(x)* | *(x)* | *(x)* |
| **Total** | **Cobertura Geral (`CT-01` a `CT-14`)** | **14** | *6* | *6* | *(x)* | *(x)* |

---

## 3. Resumo de Defeitos e Achados (`04-bug-reports.md`)

| Severidade | Total Identificado | Abertos / Ativos | Documentados / Mitigados | Referências |
| :--- | :---: | :---: | :---: | :--- |
| **Crítica** | *(x)* | *(x)* | *(x)* | — |
| **Alta** | *(x)* | *(x)* | *(x)* | *(ex.: BUG-XX)* |
| **Média** | *(x)* | *(x)* | *(x)* | *(ex.: BUG-01)* |
| **Baixa** | *(x)* | *(x)* | *(x)* | *(ex.: BUG-02)* |

---

## 4. Premissas, Limitações e Evidências

* **Limite de Requisições (`Rate Limit`):** O plano gratuito impõe limite de requisições por minuto; a suíte automatizada utiliza controle de intervalo (*throttling*) e segregação de `FOOTBALL_API_KEY` via variáveis de ambiente/secrets para evitar falsos negativos.
* **Dinamicidade dos Dados Esportivos:** Como os dados refletem competições reais, os testes priorizam invariantes matemáticas e regras estruturais (`RN-01` a `RN-05`) em vez de valores estáticos suscetíveis a mudanças de rodada.
* **Evidências:** Capturas de tela, payloads e logs de execução estão armazenados em [`/evidences`](../evidences) e os códigos dos testes automatizados em [`/tests`](../tests).

---

## 5. Critérios de Decisão e Parecer Final

* **Critério de Aprovação (Go):** Zero defeitos de severidade **Crítica** ou **Alta** sem mitigação em `RSK-01` a `RSK-05` e 100% dos cenários críticos/altos executados.
* **Parecer do Ciclo:** *(Selecionar: **APROVADO** | **APROVADO COM RESSALVAS** | **NÃO APROVADO**)*
* **Justificativa Técnica:** *(Descrever de forma objetiva o nível de confiança nos dados consultados, o comportamento observado nas regras de negócio e o plano de acompanhamento para eventuais defeitos de severidade Média ou Baixa registrados em `04-bug-reports.md`.)*
