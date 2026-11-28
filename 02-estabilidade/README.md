# 💥 Módulo 02 · Estabilidade numérica: quando a simulação explode

[⬅ Erros numéricos](../01-erros-numericos/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Sistemas lineares](../03-sistemas-lineares/README.md)

## Teoria em 2 minutos

Simulamos um fluido entre duas placas: a de cima se move a $U = 1$ m/s e "arrasta" o fluido pela viscosidade (equação da difusão). O método explícito de **diferenças finitas** avança no tempo em passos de $\Delta t$:

$$u_i^{n+1} = u_i^n + r\,(u_{i+1}^n - 2u_i^n + u_{i-1}^n), \qquad r = \frac{\nu\,\Delta t}{\Delta y^2}$$

A regra de ouro é a **condição de estabilidade**:

$$\boxed{r \le \tfrac12}$$

| Caso | $\Delta t$ | $r$ | Resultado |
|---|---|---|---|
| A | 0,001 s | 0,4 | ✅ estável, converge para o perfil linear |
| B | 0,002 s | 0,8 | 💥 instável, os valores crescem até dar *overflow* |

## 📓 Notebook

| Notebook | O que tem | Abrir |
|---|---|---|
| [estabilidade_difusao.ipynb](estabilidade_difusao.ipynb) | casos estável e instável, detecção de *overflow* em float32 vs float64, refinamento de malha (21 → 41 pontos), comparação com a solução analítica | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/02-estabilidade/estabilidade_difusao.ipynb) |

## 💡 A grande sacada

* Trocar `float32` por `float64` **não resolve** a instabilidade, só adia a explosão. O problema está no **método**, não na precisão.
* Diminuir $\Delta y$ pela metade obriga a diminuir $\Delta t$ **quatro vezes** ($\Delta t \propto \Delta y^2$). Malha mais fina sai bem mais cara.

## 🧩 Desafio

No notebook, rode com $r = 0{,}5$ exatamente e depois com $r = 0{,}51$. Quantos passos leva até a solução "explodir"?
