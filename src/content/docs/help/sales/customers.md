---
title: Clientes
description: Veja quem comprou na sua loja, consulte o histórico de cada cliente e libere ou revogue acesso a produtos manualmente.
sidebar:
  order: 3
---

A página de clientes junta todos os pedidos da loja por e-mail. Cada pessoa aparece uma vez, com o histórico completo dela.

## A lista de clientes

No menu lateral, clique em **Clientes**.

Entra na lista todo e-mail que já fez um pedido na loja, pago ou não. Quem só gerou um Pix e não pagou também aparece, com a etiqueta **Lead**. Retirar um produto gratuito conta como pedido pago, então quem baixou um brinde não fica marcado como lead.

Cada linha mostra:

| Coluna | O que mostra |
|--------|--------------|
| Cliente | Nome e e-mail. Quando o cliente nunca informou o nome, aparece "Sem nome". |
| Pedidos | Quantidade de pedidos, somando todos os status. |
| Receita | Soma dos pedidos pagos desse cliente. |
| Último pedido | Data do pedido mais recente. |

A lista começa por quem fez pedido mais recentemente e mostra 20 clientes por página. Acima dela aparece o total de clientes.

### Buscando e filtrando

O campo **Buscar por email...** filtra enquanto você digita. Dá para buscar por parte do endereço, como `@empresa.com.br`.

O botão **Produto** abre uma lista com os produtos da loja. Marque um ou mais para ver só quem tem pedido com aqueles produtos. Para tirar o filtro, clique em **Limpar** ou no × de cada produto.

Com o filtro de produto ligado, as colunas Pedidos e Receita contam só os pedidos que têm aqueles produtos.

## Detalhes do cliente

Clique em qualquer linha para abrir a ficha do cliente. No topo ficam o nome, o e-mail, o telefone e o CPF. O telefone é o informado mais recentemente, já que nem todo produto pede telefone no checkout.

Logo abaixo vêm quatro números:

| Indicador | O que mede |
|-----------|------------|
| Total de pedidos | Todos os pedidos, em qualquer status. |
| Pedidos pagos | Só os pedidos pagos. |
| Receita | Soma dos pedidos pagos. |
| Cliente desde | Data do primeiro pedido. |

Em **Histórico** fica a lista de pedidos, do mais recente para o mais antigo. Cada pedido mostra o status (Pago, Pendente, Cancelado, Reembolsado ou Chargeback), um ícone de Pix ou cartão, a data, o valor e os produtos. Pedidos de produto gratuito aparecem como "Grátis".

## Liberando acesso manualmente

Serve para dar um produto sem cobrar: um brinde, uma cortesia para parceiro, um cliente que pagou por fora ou um caso de suporte.

### Para um cliente que já está na lista

1. Abra a ficha do cliente.
2. Clique em **Liberar produto**.
3. Escolha o produto em **Produto**. A lista não mostra os produtos que o cliente já tem.
4. Clique em **Liberar acesso**.

### Para alguém que ainda não comprou

1. Na página **Clientes**, clique em **Liberar produto**.
2. Preencha o **E-mail do cliente**.
3. Se quiser, preencha o **Nome do cliente**.
4. Escolha o produto e clique em **Liberar acesso**.

Se a loja ainda não tem nenhum cliente, o botão aparece como **Liberar produto manualmente**.

### O que acontece depois

- A Miblify cria um pedido pago de R$ 0,00, marcado como **Liberado manualmente** no histórico.
- O cliente recebe o mesmo e-mail de confirmação de uma compra normal, e o produto aparece na [Minha Biblioteca](/help/products/content-and-delivery/#como-o-comprador-acessa-a-minha-biblioteca) dele.
- Se você tem [webhooks](/help/integrations/webhooks/) configurados, eles recebem o aviso de pedido pago, como numa venda.
- O pedido não entra em receita, vendas nem conversão do dashboard.
- Módulos com liberação por dias começam a contar a partir do momento da liberação.

Sem nome preenchido, a Miblify usa o nome de algum pedido anterior desse e-mail na loja, se houver.

Dá para liberar produtos em rascunho. Produtos arquivados não aparecem na lista. Se o cliente já tem acesso ao produto, aparece o aviso "Este cliente já tem acesso a este produto."

:::tip
Confira o e-mail antes de liberar. O acesso fica preso ao endereço digitado, e um erro de digitação manda o produto para outra pessoa.
:::

## Revogando um acesso

Só os acessos liberados manualmente podem ser revogados. Compras feitas pelo checkout não têm essa opção.

1. Abra a ficha do cliente.
2. Em **Histórico**, encontre o pedido com a etiqueta **Liberado manualmente**.
3. Clique em **Revogar** e confirme.

O pedido passa para Cancelado e o produto sai da biblioteca do cliente. O cliente não recebe nenhum aviso por e-mail.

Se o cliente também comprou o mesmo produto pelo checkout, ele continua com acesso pela compra.
