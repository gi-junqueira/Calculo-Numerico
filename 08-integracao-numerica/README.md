# ∫ Módulo 08 · Integração numérica

[⬅ Interpolação](../07-interpolacao/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Python na literatura](../09-python-na-literatura/README.md)

## Teoria em 2 minutos

Quando $\int_a^b f(x)\,dx$ não tem primitiva fácil (ou só temos uma **tabela** de dados), dividimos $[a,b]$ em $n$ pedaços de largura $h$ e somamos áreas simples:

| Regra | Aproxima $f$ por | Erro diminui como |
|---|---|---|
| **Ponto médio** | retângulos na altura do meio | $h^2$ |
| **Trapézios** | segmentos de reta | $h^2$ |
| **Simpson 1/3** | parábolas (precisa de $n$ **par**) | $h^4$ |

**Richardson:** calculando com $h$ e com $h/2$, dá para **estimar o erro** e até melhorar o resultado, sem conhecer a resposta exata.

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Integração numérica](aulas/aula_integracao_numerica.ipynb) | ponto médio, trapézios, Simpson 1/3, comparação e convergência, estimativa de erro por Richardson, dados tabelados, cuidados práticos, atividade guiada | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/08-integracao-numerica/aulas/aula_integracao_numerica.ipynb) |

> ✍️ Ainda não há resolução minha para este assunto no repositório.

## 💡 A grande sacada

Dobrar o número de intervalos divide o erro dos trapézios por **4** e o de Simpson por **16**. Por isso Simpson costuma ser a melhor escolha para funções suaves.

## 🧩 Desafio

Aproxime $\int_0^1 e^{-x^2}dx$ (não tem primitiva elementar!) com trapézios e Simpson para $n=4,8,16$. Quantas casas decimais cada um acerta?
