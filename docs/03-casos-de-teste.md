# 🧪 Casos de Teste — Football-Data API (v4)

Cenários modelados em formato **BDD (`Dado / Quando / Então`)** rastreados aos riscos (`RSK-01` a `RSK-07`) e regras de negócio (`RN-01` a `RN-05`).

---

## CT-01 — Cálculo de Pontos e Jogos Disputados na Classificação
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 — `GET /v4/competitions/{code}/standings`, HTTP `200 OK`, cálculo `points` e `playedGames` conferido)
* **Evidência:** [`evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png`](../evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png)
* **Risco / Regra:** `RSK-01` (🔴 Crítico) | `RN-01`, `RN-02`
* **Tipo:** Positivo / Integridade Matemática
* **Dado** que possuo uma `FOOTBALL_API_KEY` válida e uma competição ativa no plano gratuito (ex.: `BSA` ou `PL`)
* **Quando** envio `GET /v4/competitions/{code}/standings` com o header `X-Auth-Token`
* **Então** a resposta deve retornar HTTP `200` e, para cada time na tabela, `points` deve ser igual a `(won * 3) + (draw * 1)` e `playedGames` deve ser igual a `won + draw + lost`.

## CT-02 — Cálculo de Saldo de Gols e Ordenação da Tabela
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 — `GET /v4/competitions/{code}/standings`, HTTP `200 OK`, `goalDifference` validado e tabela retornada por `position`)
* **Evidência:** [`evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png`](../evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png)
* **Risco / Regra:** `RSK-01` (🔴 Crítico) | `RN-03`, `RN-05`
* **Tipo:** Positivo / Caso de Borda (saldo zero/negativo e empates)
* **Dado** que a consulta `GET /v4/competitions/{code}/standings` retorna a classificação completa
* **Quando** inspeciono cada linha da tabela de classificação
* **Então** `goalDifference` deve ser igual a `goalsFor - goalsAgainst` (incluindo valores negativos ou zero) e os itens devem estar ordenados de forma crescente por `position`.

## CT-03 — Caso de Borda: Clube sem Pontos ou com Empate em Pontos
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 - `GET /v4/competitions/{code}/standings`, HTTP `200 OK`, sem valores nulos ou negativos e ordenados por `position`)
* **Evidência:** [`evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png`](../evidences/ct-01-02-03-standings-math-pass-standings-edge-cases.png)
* **Risco / Regra:** `RSK-01` (🔴 Crítico) | `RN-01`, `RN-05`
* **Tipo:** Borda
* **Dado** que a tabela de classificação contém clubes com pontuação igual ou zerada
* **Quando** valido os campos `points`, `won`, `draw`, `lost` e `position`
* **Então** nenhum campo numérico obrigatório deve ser nulo ou negativo, e `position` deve permanecer única e crescente sem duplicidade.

## CT-04 — Autenticação com Token Válido
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 — `GET /v4/competitions`, HTTP `200 OK`, lista de competições retornada com sucesso)
* **Evidência:** [`evidences/ct-04-auth-valid-token-200.png`](../evidences/ct-04-auth-valid-token-200.png)
* **Risco / Regra:** `RSK-02` (🟠 Alto)
* **Tipo:** Positivo
* **Dado** que informo o header `X-Auth-Token` com uma chave válida
* **Quando** executo `GET /v4/competitions`
* **Então** a API deve retornar HTTP `200` com a lista de competições disponíveis.

## CT-05 — Autenticação com Token Ausente ou Inválido
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 — `GET /v4/competitions`, HTTP `400 Bad Request`)
* **Evidência:** [`evidences/ct-05-auth-invalid-token-400.png`](../evidences/ct-05-auth-invalid-token-400.png)
* **Risco / Regra:** `RSK-02` (🟠 Alto)
* **Tipo:** Negativo
* **Dado** que envio uma requisição para `GET /v4/competitions` sem o header `X-Auth-Token` ou com um token inválido/expirado
* **Quando** recebo a resposta da API
* **Então** o acesso não deve ser autorizado (`400`, `401` ou `403` conforme especificado) e a mensagem de erro não deve expor stack trace ou dados internos.

