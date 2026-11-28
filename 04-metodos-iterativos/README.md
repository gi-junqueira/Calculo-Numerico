# 🔁 Módulo 04 · Métodos iterativos: Gauss-Seidel

[⬅ Sistemas lineares](../03-sistemas-lineares/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Interpolação](../05-interpolacao/README.md)

## Teoria em 2 minutos

Em vez de eliminar, **chutamos** uma solução e vamos melhorando. Isolamos cada variável na sua equação:

$$x_i^{(k+1)} = \frac{1}{a_{ii}}\Big(b_i - \sum_{j<i} a_{ij}\,x_j^{(k+1)} - \sum_{j>i} a_{ij}\,x_j^{(k)}\Big)$$

* **Jacobi:** usa só os valores da iteração anterior.
* **Gauss-Seidel:** usa os valores **novos** assim que são calculados, então costuma convergir mais rápido.

Paramos quando $\lVert \mathbf{x}^{(k+1)} - \mathbf{x}^{(k)} \rVert_\infty < \text{tol}$.
**Garantia de convergência:** matriz **estritamente diagonal dominante**.

## 📓 Material

| Arquivo | O que tem | Abrir |
|---|---|---|
| [gauss_seidel.ipynb](gauss_seidel.ipynb) | sistema 3×3 diagonal dominante, tabela de iterações e gráficos de convergência. Converge para $(1,\,2,\,-1)$ em **6 iterações** com tol = $10^{-5}$ | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/04-metodos-iterativos/gauss_seidel.ipynb) |
| [gauss_seidel_respostas.pdf](gauss_seidel_respostas.pdf) | respostas escritas das questões teóricas | — |

👉 O **Método de Jacobi** aparece no [Módulo 06](../06-python-na-literatura/README.md), refazendo um exemplo de um livro.

## 💡 A grande sacada

Para matrizes **enormes e cheias de zeros** (como as de simulação), métodos iterativos gastam muito menos memória que a eliminação de Gauss.

## 🧩 Desafio

Troque a ordem das equações do sistema para a matriz deixar de ser diagonal dominante. O Gauss-Seidel ainda converge?
