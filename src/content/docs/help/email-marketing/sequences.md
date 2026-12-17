---
title: Sequências automáticas
description: Configure e-mails que saem sozinhos alguns dias depois de uma compra e param quando o cliente compra o produto que você escolher.
sidebar:
  order: 1
---

Uma sequência é uma série de e-mails enviados automaticamente depois que alguém compra um produto. O uso mais comum é nutrir quem pegou um produto gratuito até a compra do produto pago.

Exemplo: quem baixou seu e-book gratuito recebe um e-mail logo depois, outro dois dias depois, outro uma semana depois. Se a pessoa comprar o curso no meio do caminho, os e-mails param.

## Criando uma sequência

1. No menu lateral, em **E-mail marketing**, clique em **Sequências**.
2. Clique em **Nova sequência**.
3. Dê um nome à sequência. Ele só aparece para você.
4. Em **Começa quando a pessoa compra**, marque os produtos que iniciam a sequência.
5. Se quiser, em **Para de enviar se a pessoa comprar**, marque os produtos que encerram a sequência.
6. Escreva os e-mails, como explicado abaixo.
7. Ligue a chave **Sequência ativa** se já quiser começar.
8. Clique em **Criar sequência**.

A sequência precisa de pelo menos um produto de entrada e um e-mail para ser salva. Um mesmo produto não pode iniciar e encerrar a mesma sequência.

---

## Quem entra na sequência

Entra quem tem um pedido pago com qualquer um dos produtos marcados em **Começa quando a pessoa compra**. Isso vale para produtos pagos, produtos gratuitos e acessos que você liberou manualmente para o cliente.

Só contam as compras feitas a partir do momento em que a sequência foi ativada. Quem comprou antes não entra.

A inscrição acontece em poucos minutos depois da confirmação do pagamento. Num Pix pago horas depois, o que vale é a hora em que o pagamento foi confirmado.

Cada endereço de e-mail entra uma única vez em cada sequência. Se a pessoa comprar o produto de novo depois, ela não recomeça do início.

Pedidos pendentes, cancelados ou reembolsados não inscrevem ninguém.

---

## Os e-mails da sequência

Cada e-mail tem três campos:

| Campo | O que faz |
|-------|-----------|
| Dias após a compra | Quando o e-mail sai. `0` significa logo após a compra. O máximo é 730 dias. |
| Assunto | O assunto que o cliente vê na caixa de entrada. Até 200 caracteres. |
| Conteúdo | O texto do e-mail, escrito no editor. |

Para incluir mais um, clique em **Adicionar e-mail**. O botão **Duplicar** cria uma cópia de um e-mail existente para você ajustar. **Remover** tira o e-mail da sequência.

A sequência aceita até 30 e-mails, e dois e-mails não podem sair no mesmo dia. A lista é organizada pelo número de dias, então a ordem em que você cria os e-mails não importa.

### Horário de envio

A contagem de dias parte da hora da compra. Se alguém comprou às 21h de segunda e o e-mail está marcado para 2 dias, ele sai por volta das 21h de quarta. Conte com alguns minutos de diferença, porque os envios são processados em rodadas.

Se um e-mail sair atrasado, por exemplo porque a sequência ficou pausada, o próximo respeita o intervalo que você definiu entre os dois. Se você planejou um e-mail a cada 2 dias, o cliente não recebe três de uma vez quando a sequência volta.

### Variáveis e imagens

O editor tem um botão **Variável** que insere dados do cliente no texto:

| Variável | O que aparece |
|----------|---------------|
| `{{primeiro_nome}}` | Primeiro nome do cliente |
| `{{nome}}` | Nome completo |
| `{{email}}` | E-mail do cliente |

As variáveis também funcionam no assunto. Se o cliente não informou o nome no checkout, a variável fica vazia. Por isso, evite frases que ficam estranhas sem o nome, como "Olá, {{primeiro_nome}}!".

Para inserir uma imagem, clique no botão de imagem na barra do editor, ou cole ou arraste o arquivo direto no texto. São aceitos JPEG, PNG, GIF e WEBP de até 5 MB. Para mudar o tamanho, clique na imagem e arraste um dos cantos. A proporção é mantida, e no celular a imagem encolhe para caber na tela.

### Enviar um teste

Embaixo do editor, o botão **Enviar teste para mim** manda o e-mail para o endereço da sua conta. O teste usa o que está na tela, mesmo que você ainda não tenha salvado. O assunto chega com `[TESTE]` na frente e as variáveis vêm preenchidas com os seus dados.

O assunto e o conteúdo precisam estar preenchidos para o teste funcionar.

---

## Quando a sequência para para um cliente

Antes de cada envio, a Miblify confere três coisas:

