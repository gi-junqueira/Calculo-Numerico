# 🧮 Módulo 03 · Sistemas lineares: Eliminação de Gauss

[⬅ Estabilidade](../02-estabilidade/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Métodos iterativos](../04-metodos-iterativos/README.md)

## Teoria em 2 minutos

Todo sistema linear pode ser escrito como $A\mathbf{x} = \mathbf{b}$. A **Eliminação de Gauss** transforma $A$ numa matriz **triangular superior** com operações entre linhas ($L_i \leftarrow L_i - m\,L_k$) e depois resolve de baixo para cima (**retrossubstituição**).

$$
\left[\begin{array}{ccc|c} \ast & \ast & \ast & \ast\\ \ast & \ast & \ast & \ast\\ \ast & \ast & \ast & \ast \end{array}\right]
\;\longrightarrow\;
\left[\begin{array}{ccc|c} \ast & \ast & \ast & \ast\\ 0 & \ast & \ast & \ast\\ 0 & 0 & \ast & \ast \end{array}\right]
$$

Quantas soluções? Compare o **posto** de $A$ com o da matriz aumentada $[A\,|\,\mathbf b]$:
única (retas concorrentes) · infinitas (coincidentes) · nenhuma (paralelas).

## 📓 Notebook

| Notebook | O que tem | Abrir |
|---|---|---|
| [eliminacao_de_gauss.ipynb](eliminacao_de_gauss.ipynb) | resolução passo a passo em LaTeX, número de soluções e posto, **implementação própria** de Gauss comparada com `numpy.linalg.solve`, aplicação num **balanço térmico** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/03-sistemas-lineares/eliminacao_de_gauss.ipynb) |

## 💡 A grande sacada

Sem pivoteamento, um pivô **zero** (ou muito pequeno) quebra o método. No balanço térmico a matriz é **diagonal dominante**, então os pivôs ficam positivos e o método é seguro. Quando não for assim, use **pivoteamento parcial**.

## 🧩 Desafio

Tente resolver $\begin{cases}0x + y = 1\\ x + y = 2\end{cases}$ com a função `gauss_sem_pivoteamento` do notebook. O que acontece? Como trocar as linhas resolve?
