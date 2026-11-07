# Diagrama ER

Modelo de dados atual do FlowFi, gerado a partir das migrations da API. As tabelas internas do Laravel (`cache`, `jobs`, `sessions` etc.) ficam de fora.

```mermaid
erDiagram
    users ||--o{ categories : "possui"
    users ||--o{ goals : "define"
    users ||--o{ transactions : "registra"
    users ||--o{ recurring_transactions : "agenda"
    users ||--o{ notifications : "recebe"
    users ||--o{ device_tokens : "registra"
    users ||--o{ personal_access_tokens : "autentica com"
    users ||..o{ otp_codes : "solicita pelo e-mail"
    categories |o--o{ transactions : "classifica"
    goals |o--o{ transactions : "recebe ou devolve"
    transactions ||--o{ installments : "dividida em"
    categories |o--o{ recurring_transactions : "classifica"
    goals |o--o{ recurring_transactions : "recebe"
    recurring_transactions |o--o{ transactions : "gera"

    users {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar phone_number
        varchar email UK
        timestamp email_verified_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    otp_codes {
        bigint id PK
        varchar email
        varchar code_hash
        timestamp expires_at
        tinyint attempts
        timestamp consumed_at
        timestamp created_at
        timestamp updated_at
    }

    personal_access_tokens {
        bigint id PK
        varchar tokenable_type
        bigint tokenable_id
        text name
        varchar token UK
        text abilities
        timestamp last_used_at
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }

    categories {
        bigint id PK
        bigint user_id FK
        varchar name
        varchar icon
        varchar color
        bigint limit_amount
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    goals {
        bigint id PK
        bigint user_id FK
        varchar name
        varchar icon
        varchar color
        bigint target_amount
        bigint current_amount
        date expires_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    transactions {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        bigint goal_id FK
        bigint recurring_transaction_id FK
        varchar type
        bigint total_amount
        date date
        text description
        int installments_count
        varchar schedule_type
        varchar period_unit
        int period_interval
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    installments {
        bigint id PK
        bigint transaction_id FK
        int step
        bigint amount
        varchar status
        date date
        timestamp paid_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    recurring_transactions {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        bigint goal_id FK
        varchar type
        bigint amount
        text description
        varchar period_unit
        int period_interval
        date start_date
        date end_date
        int occurrences
        int generated_count
        date next_occurrence_on
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    notifications {
        bigint id PK
        bigint user_id FK
        varchar title
        text message
        varchar type
        varchar subject
        bigint subject_id
        timestamp read_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    device_tokens {
        bigint id PK
        bigint user_id FK
        varchar token UK
        varchar platform
        timestamp last_used_at
        timestamp created_at
        timestamp updated_at
    }
```

## Tabelas

| Tabela | O que guarda |
|---|---|
| `users` | Conta do usuário. Não tem senha: o login é feito por código enviado ao e-mail. |
| `otp_codes` | Códigos de login enviados por e-mail. Só o hash do código é guardado. |
| `personal_access_tokens` | Tokens de acesso à API (Laravel Sanctum), criados depois que o código é confirmado. |
| `categories` | Categorias do usuário, com limite mensal opcional. |
| `goals` | Metas de economia. `current_amount` é o valor já guardado na meta. |
| `transactions` | Entradas, saídas, transferências para metas e resgates de metas. |
| `installments` | Parcelas de uma saída, cada uma com vencimento e situação (paga ou pendente). |
| `recurring_transactions` | Moldes de transações que se repetem. Uma rotina diária gera cada ocorrência em `transactions`. |
| `notifications` | Caixa de entrada de avisos do usuário. |
| `device_tokens` | Aparelhos registrados para receber notificações push (Firebase). |

## Regras do modelo

- **Valores em centavos.** Todas as colunas de dinheiro (`limit_amount`, `target_amount`, `current_amount`, `total_amount`, `amount`) guardam centavos como número inteiro, para evitar erros de arredondamento. A API recebe e devolve valores decimais, como `"150.50"`.
- **Exclusão lógica.** As tabelas com `deleted_at` não apagam linhas: o registro é marcado como excluído e some das consultas.
- **Cada usuário só acessa os próprios dados.** Toda tabela de dados do usuário tem `user_id`, exceto `installments`, que pertence ao usuário pela transação.
- **Tipos de transação.** `type` é `income` (entrada), `expense` (saída), `transfer` (saldo → meta) ou `withdrawal` (meta → saldo). Transferências e resgates usam `goal_id` e não usam `category_id`.
- **Só saídas têm parcelas.** Uma saída tem uma ou mais linhas em `installments`; entradas, transferências e resgates não têm nenhuma.
- **Como as parcelas foram geradas.** `schedule_type` vale `single` (à vista), `periodic` (parcelas iguais a cada `period_interval` × `period_unit`) ou `custom` (valores e datas livres). `installments_count` repete o número de parcelas para a listagem não precisar contá-las.
- **Recorrências.** Uma recorrência termina em `end_date`, depois de `occurrences` lançamentos ou nunca, se os dois forem nulos. `next_occurrence_on` é a próxima data a gerar; nulo significa que ela terminou. A combinação `(recurring_transaction_id, date)` é única em `transactions`, para que um mesmo dia não seja gerado duas vezes.
- **Ligações sem chave estrangeira.** `otp_codes` se liga a `users` pelo e-mail, porque o código pode ser pedido antes de a conta existir. `notifications.subject_id` aponta para o registro que gerou o aviso, que pode estar em tabelas diferentes. `personal_access_tokens` usa uma ligação polimórfica do Laravel.
