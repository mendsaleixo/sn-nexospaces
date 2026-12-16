# NexoSpaces

Projeto de treino, em construção desde setembro de 2026. Antes da primeira tabela, mapeei o negócio e os processos em ITIL. Depois, construo uma etapa por vez: implemento, testo e documento.

![Resumo do projeto](docs/card01.png)

## O desafio

Uma rede de coworking com 5 unidades recebia tudo por WhatsApp e e-mail, do cabo HDMI emprestado à queda de internet, sem triagem, prazo nem histórico. O objetivo é levar essa operação para uma aplicação escopada no ServiceNow: reserva de espaços, catálogo de serviços, incidentes com prioridade e SLA, portal para os membros e painel para a diretoria.

## Como funciona hoje

1. Os espaços das 5 unidades entram por importação de planilha, com tipo, unidade, capacidade e status.
2. Na reserva, assim que espaço, início e fim estão preenchidos, o formulário pergunta ao servidor se o espaço já tem reserva naquele horário.
3. Se houver conflito, o formulário avisa e limpa o campo alterado, o que impede o envio.
4. Ao gravar, uma Business Rule refaz a conferência no servidor e cancela a gravação se houver conflito, inclusive quando a reserva é alterada pela lista.

## O que a aplicação tem

- Aplicação escopada com papéis de administrador e usuário
- Tabelas Espaço e Reserva criadas do zero, e Incidente de TI e Chamado de Facilities estendendo a Task
- Espaços importados de uma planilha Excel por Import Set e Transform Map
- ACLs por papel nas quatro tabelas e menu com as listas e os formulários de cada uma
- Conferência de conflito em duas camadas, com a regra num único Script Include (`ReservaAjaxUtils`): três Client Scripts onChange (espaço, início e fim) avisam no formulário por GlideAjax, e uma Business Rule before insert/update bloqueia a gravação no servidor

## Habilidades

Levantamento de requisitos · Práticas ITIL · Aplicação escopada · Source Control · Papéis e ACLs · Extensão da Task · Import Set e Transform Map · Client Script, GlideAjax e Script Include · Business Rule · GlideRecord e GlideDateTime

## Etapas

| Etapa | O que foi feito | Status |
|---|---|---|
| [Etapa 0](docs/etapa00.md) | Contexto do negócio, personas e requisitos | Concluída |
| [Etapa 1](docs/etapa01.md) | Práticas ITIL aplicadas ao coworking e matriz de prioridade e SLA | Concluída |
| [Etapa 2](docs/etapa02.md) | Aplicação escopada, idioma e papéis de acesso | Concluída |
| [Etapa 3](docs/prints/espacos-importados.png) | Tabelas de espaços, reservas, incidentes de TI e chamados de facilities; conferência de conflito de horário na reserva, no formulário e no servidor | Em andamento |

Clique no nome da etapa para ver o documento ou o print. Mais prints: [aviso de conflito no formulário](docs/prints/reserva-conflito.png) · [bloqueio no servidor, pela lista](docs/prints/reserva-bloqueio-servidor.png)

Próximo passo: fechar o fluxo de reserva de sala, do pedido à confirmação.

## Código

A aplicação está na pasta [`dc8f74a183a34b14568895d0deaad321`](dc8f74a183a34b14568895d0deaad321), ligada ao PDI pelo Source Control.

## Decisões

- Aplicação escopada e só dois papéis, largos de propósito: o acesso por persona entra quando o catálogo existir.
- Incidente de TI e Chamado de Facilities estendem a Task para herdar número, estado, atribuição e SLA, em vez de recriar esses campos.
- O conflito é conferido em duas camadas: o formulário avisa na hora, e a Business Rule garante antes de gravar, porque a reserva também pode mudar pela lista, por script ou por API. As duas usam o mesmo Script Include, que aceita a chamada do navegador e a do servidor.
- A conferência converte as datas da tela para o formato do banco antes de comparar e, ao editar uma reserva, deixa ela mesma de fora.

## Vídeos

Os avanços saem no meu LinkedIn: [Etapa 2](https://www.linkedin.com/feed/update/urn:li:activity:7509296944167452672/) · [modelo de dados e importação](https://www.linkedin.com/feed/update/urn:li:activity:7510356501115383808/) · [aviso de conflito no formulário](https://www.linkedin.com/feed/update/urn:li:activity:7511502875483856896/) · [bloqueio no servidor](https://www.linkedin.com/feed/update/urn:li:activity:7511854574065012737/)
