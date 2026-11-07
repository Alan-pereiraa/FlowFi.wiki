# Casos de Uso

Diagrama de casos de uso atualizado com as decisões do projeto. Em relação ao diagrama original:

- **Manter conta financeira** saiu: cada usuário tem um único saldo, e não várias contas.
- **Recuperar senha** saiu: o login é sem senha, por código enviado ao e-mail.
- **Manter meta**, **Manter recorrência** e **Gerenciar notificações** entraram.
- **Visualizar dashboard** deixou de estender "Manter transação" e virou um caso de uso próprio.
- A rotina diária do sistema (o **Agendador**) entra como ator secundário: ela gera as recorrências e envia os lembretes.

```mermaid
flowchart LR
    U([Usuário])
    A([Agendador])

    subgraph FlowFi
        UC1(Autenticar-se por código)
        UC2(Manter usuário)
        UC3(Manter categoria)
        UC4(Definir orçamento)
        UC5(Manter transação)
        UC6(Pagar ou desfazer parcela)
        UC7(Preencher transação por voz)
        UC8(Manter recorrência)
        UC9(Manter meta)
        UC10(Transferir para meta ou resgatar)
        UC11(Visualizar dashboard)
        UC12(Gerenciar notificações)
        UC13(Gerar ocorrências de recorrência)
        UC14(Enviar lembretes)
    end

    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4
    U --- UC5
    U --- UC8
    U --- UC9
    U --- UC11
    U --- UC12

    UC6 -. extend .-> UC5
    UC7 -. extend .-> UC5
    UC10 -. extend .-> UC9
    UC4 -. extend .-> UC3

    A --- UC13
    A --- UC14
```
