# ⚠️ Matriz de Risco — Football-Data API (v4)

| Metadado | Detalhe |
| :--- | :--- |
| **Projeto** | QA — Football-Data API (`qa-football-data-api`) |
| **Documento Vinculado** | `docs/01-plano-de-testes.md` |
| **Autor** | Guilherme Nunes Santana (ISTQB® CTFL) |
| **Base Metodológica** | Teste Baseado em Risco (Risk-Based Testing — ISTQB® CTFL) |

---

## 1. Critérios de Classificação

### 1.1 Escala de Probabilidade e Impacto
* **Alta (3):** Alta complexidade de cálculo/filtro, dependência de múltiplas variáveis ou impacto direto na confiabilidade dos dados exibidos ao usuário final e quebra de contrato com clientes consumidores.
* **Média (2):** Comportamento secundário ou filtro específico onde uma falha degrada a experiência, mas não inviabiliza o uso principal da API.
* **Baixa (1):** Cenários de baixa ocorrência, metadados acessórios ou falhas cosméticas sem impacto funcional crítico.

### 1.2 Matriz de Severidade do Risco (`Probabilidade x Impacto`)

| Probabilidade \ Impacto | Baixo (1) | Médio (2) | Alto (3) |
| :--- | :---: | :---: | :---: |
| **Alta (3)** | 🟡 Médio (3) | 🟠 Alto (6) | 🔴 Crítico (9) |
| **Média (2)** | 🟢 Baixo (2) | 🟡 Médio (4) | 🟠 Alto (6) |
| **Baixa (1)** | 🟢 Baixo (1) | 🟢 Baixo (2) | 🟡 Médio (3) |

---

## 2. Mapeamento e Priorização dos Riscos do Produto

| ID | Funcionalidade / Endpoint | Descrição do Risco | Prob. | Imp. | Nível de Risco | Estratégia de Mitigação e Cobertura |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **RSK-01** | **Tabela de Classificação** (`GET /competitions/{code}/standings`) | Inconsistência matemática entre pontos, vitórias, empates, derrotas e saldo de gols (`RN-01`, `RN-02`, `RN-03`), gerando classificação incorreta. | Alta (3) | Alto (3) | 🔴 **Crítico (9)** | Automatizar validação matemática em 100% dos clubes retornados na tabela e verificar ordenação por `position` (`RN-05`). |
| **RSK-02** | **Autenticação e Autorização** (Header `X-Auth-Token`) | API permitir acesso a recursos restritos sem token ou retornar mensagens internas/stack trace em falhas de autenticação. | Média (2) | Alto (3) | 🟠 **Alto (6)** | Executar testes negativos com token ausente, inválido, malformado e recursos fora do plano gratuito (`401`/`403`). |
| **RSK-03** | **Coerência de Partidas e Placares** (`GET /competitions/{code}/matches`) | Partida `FINISHED` retornar placar nulo ou partida `SCHEDULED` exibir placar preenchido (`RN-04`), corrompendo histórico de jogos. | Média (2) | Alto (3) | 🟠 **Alto (6)** | Validar obrigatoriedade e nulidade do objeto `score.fullTime` conforme o atributo `status` da partida. |
| **RSK-04** | **Filtros Combinados de Consulta** (`status`, `matchday`, `dateFrom`, `dateTo`) | Filtros serem ignorados silenciosamente ou retornarem registros fora do intervalo/status solicitado, especialmente em datas invertidas. | Alta (3) | Médio (2) | 🟠 **Alto (6)** | Aplicar Análise de Valor Limite e Particionamento de Equivalência em datas, rodadas válidas/inválidas e status combinados. |
| **RSK-05** | **Contrato e Schema JSON** (Todos os endpoints) | Alteração silenciosa de nomes de campos, tipagem inesperada (ex.: string no lugar de inteiro) ou ausência de nós obrigatórios. | Média (2) | Alto (3) | 🟠 **Alto (6)** | Implementar validação estrutural de schema/contrato nos testes automatizados de API. |
| **RSK-06** | **Controle de Taxa (`Rate Limit`)** (Todos os endpoints) | Excesso de requisições retornar erro genérico `500` em vez de `429 Too Many Requests` ou omitir orientação de espera. | Alta (3) | Baixo (1) | 🟡 **Médio (3)** | Executar teste controlado de limite de requisições e implementar *throttling* na suíte automatizada. |
| **RSK-07** | **Artilharia e Metadados** (`GET /competitions/{code}/scorers` e `/competitions`) | Duplicidade de atletas, contagem inconsistente de gols ou retorno vazio sem tratamento claro para códigos inexistentes (`404`). | Baixa (1) | Médio (2) | 🟢 **Baixo (2)** | Cobrir com testes funcionais básicos de estrutura, ordenação de gols e tratamento de `404 Not Found`. |

---

## 3. Diretriz de Execução Baseada em Risco

1. **Prioridade 1 (🔴 Crítico e 🟠 Alto — `RSK-01` a `RSK-05`):** Cobertura obrigatória tanto nos casos de teste documentados (`03-casos-de-teste.md`) quanto na suíte automatizada de regressão no CI. Nenhuma release é recomendada se houver falha aberta nesses itens.
2. **Prioridade 2 (🟡 Médio — `RSK-06`):** Cobertura via teste exploratório controlado e configuração preventiva na automação para evitar falso-positivo por bloqueio de cota.
3. **Prioridade 3 (🟢 Baixo — `RSK-07`):** Cobertura via smoke test funcional e validação de códigos HTTP padrão.
