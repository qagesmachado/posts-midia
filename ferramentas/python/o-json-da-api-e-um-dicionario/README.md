# o-json-da-api-e-um-dicionario

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Python para QA: a API respondeu. Como você pega o nome?

A resposta da API chega como texto. O json.loads transforma esse texto num dicionário do Python.
Com o dicionário, você pega cada valor pela chave e confere no teste com assert.
Se a chave pode não vir, use .get(): ele devolve None em vez de parar o programa.

Próximo post: Uma função, um passo de teste. Salve este post para revisar depois.

#python #qa #pytest #testedeapi #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: no JSON a resposta veio com "ativo": false. Depois do json.loads, o que dados["ativo"] mostra? Responda em uma palavra.
```

## TikTok

Título:

```
Python para QA: a API respondeu. Como você pega o nome?
```

Legenda:

```
A resposta da API chega como texto. O json.loads transforma esse texto num dicionário do Python.
Com o dicionário, você pega cada valor pela chave e confere no teste com assert.
Se a chave pode não vir, use .get(): ele devolve None em vez de parar o programa.

Próximo post: Uma função, um passo de teste. Salve este post para revisar depois.

#python #qa #pytest #testedeapi #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | Chaves { }, a resposta da API em Python. A API respondeu. Como você pega o nome? |
| 2 | `02.jpg` | JSON vira dicionário, peça por peça. No JSON, o texto da API: { } vira dict; "Ana" vira str; 7 vira int; true vira True; null vira None. Quem faz a conversão é o json.loads, que já vem no Python. |
| 3 | `03.jpg` | Pegue o valor pela chave. Código ler_resposta.py: import json; resposta com id 7, nome Ana, ativo true e cupom null; dados = json.loads(resposta); print(type(dados)); print(dados["nome"]); print(dados["ativo"]); print(dados["cupom"]). Saída real com Python 3.11: <class 'dict'>, Ana, True, None. |
| 4 | `04.jpg` | Chave que não veio: .get() avisa. Saída real de chave_que_nao_existe.py: None, depois print(dados["email"]) e KeyError: 'email'. dados.get("email") devolve None e o programa segue. dados["email"] para o programa com KeyError. |
| 5 | `05.jpg` | No teste, um assert por campo. Código test_usuario.py: dados = json.loads(resposta); assert dados["nome"] == "Ana"; assert dados["ativo"] is True; assert "email" not in dados. Saída real do pytest 8.3: 1 passed in 0.02s. |
| 6 | `06.jpg` | Da resposta ao assert. 1. json.loads transforma texto em dict. 2. true vira True, null vira None. 3. dados["nome"] pega o valor. 4. .get() devolve None se faltar. 5. "chave" in dados confere se veio. |
| 7 | `07.jpg` | Próximo post: Uma função, um passo de teste. Salve este post para revisar depois. |
