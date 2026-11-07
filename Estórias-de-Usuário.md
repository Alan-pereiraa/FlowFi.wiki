# Estórias de Usuário

Estórias do documento original, com os critérios de aceitação atualizados pelas decisões do projeto. Critérios que ainda não foram atendidos estão marcados como **(pendente)**. Os motivos das mudanças estão em [[Decisões do Projeto]].

## Módulo 1 – Autenticação

### US01 – Criar conta

Como usuário, quero criar uma conta, para ter acesso individual e seguro ao sistema de gestão financeira.

**Requisitos contemplados:** RF01.

**Critérios de aceitação:**
- A conta é criada no primeiro login com um e-mail que ainda não está cadastrado.
- Depois do primeiro acesso, o usuário informa nome, sobrenome e telefone (opcional).
- O sistema informa claramente os campos obrigatórios que não forem preenchidos.
- O sistema não armazena senha.

### US02 – Acessar minha conta

Como usuário, quero entrar no sistema com meu e-mail, para acessar minhas informações financeiras de forma segura.

**Requisitos contemplados:** RF02, RNF02 e RNF03.

**Critérios de aceitação:**
- O usuário informa o e-mail e recebe um código de 6 dígitos.
- O código vale 15 minutos, pode ser usado uma única vez e aceita até 5 tentativas.
- O sistema impede o acesso com código inválido ou expirado e mostra uma mensagem clara.
- As requisições à API exigem um token válido.
- O usuário acessa somente os próprios dados.

### ~~US03 – Recuperar acesso à conta~~

Removida: como não há senha, o próprio login por código já recupera o acesso.

### US04 – Gerenciar dados cadastrais

Como usuário, quero visualizar e alterar meus dados cadastrais, para manter minhas informações atualizadas.

**Requisitos contemplados:** RF04.

**Critérios de aceitação:**
- O sistema permite visualizar nome, sobrenome, telefone e e-mail.
- O sistema permite alterar esses dados.
- O sistema impede usar um e-mail que já pertence a outra conta.
- As alterações valem somente para a conta do usuário autenticado.

### US05 – Excluir minha conta

Como usuário, quero excluir minha conta, para deixar de utilizar o sistema.

**Requisitos contemplados:** RF05.

**Critérios de aceitação:**
- O sistema permite que o usuário solicite a exclusão da própria conta.
- O sistema pede confirmação antes da exclusão.
- A conta é desativada e todas as sessões são encerradas.
- Após a exclusão, o e-mail não consegue mais entrar.

## Módulo 2 – Movimentações financeiras

### US06 – Registrar transação

Como usuário, quero registrar entradas e saídas, para manter meu fluxo financeiro atualizado.

**Requisitos contemplados:** RF06, RNF05 e RNF07.

**Critérios de aceitação:**
- O usuário escolhe o tipo: entrada, saída, transferência para meta ou resgate de meta.
- Entradas e saídas exigem uma categoria; transferências e resgates exigem uma meta.
- O usuário informa valor, data e descrição (opcional).
- Uma saída pode ser à vista, em parcelas iguais com intervalo fixo ou em parcelas com valores e datas livres.
- O saldo é atualizado depois do registro.
- O sistema apresenta mensagens de erro claras, em português.
- Anexar comprovante. **(pendente)**

### US06.1 – Preencher transação por voz

Como usuário, quero falar ou escrever a transação do meu jeito, para registrar sem preencher campo por campo.

**Requisitos contemplados:** RF06.3.

**Critérios de aceitação:**
- O usuário pode gravar um áudio ou digitar um texto livre.
- O sistema devolve um rascunho preenchido, que o usuário revisa antes de salvar.
- Se o texto descrever algo que se repete, o rascunho vem como recorrência.
- Nada é salvo sem a confirmação do usuário.

### US07 – Configurar transações recorrentes

Como usuário, quero cadastrar uma transação que se repete, para que os lançamentos sejam gerados automaticamente.

**Requisitos contemplados:** RF07.

