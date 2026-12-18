# Etapa 1: Práticas ITIL e arquitetura

Continuação da Etapa 0. Aqui o dia a dia da NexoSpaces é traduzido para as práticas de ITIL, os requisitos que faltavam são identificados e fica decidido o que vira construção e o que fica só documentado.

## As práticas ITIL no dia a dia da NexoSpaces

### 1. Gestão de Incidentes (Incident Management)

**Cenário:** segunda-feira, 8h30, a catraca biométrica da Unidade Centro para de ler digitais e forma-se fila na recepção. Ao mesmo tempo, o Wi-Fi do 3º andar cai.
**Na visão ITIL:** interrupção não planejada de um serviço.
**No ServiceNow:** o Community Manager abre um incidente, e a matriz de prioridade (impacto x urgência) faz a triagem: a catraca, que afeta dezenas de pessoas, é P1; um ar-condicionado pingando numa sala vazia é P4.
**Requisitos:** RF08 (matriz de prioridade) e RF03, que ganha um critério formal de classificação.

### 2. Cumprimento de Requisição (Request Fulfillment e Service Catalog)

**Cenário:** uma startup contratou 3 desenvolvedores e precisa de 3 cadeiras ergonômicas e 3 monitores.
**Na visão ITIL:** nada quebrou; é um pedido padrão.
**No ServiceNow:** a startup pede pelo catálogo no portal. Um fluxo pede a aprovação do financeiro e cria duas tarefas: uma para a TI preparar os monitores e outra para Facilities separar as cadeiras.
**Requisitos:** já cobertos por RF02 e RF05.

### 3. Gestão de Problemas (Problem Management)

**Cenário:** o roteador da Unidade Sul trava toda terça às 15h. A TI reinicia e resolve na hora, mas o problema volta toda semana.
**Na visão ITIL:** o incidente apaga o incêndio; o problema busca a causa raiz para ele não voltar.
**No ServiceNow:** um registro de problema é aberto e ligado aos incidentes repetidos. A causa (um erro de firmware) é investigada, e uma solução de contorno fica documentada até a correção definitiva.
**Requisito:** RF09.

### 4. Gestão de Mudanças (Change Enablement)

**Cenário:** para resolver o roteador de vez, a TI precisa atualizar o firmware nas 5 unidades sem derrubar a rede em horário comercial.
**Na visão ITIL:** mudança em produção exige controle e aprovação.
**No ServiceNow:** a TI abre uma Change Request, que passa por aprovação e é agendada para sábado de madrugada, com plano de retorno documentado.
**Requisito:** RF10.

### 5. Base de Conhecimento (Knowledge Management)

**Cenário:** a TI passa boa parte do tempo respondendo, pelo WhatsApp, "como configuro a impressora no Mac?".
**Na visão ITIL:** o conhecimento repetido precisa virar autoatendimento.
**No ServiceNow:** uma base de conhecimento. Quem busca "impressora" no portal recebe o artigo antes de abrir o chamado, e muitas vezes o chamado nem chega a existir.
**Requisito:** RF11.

### 6. Gestão de Nível de Serviço (SLA, OLA e UC)

**Cenário:** um executivo reserva a sala principal, e o projetor queima 5 minutos antes da apresentação.
**Na visão ITIL:** há promessas de prazo em camadas, internas e externas.
**No ServiceNow:** o SLA com o cliente é de 2h para resolver. Por trás, uma OLA interna dá 15 minutos para a recepção repassar o chamado à TI, e um UC (o contrato com o fornecedor do projetor) exige a troca em 24h.
**Requisitos:** RF08 (matriz e SLA) e RF13 (contratos com fornecedores).

### 7. CMDB e Gestão de Ativos

**Cenário:** um raio queima o switch principal da Unidade Norte.
**Na visão ITIL:** é preciso saber o que quebrou, onde está, quanto custou e o que mais foi afetado.
**No ServiceNow:** o técnico liga o incidente a um item de configuração (CI). Pelo mapa de dependências, a TI já sabe que o switch derruba as impressoras e as catracas, e tem a garantia e o número de série em mãos.
**Requisito:** RF12.

```mermaid
graph TD
    SW[Switch principal - Unidade Norte] --> IMP[Impressoras em nuvem]
    SW --> CAT[Catracas biométricas]
    SW --> WIFI[Wi-Fi do 3º andar]
```

---

## Requisitos acrescentados (depois de RF01 a RF07)

| ID | Requisito | Prática ITIL | Etapa prevista |
|---|---|---|---|
| RF08 | Matriz de prioridade (impacto x urgência) classificando incidentes de P1 a P4, com SLA por prioridade | Incidentes e SLA | 4 |
| RF09 | Problema ligado a incidentes repetidos, com causa raiz e solução de contorno | Problemas | 4 |
| RF10 | Change Request com aprovação e plano de retorno | Mudanças | 4 |
| RF11 | Base de conhecimento com sugestão de artigo na busca do portal | Conhecimento | 5 |
| RF12 | Itens de configuração para os ativos críticos, com dependências entre eles | CMDB | 3 |
| RF13 | Contratos com fornecedores ligados ao prazo de reposição (ex.: projetor em 24h) | UC | 3 |

## Matriz de prioridade e SLA

| | Urgência alta | Urgência média | Urgência baixa |
|---|---|---|---|
| **Impacto alto** | P1: resposta em 15 min, resolução em 2h | P2: 30 min e 4h | P3: 2h e 8h |
| **Impacto médio** | P2: 30 min e 4h | P3: 2h e 8h | P4: 4h e 24h |
| **Impacto baixo** | P3: 2h e 8h | P4: 4h e 24h | P4: 4h e 24h |

- **OLA (interna):** a recepção repassa à TI em até 15 minutos.
- **UC (externo, exemplo):** o fornecedor troca o projetor em até 24h.

---

## O que vira construção e o que fica documentado

Sete práticas inteiras seriam grandes demais para um projeto de treino. Esta tabela define o nível de cada uma:

| Prática | Nível | Por quê |
|---|---|---|
| Incidentes | Construção completa | É o centro do projeto |
| Requisições e catálogo | Construção completa | Já estava no escopo (RF02 e RF05) |
| SLA (matriz P1 a P4) | Construção, com SLA Definitions simples | Pouco esforço e muito valor |
| Base de conhecimento | Versão simples (2 ou 3 artigos e a busca) | Extensão natural do portal |
| Problemas | Versão simples (tabela ligada aos incidentes) | Mostra a diferença entre incidente e problema |
| CMDB | Cadastro manual de 3 ou 4 CIs, sem Discovery | Discovery foge do escopo; o cadastro já mostra o conceito |
| Mudanças | Versão simples, com uma aprovação | Um CAB completo é coisa de nível mais sênior |
| OLA e UC | Só na documentação | Pouco retorno técnico pelo esforço |

---

**Próxima etapa:** com os requisitos e a matriz definidos, a fundação técnica pode começar sabendo quais tabelas e relações o modelo de dados vai precisar.
