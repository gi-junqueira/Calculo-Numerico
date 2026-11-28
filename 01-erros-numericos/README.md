# 🎯 Módulo 01 · Erros numéricos

[⬅ Comece aqui](../00-comece-aqui/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Estabilidade](../02-estabilidade/README.md)

## Teoria em 2 minutos

Todo número no computador tem um número **finito** de dígitos. Por isso aparecem dois tipos de erro:

* **Arredondamento:** `round(3.14159, 2)` → `3.14` (vai para o mais próximo).
* **Truncamento:** cortar as casas que sobram: `3.14159` → `3.14`, sem olhar o próximo dígito.

Para medir o erro, comparamos o valor exato $x$ com a aproximação $\tilde x$:

| Medida | Fórmula | Quando usar |
|---|---|---|
| Erro absoluto | $E_a = \lvert x - \tilde x\rvert$ | quando a escala do número importa |
| Erro relativo | $E_r = \dfrac{\lvert x - \tilde x\rvert}{\lvert x\rvert}$ | para comparar números de tamanhos diferentes |
| Erro percentual | $100\cdot E_r$ % | para explicar para humanos 🙂 |

⚠️ **Cancelamento catastrófico:** subtrair dois números quase iguais faz os dígitos significativos "sumirem". Também existe diferença entre `float32` (~7 dígitos) e `float64` (~16 dígitos).

## 📓 Notebook

| Notebook | O que tem | Abrir |
|---|---|---|
| [erros_arredondamento_truncamento.ipynb](erros_arredondamento_truncamento.ipynb) | erros em $\pi$ e outros números; pressão arterial arredondada vs truncada; vazão de **Poiseuille** num **nanocateter** ($Q\propto r^4$: um erro pequeno no raio vira um erro grande na vazão); float32 vs float64; **animação com Manim** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/01-erros-numericos/erros_arredondamento_truncamento.ipynb) |

## 💡 A grande sacada

Na lei de Poiseuille $Q = \dfrac{\pi r^4 \Delta p}{8\mu L}$, o raio está **na quarta potência**. Então um erro relativo de 1% no raio vira **cerca de 4%** de erro na vazão. Os erros se **propagam**, e às vezes crescem.

## 🧩 Desafio

Calcule `(1 + 1e-16) - 1` em Python. Deveria dar `1e-16`, mas dá `0.0`. Use `np.finfo(float).eps` para descobrir o porquê.
