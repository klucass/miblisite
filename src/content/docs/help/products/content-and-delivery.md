---
title: Conteúdo, módulos e entrega
description: Organize os arquivos do produto em módulos, programe a liberação de cada um e entenda como o comprador recebe o material.
sidebar:
  order: 2
---

Tudo que o cliente recebe depois da compra fica na aba **Conteúdo** do produto. Os arquivos são organizados em módulos, e cada módulo pode ser liberado na hora ou mais tarde.

## Criando módulos

A aba **Conteúdo** só aparece depois que o produto foi criado. Para chegar nela:

1. No menu lateral, clique em **Produtos** e abra o produto para edição.
2. Clique na aba **Conteúdo**.
3. Clique em **Criar novo módulo**.

O módulo nasce com o nome "Módulo #1", "Módulo #2" e assim por diante. Para mudar o nome, passe o mouse sobre o módulo e clique no ícone de lápis. Ali você também escreve uma descrição curta e define a liberação. Clique em **Salvar** para gravar.

Para mudar a ordem, arraste o módulo pela alça à esquerda do título. O aluno vê os módulos na mesma ordem.

O ícone de lixeira remove o módulo junto com todos os arquivos dele. Não tem como desfazer.

## Adicionando arquivos

Abra o módulo e clique em **Clique para subir arquivos neste módulo**. O envio é de um arquivo por vez, e uma barra mostra o progresso até terminar.

O tipo de cada item é identificado sozinho pelo arquivo:

| Tipo | Arquivos |
|------|----------|
| Vídeo | Qualquer formato de vídeo. |
| Áudio | Qualquer formato de áudio. |
| PDF | Arquivos PDF. |
| Documento | Word e outros arquivos do Office. |
| Arquivo | Todo o resto, como ZIP, imagens e planilhas em outros formatos. |

Todos os itens são entregues para download. A biblioteca não reproduz vídeo nem áudio dentro da página: o aluno baixa o arquivo e abre no aparelho dele.

O item aparece com o nome original do arquivo, então vale renomear o arquivo no computador antes de subir. Para tirar um item, clique na lixeira ao lado dele e confirme.

## Liberação programada

Cada módulo tem uma regra de liberação. Para mudar, edite o módulo pelo ícone de lápis e escolha uma opção em **Liberação do módulo**:

| Opção | Como funciona |
|-------|---------------|
| Imediata | O módulo fica disponível assim que o pagamento é confirmado. É o padrão. |
| Alguns dias após a compra | O módulo abre um número de dias depois da compra de cada aluno. Aceita de 1 a 3650 dias. |
| Em uma data fixa | O módulo abre para todos os alunos no mesmo dia e hora. |

Depois de salvar, o módulo mostra a regra no cabeçalho, por exemplo "Libera 7 dias após a compra".

### Como os prazos são contados

Na liberação por dias, a contagem começa quando o pagamento é confirmado, não quando o pedido é criado. Se o cliente gerou o Pix na segunda e pagou na quarta, os dias contam a partir de quarta. A conta é feita em horas: um módulo de 7 dias para quem pagou às 15h abre às 15h do sétimo dia.

Quem recebe o produto por [liberação manual](/help/sales/customers/) começa a contar no momento em que o acesso foi liberado.

Na data fixa, você digita a data e a hora no seu horário local (o campo mostra qual fuso está sendo usado). Cada aluno vê o horário de liberação convertido para o fuso dele.

A regra vale para todos os alunos, inclusive para quem já comprou. Se você mudar um módulo de "Imediata" para "Em uma data fixa", ele fecha também para quem já tinha acesso, até a nova data chegar.

### O que o aluno vê

Na Minha Biblioteca, um módulo ainda fechado aparece com um cadeado e a mensagem "Módulo ainda não liberado". Logo abaixo vem quando ele abre:

- "Disponível hoje às 15:00"
- "Disponível amanhã às 09:30"
- "Disponível em 20/03/2027 às 10:00"

O dia e a hora aparecem no fuso horário do aparelho do aluno. Quem mora em Portugal vê o horário de Portugal, quem está em Manaus vê o horário de Manaus.

Enquanto o módulo estiver fechado, os arquivos dele não aparecem e não podem ser baixados, nem por link direto.

:::tip
O botão **Visualizar área de membros**, na edição do produto, abre a área do aluno para você conferir módulos e arquivos. Como não existe uma compra sua, os módulos liberados por dias aparecem abertos, com a regra escrita no lugar da data.
:::

## Marca d'água nos PDFs

Todo PDF baixado pela Minha Biblioteca sai com uma linha de identificação no rodapé de cada página:

```
Licenciado para Maria Silva   |   maria@email.com   |   CPF 123.456.789-00
```

O texto usa o nome, o e-mail e o CPF (ou CNPJ) informados no pedido que deu acesso ao produto. Se algum desses dados não existir, por exemplo o CPF numa liberação manual, a linha sai só com o que tiver. Acentos são removidos, então "José" aparece como "Jose".

A ideia não é impedir a cópia. É fazer com que um PDF compartilhado leve junto o nome e o documento de quem comprou, o que desestimula o repasse.

Alguns detalhes:

- A marca é pequena e centralizada no rodapé. Ela continua legível em página branca, escura ou com foto.
- Só PDFs recebem marca. Vídeos, áudios, documentos do Office e arquivos ZIP são entregues como foram enviados. Um PDF dentro de um ZIP também sai sem marca.
- O arquivo que você subiu continua original. A marca é aplicada a cada download, com os dados de quem está baixando.
- Se um PDF estiver em um formato que não permite a marca, o aluno recebe o arquivo original para não ficar sem o material.
- Não existe opção para desligar a marca d'água.

## Como o comprador acessa a Minha Biblioteca

A Minha Biblioteca é a área onde o cliente encontra tudo que comprou, de todas as lojas da Miblify, com o mesmo e-mail.

Depois do pagamento, o cliente recebe um e-mail de confirmação. Por padrão, o botão desse e-mail leva direto para a Minha Biblioteca, sem senha, e o link vale por 30 dias. Se você trocou o destino do botão na [personalização do produto](/help/products/personalization/), o cliente entra pelo caminho abaixo.

Se o link venceu ou o e-mail se perdeu, o cliente entra assim:

1. Acessa `app.miblify.com/login/my_library`.
2. Informa o e-mail usado na compra.
3. Recebe um e-mail com um código de 6 dígitos e um novo link.
4. Digita o código na tela ou clica no link.

O código vale por 10 minutos. Só recebe o e-mail quem tem pelo menos uma compra paga com aquele endereço.

Dentro da biblioteca, o cliente vê a lista de produtos. Ao abrir um deles, aparecem os módulos, os arquivos com tamanho e tipo, e os detalhes do pedido.

Se você excluir sua conta, os clientes continuam acessando o que compraram pela biblioteca.
