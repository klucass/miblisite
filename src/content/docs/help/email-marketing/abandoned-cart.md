---
title: Carrinho abandonado
description: Lembretes automáticos por e-mail para quem começou a comprar e não terminou, com o checkout já preenchido.
sidebar:
  order: 3
---

Quando alguém preenche o checkout e não conclui a compra, a Miblify manda até dois lembretes por e-mail para essa pessoa. O botão do e-mail leva de volta ao checkout do produto com nome, e-mail e telefone já preenchidos.

Isso cobre os casos mais comuns de venda perdida: Pix gerado e não pago, cartão recusado e desistência no meio do caminho.

A recuperação já vem **ligada** em todas as lojas.

## Quando os lembretes saem

| Lembrete | Quando |
|---|---|
| 1º | Cerca de 1 hora depois do abandono |
| 2º | Cerca de 24 horas depois do abandono |

O checkout é considerado abandonado depois de 30 minutos sem atividade. No caso do Pix, isso conta a partir do momento em que ele expira.

Nenhum lembrete sai entre 22h e 8h (horário de Brasília). Se cair nesse horário, ele espera até a manhã seguinte.

## Quem não recebe

A Miblify não manda lembrete quando:

- a pessoa já comprou o produto (de qualquer jeito, não só pelo link);
- ela se descadastrou dos e-mails da sua loja;
- o checkout não chegou a ter um e-mail;
- o produto é gratuito, está arquivado ou voltou para rascunho;
- as vendas da loja estão bloqueadas;
- o abandono foi há mais de 7 dias.

Cada carrinho recebe no máximo 2 lembretes. Se a mesma pessoa abrir vários checkouts do mesmo produto, ela recebe uma sequência só a cada 7 dias.

:::tip
Todo lembrete sai com o nome da sua loja, as respostas vão para o seu e-mail e há um link para a pessoa deixar de receber e-mails da loja. Quem se descadastra também sai das suas sequências e campanhas.
:::

## Editando os textos

1. No menu lateral, em **E-mail marketing**, clique em **Carrinho abandonado**.
2. Edite o **Assunto** e a **Mensagem** de cada lembrete.
3. Clique em **Salvar**.

A mensagem é texto simples. Deixe uma linha em branco para separar parágrafos. Você pode usar estas variáveis:

| Variável | Vira |
|---|---|
| `{{primeiro_nome}}` | Primeiro nome do comprador |
| `{{nome}}` | Nome completo |
| `{{produto}}` | Nome do produto |
| `{{loja}}` | Nome da sua loja |

Abaixo do texto, o e-mail sempre mostra o produto com o preço e o botão **Finalizar minha compra**.

Para voltar ao texto original, clique em **Texto padrão** e salve.

## Desligando

Na mesma tela, desmarque **Enviar lembretes** e clique em **Salvar**. Nenhum lembrete novo sai a partir daí.

## Acompanhando os resultados

O card **Recuperado** no Dashboard mostra quanto voltou em vendas no período escolhido e quantos carrinhos foram recuperados. Um carrinho conta como recuperado quando a pessoa recebeu ao menos um lembrete e comprou o produto em até 7 dias. Se o pedido for reembolsado, ele sai da conta.

A tela **Carrinho abandonado** também mostra os números dos últimos 30 dias, incluindo quantos lembretes foram enviados. Os lembretes entram no uso de e-mails da loja.
