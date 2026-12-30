# tdd

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
TDD: o teste vem antes do código. Como isso funciona?

TDD é a sigla em inglês de desenvolvimento orientado por testes.
Primeiro você escreve o teste, que falha porque o código ainda não existe. Depois escreve o código que faz passar. Por fim, melhora o que escreveu.
O exemplo do post é o frete grátis de uma loja.

TDD: o teste falha, o código faz passar, e só então você melhora. Salve para revisar quando precisar.

#tdd #testedesoftware #qa #automacaodetestes #pytest
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Você já viu um time usar TDD de verdade? Comenta sim ou não.
```

## TikTok

Título:

```
TDD: o teste vem antes do código. Como isso funciona?
```

Legenda:

```
TDD é a sigla em inglês de desenvolvimento orientado por testes.
Primeiro você escreve o teste, que falha porque o código ainda não existe. Depois escreve o código que faz passar. Por fim, melhora o que escreveu.
O exemplo do post é o frete grátis de uma loja.

TDD: o teste falha, o código faz passar, e só então você melhora. Salve para revisar quando precisar.

#tdd #testedesoftware #qa #automacaodetestes #pytest
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | TDD: desenvolvimento orientado por testes. O teste vem antes do código. Dá certo? |
| 2 | `02.jpg` | O ciclo tem 3 passos. Fluxo de cima para baixo: Vermelho: escreva o teste e veja falhar; Verde: escreva o código que faz o teste passar; Refatorar: melhore o código, com o teste passando. Depois, começa de novo com o próximo teste. |
| 3 | `03.jpg` | Vermelho: ainda não existe código. Código do teste: compra de 200 tem frete 0 e compra de 199 paga 20. Saída real: ModuleNotFoundError, No module named frete, 1 error. A regra: a partir de R$ 200, frete grátis. Abaixo, R$ 20. |
| 4 | `04.jpg` | Verde: só o necessário. Código de frete.py: se o total for maior ou igual a 200, devolve 0; senão, 20. Saída real: 2 passed. |
| 5 | `05.jpg` | Refatorar: melhora sem medo. Código refatorado: os números 20 e 200 ganham os nomes FRETE e MINIMO_GRATIS. Saída real: 2 passed. Os números ganharam nome. O teste confirma que a regra não mudou. |
| 6 | `06.jpg` | E o QA nessa história? Quem escreve o teste: em geral, o desenvolvedor, junto com o código. Onde o QA ajuda: sugerindo os casos: 200, 199 e o carrinho vazio. O que fica: testes automáticos que protegem as próximas mudanças. |
| 7 | `07.jpg` | TDD: o teste falha, o código faz passar, e só então você melhora. Salve para revisar quando precisar. |