- **Comprou um produto de saída.** Se o cliente comprou, depois de entrar na sequência, algum produto marcado em **Para de enviar se a pessoa comprar**, ele sai da sequência e não recebe mais nada. Isso conta como conversão.
- **Pedido reembolsado ou estornado.** Se a compra que colocou o cliente na sequência foi reembolsada ou contestada, ele sai. A exceção é quando ele ainda tem outra compra paga do mesmo produto.
- **Descadastrou-se.** Se o cliente clicou no link de descadastro de qualquer e-mail da sua loja, ele também sai.

Quem já tinha o produto de saída antes de entrar na sequência sai no primeiro envio, sem receber nenhum e-mail, e não conta como conversão.

---

## Ativar e pausar

A chave na coluna **Status**, na lista de sequências, liga e desliga a sequência sem abrir a edição. A mesma chave aparece como **Sequência ativa** dentro da sequência.

Quando você pausa:

- Os e-mails param de sair. Quem já estava na sequência fica esperando.
- As compras continuam sendo registradas. Quem comprar o produto durante a pausa entra quando você ativar de novo.

Quando você ativa de novo:

- Quem comprou durante a pausa entra e começa do primeiro e-mail, no ritmo normal da sequência.
- Quem já estava na sequência continua de onde parou. Se algum e-mail ficou atrasado durante a pausa, ele sai logo, e os seguintes respeitam o intervalo entre eles.

Uma sequência criada já pausada e nunca ativada não puxa compras antigas: só entra quem comprar a partir da primeira ativação.

Só é possível ativar uma sequência que tenha pelo menos um e-mail.

---

## Editando uma sequência em andamento

Dá para editar uma sequência ativa. Clique em **Salvar alterações** para gravar. Algumas regras:

- Mudanças no assunto ou no conteúdo valem para os próximos envios. Quem já recebeu aquele e-mail não recebe de novo.
- Um e-mail novo marcado para um dia que o cliente já passou não é enviado para ele, porque chegaria fora de ordem. Ele vale para quem ainda não chegou naquele dia.
- Clientes que já concluíram a sequência não recebem e-mails adicionados depois.
- Ao remover um e-mail que já foi enviado, você precisa confirmar. A contagem de envios dele some junto.

---

## Acompanhando os resultados

Na lista de sequências você vê, para cada uma:

| Coluna | O que mostra |
|--------|--------------|
| E-mails | Quantos e-mails a sequência tem, em quantos dias, e quantos já foram enviados no total. |
| Inscritos | Total de pessoas que entraram, quantas estão em andamento, quantas concluíram e quantas converteram (compraram um produto de saída). |
| Status | Ativa ou Pausada. |

Dentro da sequência, cada e-mail mostra quantas vezes foi enviado. No fim da página, **Inscritos recentes** lista as últimas 50 pessoas que entraram, com a data de entrada, o último e-mail recebido e a situação:

| Situação | Significado |
|----------|-------------|
| Em andamento | Ainda vai receber e-mails. |
| Concluída | Já recebeu todos os e-mails. |
| Encerrada | Saiu antes do fim. O motivo aparece embaixo: "Comprou o produto de saída", "Já tinha o produto de saída", "Pedido reembolsado ou estornado" ou "Descadastrou-se". |

:::note
Só conta como "converteu" quem comprou o produto de saída depois de entrar na sequência.
:::

---

## Excluindo uma sequência

Na lista de sequências, clique no ícone de lixeira e confirme. Os envios param na hora e o histórico de envios da sequência é apagado junto. Se só quiser interromper por um tempo, pause em vez de excluir.

---

## Como o e-mail chega ao cliente

Todo e-mail sai com o nome da sua loja como remetente, de um endereço só dela (`sualoja@stores.miblify.com`). Quando o cliente responde, a resposta vai para o e-mail da sua conta na Miblify.

O topo do e-mail mostra o logo da loja, ou o nome dela se você não tiver logo. No rodapé há o selo "Enviado com Miblify" e um link para o cliente parar de receber e-mails da sua loja. Veja mais sobre isso em [Campanhas](/help/email-marketing/broadcasts/#descadastro).

---

## Boas práticas

Uma sequência de boas-vindas para um produto gratuito pode começar assim:

1. **Dia 0:** agradeça e explique como acessar o material.
2. **Dia 2:** dê uma dica prática ligada ao conteúdo.
3. **Dia 5:** conte um caso de alguém que teve resultado.
4. **Dia 7:** apresente o produto pago com o link do checkout.

Marque o produto pago em **Para de enviar se a pessoa comprar**. Assim quem comprou não continua recebendo oferta de algo que já tem.

Antes de ativar, mande um teste de cada e-mail para você e confira os links e as imagens no celular.
