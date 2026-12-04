# 📋 Plano de Testes — Football-Data API (v4)

| Metadado | Detalhe |
| :--- | :--- |
| **Projeto** | QA — Football-Data API (`qa-football-data-api`) |
| **Alvo do Teste** | Football-Data.org REST API (`https://api.football-data.org/v4`) |
| **Autor** | Guilherme Nunes Santana (ISTQB® CTFL) |
| **Versão** | 1.0 |

---

## 1. Objetivo
Garantir a confiabilidade, conformidade de contrato JSON, coerência de filtros e integridade matemática dos dados esportivos retornados pelos endpoints públicos de consulta da **Football-Data.org API (v4)**.

---

## 2. Escopo

### 2.1 Dentro do Escopo (In Scope)
* **Endpoints de Consulta:**
  * `GET /v4/competitions` (listagem de competições disponíveis)
  * `GET /v4/competitions/{code}/standings` (tabela de classificação)
  * `GET /v4/competitions/{code}/matches` (listagem e filtro de partidas)
  * `GET /v4/competitions/{code}/scorers` (artilharia da competição)
* **Autenticação:** Validação do header `X-Auth-Token` (token válido, ausente, inválido e acesso a recursos restritos do plano gratuito).
* **Regras de Negócio Esportivas:** Consistência matemática de pontos, jogos disputados, saldo de gols, ordenação da tabela e coerência de placar conforme status da partida (`RN-01` a `RN-05`).
* **Filtros e Parâmetros:** Validação de `status`, `matchday`, `dateFrom` e `dateTo` (cenários válidos, inválidos e valores limite).
* **Resiliência HTTP:** Tratamento adequado para `400 Bad Request`, `401/403`, `404 Not Found` e `429 Too Many Requests` (`rate limit`).

### 2.2 Fora do Escopo (Out of Scope)
* **Operações de Escrita (`POST`, `PUT`, `DELETE`):** A API alvo é exclusivamente de leitura.
* **Endpoints Exclusivos de Planos Pagos:** Recursos restritos que retornam bloqueio de assinatura no plano gratuito serão validados apenas quanto ao status de restrição.
* **Testes de Carga e Estresse:** Não serão executados testes de volume massivo para respeitar os limites de uso da API pública de terceiros.
* **Interface Gráfica (UI):** O escopo concentra-se exclusivamente na camada de serviço/API.

---

## 3. Estratégia e Abordagem de Teste

### 3.1 Tipos e Técnicas Aplicadas
* **Testes Funcionais de API (Caixa-Preta):** Validação de respostas e regras de negócio a partir da documentação oficial.
* **Particionamento de Equivalência e Análise de Valor Limite:** Aplicados a intervalos de datas, números de rodada (`matchday`), placares zerados (`0x0`) e limites de paginação/filtros.
* **Testes de Contrato (Schema Validation):** Verificação de tipos de dados, campos obrigatórios e estrutura de objetos aninhados.
* **Testes Exploratórios (Timeboxed):** Sessões de 30 minutos focadas em combinações atípicas de parâmetros e tratamento de erros.

### 3.2 Oráculos de Teste
* `RN-01`: `points == (won * 3) + (draw * 1)`
* `RN-02`: `playedGames == won + draw + lost`
* `RN-03`: `goalDifference == goalsFor - goalsAgainst`
* `RN-04`: Partidas `FINISHED` possuem placar numérico não nulo; partidas `SCHEDULED` possuem placar nulo (`null`).
* `RN-05`: A lista `standings[].table` está ordenada de forma crescente por `position`.

---

## 4. Ambiente, Ferramentas e Massa de Dados
* **Ambiente Alvo:** Produção pública da API (`https://api.football-data.org/v4`).
* **Autenticação:** Chave gratuita fornecida via variável de ambiente `FOOTBALL_API_KEY`.
* **Ferramentas:**
  * **Postman:** Exploração inicial, organização de coleções e captura de payloads de evidência.
  * **C# / .NET + xUnit + HttpClient:** Automação da suíte de regressão e validação de regras/contratos.
  * **GitHub Actions:** Execução automatizada em pipeline de CI.
* **Massa de Dados:** Competições acessíveis no plano gratuito (ex.: Campeonato Brasileiro Série A `BSA`, Premier League `PL`, UEFA Champions League `CL`).

---

## 5. Critérios de Entrada, Saída e Suspensão

### 5.1 Critérios de Entrada (Entry Criteria)
* Chave `FOOTBALL_API_KEY` ativa e validada.
* Endpoints principais respondendo com disponibilidade básica (`smoke check`).
* Matriz de Risco (`02-matriz-de-risco.md`) e Casos de Teste (`03-casos-de-teste.md`) revisados.

### 5.2 Critérios de Saída (Exit Criteria)
* 100% dos cenários classificados como **Risco Crítico e Alto** executados.
* Suíte automatizada executando de forma determinística (sem falhas intermitentes por `rate limit`).
* Todos os defeitos ou ambiguidades identificados devidamente documentados em `04-bug-reports.md` com evidências.
* Relatório final de qualidade (`05-relatorio-release.md`) publicado.

### 5.3 Critérios de Suspensão e Retomada
* **Suspensão:** Indisponibilidade externa da API (`502`/`503`) por mais de 15 minutos ou bloqueio temporário da cota da conta de teste.
* **Retomada:** Restabelecimento do serviço ou renovação da janela de requisições.

---

## 6. Riscos e Mitigações do Planejamento

| Risco Operacional | Impacto | Mitigação |
| :--- | :--- | :--- |
| **Rate Limit do plano gratuito (10 req/min)** | Falha em cadeia na execução rápida da suíte automatizada (`HTTP 429`). | Implementar controle de intervalo (`throttling`) entre requisições na suíte automatizada e reaproveitar payloads quando possível. |
| **Dinamicidade dos dados em tempo real** | Alteração de placares/posições durante jogos ao vivo (`LIVE`). | Validar regras relacionais/matemáticas (`RN-01` a `RN-05`) em vez de valores fixos hard-coded de pontuação. |
| **Exposição acidental da API Key** | Comprometimento da credencial no repositório público. | Uso exclusivo de variáveis de ambiente locais e `GitHub Secrets` no CI. |
