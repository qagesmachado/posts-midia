# o-page-object-comeca-aqui

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Python para QA: a tela de login mudou? Com classe, você troca em 1 lugar

Uma classe junta tudo o que dá para fazer numa página: é o molde.
O objeto é a página criada a partir dele, e o método é a ação, como entrar.
O teste só chama o método. Se a tela mudar, você troca na classe e os testes ficam iguais.
É essa a ideia do page object no Selenium e no Playwright.

Próximo post: Traceback de baixo para cima. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: crie um teste novo que chama pagina.entrar com um e-mail que não está em USUARIOS. O que o método devolve?
```

## TikTok

Título:

```
Python para QA: a tela de login mudou? Com classe, você troca em 1 lugar
```

Legenda:

```
Uma classe junta tudo o que dá para fazer numa página: é o molde.
O objeto é a página criada a partir dele, e o método é a ação, como entrar.
O teste só chama o método. Se a tela mudar, você troca na classe e os testes ficam iguais.
É essa a ideia do page object no Selenium e no Playwright.

Próximo post: Traceback de baixo para cima. Salve este post para revisar depois.

#python #qa #pytest #automacaodetestes #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | class. uma classe em Python. A tela de login mudou. Você troca em 1 lugar. |
| 2 | `02.jpg` | 3 palavras para ler um page object. Classe: o molde de uma página, class PaginaLogin. Objeto: a página criada a partir do molde, pagina = PaginaLogin(...). Método: o que dá para fazer na página, pagina.entrar(...). |
| 3 | `03.jpg` | A página vira uma classe. Código test_login.py: class PaginaLogin: / def __init__(self, usuarios): / self.usuarios = usuarios / def entrar(self, email, senha): / if self.usuarios.get(email) == senha: / return "Home" / return "Senha incorreta". __init__: prepara o objeto quando ele é criado. self: a própria página, dentro da classe. |
| 4 | `04.jpg` | O teste só chama a página. Código test_login.py: USUARIOS = {"ana@teste.com": "Test@123"} / def test_login_valido(): / pagina = PaginaLogin(USUARIOS) / tela = pagina.entrar("ana@teste.com", "Test@123") / assert tela == "Home" / def test_senha_errada(): / pagina = PaginaLogin(USUARIOS) / tela = pagina.entrar("ana@teste.com", "123") / assert tela == "Senha incorreta". saída real · pytest 8.3 · 08/12/2026. Saída do terminal: > pytest -q test_login.py / 2 passed in 0.01s. |
| 5 | `05.jpg` | O page object começa aqui. Sem a classe. Cada teste repete o caminho. Mudou a tela, muda tudo. Com a classe. O caminho fica no método. No Selenium, entrar() digita e clica. Aqui, um dicionário simula a página. |
| 6 | `06.jpg` | Da tela à classe. Classe é o molde da página. Objeto é a página criada. Método é o que a página faz. O teste só chama o método. A tela mudou: troca na classe. |
| 7 | `07.jpg` | Próximo post: Traceback de baixo para cima. Salve este post para revisar depois. |