## CT-06 — Consulta a Recurso Restrito no Plano Gratuito
* **Status da Execução:** ✅ **Aprovado** (07/12/2026 - `GET /v4/competitions`, HTTP `403`, `competition_code` não disponível no plano gratuito)
* **Evidência:** [`evidences/ct-06-invalid-standing-403.PNG`](../evidences/ct-06-invalid-standing-403.PNG)
* **Risco / Regra:** `RSK-02` (🟠 Alto)
* **Tipo:** Negativo / Permissão
* **Dado** que utilizo uma chave do plano gratuito
* **Quando** solicito uma competição ou recurso não habilitado no plano atual
* **Então** a API deve responder com status de restrição/acesso negado (`403` ou `404`) de forma consistente e documentada.

## CT-07 — Coerência de Placar em Partidas Finalizadas (`FINISHED`)
* **Status da Execução:** 🚫 **Bloqueado por Restrição de Plano / Massa de Dados** (08/12/2026)
* **Evidências:** 
  * [`evidences/ct-06-restricted-subresource-403.png`](../evidences/ct-06-restricted-subresource-403.png) (Bloqueio `403` nos subrecursos `/competitions/{code}/matches`)
  * [`evidences/ct-07-matches-empty-window.png`](../evidences/ct-07-matches-empty-window.png) (Retorno `200 OK` com `count: 0` na rota raiz `/v4/matches`)
* **Risco / Regra:** `RSK-03` (🟠 Alto) | `RN-04`
* **Tipo:** Positivo / Borda (`0x0`)
* **Dado** que consulto `GET /v4/competitions/{code}/matches?status=FINISHED`
* **Quando** avalio o objeto `score.fullTime` das partidas retornadas
* **Então** todas as partidas devem possuir `status == "FINISHED"` e placares numéricos inteiros (`home` e `away` não nulos), incluindo empates `0x0`.
* **Resultado Obtido & Observação Técnica:**
  1. Os endpoints granulares por competição (`GET /v4/competitions/BSA/matches` e `GET /v4/competitions/PL/matches`) retornaram **HTTP `403 Forbidden`** (`"The resource you are looking for is restricted and apparently not within your permissions"`), confirmando restrição de assinatura do plano gratuito para subrecursos aninhados.
  2. Como alternativa, foi testada a rota raiz `GET /v4/matches`, que retornou **HTTP `200 OK`**, porém com `resultSet.count: 0` e `matches: []` na janela disponível do plano gratuito, impossibilitando a verificação matemática de placares encerrados (`HOME_TEAM` / `AWAY_TEAM` / `DRAW`) sem elevar o nível da assinatura.

## CT-08 — Coerência de Placar em Partidas Agendadas (`SCHEDULED`)
* **Status da Execução:** 🚫 **Bloqueado por Restrição de Plano / Massa de Dados** (14/12/2026)
* **Evidências:** [`evidences/ct-08-restricted-subresource-403.png`](../evidences/ct-08-restricted-subresource-403.png) (Bloqueio `403` nos subrecursos `/competitions/{code}/matches`)
* **Risco / Regra:** `RSK-03` (🟠 Alto) | `RN-04`
* **Tipo:** Positivo
* **Dado** que consulto `GET /v4/competitions/{code}/matches?status=SCHEDULED`
* **Quando** avalio o objeto `score.fullTime` das partidas ainda não realizadas
* **Então** todas as partidas devem possuir `status == "SCHEDULED"` e placares nulos (`null`) em `score.fullTime.home` e `score.fullTime.away`.

## CT-09 — Filtro por Rodada (`matchday`) Válida e Inválida
* **Status da Execução:** 🚫 **Bloqueado por Restrição de Plano / Massa de Dados** (14/12/2026)
* **Evidências:** [`evidences/ct-08-restricted-subresource-403.png`](../evidences/ct-08-restricted-subresource-403.png) (Bloqueio `403` nos subrecursos `/competitions/{code}/matches`)
* **Risco / Regra:** `RSK-04` (🟠 Alto)
* **Tipo:** Positivo e Negativo / Valor Limite
* **Dado** que consulto `GET /v4/competitions/{code}/matches`
* **Quando** informo `matchday` válido (ex.: `matchday=1`) ou inválido/fora do intervalo (ex.: `matchday=999` ou `matchday=abc`)
* **Então** para `matchday=1` devem retornar apenas partidas da 1ª rodada; para parâmetros inválidos a API deve retornar erro (`400` ou `404`) ou lista vazia conforme o parâmetro.

