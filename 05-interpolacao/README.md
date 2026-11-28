# 📈 Módulo 05 · Interpolação e o perigo de Runge

[⬅ Métodos iterativos](../04-metodos-iterativos/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Python na literatura](../06-python-na-literatura/README.md)

## Teoria em 2 minutos

Dados $n+1$ pontos, existe **um único** polinômio de grau $\le n$ que passa por todos eles. Com ele estimamos valores **entre** os pontos (interpolação) ou **fora** deles (extrapolação, que é bem mais arriscada ⚠️).

Mais pontos nem sempre significa melhor. Com nós **igualmente espaçados**, o polinômio pode **oscilar loucamente** perto das pontas. É o **fenômeno de Runge**, clássico com $f(x) = \dfrac{1}{1+25x^2}$.

| Ferramenta | Quando usar |
|---|---|
| Polinômio de Lagrange com nós de **Chebyshev** | função suave e você pode escolher onde medir |
| **Spline cúbica** | uso geral, seguro e sem oscilações |
| **Spline de suavização** | dados com **ruído** (não passa exatamente pelos pontos) |

## 📓 Notebooks

| Notebook | O que tem | Abrir |
|---|---|---|
| [interpolacao_polinomial.ipynb](interpolacao_polinomial.ipynb) | conceito, polinômio interpolador, interpolação × extrapolação, sensibilidade a um ponto alterado, **fenômeno de Runge** | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/05-interpolacao/interpolacao_polinomial.ipynb) |
| [erros_na_interpolacao.ipynb](erros_na_interpolacao.ipynb) | **perfil de temperatura** medido por sensores: Lagrange × splines, nós equiespaçados × Chebyshev, $N$ de 4 a 40, sensores com ruído e recomendação técnica | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/05-interpolacao/erros_na_interpolacao.ipynb) |

## 💡 A grande sacada

Com nós de Chebyshev, o erro cai até a **precisão da máquina** (~$10^{-14}$). Com nós equiespaçados e muitos pontos, o erro **volta a crescer**. E quando há ruído, quem passa exatamente pelos pontos **copia o ruído**.

## 🧩 Desafio

No notebook do Runge, troque `np.linspace` pelos nós de Chebyshev $x_k = \cos\!\left(\frac{k\pi}{n-1}\right)$. As oscilações somem?
