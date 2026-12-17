---
title: Campanhas
description: Envie um e-mail único para quem comprou determinados produtos, na hora ou com data marcada.
sidebar:
  order: 2
---

Uma campanha é um e-mail enviado uma vez para os clientes que compraram determinados produtos. Serve para avisar de um lançamento, de uma aula ao vivo ou de uma atualização no conteúdo.

Cada pessoa recebe a campanha uma única vez, mesmo que tenha comprado mais de um dos produtos escolhidos.

## Criando uma campanha

1. No menu lateral, em **E-mail marketing**, clique em **Campanhas**.
2. Clique em **Nova campanha**.
3. Preencha o **Nome interno**. Ele só aparece para você.
4. Escreva o **Assunto** e o conteúdo do e-mail.
5. Em **Quem recebe**, escolha os produtos que definem o público.
6. Envie na hora ou agende, como explicado abaixo.

Se ainda não for enviar, clique em **Salvar rascunho**. A campanha fica na lista e você pode voltar a ela depois.

---

## Quem recebe

O público é formado por quem tem um pedido pago dos produtos que você marcar. Contam produtos pagos, produtos gratuitos e acessos que você liberou manualmente. Pedidos pendentes, cancelados ou reembolsados ficam de fora.

Acima da lista de produtos, escolha como combinar a seleção:

| Opção | Quem entra |
|-------|------------|
| Comprou qualquer um | Quem comprou pelo menos um dos produtos marcados. |
| Comprou todos | Só quem comprou todos os produtos marcados. |

### Excluindo compradores de outro produto

Abra **Excluir quem comprou...** e marque os produtos cujos compradores não devem receber a campanha. Por exemplo: para avisar do lançamento de um curso novo, marque seus produtos antigos no público e o curso novo na exclusão. Assim só recebe quem ainda não comprou.

Um produto não pode estar ao mesmo tempo no público e na exclusão.

### Contagem do público

O quadro abaixo da seleção mostra quantas pessoas vão receber, sem repetir e-mail. O número é atualizado enquanto você marca e desmarca produtos.

Clientes que se descadastraram dos e-mails da sua loja já ficam fora dessa conta.

A lista final é montada no momento do envio. Numa campanha agendada, quem comprar até a hora marcada também recebe, então o número pode mudar até lá.

Produtos arquivados não aparecem na lista, a não ser que já estivessem marcados na campanha.

---

## Escrevendo o e-mail

O editor tem negrito, itálico, sublinhado, título, subtítulo, listas, citação e link.

O botão **Variável** insere dados do cliente no texto:

| Variável | O que aparece |
|----------|---------------|
| `{{primeiro_nome}}` | Primeiro nome do cliente |
| `{{nome}}` | Nome completo |
| `{{email}}` | E-mail do cliente |

As variáveis também funcionam no assunto. O nome usado é o do pedido mais recente do cliente com nome preenchido. Se ele nunca informou o nome, a variável fica vazia.

### Imagens

Clique no botão de imagem na barra do editor, ou cole ou arraste o arquivo direto no texto. São aceitos JPEG, PNG, GIF e WEBP de até 5 MB.

Para mudar o tamanho, clique na imagem e arraste um dos cantos. A proporção é mantida. No celular, a imagem encolhe para caber na largura da tela.

### Enviar um teste

O botão **Enviar teste para mim** manda o e-mail para o endereço da sua conta. O teste usa o que está na tela, mesmo sem salvar. O assunto chega com `[TESTE]` na frente e as variáveis vêm preenchidas com os seus dados.

O assunto e o conteúdo precisam estar preenchidos para o teste funcionar.

---

## Enviando ou agendando

No quadro **Envio**:

1. Escolha **Enviar agora** ou **Agendar**.
2. Se escolher agendar, informe a data e a hora.
3. Clique em **Enviar campanha** ou **Agendar campanha**.
4. Confirme na janela que aparece.

Antes de enviar, a Miblify confere se a campanha tem assunto, conteúdo, pelo menos um produto no público e pelo menos uma pessoa para receber. O botão fica desabilitado enquanto o público estiver zerado.

