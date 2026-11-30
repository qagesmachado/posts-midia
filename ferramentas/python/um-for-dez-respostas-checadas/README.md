# um-for-dez-respostas-checadas

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Python para QA: 10 respostas da API. Você confere uma por uma?

O for passa em cada item da lista e o if separa o 200 do erro.
Com o assert dentro do for, o teste para na primeira falha e esconde as outras.
Junte as falhas numa lista e faça um assert só no fim: o pytest mostra todas de uma vez.

Próximo post: O JSON da API é um dicionário. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: se a lista tivesse 3 respostas com erro, o que o assert dentro do for mostraria? Responda com o número da resposta.
```

## TikTok

Título:

```
Python para QA: 10 respostas da API. Você confere uma por uma?
```

Legenda:

```
O for passa em cada item da lista e o if separa o 200 do erro.
Com o assert dentro do for, o teste para na primeira falha e esconde as outras.
Junte as falhas numa lista e faça um assert só no fim: o pytest mostra todas de uma vez.

Próximo post: O JSON da API é um dicionário. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | for. 1 laço no lugar de 10 linhas iguais. 10 respostas. Você confere uma por uma? |
| 2 | `02.jpg` | A API respondeu 10 vezes. Grade com 10 códigos: 200, 200, 200, 404, 200, 200, 500, 200, 200, 200. Os erros são a resposta 4 (404) e a 7 (500). 200 é o código de sucesso. 404 e 500 são erro. Achar os 2 no olho cansa. O for faz isso por você. |
| 3 | `03.jpg` | O for passa em cada item. Código checar_status.py: status = [200, 200, 200, 404, 200, 200, 500, 200, 200, 200]. for codigo in status: if codigo == 200: print("ok"); else: print("falhou:", codigo). Saída real com Python 3.11: ok, ok, ok, falhou: 404, ok, ok, falhou: 500, ok, ok, ok. |
| 4 | `04.jpg` | Com assert dentro, o for para no 1º erro. Saída real do pytest 8.3 para test_status_para.py: assert codigo == 200 dentro do for; E assert 404 == 200; 1 failed in 0.13s. O 500 da resposta 7 nem aparece. Você corrige o 404 e só então descobre o próximo. |
| 5 | `05.jpg` | Junte as falhas, depois o assert. Código test_status_junta.py: falhas = []; for codigo in status: if codigo != 200: falhas.append(codigo); assert falhas == []. Saída real do pytest: E assert [404, 500] == []; 1 failed in 0.12s. As 2 falhas aparecem de uma vez: a resposta 4 e a 7. |
| 6 | `06.jpg` | Um for, todas as falhas. 1. for passa em cada item da lista. 2. if separa o ok do erro. 3. assert no for para no 1º erro. 4. Junte as falhas numa lista. 5. Um assert no fim mostra todas. |
| 7 | `07.jpg` | Próximo post: O JSON da API é um dicionário. Salve este post para revisar depois. |
