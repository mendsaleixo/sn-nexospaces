# Etapa 2: Fundação técnica

## O que era esperado

Criar a base da aplicação na plataforma, antes de qualquer tabela:

- uma aplicação escopada só do NexoSpaces;
- os papéis de acesso iniciais;
- a interface em português para os membros (RNF02);
- o código versionado no GitHub desde o começo.

---

## Como foi feito

1. **Aplicação escopada.** Criada pelo App Engine Studio com o nome NexoSpaces. O escopo gerado pela instância é `x_1915295_nexosp_0`: o prefixo vem do PDI e é o mesmo em tudo o que a aplicação cria (tabelas, papéis, scripts).
2. **Papéis.**
   - `nexospaces_admin`: acesso total à aplicação;
   - `nexospaces_user`: acesso de operação (Community Manager, TI e Facilities), sem poder de configuração.
3. **Idioma.** O plugin de tradução pt-BR é da instância, não da aplicação: não existe versão escopada dele. O idioma de cada pessoa é escolhido no perfil do usuário: quem administra trabalha em inglês, e os membros, que vão usar o portal, ficam em português.
4. **Versionamento.** A aplicação foi ligada ao repositório `sn-nexospaces` pelo Source Control. Cada etapa vira um ou mais commits, e a pasta `dc8f74a183a34b14568895d0deaad321` é a aplicação inteira, como o ServiceNow a grava.

### Decisões

- **Escopo próprio, e não global:** tabelas, papéis e scripts ficam isolados no espaço da aplicação. Nada colide com o que já existe na instância, e fica claro onde a aplicação começa e termina.
- **Só dois papéis, largos de propósito:** a Etapa 0 mapeou cinco personas, mas o acesso por persona (RNF03) só faz sentido quando houver tabelas e catálogo. O refinamento fica para a etapa do catálogo.
- **Source Control desde o começo:** o histórico de commits mostra o processo, não só o resultado.

### Diferenças em relação ao plano

- **Nome do escopo.** O plano falava em `x_nexospaces`; a instância gerou `x_1915295_nexosp_0`, com o prefixo do PDI. O nome é definido pela plataforma na criação.
- **Update sets.** O plano previa um update set por etapa. Com o Source Control, o versionamento passou a ser pelos commits; o update set fica só para a versão fechada, no fim do projeto.
- **Traduções do portal.** As mensagens próprias traduzidas (`sys_ui_message`) ficam para quando o portal existir: ainda não há texto de portal para traduzir.

---

## Testes

| Verificação | Resultado |
|---|---|
| A aplicação abre no App Engine Studio | Sim, com as tabelas, formulários e segurança da aplicação |
| Os dois papéis existem no escopo da aplicação | `nexospaces_admin` e `nexospaces_user` |
| A aplicação instala a partir do GitHub | Sim: importada pelo Source Control em outro PDI em dezembro de 2026, sem erros |

---

## Prática

![A aplicação no App Engine Studio](prints/etapa02-aplicacao.jpg)

![Os papéis da aplicação](prints/etapa02-papeis.jpg)
