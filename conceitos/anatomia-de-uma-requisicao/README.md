# anatomia-de-uma-requisicao

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Teste de API: o que sai do app quando você toca em Comprar?

Cada toque num app pode virar um pedido para outro sistema. O nome desse pedido é requisição.
Ela tem método, endereço, cabeçalho e, quando precisa enviar dado, um corpo.
Quem entende as partes sabe onde mexer para testar.

Método diz o que fazer. Endereço, onde. Cabeçalho, como ler. Corpo, o dado. Salve para revisar quando precisar.

#testedeapi #api #qa #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Se você fosse testar esse pedido, que quantidade estranha mandaria no corpo? Comenta um valor.
```

## TikTok

Título:

```
Teste de API: o que sai do app quando você toca em Comprar?
```

Legenda:

```
Cada toque num app pode virar um pedido para outro sistema. O nome desse pedido é requisição.
Ela tem método, endereço, cabeçalho e, quando precisa enviar dado, um corpo.
Quem entende as partes sabe onde mexer para testar.

Método diz o que fazer. Endereço, onde. Cabeçalho, como ler. Corpo, o dado. Salve para revisar quando precisar.

#testedeapi #api #qa #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | Você tocou em Comprar. O que saiu do app? |
| 2 | `02.jpg` | Pense num restaurante. Tabela com No restaurante, No app. Você, na mesa; o app: cliente. O garçom; a API. A cozinha; o servidor. API é o combinado que deixa um sistema pedir algo a outro. O pedido se chama requisição. |
| 3 | `03.jpg` | O pedido tem 4 partes. Quatro blocos empilhados. Método: POST, o que fazer. Endereço: /pedidos, onde. Cabeçalho: Content-Type application/json, como ler. Corpo: produto 42, quantidade 1, o dado do pedido. |
| 4 | `04.jpg` | De verdade, é só texto. Saída real do curl. Pedido: POST /pedidos, com Host, Content-Type e Content-Length. Resposta: 201 Created, Content-Type application/json e o corpo com id 1, produto 42 e quantidade 1. |
| 5 | `05.jpg` | A resposta tem 3 partes. Status: 201: criado. É o resultado em número. Cabeçalho: avisa o formato do que voltou. Corpo: o pedido criado, agora com um id. |
| 6 | `06.jpg` | O que o QA muda em cada parte. Tabela com Parte, Teste. Método; pedir de um jeito que a API não aceita. Endereço; buscar um pedido que não existe. Cabeçalho; enviar sem se identificar. Corpo; quantidade -1, ou vazia. A API deve recusar e explicar. |
| 7 | `07.jpg` | Método diz o que fazer. Endereço, onde. Cabeçalho, como ler. Corpo, o dado. Salve para revisar quando precisar. |
