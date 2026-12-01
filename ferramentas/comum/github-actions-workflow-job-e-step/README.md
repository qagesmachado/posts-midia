# github-actions-workflow-job-e-step

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
GitHub Actions: workflow, job, step. Quem é quem?

O workflow é o arquivo .yml que roda quando alguém faz push ou abre um pull request.
Dentro dele, cada job roda numa máquina própria, e cada step é um comando que roda em ordem.
Quando o pipeline fica vermelho, o log que explica a falha está no step.

Próximo post: Gatilho de push e PR. Salve este post para revisar depois.

#qa #githubactions #cicd #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: no exemplo, o step 2 do job api falhou. O job tela ainda roda? Responda S ou N.
```

## TikTok

Título:

```
GitHub Actions: workflow, job, step. Quem é quem?
```

Legenda:

```
O workflow é o arquivo .yml que roda quando alguém faz push ou abre um pull request.
Dentro dele, cada job roda numa máquina própria, e cada step é um comando que roda em ordem.
Quando o pipeline fica vermelho, o log que explica a falha está no step.

Próximo post: Gatilho de push e PR. Salve este post para revisar depois.

#qa #githubactions #cicd #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | 3 nomes que aparecem em todo pipeline do GitHub. Workflow, job, step. Quem é quem? |
| 2 | `02.jpg` | Um dentro do outro. Uma caixa grande, o workflow, que é o arquivo testes.yml. Dentro dela, dois jobs lado a lado, api e tela. Dentro de cada job, três steps em ordem: 1 checkout, 2 instalar, 3 rodar teste. |
| 3 | `03.jpg` | No arquivo, 2 jobs com 3 steps. Arquivo .github/workflows/testes.yml: name: testes; on: [push, pull_request]; jobs: api, com runs-on ubuntu-latest e os steps uses actions/checkout@v4, run pip install pytest, run pytest -q tests/api; e tela, com os mesmos steps rodando pytest -q tests/tela. Cada linha com hífen é um step. |
| 4 | `04.jpg` | O que cada um faz. Workflow: o arquivo .yml; roda no evento: push ou pull request. Job: roda numa máquina própria; por padrão, os jobs rodam ao mesmo tempo. Step: um comando ou ação pronta, em ordem; se um falha, os seguintes param. |
| 5 | `05.jpg` | Ficou vermelho? Ache o step. 1. Aba Actions do repositório. 2. A execução do workflow. 3. O job com o X vermelho. 4. O step que falhou: abra o log dele. |
| 6 | `06.jpg` | Workflow, job e step numa tela. 1. Workflow é o arquivo .yml. 2. O evento dispara o workflow. 3. Cada job tem sua máquina. 4. Steps rodam em ordem. 5. O log mora no step. |
| 7 | `07.jpg` | Próximo post: Gatilho de push e PR. Salve este post para revisar depois. |
