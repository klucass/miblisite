---
title: Checkout e vendas
description: Entenda como funciona o checkout, o pagamento por Pix e cartão de crédito e o acompanhamento de vendas na Miblify.
sidebar:
  order: 1
---

Este artigo acompanha uma compra na sua loja do começo ao fim, desde a chegada do cliente na vitrine até a confirmação do pagamento.

## Vitrine da loja

Sua loja tem uma vitrine pública no endereço:

```
https://sua-loja.miblify.com
```

Lá o cliente vê todos os produtos publicados, com nome, descrição, imagem e preço. Ao clicar em um deles, vai direto para o checkout.

## Tipos de checkout

O checkout muda conforme o produto:

| Tipo do produto | Checkout exibido |
|-----------------|------------------|
| Pago | Formulário de dados pessoais e pagamento por Pix, cartão de crédito ou os dois. |
| Gratuito | Checkout simplificado, sem etapa de pagamento. |
| Em rascunho | Página avisando que o produto ainda não está disponível. |

## Formas de pagamento no checkout

O checkout mostra só as formas de pagamento que têm um gateway escolhido. Você define isso em **Integrações**, na aba **Gateways de pagamento**, no bloco **Configuração de Pagamento**: um gateway para **Cartão de Crédito** e outro para **Pix**. Se só o Pix estiver configurado, o cliente vê só o Pix, e o mesmo vale para o cartão.

Hoje o cartão de crédito funciona com o Mercado Pago. O Pix funciona com o Mercado Pago ou com o Pague Dev. Veja como conectar em [configurando pagamentos](/help/payments/setup-payments/).

## Compra paga com Pix

1. O cliente preenche nome, e-mail e CPF.
2. Escolhe pagar com Pix.
3. A Miblify gera o código Pix pelo gateway que você conectou.
4. O cliente vai para a página de finalização e pode copiar o código ou escanear o QR Code.
5. Quando o banco confirma o pagamento, o pedido passa para pago automaticamente.

## Compra paga com cartão de crédito

1. O cliente preenche nome, e-mail e CPF.
2. Escolhe **Cartão de Crédito**.
3. Digita número, validade, código de segurança e o nome como está no cartão. O checkout aceita as bandeiras mais usadas no Brasil, inclusive Elo e Hipercard (com até 19 dígitos), American Express e Diners.
4. Escolhe o número de parcelas.
5. Clica em **Finalizar Pagamento**.

Se o pagamento for aprovado, o cliente vai para a tela "Pagamento aprovado!" e o pedido passa para pago na hora, com o acesso liberado.

Às vezes o Mercado Pago coloca o pagamento em análise antes de aprovar. Nesse caso o cliente vê a tela "Pagamento em análise", com o aviso de que não precisa pagar de novo, e o pedido fica aguardando. Quando a análise termina e o pagamento é aprovado, o pedido passa para pago e o acesso é liberado sozinho. Se for recusado, o pedido é cancelado.

Se o banco recusar, o cliente continua no checkout e vê o motivo, quando o Mercado Pago informa: saldo insuficiente, código de segurança incorreto, cartão bloqueado, entre outros. Ele pode corrigir os dados, tentar outro cartão ou pagar com Pix. Uma tentativa recusada não gasta o uso do cupom, e o cliente pode receber os lembretes de [carrinho abandonado](/help/email-marketing/abandoned-cart/) se não voltar para concluir.

### Parcelamento

O campo **Parcelamento** aparece depois que o cliente digita os seis primeiros números do cartão. As opções vêm do Mercado Pago, já com o valor de cada parcela e o total, e a primeira opção vem marcada.

Quem define o número de parcelas e os juros é o Mercado Pago, de acordo com o cartão e com as condições de parcelamento da sua conta de lá. A Miblify não cobra nem define juros. O pedido fica registrado na Miblify com o preço do produto, já descontado o cupom, se houver. Os juros de parcelamento, quando existem, são cobrados pelo Mercado Pago do cliente.

Se o cliente aplicar um cupom depois de digitar o cartão, as parcelas são recalculadas com o novo valor.

### Assinaturas

O tipo de produto Assinatura ainda aparece como "em breve" no cadastro. Por enquanto, todo produto pago é cobrado uma única vez, no Pix ou no cartão.

## Compra de produto gratuito

O cliente preenche nome e e-mail, e o produto é liberado na hora.

## Cancelamento automático de Pix

Um Pix que não for pago em até uma hora é cancelado sozinho. Dentro dessa janela, a Miblify confere o pagamento com o gateway de tempos em tempos, para que nenhuma confirmação se perca no caminho. Depois do cancelamento, o cliente pode receber os lembretes de [carrinho abandonado](/help/email-marketing/abandoned-cart/).

## Origem da venda (UTMs)

Se o link que trouxe o cliente tiver parâmetros UTM, por exemplo o link da sua página de vendas, eles acompanham o cliente até a compra. A origem aparece no detalhe do pedido, no ranking de origem do dashboard e no webhook. Veja como montar esses links em [parâmetros do checkout](/help/sales/checkout-params/).

## Acompanhando suas vendas

### Painel principal

O dashboard resume o período escolhido em receita, número de vendas, ticket médio e taxa de conversão, cada um comparado com o período anterior. Abaixo vêm o gráfico de receita por dia, o funil de conversão, os produtos que mais faturaram, a origem das vendas e a lista dos dez pedidos mais recentes. Os detalhes de cada painel estão no artigo do [painel administrativo](/help/admin/dashboard/).

### Página de pedidos

No menu lateral, clique em **Pedidos** para ver todos os pedidos da loja. Cada linha traz o identificador do pedido, o nome e e-mail do cliente, o produto, o valor total, a data de criação e o status, que pode ser pago, aguardando ou cancelado.

## Próximo passo

Para conectar sua loja com sistemas externos e receber dados de venda automaticamente, configure as [integrações e webhooks](/help/integrations/webhooks/).
