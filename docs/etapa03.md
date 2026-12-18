# Etapa 3: Modelo de dados e conflito de reserva

## O que era esperado

- As tabelas do coworking: Espaço, Reserva, Incidente de TI e Chamado de Facilities.
- Os espaços das 5 unidades carregados de uma planilha, sem digitação.
- Acesso por papel em todas as tabelas e um menu para chegar a elas.
- A primeira regra de negócio: um espaço não pode ter duas reservas no mesmo horário.

---

## Como foi feito

1. **Tabelas.**

   | Tabela | Tipo | Campos próprios |
   |---|---|---|
   | Espaço | Criada do zero | Nome, Tipo, Unidade, Capacidade, Status |
   | Reserva | Criada do zero | Espaço (referência), Solicitante (usuário), Data Início, Data Fim, Status (Pendente, Aprovada, Cancelada) |
   | Incidente de TI | Estende a Task | Categoria de TI, Severidade |
   | Chamado de Facilities | Estende a Task | Tipo de instalação, Andar/Setor |

   Incidente e Chamado estendem a Task para herdar número, estado, responsável, work notes e SLA, sem recriar esses campos.

2. **Importação dos espaços.** A planilha `espacos_coworking.xlsx` entrou por um Data Source (arquivo Excel), e um Transform Map leva as colunas para a tabela Espaço: nome, tipo, unidade, capacidade e status.

3. **Segurança e menu.**
   - ACLs de leitura, criação, escrita e exclusão nas quatro tabelas, para os dois papéis da aplicação;
   - uma ACL que libera a chamada do Script Include pelo navegador;
   - o menu NexoSpaces, com as listas e os formulários de cada tabela.

4. **Conferência de conflito, em duas camadas.**
   - **Script Include `ReservaAjaxUtils`** (chamável pelo navegador). O método `verificarDisponibilidadeEspaco` recebe espaço, início, fim e o ID da própria reserva. Converte as datas da tela para o formato do banco com `GlideDateTime.setDisplayValue` e procura outra reserva do mesmo espaço que comece antes do fim e termine depois do início. Ao editar, deixa a própria reserva de fora.
   - **No formulário:** três Client Scripts onChange, um para cada campo (espaço, início e fim). Assim que os três estão preenchidos, chamam o Script Include por GlideAjax. Se houver conflito, mostram o aviso e limpam o campo alterado, o que impede o envio.
   - **No servidor:** a Business Rule *before* de insert e update chama o mesmo método. Se houver conflito, mostra "Bloqueio de Servidor" e cancela a gravação com `setAbortAction(true)`. Isso protege a reserva quando ela muda pela lista, por script ou por API, sem passar pelo formulário.

### Decisões

- **Uma regra só, em dois lugares.** O formulário avisa na hora e o servidor garante. A lógica fica num único Script Include, que aceita a chamada do navegador (parâmetros do GlideAjax) e a do servidor (argumentos da função).
- **Comparação no formato do banco.** As datas chegam da tela no fuso e no formato do usuário; sem a conversão, a busca compararia horários diferentes.
- **Encostar não é conflito.** A busca usa "menor que" e "maior que": uma reserva que termina às 16h não conflita com outra que começa às 16h.

### Diferenças em relação ao plano

- **Numeração da reserva.** A tabela tem o campo Number, mas ainda sem numeração automática configurada.
- **CMDB e contratos (RF12 e RF13)** ficaram para depois: esta etapa cobriu as quatro tabelas que o fluxo de reserva e os chamados precisam.

---

## Testes

Feitos em dezembro de 2026, com a aplicação importada do GitHub e os 12 espaços da planilha recriados para o teste.

| Verificação | Resultado |
|---|---|
| Lista de Espaços | 12 espaços nas 5 unidades, dois em manutenção |
| Reserva da Sala Alpha das 14h às 16h | Gravada |
| Nova reserva da mesma sala das 15h às 17h, pelo formulário | Aviso de conflito, e o campo alterado é limpo |
| Mesma sala das 16h às 18h | Sem aviso, gravada (encostar não é conflito) |
| Mudar o início dessa reserva para 15h direto na lista | "Bloqueio de Servidor", e o horário continua 16h |

---

## Prática

### 1. Tabelas e espaços

![Espaços cadastrados](prints/etapa03-espacos.jpg)

![Espaços importados da planilha, em setembro de 2026](prints/espacos-importados.png)

### 2. Segurança

![ACLs da aplicação](prints/etapa03-acls.jpg)

### 3. Conflito no formulário

![Aviso de conflito ao preencher a reserva](prints/etapa03-conflito-formulario.jpg)

### 4. Bloqueio no servidor

![Edição pela lista barrada pela Business Rule](prints/etapa03-bloqueio-servidor.jpg)
