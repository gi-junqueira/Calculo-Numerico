# 🔁 Módulo 06 · Métodos iterativos: Gauss-Seidel e SOR

[⬅ Sistemas lineares](../05-sistemas-lineares/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Interpolação](../07-interpolacao/README.md)

## Teoria em 2 minutos

Em vez de eliminar, **chutamos** uma solução e vamos melhorando:

* **Jacobi:** usa só os valores da iteração anterior.
* **Gauss-Seidel:** usa os valores **novos** assim que são calculados.
* **SOR (sobrerrelaxação):** dá um "empurrão" a mais na correção do Gauss-Seidel:

$$x_i^{(k+1)} = (1-\omega)\,x_i^{(k)} + \omega\,x_i^{\text{GS}}, \qquad 0<\omega<2$$

Com $\omega=1$ o SOR **é** o Gauss-Seidel. Com $\omega>1$ pode convergir bem mais rápido, se o $\omega$ for bem escolhido.
**Garantia de convergência:** matriz **estritamente diagonal dominante** (ou simétrica positiva definida, no SOR).

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Método SOR](aulas/aula_sor.ipynb) | de Gauss-Seidel ao SOR, quando esperar convergência, efeito de $\omega$, casos que falham, exercícios guiados | ✅ [Gauss-Seidel](resolucoes/gauss_seidel.ipynb) (SOR com $\omega=1$) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/06-metodos-iterativos/aulas/aula_sor.ipynb) |

## ✍️ Minhas resoluções

| Arquivo | O que tem | Abrir |
|---|---|:-:|
| [gauss_seidel.ipynb](resolucoes/gauss_seidel.ipynb) | **Atividade Gauss (questões 5, 6 e 7):** sistema 3×3 diagonal dominante, tabela de iterações e gráficos de convergência. Converge para $(1,\,2,\,-1)$ em **6 iterações** com tol = $10^{-5}$ | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/06-metodos-iterativos/resolucoes/gauss_seidel.ipynb) |
| [gauss_seidel_respostas.pdf](resolucoes/gauss_seidel_respostas.pdf) | respostas escritas das questões teóricas | — |

👉 O **Método de Jacobi** aparece no [Módulo 09](../09-python-na-literatura/README.md), refazendo um exemplo de um livro.

## 💡 A grande sacada

Para matrizes **enormes e cheias de zeros** (como as de simulação), métodos iterativos gastam muito menos memória que a eliminação de Gauss.

## 🧩 Desafio

Pegue a função `sor` da aula e rode o sistema da minha resolução de Gauss-Seidel com $\omega = 0{,}8;\ 1{,}0;\ 1{,}1;\ 1{,}5$. Qual precisa de menos iterações?
