# gatilho-de-push-e-pr

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
GitHub Actions: fez push e nada rodou? Veja o gatilho

O gatilho diz em que momento a pipeline começa. No GitHub Actions, ele fica no on: do arquivo.
Um uso comum é rodar no pull request, antes de juntar o código, e de novo quando ele entra na main.
Se nada rodou, o motivo costuma estar no evento, na branch ou no lugar do arquivo.

Próximo post: Git, GitHub, GitLab e Bitbucket. Salve este post para revisar depois.

#githubactions #qa #cicd #automacaodetestes #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: você quer rodar o teste toda noite, sem ninguém fazer push. Qual gatilho usa?
```

## TikTok

Título:

```
GitHub Actions: fez push e nada rodou? Veja o gatilho
```

Legenda:

```
O gatilho diz em que momento a pipeline começa. No GitHub Actions, ele fica no on: do arquivo.
Um uso comum é rodar no pull request, antes de juntar o código, e de novo quando ele entra na main.
Se nada rodou, o motivo costuma estar no evento, na branch ou no lugar do arquivo.

Próximo post: Git, GitHub, GitLab e Bitbucket. Salve este post para revisar depois.

#githubactions #qa #cicd #automacaodetestes #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | on: a parte do arquivo que diz quando rodar. Fez push e nada rodou? Veja o gatilho. |
| 2 | `02.jpg` | 2 momentos para rodar o teste. Push: Você enviou commits para uma branch. Pull request (PR): Você pediu para juntar a sua branch na principal. Gatilho é o evento que faz a pipeline começar. |
| 3 | `03.jpg` | No GitHub Actions, fica no on: Arquivo testes.yml: on push na branch main, on pull_request para a branch main, e um job que instala e roda o pytest. |
| 4 | `04.jpg` | Com esse arquivo, roda ou não? Tabela com O que você fez, Teste. Push na sua branch; não roda. Abriu o PR para a main; roda. Novo commit nesse PR; roda. Merge na main; roda. O filtro branches deixa a sua branch de fora do push. |
| 5 | `05.jpg` | Mais 2 gatilhos úteis. Trecho de YAML: workflow_dispatch e schedule com cron 0 9 * * 1-5. workflow_dispatch cria um botão para rodar à mão. schedule roda em horário marcado: segunda a sexta, 9h em UTC, 6h em Brasília. |
| 6 | `06.jpg` | Não rodou? Confira 3 coisas. O lugar do arquivo: precisa estar em .github/workflows. O evento: push ou pull_request está no on:? A branch: ela está no filtro branches? |
| 7 | `07.jpg` | Próximo post: Git, GitHub, GitLab e Bitbucket. Salve este post para revisar depois. |
