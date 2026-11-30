# abrir-um-pull-request

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Pull request: subiu direto no main e ninguém revisou

O pull request é o pedido para juntar a sua branch ao main. No GitLab, ele se chama merge request.
No terminal você cria a branch, faz o commit e o push. Na plataforma, abre o pedido, o time revisa, a pipeline roda o teste e só então vem o merge.
O revisor não lê o projeto inteiro: ele vê só as linhas que mudaram.

Salve este post para revisar depois.

#git #github #qa #pullrequest #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: no git diff, a linha com + é a que entrou. E a linha que começa com -, o que ela quer dizer? Responda em uma palavra.
```

## TikTok

Título:

```
Pull request: subiu direto no main e ninguém revisou
```

Legenda:

```
O pull request é o pedido para juntar a sua branch ao main. No GitLab, ele se chama merge request.
No terminal você cria a branch, faz o commit e o push. Na plataforma, abre o pedido, o time revisa, a pipeline roda o teste e só então vem o merge.
O revisor não lê o projeto inteiro: ele vê só as linhas que mudaram.

Salve este post para revisar depois.

#git #github #qa #pullrequest #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | Subiu direto no main. Ninguém revisou. |
| 2 | `02.jpg` | Pull request: o pedido para juntar a sua branch. Uma linha principal chamada main. Dela sai uma branch com dois commits do teste novo. A branch volta para o main pelo pull request, onde o time revisa antes de juntar. No GitLab, o mesmo pedido se chama merge request. |
| 3 | `03.jpg` | Do terminal até o remoto. Saída real do git: git switch -c senha-errada cria a branch senha-errada. git commit -m "Testa senha errada" grava 1 arquivo com 4 linhas novas. git push -u origin senha-errada envia a branch nova para o remoto. O remoto aqui é uma pasta local, no lugar do GitHub. O pedido se abre na página da plataforma. |
| 4 | `04.jpg` | Na plataforma, 4 etapas. 1. Abrir: da sua branch para o main, com título e descrição. 2. Revisar: alguém do time lê, comenta e aprova. 3. Rodar a pipeline: o teste roda sozinho, sem ninguém clicar. 4. Merge: a branch entra no main. |
| 5 | `05.jpg` | O revisor vê só o que mudou. Saída real de git diff main: o teste de senha certa aparece sem marca, porque o main já tinha. Com + na frente, as linhas novas: a função test_login_com_senha_errada, com assert "incorreta" in "Senha incorreta". |
| 6 | `06.jpg` | Seu teste chega ao main revisado. 1. Crie uma branch para o trabalho. 2. Commit e push da branch. 3. Abra o pull request. 4. O time revisa e a pipeline roda. 5. Merge no main. |
| 7 | `07.jpg` | Próximo post: O que a pipeline faz com o teste. Salve este post para revisar depois. |
