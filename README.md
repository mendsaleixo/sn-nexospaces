# NexoSpaces

Projeto pessoal, em construção. Uma rede de coworking com 5 unidades recebia tudo por WhatsApp e e-mail, do cabo HDMI emprestado à queda de internet, sem triagem, prazo nem histórico. Estou levando essa operação para uma aplicação escopada no ServiceNow.

![Resumo do projeto](./assets/card01.png)

Antes de criar a primeira tabela, mapeei o negócio e os processos em ITIL. Depois, construo uma etapa por vez: implemento, testo e documento.

## Etapas

| Etapa | O que foi feito | Status |
|---|---|---|
| [Etapa 0](etapa00.md) | Contexto do negócio, personas e requisitos | Concluída |
| [Etapa 1](etapa01.md) | Práticas ITIL aplicadas ao coworking e matriz de prioridade e SLA | Concluída |
| [Etapa 2](etapa02.md) | Aplicação escopada, idioma e papéis de acesso | Concluída |
| Etapa 3 | Tabelas de espaços, reservas, incidentes de TI e chamados de facilities; aviso de conflito de horário na reserva (Client Script e GlideAjax) | Em andamento |

O código da aplicação está no repositório [sn-nexospaces](https://github.com/mendsaleixo/sn-nexospaces), ligado ao PDI pelo Source Control.

Próximo passo: fechar o fluxo de reserva de sala, do pedido à confirmação.

Os avanços também saem no meu [LinkedIn](https://www.linkedin.com/in/mendelson-aleixo/).
