# Requisitos

Requisitos do documento original, atualizados com o que foi decidido durante o desenvolvimento. A coluna **Situação** usa quatro valores:

- **Implementado**: funciona como descrito.
- **Alterado**: existe, mas de um jeito diferente do documento original.
- **Parcial**: parte existe, parte não.
- **Não implementado**: ainda não existe.

O motivo de cada mudança está em [[Decisões do Projeto]].

## Requisitos funcionais

### 1. Autenticação

| Código | Requisito | Situação |
|---|---|---|
| RF01 | O sistema deve permitir criar uma conta individual. A conta é criada no primeiro login, só com o e-mail. Nome, sobrenome e telefone (opcional) são preenchidos no perfil em seguida. | Alterado |
| RF02 | O sistema deve permitir o login sem senha: o usuário informa o e-mail, recebe um código de 6 dígitos e o troca por um token de acesso. O código vale 15 minutos e aceita até 5 tentativas. | Alterado |
| RF03 | ~~Recuperar a conta em caso de esquecimento da senha.~~ Não se aplica: não existe senha, e o próprio login por código já serve para recuperar o acesso. | Removido |
| RF04 | O sistema deve permitir ao usuário visualizar e alterar seus dados cadastrais (nome, sobrenome, telefone e e-mail). | Implementado |
| RF05 | O sistema deve permitir ao usuário excluir a própria conta. A conta é desativada (exclusão lógica), os tokens são revogados e o e-mail não consegue mais entrar. | Alterado |

### 2. Transações

| Código | Requisito | Situação |
|---|---|---|
| RF06 | O sistema deve permitir cadastrar transações informando tipo, categoria, valor, data e descrição (opcional). Os tipos são **entrada**, **saída**, **transferência** (saldo → meta) e **resgate** (meta → saldo). Transferências e resgates não usam categoria. O upload de comprovante não foi implementado. | Alterado |
| RF06.1 | O sistema deve permitir parcelar uma saída de três formas: à vista, em N parcelas iguais com intervalo fixo (dias, semanas, meses ou anos) ou em parcelas com valores e datas livres. Só saídas podem ser parceladas. | Novo |
| RF06.2 | O sistema deve permitir marcar uma parcela como paga ou pendente. Parcelas com vencimento até hoje já nascem pagas; as futuras nascem pendentes. | Novo |
| RF06.3 | O sistema deve permitir preencher uma transação por voz ou por texto livre. A IA (Gemini) devolve um rascunho que o usuário revisa antes de salvar. | Novo |
| RF07 | O sistema deve permitir cadastrar uma recorrência (entrada, saída ou transferência) com frequência, data de início e fim opcional (data final ou número de ocorrências). Uma rotina diária gera cada ocorrência quando ela vence, em vez de criar todos os lançamentos futuros de uma vez. A recorrência pode ser encerrada a qualquer momento. | Alterado |
| RF08 | O sistema deve permitir ao usuário visualizar detalhadamente cada transação cadastrada. | Implementado |
| RF09 | O sistema deve permitir listar e filtrar transações por período, categoria e tipo, além de um filtro de parcelas vencidas. A lista é paginada. | Implementado |
| RF10 | O sistema deve permitir editar transações. O cronograma de parcelas é recalculado quando valor, número de parcelas, período ou data mudam. O tipo não pode ser alterado depois de criado. | Implementado |
| RF11 | Manter histórico de alterações de uma transação (valor anterior e data da alteração). | Não implementado |
| RF12 | O sistema deve permitir ao usuário excluir transações cadastradas por ele. As parcelas são excluídas junto. | Implementado |
| RF13 | O resumo de cada mês (entradas, saídas e saldo) é calculado na hora da consulta, a partir das transações e parcelas, em vez de ser fechado e gravado ao fim do mês. | Alterado |

### 3. Categorias

| Código | Requisito | Situação |
|---|---|---|
| RF14 | O sistema deve permitir criar categorias informando nome, ícone, cor e limite mensal (opcional). Categorias não têm tipo (entrada ou saída). | Alterado |
| RF15 | O sistema deve permitir ao usuário visualizar suas categorias. Não existem categorias padrão compartilhadas: cada usuário tem as suas. | Alterado |
| RF16 | O sistema deve permitir ao usuário editar categorias criadas por ele. | Implementado |
| RF17 | Desativar categorias sem remover as movimentações associadas. | Não implementado |
| RF18 | O sistema deve permitir excluir categorias que não tenham transações nem recorrências ativas. | Implementado |

### 4. Orçamento

