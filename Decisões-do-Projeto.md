# Decisões do Projeto

O que mudou em relação ao documento original e por quê. A situação de cada requisito está em [[Requisitos]].

## Autenticação

**Login sem senha (RF01, RF02, RF03, RNF01).** O usuário entra com o e-mail e um código de 6 dígitos enviado a ele. Sem senha, não há o que vazar nem o que recuperar, e o fluxo de "esqueci minha senha" deixa de existir. A conta é criada no primeiro login, e os dados de perfil vêm depois, para que o primeiro acesso tenha um único campo.

**Dados cadastrais.** O nome foi dividido em nome e sobrenome, e entrou um telefone opcional. A data de nascimento saiu, porque nenhuma funcionalidade a usa.

**Token do Laravel Sanctum em vez de JWT (RNF02).** O Sanctum já vem integrado ao Laravel e permite revogar um token no logout ou na exclusão da conta, o que um JWT não faz sem uma lista de bloqueio.

**Exclusão de conta lógica (RF05).** A conta é marcada como excluída, e não apagada do banco. Os tokens são revogados e o e-mail não consegue mais entrar.

## Transações

**Quatro tipos de transação (RF06, RF23, RF24).** Além de entrada e saída, existem a **transferência** (do saldo para uma meta) e o **resgate** (de uma meta para o saldo). Com isso, o dinheiro guardado em metas passa pelo mesmo registro das demais movimentações e aparece no extrato. Transferências e resgates não usam categoria, porque não são gasto nem receita.

**Parcelamento só em saídas.** Uma saída pode ser à vista, em N parcelas iguais com intervalo fixo ou em parcelas com valores e datas livres. O centavo que sobra na divisão vai para as primeiras parcelas, para que a soma sempre bata com o total. Entradas, transferências e resgates não são parcelados: no início eles também tinham parcelas, mas isso não fazia sentido para o usuário e foi removido.

**Parcelas nascem pagas ou pendentes pela data.** Uma parcela com vencimento até hoje (horário de Brasília) já nasce paga, e uma futura nasce pendente. O usuário pode marcar ou desmarcar cada parcela. Assim, quem registra uma compra antiga não precisa dar baixa parcela por parcela.

**Recorrência como molde (RF07).** Uma recorrência guarda o valor, a frequência e o período, e uma rotina diária (00:10) cria cada transação quando ela vence. Gerar todos os lançamentos futuros de uma vez não funcionaria para recorrências sem data de fim, como um salário. Recorrência é diferente de parcelamento: na recorrência o valor inteiro se repete a cada período; no parcelamento, um valor é dividido.

**Tipo da transação não pode ser editado (RF10).** O tipo decide efeitos que só acontecem na criação, como gerar parcelas, checar o limite da categoria e mexer no saldo da meta. Para trocar o tipo, o usuário exclui e cria de novo.

**Preenchimento por voz ou texto.** O usuário pode gravar um áudio ou escrever algo como "gastei 50 no mercado ontem". A IA (Google Gemini) devolve um rascunho de transação ou de recorrência, e nada é salvo sem a revisão do usuário. Essa funcionalidade não estava no documento original.

**Fechamento mensal calculado na hora (RF13).** Em vez de gravar um balanço ao fim de cada mês, o dashboard calcula o resumo de qualquer mês a partir das transações. Assim, editar uma transação antiga atualiza o mês dela sem precisar reabrir um fechamento.

**Ainda não implementados:** histórico de alterações (RF11), upload de comprovante (RF06) e modo offline (RNF09, RNF10).

## Categorias e orçamento

**Categorias sem tipo (RF14).** Uma categoria não é de entrada nem de saída; o tipo fica na transação. Na prática, o limite e o gráfico de gastos só consideram saídas.

**Categorias por usuário (RF15).** Não existem categorias do sistema compartilhadas entre usuários: cada um tem as suas e pode editar ou excluir todas.

**Limite bloqueia em vez de só avisar (RF21).** Ao chegar a 80% do limite mensal, o usuário recebe um aviso (uma vez por mês por categoria). Uma saída que passaria de 100% é recusada com uma mensagem que indica o mês, em vez de ser aceita com uma notificação.

**Exclusão de categoria (RF18).** Só é possível excluir uma categoria sem transações e sem recorrências ativas. A desativação (RF17) ainda não foi implementada.

## Metas

**Campos da meta (RF22).** Uma meta tem nome, valor alvo, prazo opcional, ícone e cor. Os campos "finalidade" e "curto/longo prazo" saíram: o nome já descreve a finalidade, e o prazo já indica se a meta é curta ou longa.

**Depósito só com saldo disponível (RF23).** Uma transferência para a meta é recusada se o saldo acumulado até hoje não cobrir o valor.

**Exclusão de meta (RF27).** Só é possível excluir uma meta sem transações. O valor guardado não volta sozinho para o saldo: o usuário faz um resgate antes, e esse resgate fica registrado no extrato.

**Notificação de meta concluída (RF26)** ainda não foi implementada.

## Dashboard e notificações

**Dashboard (RF28, RF29).** O resumo do mês separa o que já foi pago do que está pendente e mostra o saldo previsto do mês, o saldo acumulado e as parcelas atrasadas. Uma compra parcelada conta em cada mês pela parcela que vence nele. O dashboard também mostra as próximas parcelas, as transações recentes e o progresso das metas.

**Previsão de patrimônio futuro (RF30)** ainda não foi implementada. Hoje existe apenas o saldo previsto do mês corrente.

**Notificações no app e por push.** As notificações ficam numa caixa de entrada no app e também são enviadas por push (Firebase Cloud Messaging). Além dos avisos de limite e de prazo de meta, há lembretes de parcelas a vencer e atrasadas e avisos sobre recorrências. Os lembretes são verificados todo dia às 08:00, e cada aviso é enviado uma única vez, mesmo que o usuário o exclua.

**Acesso a dados de outros usuários responde 404 (RNF03).** Pedir uma meta, categoria ou transação de outra pessoa responde 404, nunca 403, para não revelar que o registro existe.
