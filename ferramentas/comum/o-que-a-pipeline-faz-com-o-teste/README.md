# o-que-a-pipeline-faz-com-o-teste

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Pipeline CI/CD: você abriu o pull request. Quem roda o teste?

A pipeline roda sozinha a cada push ou pull request, numa máquina limpa.
O passo a passo fica num arquivo do repositório. No GitHub Actions, é um YAML em .github/workflows.
Ela lê o código de saída do pytest: 0 vira verde, 1 vira vermelho, e o time vê antes do merge.

Próximo post: GitHub Actions: workflow, job e step. Salve este post para revisar depois.

#qa #cicd #githubactions #pytest #testedesoftware
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
Desafio: se o pytest não achar nenhum teste para rodar, a pipeline fica verde ou vermelha? Responda V ou R.
```

## TikTok

Título:

```
Pipeline CI/CD: você abriu o pull request. Quem roda o teste?
```

Legenda:

```
A pipeline roda sozinha a cada push ou pull request, numa máquina limpa.
O passo a passo fica num arquivo do repositório. No GitHub Actions, é um YAML em .github/workflows.
Ela lê o código de saída do pytest: 0 vira verde, 1 vira vermelho, e o time vê antes do merge.

Próximo post: GitHub Actions: workflow, job e step. Salve este post para revisar depois.

#qa #cicd #githubactions #pytest #testedesoftware
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | Você abriu o pull request. Quem roda o teste? |
| 2 | `02.jpg` | A pipeline roda sozinha a cada push. 1. Você faz push ou abre o pull request. 2. Uma máquina limpa baixa o código e instala o que falta. 3. Roda os testes. 4. O pull request fica verde ou vermelho. |
| 3 | `03.jpg` | O passo a passo fica num arquivo. Arquivo .github/workflows/testes.yml: name: testes; on: [push, pull_request]; jobs: pytest: runs-on: ubuntu-latest; steps: uses actions/checkout@v4; uses actions/setup-python@v5 com python-version "3.11"; run: pip install pytest; run: pytest -q. Exemplo no GitHub Actions. A linha 2 diz quando roda. A última roda o teste. |
| 4 | `04.jpg` | A pipeline lê o código de saída. Saída real do pytest 8.3: com os testes passando, 2 passed in 0.01s, código de saída 0. Com um teste falhando, assert "incorreta" in "Senha errada", 1 failed, 1 passed in 0.12s, código de saída 1. 0 quer dizer que tudo passou. Qualquer outro número quer dizer que algo falhou. Os comandos do arquivo, rodados no meu computador. A pipeline roda os mesmos. |
| 5 | `05.jpg` | 0 ou 1 vira a cor do pull request. 0: verde, todos os testes passaram, o revisor pode seguir. 1: vermelho, algum teste falhou, e o time vê antes do merge. |
| 6 | `06.jpg` | O teste roda sem ninguém clicar. 1. Push ou pull request dispara. 2. Máquina limpa baixa o código. 3. Instala e roda os testes. 4. Saída 0: verde. 1: vermelho. 5. O time vê antes do merge. |
| 7 | `07.jpg` | Próximo post: GitHub Actions: workflow, job e step. Salve este post para revisar depois. |
