# 🧮 Módulo 05 · Sistemas lineares: métodos diretos

[⬅ Raízes de equações](../04-raizes-de-equacoes/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Métodos iterativos](../06-metodos-iterativos/README.md)

## Teoria em 2 minutos

Todo sistema linear pode ser escrito como $A\mathbf{x} = \mathbf{b}$. Os **métodos diretos** chegam na solução num número fixo de passos:

* **Eliminação de Gauss:** transforma $A$ em **triangular superior** com operações entre linhas ($L_i \leftarrow L_i - m\,L_k$) e resolve de baixo para cima (**retrossubstituição**). Use **pivoteamento parcial** para evitar pivôs zero ou muito pequenos.
* **Decomposição LU:** guarda a eliminação como $A=LU$. Vale a pena quando há **vários** vetores $\mathbf b$ para a mesma matriz.
* **Cholesky:** $A=LL^T$, para matrizes **simétricas positivas definidas**. Custa cerca de metade da LU.

Quantas soluções? Compare o **posto** de $A$ com o da matriz aumentada: única (retas concorrentes) · infinitas (coincidentes) · nenhuma (paralelas).

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Gauss e decomposição LU](aulas/aula_gauss_e_lu.ipynb) | eliminação à mão, pivoteamento parcial, resíduo, LU de Doolittle passo a passo, quando usar Gauss ou LU | ✅ [Sistemas lineares](resolucoes/eliminacao_de_gauss.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/05-sistemas-lineares/aulas/aula_gauss_e_lu.ipynb) |
| [Decomposição de Cholesky](aulas/aula_cholesky.ipynb) | diagnóstico da matriz (simetria, positividade) e fatoração $A=LL^T$ | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/05-sistemas-lineares/aulas/aula_cholesky.ipynb) |

## ✍️ Minhas resoluções

| Arquivo | O que tem | Abrir |
|---|---|:-:|
| [eliminacao_de_gauss.ipynb](resolucoes/eliminacao_de_gauss.ipynb) | **Sistemas lineares (Partes 1 a 4):** resolução passo a passo em LaTeX, número de soluções e posto, **implementação própria** de Gauss comparada com `numpy.linalg.solve`, aplicação num **balanço térmico** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/05-sistemas-lineares/resolucoes/eliminacao_de_gauss.ipynb) |

## 💡 A grande sacada

Depois de resolver, confira o **resíduo** $\lVert A\mathbf{x}-\mathbf b\rVert$: é o jeito mais barato de saber se a resposta presta.

## 🧩 Desafio

Tente resolver $\begin{cases}0x + y = 1\\ x + y = 2\end{cases}$ com a função `gauss_sem_pivoteamento` da resolução. O que acontece? Como trocar as linhas resolve?
