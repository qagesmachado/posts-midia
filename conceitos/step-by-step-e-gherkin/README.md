# step-by-step-e-gherkin

Carrossel de 7 slides (JPG). Versão TOFU. Texto usado na publicação pelo Buffer (Instagram, Facebook e TikTok).

## Legenda do Instagram e do Facebook

```
Caso de teste: o mesmo login em passos numerados ou em Dado, Quando, Então

Step-by-step escreve pré-condição, passos numerados e resultado esperado.
Gherkin escreve o mesmo caso como comportamento: Dado, Quando, Então.
As partes são as mesmas, com outro nome. O que estraga os dois é o texto vago.

Salve para revisar quando precisar.

#testedesoftware #qa #gherkin #bdd #casodeteste
```

## Primeiro comentário (Instagram e Facebook, só no plano pago do Buffer)

```
No seu time os casos de teste são escritos em passos ou em Gherkin? Comenta qual.
```

## TikTok

Título:

```
Caso de teste: o mesmo login em passos numerados ou em Dado, Quando, Então
```

Legenda:

```
Step-by-step escreve pré-condição, passos numerados e resultado esperado.
Gherkin escreve o mesmo caso como comportamento: Dado, Quando, Então.
As partes são as mesmas, com outro nome. O que estraga os dois é o texto vago.

Salve para revisar quando precisar.

#testedesoftware #qa #gherkin #bdd #casodeteste
```

## Texto alternativo

| Slide | Arquivo | Texto alternativo |
| --- | --- | --- |
| 1 | `01.jpg` | 2 jeitos de escrever o mesmo caso. O mesmo login, em passos ou em Dado, Quando, Então. |
| 2 | `02.jpg` | Jeito 1: step-by-step. Pré-condição: usuário cadastrado e ativo no sistema. Passos: 1, acessar a página de login do sistema. 2, informar o e-mail válido no campo “E-mail”. 3, informar a senha válida no campo “Senha”. 4, clicar no botão “Entrar”. Resultado esperado: o usuário é redirecionado para a página inicial (Home). |
| 3 | `03.jpg` | Jeito 2: Gherkin. Cenário: Login com credenciais válidas. Dado que o usuário está cadastrado e ativo. E acessa a página de login do sistema. Quando informa o e-mail "user@test.com". E informa a senha "Test@123". E clica no botão "Entrar". Então o sistema deve autenticar o usuário com sucesso. E redirecioná-lo para a página inicial. |
| 4 | `04.jpg` | Gherkin vago não testa nada. Vago. Quando ele faz login. Então o sistema deve funcionar corretamente. Testável. Quando informa o e-mail "user@test.com". Então o sistema deve autenticar o usuário com sucesso. Funcionar corretamente não diz o que conferir. |
| 5 | `05.jpg` | As mesmas 3 partes, com outro nome. Pré-condição vira Dado (Given). Passos viram Quando (When). Resultado esperado vira Então (Then). O “E” soma mais uma linha a qualquer parte. |
| 6 | `06.jpg` | Quando cada um ajuda. Step-by-step. Muito detalhe e fácil de executar à mão. Pode ficar longo e trabalhoso de manter. Gherkin. Focado na regra de negócio, todo o time entende e facilita a automação. |
| 7 | `07.jpg` | Step-by-step numera os passos. Gherkin conta o comportamento. Os dois precisam ser testáveis. Salve para revisar quando precisar. |
