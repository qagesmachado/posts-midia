# dez-texto-nao-e-dez-numero

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Python para QA: o assert falhou e os dois valem 10

Com aspas, "10" é texto (str). Sem aspas, 10 é número (int). Para o Python, os dois nunca são iguais.
O número chega como texto mais do que parece: o que a pessoa digita, a célula do .csv, a variável de ambiente.
Converta com int() antes do assert e o teste mede o que você queria medir.

Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio rápido: o que o Python imprime com print("2" * 3)? Responda só com o resultado.
```

## TikTok

Título:

```
Python para QA: o assert falhou e os dois valem 10
```

Legenda:

```
Com aspas, "10" é texto (str). Sem aspas, 10 é número (int). Para o Python, os dois nunca são iguais.
O número chega como texto mais do que parece: o que a pessoa digita, a célula do .csv, a variável de ambiente.
Converta com int() antes do assert e o teste mede o que você queria medir.

Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | 10 ≠ 10, segundo o seu teste. O assert falhou. Os dois valem 10. |
| 2 | `02.jpg` | O pytest mostra as aspas. Saída real do terminal: o teste test_preco_do_carrinho guarda preco = "10", que veio do campo da tela, e compara com assert preco == 10. Resultado: AssertionError: assert '10' == 10, 1 failed. '10' com aspas é texto. 10 sem aspas é número. Para o Python, os dois nunca são iguais. |
| 3 | `03.jpg` | Texto e número somam diferente. Código em tipos.py: print(type("10")), print(type(10)), print("10" + "5") e print(10 + 5). Saída real: class str, class int, 105 e 15. |
| 4 | `04.jpg` | Onde o número chega como texto. input(): tudo o que a pessoa digita vem como str. Arquivo .csv: o módulo csv lê cada célula como str. Variável de ambiente: os.environ guarda só str. |
| 5 | `05.jpg` | Converta antes de comparar. Código: preco = "10" e assert int(preco) == 10. Antes, com assert preco == 10: 1 failed. Depois, com assert int(preco) == 10: 1 passed. Saída real do pytest, 30/11/2026. int() para inteiro; preço com centavos pede outro cuidado. |
| 6 | `06.jpg` | Antes de culpar o sistema. 1. Aspas fazem texto: "10". 2. type() mostra o tipo. 3. "10" + "5" dá "105". 4. Tela, csv e ambiente trazem str. 5. int() converte antes do assert. |
| 7 | `07.jpg` | Próximo post: Um for, dez respostas checadas. Salve este post para revisar depois. |
