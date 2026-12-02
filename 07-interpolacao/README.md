# 📈 Módulo 07 · Interpolação e o perigo de Runge

[⬅ Métodos iterativos](../06-metodos-iterativos/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Integração numérica](../08-integracao-numerica/README.md)

## Teoria em 2 minutos

Dados $n+1$ pontos, existe **um único** polinômio de grau $\le n$ que passa por todos eles. Com ele estimamos valores **entre** os pontos (interpolação) ou **fora** deles (extrapolação, bem mais arriscada ⚠️).

* **Lagrange:** $P(x)=\sum_i y_i\,L_i(x)$, em que cada $L_i$ vale 1 no seu nó e 0 nos outros.
* **Newton (diferenças divididas):** a mesma curva, mas fácil de **atualizar** quando chega um ponto novo.
* **Fenômeno de Runge:** com muitos nós **igualmente espaçados**, o polinômio oscila muito perto das pontas.

| Ferramenta | Quando usar |
|---|---|
| Lagrange / Newton com nós de **Chebyshev** | função suave e você pode escolher onde medir |
| **Spline cúbica** | uso geral, seguro e sem oscilações |
| **Spline de suavização** | dados com **ruído** |

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Atividade · Interpolação polinomial](aulas/atividade_interpolacao_polinomial.ipynb) | ideia central, nós e grau, interpolação × extrapolação, alterar uma medição, grau alto, interpolação × regressão | ✅ [Interpolação polinomial](resolucoes/interpolacao_polinomial.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/aulas/atividade_interpolacao_polinomial.ipynb) |
| [Interpolação de Lagrange](aulas/aula_lagrange.ipynb) | polinômios fundamentais de Lagrange | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/aulas/aula_lagrange.ipynb) |
| [Continuação · Newton e splines](aulas/aula_newton_e_splines.ipynb) | diferenças divididas, atualização com um novo dado, interpolação global × spline cúbica, exemplo com $e^x$ | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/aulas/aula_newton_e_splines.ipynb) |
| [Tarefa · Erros na interpolação](aulas/tarefa_erros_na_interpolacao.ipynb) | perfil de temperatura (transferência de calor), métricas de erro, número e posição dos sensores, decisão técnica | ✅ [Erros na interpolação](resolucoes/erros_na_interpolacao.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/aulas/tarefa_erros_na_interpolacao.ipynb) |

## ✍️ Minhas resoluções

| Arquivo | O que tem | Abrir |
|---|---|:-:|
| [interpolacao_polinomial.ipynb](resolucoes/interpolacao_polinomial.ipynb) | conceito, polinômio interpolador, interpolação × extrapolação, sensibilidade a um ponto alterado, **fenômeno de Runge** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/resolucoes/interpolacao_polinomial.ipynb) |
| [erros_na_interpolacao.ipynb](resolucoes/erros_na_interpolacao.ipynb) | **perfil de temperatura** medido por sensores: Lagrange × splines, nós equiespaçados × Chebyshev, $N$ de 4 a 40, sensores com ruído e recomendação técnica | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/07-interpolacao/resolucoes/erros_na_interpolacao.ipynb) |

## 💡 A grande sacada

Com nós de Chebyshev, o erro cai até a **precisão da máquina** (~$10^{-14}$). Com nós equiespaçados e muitos pontos, o erro **volta a crescer**. E quando há ruído, quem passa exatamente pelos pontos **copia o ruído**.

## 🧩 Desafio

Na resolução de interpolação, troque `np.linspace` pelos nós de Chebyshev $x_k = \cos\left(\frac{k\pi}{n-1}\right)$. As oscilações somem?
