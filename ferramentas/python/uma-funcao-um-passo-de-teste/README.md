# uma-funcao-um-passo-de-teste

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Python para QA: o mesmo assert em 10 testes? Escreva 1 vez.

Quando o mesmo passo aparece em vários testes, ele vira uma função com def.
O que muda de um teste para outro entra como parâmetro.
Se a regra mudar, você troca num lugar só. E quando falha, o pytest mostra os valores que a função recebeu.

Próximo post: O page object começa aqui. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: um teste chama conferir_usuario(dados, "Ana"), mas os dados vieram com nome "Bia" e ativo True. Qual linha da função falha? Responda 2 ou 3.
```

## TikTok

Título:

```
Python para QA: o mesmo assert em 10 testes? Escreva 1 vez.
```

Legenda:

```
Quando o mesmo passo aparece em vários testes, ele vira uma função com def.
O que muda de um teste para outro entra como parâmetro.
Se a regra mudar, você troca num lugar só. E quando falha, o pytest mostra os valores que a função recebeu.

Próximo post: O page object começa aqui. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | A palavra def, uma função em Python. O mesmo assert em 10 testes? Escreva 1 vez. |
| 2 | `02.jpg` | Sem função, o passo se repete. Código test_sem_funcao.py: test_usuario_7 com dados de Ana ativa e dois asserts, ativo is True e nome == "Ana"; test_usuario_8 com dados de Bia ativa e os mesmos dois asserts com "Bia". Saída real do pytest 8.3: 2 passed in 0.01s. Mudou a regra? Você troca em 2 lugares. Com 10 testes, em 10. |
| 3 | `03.jpg` | Uma função, peça por peça. Linha def conferir_usuario(dados, nome):. def cria a função. conferir_usuario é o nome do passo. (dados, nome) são os parâmetros: o que muda em cada teste. 4 espaços: o corpo, escrito 1 vez só. |
| 4 | `04.jpg` | Cada teste chama o passo. Código test_com_funcao.py: a função conferir_usuario(dados, nome) com assert dados["ativo"] is True e assert dados["nome"] == nome; test_usuario_7 chama conferir_usuario(dados, "Ana"); test_usuario_8, com ativo False, chama conferir_usuario(dados, "Bia"). Saída real do pytest 8.3: 1 failed, 1 passed in 0.12s. |
| 5 | `05.jpg` | A falha mostra o passo e os valores. Saída real do pytest: a linha conferir_usuario(dados, "Bia") marcada; dados = {'ativo': False, 'nome': 'Bia'}, nome = 'Bia'; dentro da função, a linha assert dados["ativo"] is True marcada e o erro E assert False is True. |
| 6 | `06.jpg` | Do passo repetido à função. 1. def cria a função. 2. Parâmetro é o que muda. 3. O passo fica escrito 1 vez. 4. Cada teste só chama o passo. 5. A falha mostra os valores. |
| 7 | `07.jpg` | Próximo post: O page object começa aqui. Salve este post para revisar depois. |