O envio não pode ser desfeito. Depois que a campanha sai, ela não pode mais ser editada nem excluída.

### Campanhas agendadas

A data precisa ser no futuro. A campanha sai na hora marcada, com alguns minutos de diferença, porque os agendamentos são processados em rodadas.

Enquanto está agendada, a campanha pode ser editada. Clique em **Salvar alterações** para gravar as mudanças: o agendamento continua valendo, e a mensagem de confirmação mostra a data e a hora do envio. Para desistir do envio, abra a campanha e clique em **Cancelar**, no aviso com a data do agendamento. Ela volta a ser rascunho.

Depois que o envio começa, não dá mais para cancelar.

### Quanto tempo leva

Os e-mails saem em fila, em ritmo controlado. Campanhas grandes podem levar alguns minutos até chegar a todos. Se um envio falhar, a Miblify tenta de novo automaticamente.

---

## Status da campanha

| Status | Significado |
|--------|-------------|
| Rascunho | Salva, ainda não enviada nem agendada. |
| Agendada | Vai sair na data marcada. Ainda pode ser editada ou cancelada. |
| Enviando | A lista de destinatários está sendo montada. |
| Enviada | Os e-mails foram para a fila de envio. |

Na lista de campanhas, as enviadas mostram quantos e-mails já saíram do total de destinatários, por exemplo "120 / 130 enviados".

Ao abrir uma campanha enviada, você vê o assunto, o conteúdo, o público e o número de destinatários, além do detalhamento dos envios:

| Situação | Significado |
|----------|-------------|
| Enviados | Entregues ao serviço de envio. |
| Na fila | Aguardando a vez. |
| Enviando | Saindo neste momento. |
| Falharam | Deram erro. A Miblify tenta de novo algumas vezes. |
| Descadastrados | A pessoa se descadastrou entre a montagem da lista e o envio. |

---

## Como o e-mail chega ao cliente

O remetente é o nome da sua loja, com um endereço só dela, formado pelo endereço da loja: a loja `sualoja.miblify.com` envia de `sualoja@stores.miblify.com`. Quando o cliente responde, a resposta vai para o e-mail da sua conta na Miblify.

O topo do e-mail mostra o logo da loja, ou o nome dela se você não tiver logo. O rodapé explica que a pessoa recebeu o e-mail por ser cliente da sua loja, traz o link de descadastro e o selo "Enviado com Miblify".

---

## Descadastro

Todo e-mail de sequência ou campanha tem no rodapé o link "Não quero mais receber e-mails de" seguido do nome da sua loja. O cliente clica, confirma em **Sim, descadastrar** e pronto. Gmail e Outlook também mostram um botão próprio de cancelar inscrição, que tem o mesmo efeito.

Depois do descadastro:

- O cliente não recebe mais campanhas nem e-mails de sequências da sua loja.
- As sequências em que ele estava são encerradas.
- Os e-mails das compras, como recibo e acesso ao produto, continuam chegando normalmente.

O descadastro vale só para a sua loja. Se o cliente comprar em outra loja da Miblify, os e-mails dela continuam.

Se o cliente marcar o seu e-mail como spam, o efeito é o mesmo de um descadastro da sua loja.

:::note
Hoje não há como desfazer um descadastro pelo painel.
:::

---

## Endereços inexistentes e reclamações de spam

Quando um e-mail volta porque o endereço não existe, esse endereço deixa de receber e-mails de marketing de qualquer loja da Miblify. Os e-mails das compras continuam sendo enviados normalmente.

Se muitos clientes da sua loja marcarem os e-mails como spam, ou se muitos endereços da sua lista não existirem, a Miblify pausa as campanhas, sequências e lembretes de carrinho da sua loja até analisar o caso. Para evitar isso, mande e-mails só para quem comprou ou pegou um produto na sua loja e escreva sobre o que a pessoa espera receber.

---

## Excluindo uma campanha

Rascunhos e campanhas agendadas podem ser excluídos pelo ícone de lixeira na lista. Campanhas enviadas não podem ser excluídas.
