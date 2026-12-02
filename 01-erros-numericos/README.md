# 🎯 Módulo 01 · Erros numéricos

[⬅ Comece aqui](../00-comece-aqui/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Bases numéricas](../02-bases-numericas/README.md)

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

⚠️ **Cancelamento catastrófico:** subtrair dois números quase iguais faz os dígitos significativos "sumirem". Por exemplo, $1-\cos x$ para $x$ pequeno: a saída é reescrever como $2\sin^2(x/2)$.

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Aula 02 · Erros computacionais](aulas/aula02_erros_computacionais.ipynb) | erros absoluto/relativo/percentual, algarismos significativos, $0{,}1+0{,}2$, `eps`, arredondamento × truncamento, propagação de erros, cancelamento | ✅ [Atividade 01](resolucoes/erros_arredondamento_truncamento.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/01-erros-numericos/aulas/aula02_erros_computacionais.ipynb) |
| [Aula 03 · Erros e cancelamento](aulas/aula03_erros_e_cancelamento.ipynb) | versão ampliada da Aula 02, com mais exemplos de cancelamento ($\sqrt{x+1}-\sqrt x$ e $1-\cos x$) e uma atividade final | ✅ [Atividade 01](resolucoes/erros_arredondamento_truncamento.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/01-erros-numericos/aulas/aula03_erros_e_cancelamento.ipynb) |

## ✍️ Minhas resoluções

| Arquivo | O que tem | Abrir |
|---|---|:-:|
| [erros_arredondamento_truncamento.ipynb](resolucoes/erros_arredondamento_truncamento.ipynb) | **Atividade 01:** erros em $\pi$ e outros números; pressão arterial arredondada × truncada; vazão de **Poiseuille** num **nanocateter** ($Q\propto r^4$); float32 × float64; **animação com Manim** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/01-erros-numericos/resolucoes/erros_arredondamento_truncamento.ipynb) |

## 💡 A grande sacada

Na lei de Poiseuille $Q = \dfrac{\pi r^4 \Delta p}{8\mu L}$, o raio está **na quarta potência**. Então um erro relativo de 1% no raio vira **cerca de 4%** de erro na vazão. Os erros se **propagam**, e às vezes crescem.

## 🧩 Desafio

Calcule `(1 + 1e-16) - 1` em Python. Deveria dar `1e-16`, mas dá `0.0`. Use `np.finfo(float).eps` para descobrir o porquê.
