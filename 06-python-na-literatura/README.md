# 📚 Módulo 06 · Cálculo numérico na literatura: da folha ao livro

[⬅ Interpolação](../05-interpolacao/README.md) · [🏠 Início](../README.md)

Este módulo junta duas coisas:

1. 📝 **Minha cola de Python**: uma folha escrita à mão com as funções que mais uso, agora digitada e comentada.
2. 📖 **Um livro de verdade**: dois exemplos do livro abaixo, refeitos em Python **usando as funções da folha**.

## 📖 A referência

> ALVES, Fábio José da Costa; PEREIRA, Cinthia Cunha Maradei. **Cálculo Numérico com Python no Google Colaboratory**. Belém: Universidade do Estado do Pará (UEPA), 2023. ISBN 978-65-84998-59-9.
> [📥 PDF gratuito no eduCAPES](https://educapes.capes.gov.br/bitstream/capes/741433/1/Livro%20C%c3%a1lculo%20Num%c3%a9rico%20com%20Python%20Google%20Colab%20F%c3%a1bio%20e%20Cinthia.pdf)

**Por que este livro?** Ele faz exatamente o que este repositório faz: ensina cálculo numérico com **Python no Google Colab**. E os códigos dele usam as mesmas funções básicas da minha folha (`import math`, `abs`, `range`, `max`, listas).

### Fichamento dos trechos usados

| Trecho | Problema | O que o livro faz | O que eu fiz |
|---|---|---|---|
| **Cap. 3.1 · Método da Bisseção** (p. 20–22) | raiz de $f(x)=x^2-3$ em $[1,3]$, tol $0{,}01$ | laço que divide o intervalo ao meio e mede o erro com `math.fabs(x_n - x_{n-1})` | reproduzi a tabela: **mesmos 8 passos**, raiz $\approx 1{,}7266$ ✅ |
| **Método de Jacobi** (p. 58–60) | $2x_1-x_2=1,\; x_1+2x_2=3$, $x^{(0)}=(0,0)$ | iterações com erro $E=\max\lvert x^{(k+1)}-x^{(k)}\rvert$ | reproduzi: $x_1=x_2\approx1{,}0010$, $E\approx0{,}0029$ em $k=10$ ✅ e mostrei que o erro **cai pela metade** a cada passo |

## 📂 Arquivos

| Arquivo | O que é | Abrir |
|---|---|---|
| [cola_python.md](cola_python.md) | a folha digitada: funções embutidas, listas, arquivos, pandas e `math`, com notas ✏️ | — |
| [folha_original.pdf](folha_original.pdf) | a folha escrita à mão (original) | — |
| [da_folha_ao_livro.ipynb](da_folha_ao_livro.ipynb) | aquecimento com a **série de Taylor** de $e^x$, **Bisseção** e **Jacobi** do livro, salvando resultados em arquivo e um 🏆 **placar** de quantas funções da folha foram usadas | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/06-python-na-literatura/da_folha_ao_livro.ipynb) |

## 💡 A grande sacada

Um método numérico "de livro" é feito das **mesmas peças simples** da folha: um `for` com `range`, um `abs` para medir o erro, um `max` para escolher o pior caso e um `append` para guardar o histórico. Quem domina a cola consegue ler e escrever esses métodos.

## 🧩 Desafio

O livro também cita outros critérios de parada: $\lvert f(x_n)\rvert \le E$ e o erro relativo $\frac{\lvert x_n-x_{n-1}\rvert}{\lvert x_n\rvert}\le E$. Mude a função `bissecao` do notebook para usar cada um deles. Em qual iteração cada critério para?

### Outras leituras

* REAMAT/UFRGS. [*Cálculo Numérico: um livro colaborativo, versão Python*](https://www.ufrgs.br/reamat/CalculoNumerico/livro-py/main.html), 2020. Gratuito; o Apêndice A é uma introdução rápida ao Python.
* Kong, Siauw & Bayen. *Python Programming and Numerical Methods*. Academic Press, 2020.