| Código | Requisito | Situação |
|---|---|---|
| RF19 | O sistema deve permitir ao usuário definir um limite de gastos mensal por categoria. | Implementado |
| RF20 | O sistema deve exibir o percentual utilizado do limite de cada categoria no mês. | Implementado |
| RF21 | O sistema deve avisar o usuário quando o gasto de uma categoria chegar a 80% do limite (uma vez por mês). Uma saída que ultrapassaria o limite é **bloqueada**, em vez de apenas gerar um aviso. | Alterado |

### 5. Metas

| Código | Requisito | Situação |
|---|---|---|
| RF22 | O sistema deve permitir criar metas informando nome, valor alvo, prazo (opcional), ícone e cor. Não há campo de finalidade nem a classificação em curto ou longo prazo. | Alterado |
| RF23 | O sistema deve permitir depositar valores em uma meta por meio de uma transação do tipo transferência. A transferência é bloqueada se o saldo disponível não cobrir o valor. | Implementado |
| RF24 | O sistema deve permitir resgatar valores de uma meta, até o valor guardado nela, devolvendo-os ao saldo. | Implementado |
| RF25 | O sistema deve permitir ao usuário acompanhar o valor guardado e o percentual de progresso de cada meta. | Implementado |
| RF26 | Notificar o usuário quando uma meta for concluída. | Não implementado |
| RF27 | O sistema deve permitir excluir metas que não tenham transações. O valor guardado não é devolvido automaticamente: o usuário resgata antes de excluir. | Alterado |

### 6. Relatórios e dashboard

| Código | Requisito | Situação |
|---|---|---|
| RF28 | O sistema deve exibir um resumo mensal com entradas, saídas e saldo, separando o que já foi pago do que está pendente, além do saldo previsto do mês e do saldo acumulado. | Implementado |
| RF29 | O sistema deve exibir os gastos do mês distribuídos por categoria. A API entrega os dados; o gráfico no app ainda não foi feito. | Parcial |
| RF30 | Calcular e exibir uma previsão de patrimônio futuro com base nas médias dos últimos meses. Hoje existe apenas o saldo previsto do mês corrente. | Não implementado |
| RF30.1 | O sistema deve exibir as próximas parcelas a vencer e as transações mais recentes. | Novo |

### 7. Notificações

| Código | Requisito | Situação |
|---|---|---|
| RF31 | O sistema deve notificar o usuário quando o gasto de uma categoria chegar a 80% do limite. | Implementado |
| RF32 | O sistema deve notificar o usuário quando uma meta não concluída vencer nos próximos 7 dias. | Implementado |
| RF33 | O sistema deve notificar o usuário sobre parcelas que vencem nos próximos 2 dias e parcelas atrasadas. | Novo |
| RF34 | O sistema deve notificar o usuário quando uma ocorrência de recorrência não puder ser gerada ou quando a recorrência for encerrada automaticamente. | Novo |
| RF35 | O sistema deve enviar as notificações também por push (Firebase Cloud Messaging), além de mantê-las numa caixa de entrada no app que permite marcar como lida e excluir. | Novo |

## Requisitos não funcionais

### 1. Segurança

| Código | Requisito | Situação |
|---|---|---|
| RNF01 | Não há senhas. Os códigos de login são guardados apenas como hash, valem uma única vez e expiram em 15 minutos. | Alterado |
| RNF02 | O sistema deve autenticar todas as requisições à API por token (Laravel Sanctum), rejeitando chamadas sem token válido. | Alterado |
| RNF03 | O sistema deve garantir que um usuário só veja e manipule os próprios dados. Pedir um recurso de outro usuário responde 404, nunca 403, para não revelar que ele existe. | Implementado |

### 2. Desempenho

| Código | Requisito | Situação |
|---|---|---|
| RNF04 | Responder às requisições da API em até 2 segundos em condições normais de uso. | Não medido |
| RNF05 | Registrar uma transação sem carregamento de tela acima de 1 segundo. | Não medido |
| RNF06 | Calcular relatórios e dashboard sem degradação perceptível para até 12 meses de histórico. | Não medido |

### 3. Usabilidade

| Código | Requisito | Situação |
|---|---|---|
| RNF07 | O sistema deve exibir mensagens de erro claras, em português (ex.: "Esta transação ultrapassa o limite da categoria em 09/2026."). | Implementado |
| RNF08 | O app deve poder ser usado sem experiência prévia com apps financeiros e sem tutorial externo. | Não medido |

### 4. Disponibilidade

| Código | Requisito | Situação |
|---|---|---|
| RNF09 | Funcionar em modo offline para registro e consulta de transações, sincronizando depois. | Não implementado |
| RNF10 | Não perder dados em caso de falha de conexão durante o envio de uma transação, reenviando automaticamente. | Não implementado |
