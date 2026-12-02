# 🔟 Módulo 02 · Bases numéricas e representação no computador

[⬅ Erros numéricos](../01-erros-numericos/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Estabilidade](../03-estabilidade/README.md)

## Teoria em 2 minutos

O mesmo número pode ser escrito em bases diferentes. Numa base $b$, cada algarismo vale pela sua **posição**:

$$(a_n\ldots a_1a_0)_b=\sum_{i=0}^{n} a_i\,b^i \qquad\text{ex.: } 1011_2 = 8+0+2+1 = 11_{10}$$

* **Decimal → base $b$:** divisões sucessivas por $b$, lendo os restos de baixo para cima.
* **Negativos com $n$ bits:** sinal e magnitude, complemento de 1 e **complemento de 2** (o que os computadores usam).
* **Frações:** $0{,}1$ é finito em decimal mas **infinito em binário** ($0{,}0\overline{0011}_2$). Por isso `0.1 + 0.2 != 0.3`.
* **Ponto flutuante:** $x=(-1)^s\,m\,2^e$, como uma notação científica em base 2.

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Aula 04 · Bases numéricas](aulas/aula04_bases_numericas.ipynb) | bases 2, 8 e 16, cores em hexadecimal, conversões, soma em binário e na base 4, complemento de 1 e de 2, overflow, frações binárias, ponto fixo × ponto flutuante, epsilon da máquina | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/02-bases-numericas/aulas/aula04_bases_numericas.ipynb) |

> ✍️ Ainda não há resolução minha para este assunto no repositório.

## 💡 A grande sacada

Esta aula explica a **causa** dos erros do Módulo 01: o computador guarda números em binário com bits limitados, então muitos decimais simples viram aproximações.

## 🧩 Desafio

Use `(0.1).as_integer_ratio()` e descubra qual fração o Python realmente guarda no lugar de $0{,}1$.
