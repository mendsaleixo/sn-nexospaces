# Etapa 0: Contexto do negócio e requisitos

Documento de partida do projeto, escrito antes de qualquer configuração na plataforma. Ele define o problema, as pessoas envolvidas e os requisitos que guiam as etapas seguintes.

## 1. Resumo

A NexoSpaces é uma rede de coworking que cresceu abrindo unidades, sem investir na mesma medida em operação centralizada. Hoje tudo chega pelo mesmo canal informal (WhatsApp e e-mail), de um cabo HDMI emprestado a uma queda de internet, sem triagem, prazo ou histórico. A diretoria decidiu adotar o ServiceNow como plataforma central de atendimento. O projeto cobre o desenho e a construção dessa solução, do levantamento de requisitos ao painel da diretoria.

## 2. Sobre a NexoSpaces

| | |
|---|---|
| Fundação | 2021 |
| Negócio | Rede de espaços de trabalho compartilhado (coworking) |
| Unidades | 5, em centros comerciais |
| Membros | Mais de 2.000 por dia: freelancers, startups e filiais de grandes empresas |
| Equipe | Cerca de 80 pessoas, em Operações (Community Managers), TI, Facilities e Comercial |

## 3. Espaços e serviços

- **Espaços:** hot desks, escritórios privativos (de 5 a 50 pessoas), salas de reunião e auditórios.
- **TI:** Wi-Fi com links redundantes, controle de acesso por biometria e crachá, impressão em nuvem.
- **Equipamentos sob demanda:** monitores, adaptadores, cabos HDMI e projetores.
- **Facilities:** climatização, copa, limpeza e manutenção do mobiliário.

## 4. Como é hoje

Os pedidos chegam pelo WhatsApp dos Community Managers ou por e-mails genéricos, sem padrão, sem triagem e sem responsável.

| Área | O problema |
|---|---|
| TI | Um pedido de cabo HDMI e uma queda geral de internet chegam com a mesma urgência aparente |
| Facilities | A manutenção é controlada em planilhas soltas, sem histórico |
| Diretoria | Não há números de volume, prazo ou custo para decidir |
| Membros | Não sabem o andamento do próprio pedido, e não existem prazos (SLA) |

Resultado: pedidos se perdem, prazos não são cumpridos porque nem existem, e a satisfação dos membros vem caindo.

## 5. Personas

| Persona | Papel | O que precisa do sistema |
|---|---|---|
| Membro | Cliente (freelancer, startup, filial) | Reservar espaço, pedir equipamento, abrir chamado e acompanhar |
| Community Manager | Operações | Deixar de ser o funil manual de tudo e ter uma triagem organizada |
| Técnico de TI | TI | Atender pela prioridade real (queda de rede antes do pedido de cabo) |
| Equipe de Facilities | Manutenção | Uma fila de chamados no lugar da planilha |
| Diretoria | Gestão | Ver custo, volume de chamados e cumprimento de prazo |

## 6. Onde se quer chegar

Trocar o WhatsApp por uma aplicação no ServiceNow: portal para os membros, catálogo de serviços (reserva de salas e pedido de itens), aprovações automáticas, gestão de incidentes de equipamento e um painel de ocupação e chamados para a diretoria.

## 7. Requisitos

### 7.1 Funcionais

| ID | Requisito | Etapa prevista |
|---|---|---|
| RF01 | Portal para os membros reservarem espaços (hot desk, sala de reunião, auditório) | 5, Portal |
| RF02 | Catálogo de serviços para pedidos de equipamento (monitor, HDMI, projetor) | 4, Catálogo |
| RF03 | Incidentes de infraestrutura de TI (Wi-Fi, controle de acesso, impressão) com triagem por prioridade | 4, Automação |
| RF04 | Chamados de Facilities (climatização, limpeza, mobiliário) | 4, Automação |
| RF05 | Aprovação automática para pedidos que exigem validação, como reserva de auditório ou equipamento de maior valor | 4, Automação |
| RF06 | Acompanhamento do pedido pelo próprio membro | 5, Portal |
| RF07 | Painel com ocupação, volume de chamados e custos | 6, Dashboards |

### 7.2 Não funcionais

| ID | Requisito |
|---|---|
| RNF01 | Prazo (SLA) por tipo de pedido: um incidente crítico de rede e um pedido de cabo HDMI têm prazos diferentes |
| RNF02 | Interface em português (pt-BR) para os membros |
| RNF03 | Perfis de acesso por público (membro, Community Manager, TI, Facilities, diretoria) |
| RNF04 | Histórico completo do pedido, da abertura ao fechamento |

## 8. O que a diretoria quer acompanhar

- Pedidos por mês e por categoria
- Percentual de SLA cumprido
- Chamados sem responsável
- Ocupação de salas e auditório por período
- Chamados em aberto (meta: nenhum pedido perdido)

## 9. Escopo

- Aplicação escopada própria (Etapa 2)
- Modelo de dados: espaços, reservas, incidentes de TI e chamados de Facilities (Etapa 3)
- Catálogo de serviços e aprovação (Etapa 4)
- Portal dos membros com identidade própria (Etapa 5)
- Painel da diretoria (Etapa 6)

## 10. Fora do escopo

- Integração com faturamento
- Gestão financeira e orçamentária da rede
- Aplicativo mobile: o portal no navegador atende por enquanto

---

**Próxima etapa:** relacionar cada requisito à prática ITIL correspondente e decidir o que vira construção e o que fica só documentado.