## CT-10 — Filtro por Intervalo de Datas (`dateFrom` e `dateTo`)
* **Status da Execução:** 🚫 **Bloqueado por Restrição de Plano / Massa de Dados** (14/12/2026)
* **Evidências:** [`evidences/ct-08-restricted-subresource-403.png`](../evidences/ct-08-restricted-subresource-403.png) (Bloqueio `403` nos subrecursos `/competitions/{code}/matches`)
* **Risco / Regra:** `RSK-04` (🟠 Alto)
* **Tipo:** Positivo e Negativo / Borda
* **Dado** que consulto `GET /v4/competitions/{code}/matches` passando `dateFrom` e `dateTo`
* **Quando** envio um intervalo válido ou um intervalo invertido (`dateFrom` posterior a `dateTo`)
* **Então** para intervalo válido todas as partidas retornadas devem estar dentro do período; para intervalo invertido a API deve rejeitar (`400`) ou retornar sem violar o intervalo.

## CT-11 — Combinação de Filtros (`status` + `matchday`)
* **Status da Execução:** 🚫 **Bloqueado por Restrição de Plano / Massa de Dados** (14/12/2026)
* **Evidências:** [`evidences/ct-08-restricted-subresource-403.png`](../evidences/ct-08-restricted-subresource-403.png) (Bloqueio `403` nos subrecursos `/competitions/{code}/matches`)
* **Risco / Regra:** `RSK-04` (🟠 Alto)
* **Tipo:** Positivo
* **Dado** que envio `GET /v4/competitions/{code}/matches?matchday=1&status=FINISHED`
* **Quando** recebo o payload de resposta
* **Então** cada partida retornada deve satisfazer simultaneamente `matchday == 1` e `status == "FINISHED"`.

## CT-12 — Validação de Contrato / Schema JSON nos Endpoints Principais
* **Status da Execução:** ✅ **Aprovado** (14/12/2026 - `/competitions`, `/standings` e `/matches`, HTTP `200`)
* **Evidência:**
  * [`evidences/ct-12-competitions-200.png`](../evidences/ct-12-competitions-200.png)
  * [`evidences/ct-12-matchs-200.png`](../evidences/ct-12-matchs-200.png)
  * [`evidences/ct-12-standings-200.png`](../evidences/ct-12-standings-200.png)
* **Risco / Regra:** `RSK-05` (🟠 Alto)
* **Tipo:** Contrato
* **Dado** que recebo respostas `200` de `/competitions`, `/standings` e `/matches`
* **Quando** valido a estrutura e os tipos dos campos principais
* **Então** todos os objetos e propriedades obrigatórias devem existir com os tipos esperados (`string`, `integer`, `array`, `object`).

## CT-13 — Comportamento ao Exceder o Rate Limit (`HTTP 429`)
* **Status da Execução:** ✅ **Aprovado** (14/12/2026 - HTTP `429`)
* **Evidência:** [`evidences/ct-13-rate-limit-429.png`](../evidences/ct-13-rate-limit-429.png)
* **Risco / Regra:** `RSK-06` (🟡 Médio)
* **Tipo:** Borda / Resiliência
* **Dado** que possuo uma chave do plano gratuito com limite por minuto
* **Quando** disparo requisições sequenciais acima do limite permitido em curto intervalo
* **Então** a API deve retornar HTTP `429 Too Many Requests` sem derrubar ou corromper respostas válidas anteriores.

## CT-14 — Competição Inexistente (`404`) e Consulta de Artilharia (`scorers`)
* **Status da Execução:** ⚠️ Parcialmente Aprovado / Bloqueado (14-12-2026 - `invalid_competition`, HTTP `404`, `/scores`, HTTP `403`)
* **Evidência:**
  * [`evidences/ct-14a-invalid-competition-404.png`](../evidences/ct-14a-invalid-competition-404.png)
  * [`evidences/ct-14b-scorers-response-403.png`](../evidences/ct-14b-scorers-response-403.png)
* **Risco / Regra:** `RSK-07` (🟢 Baixo)
* **Tipo:** Negativo e Positivo
* **Dado** que consulto um código de competição inexistente (`GET /v4/competitions/INVALID_CODE/standings`) ou a artilharia de uma competição válida (`GET /v4/competitions/{code}/scorers`)
* **Quando** analiso o retorno da API
* **Então** o código inexistente deve retornar HTTP `404 Not Found` e a artilharia válida deve retornar HTTP `200` com lista estruturada de artilheiros (`scorers`).