**Critérios de aceitação:**
- O usuário define tipo, valor, frequência e data de início.
- O fim é opcional: uma data final, um número de ocorrências ou nenhum.
- O sistema gera cada lançamento quando ele vence, com os dados da recorrência.
- O usuário consegue identificar que um lançamento veio de uma recorrência.
- O usuário pode encerrar a recorrência; os lançamentos já gerados continuam.

### US08 – Consultar movimentações

Como usuário, quero listar, detalhar e filtrar minhas transações, para encontrar e analisar minhas movimentações.

**Requisitos contemplados:** RF08 e RF09.

**Critérios de aceitação:**
- O sistema lista as transações do usuário, com paginação.
- O sistema mostra os detalhes de uma transação, incluindo as parcelas.
- O usuário filtra por período, categoria, tipo e parcelas vencidas.
- Uma saída parcelada aparece no período de cada parcela.
- Os resultados mostram somente transações do usuário autenticado.

### US09 – Editar movimentação

Como usuário, quero editar uma transação, para corrigir informações e manter meu balanço atualizado.

**Requisitos contemplados:** RF10 e RF11.

**Critérios de aceitação:**
- O sistema permite editar uma transação do usuário.
- Mudar valor, número de parcelas, intervalo ou data recalcula as parcelas.
- O usuário pode marcar uma parcela como paga ou pendente.
- O tipo da transação não pode ser alterado.
- O resumo do mês reflete a alteração.
- Registrar o valor anterior e a data da alteração. **(pendente)**

### US10 – Excluir movimentação

Como usuário, quero excluir uma transação, para remover registros inseridos incorretamente.

**Requisitos contemplados:** RF12.

**Critérios de aceitação:**
- O sistema permite excluir uma transação do usuário, com as parcelas dela.
- O sistema pede confirmação antes da exclusão.
- A exclusão atualiza o saldo e o resumo do período.
- O usuário não consegue excluir transações de outro usuário.

### US11 – Consultar balanço mensal

Como usuário, quero consultar o balanço de qualquer mês, para ter um histórico financeiro mensal organizado.

**Requisitos contemplados:** RF13.

**Critérios de aceitação:**
- O sistema calcula o total de entradas, saídas e o saldo de qualquer mês consultado.
- Uma saída parcelada conta em cada mês pela parcela que vence nele.
- Alterar uma transação antiga atualiza o balanço do mês dela.

## Módulo 3 – Categorias

### US12 – Gerenciar categorias

Como usuário, quero criar, visualizar e editar minhas categorias, para organizar minhas movimentações.

**Requisitos contemplados:** RF14, RF15 e RF16.

**Critérios de aceitação:**
- O usuário cria categorias com nome, ícone, cor e limite mensal opcional.
- O nome é único entre as categorias do usuário.
- O usuário vê e edita as próprias categorias.

### US13 – Excluir categorias

Como usuário, quero excluir categorias que não uso, para manter minha organização sem comprometer meu histórico.

**Requisitos contemplados:** RF17 e RF18.

**Critérios de aceitação:**
- O sistema permite excluir categorias sem transações e sem recorrências ativas.
- O sistema impede a exclusão de categorias com transações ou recorrências ativas e explica o motivo.
- Desativar uma categoria para que ela não apareça em novas transações. **(pendente)**

## Módulo 4 – Orçamento

### US14 – Definir orçamento por categoria

Como usuário, quero definir um limite mensal de gastos para cada categoria, para controlar meus gastos.

**Requisitos contemplados:** RF19, RF20, RF21 e RF31.

**Critérios de aceitação:**
- O usuário define um limite mensal para uma categoria.
- O sistema mostra quanto do limite já foi usado no mês.
- O percentual é atualizado a cada nova saída.
- O sistema avisa o usuário quando o gasto chega a 80% do limite, uma vez por mês.
- O sistema recusa uma saída que faria o gasto passar do limite e indica o mês afetado.

## Módulo 5 – Metas

### US15 – Criar meta

Como usuário, quero criar metas com valor e prazo, para planejar e alcançar objetivos financeiros.

