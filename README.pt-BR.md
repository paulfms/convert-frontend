# Convert

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-convert-frontend/)

## Sobre

Converta um valor em dólar, euro ou libra para reais. O resultado exibe a cotação usada e permite conferir a conta.

## Capturas em diferentes dispositivos

![Convert · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Convert · Tablet](./docs/screenshots/tablet.jpg) | ![Convert · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`scripts.js`](./scripts.js) | Lê a moeda selecionada, filtra o campo de valor e multiplica por uma cotação fixa definida no arquivo. |
| [`index.html`](./index.html) | Define o formulário de moedas e o espaço que o JavaScript atualiza com o resultado. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-convert-frontend/blob/8db0a1c7f6e07994d78d353827a46262f19c7b2f/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Digite 10 e selecione USD. Com a cotação fixa de 5,36, o resultado é R$ 53,60.