**Requisitos contemplados:** RF22.

**Critérios de aceitação:**
- O usuário informa nome, valor alvo, prazo (opcional), ícone e cor.
- O nome é único entre as metas do usuário.

### US16 – Adicionar dinheiro à meta

Como usuário, quero transferir valores do meu saldo para uma meta, para acumular recursos para o objetivo.

**Requisitos contemplados:** RF23.

**Critérios de aceitação:**
- O usuário registra uma transferência escolhendo a meta e o valor.
- O valor sai do saldo e é somado à meta.
- O sistema recusa a transferência se o saldo não cobrir o valor.
- A transferência aparece no extrato.

### US17 – Retirar dinheiro da meta

Como usuário, quero resgatar valores de uma meta, para devolver esse dinheiro ao meu saldo quando precisar.

**Requisitos contemplados:** RF24.

**Critérios de aceitação:**
- O usuário registra um resgate pela tela da meta, informando o valor.
- O valor sai da meta e volta para o saldo.
- O sistema recusa um resgate maior que o valor guardado na meta.

### US18 – Acompanhar meta

Como usuário, quero acompanhar o progresso e o prazo das minhas metas, para saber quanto falta para cada objetivo.

**Requisitos contemplados:** RF25 e RF32.

**Critérios de aceitação:**
- O sistema mostra o valor guardado, o valor alvo e o percentual de progresso.
- O sistema mostra o prazo definido.
- O sistema avisa o usuário quando faltam 7 dias ou menos para o prazo de uma meta não atingida.

### US19 – Concluir ou excluir meta

Como usuário, quero saber quando atingi uma meta e poder excluí-la, para gerenciar o ciclo dos meus objetivos.

**Requisitos contemplados:** RF26 e RF27.

**Critérios de aceitação:**
- O sistema permite excluir uma meta sem transações.
- Para excluir uma meta com dinheiro guardado, o usuário resgata o valor antes.
- Notificar o usuário quando a meta for concluída. **(pendente)**

## Módulo 6 – Dashboard e relatórios

### US20 – Visualizar resumo financeiro

Como usuário, quero ver um resumo mensal das minhas entradas, saídas e saldo, para entender minha situação em cada período.

**Requisitos contemplados:** RF28 e RNF06.

**Critérios de aceitação:**
- O sistema mostra entradas, saídas e saldo do mês, separando pago e pendente.
- O sistema mostra o saldo previsto do mês e o saldo acumulado.
- O sistema mostra as parcelas atrasadas, as próximas parcelas e as transações recentes.
- O usuário pode consultar outros meses.

### US21 – Analisar gastos por categoria

Como usuário, quero ver meus gastos distribuídos por categoria, para identificar onde estou gastando mais.

**Requisitos contemplados:** RF29 e RNF06.

**Critérios de aceitação:**
- O sistema calcula os gastos do mês por categoria, com o percentual do limite usado.
- Uma categoria excluída continua aparecendo nos meses em que teve gastos.
- Exibir os gastos em um gráfico no app. **(pendente)**

### US22 – Prever patrimônio futuro

Como usuário, quero ver uma previsão do meu patrimônio futuro, para planejar minha situação financeira a longo prazo.

**Requisitos contemplados:** RF30 e RNF06.

**Situação:** pendente. Hoje existe apenas o saldo previsto do mês corrente, que soma as entradas e parcelas pendentes do mês.

## Módulo 7 – Notificações

### US23 – Receber lembretes e avisos

Como usuário, quero ser avisado de parcelas, limites e metas, para não perder prazos.

**Requisitos contemplados:** RF31 a RF35.

**Critérios de aceitação:**
- O sistema avisa sobre parcelas que vencem nos próximos 2 dias e parcelas atrasadas.
- O sistema avisa quando uma recorrência não pôde gerar um lançamento ou foi encerrada.
- Os avisos chegam por push e ficam numa caixa de entrada no app.
- O usuário pode marcar avisos como lidos (um ou todos) e excluí-los.
- Cada aviso é enviado uma única vez.
