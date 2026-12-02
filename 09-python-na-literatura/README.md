# 📚 Módulo 09 · Cálculo numérico na literatura: da folha ao livro

[⬅ Integração numérica](../08-integracao-numerica/README.md) · [🏠 Início](../README.md)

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
| [da_folha_ao_livro.ipynb](da_folha_ao_livro.ipynb) | aquecimento com a **série de Taylor** de $e^x$, **Bisseção** e **Jacobi** do livro, salvando resultados em arquivo e um 🏆 **placar** de quantas funções da folha foram usadas | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/09-python-na-literatura/da_folha_ao_livro.ipynb) |

## 💡 A grande sacada

Um método numérico "de livro" é feito das **mesmas peças simples** da folha: um `for` com `range`, um `abs` para medir o erro, um `max` para escolher o pior caso e um `append` para guardar o histórico. Quem domina a cola consegue ler e escrever esses métodos.

## 🧩 Desafio

O livro também cita outros critérios de parada: $\lvert f(x_n)\rvert \le E$ e o erro relativo $\frac{\lvert x_n-x_{n-1}\rvert}{\lvert x_n\rvert}\le E$. Mude a função `bissecao` do notebook para usar cada um deles. Em qual iteração cada critério para?

## 📚 Sobre as referências

### 1. Alves & Pereira (2023): a fonte principal deste módulo

| | |
|---|---|
| **Título** | Cálculo Numérico com Python no Google Colaboratory |
| **Autores** | Fábio José da Costa Alves e Cinthia Cunha Maradei Pereira |
| **Editora** | Grupo de Pesquisa em Ensino da Matemática e Tecnologias, Universidade do Estado do Pará (UEPA), Belém, 2023 |
| **ISBN** | 978-65-84998-59-9 |
| **Acesso** | gratuito, [PDF no eduCAPES](https://educapes.capes.gov.br/bitstream/capes/741433/1/Livro%20C%c3%a1lculo%20Num%c3%a9rico%20com%20Python%20Google%20Colab%20F%c3%a1bio%20e%20Cinthia.pdf) |

**Do que trata:** é um livro didático que ensina cálculo numérico usando **Python no Google Colab**, a mesma proposta deste repositório. Começa com sistemas numéricos e erros e um capítulo sobre o Colab. Depois passa por equações não lineares (bisseção, cordas, Newton), sistemas lineares (Gauss-Jordan, Jacobi, Gauss-Seidel), ajuste de curvas, interpolação e integração numérica.

**Por que foi escolhido:**
* Está em português, é gratuito e usa o mesmo ambiente das nossas aulas (Colab).
* Os códigos usam as funções básicas da [minha folha](cola_python.md): `import math`, `math.fabs`/`abs`, `range`, `max`, listas e `print`.
* Os exemplos têm tabelas de iterações completas, então dá para **conferir** se o nosso código chega nos mesmos números.

**Trechos usados:**
* **Bisseção** (p. 20–22): raiz de $f(x)=x^2-3$ em $[1,3]$ com tolerância $0{,}01$. O livro chega em $x\approx1{,}7266$ em 8 linhas de tabela, e o nosso notebook reproduz a tabela inteira.
* **Método de Jacobi** (p. 58–60): sistema $2x_1-x_2=1,\; x_1+2x_2=3$ com $x^{(0)}=(0,0)$. O livro mostra $x_1=x_2\approx1{,}0010$ com $E\approx0{,}0029$ em $k=10$, e o nosso notebook chega nos mesmos valores.
* **Critérios de parada:** o livro apresenta três ($\lvert f(x_n)\rvert\le E$, $\lvert x_n-x_{n-1}\rvert\le E$ e o erro relativo). Daí vem o desafio deste módulo.

> ⚠️ **Nota de leitura:** a numeração do PDF tem algumas inconsistências (por exemplo, no sumário o capítulo de Interpolação aparece antes do de Ajuste de Curvas, e o Método de Jacobi está numerado como 3.4 no texto e 4.2 no sumário). Por isso, aqui as citações usam **o nome do método e a página impressa**.

### 2. REAMAT/UFRGS (2020): apoio para a teoria

| | |
|---|---|
| **Título** | Cálculo Numérico: um livro colaborativo, versão Python |
| **Autoria** | projeto REAMAT da UFRGS, escrito de forma colaborativa por professores e alunos |
| **Licença** | Creative Commons CC-BY-SA 3.0 (pode ser copiado e adaptado citando a fonte) |
| **Acesso** | gratuito, [versão online](https://www.ufrgs.br/reamat/CalculoNumerico/livro-py/main.html) |

**Do que trata:** é um curso completo de introdução ao cálculo numérico para matemática, física e engenharias, com foco em formular o problema, implementar no computador e interpretar o resultado. É mais teórico e mais extenso que o livro da UEPA. Tem capítulos sobre aritmética de máquina e **cancelamento catastrófico** (ligado ao Módulo 01), **fatoração LU** e **métodos iterativos** (Módulos 05 e 06) e **interpolação** de Newton e Lagrange (Módulo 07).

**Destaque:** o **Apêndice A, "Rápida introdução ao Python"**, é um bom complemento à cola deste módulo.

> ⚠️ Alguns exemplos foram escritos para Python 2.7 e podem precisar de pequenos ajustes no Python 3 do Colab.

### 3. Kong, Siauw & Bayen (2020): leitura extra, em inglês

| | |
|---|---|
| **Título** | Python Programming and Numerical Methods: A Guide for Engineers and Scientists |
| **Autores** | Qingkai Kong, Timmy Siauw e Alexandre Bayen (UC Berkeley) |
| **Editora** | Academic Press (Elsevier), 2020, 480 páginas |
| **ISBN** | 978-0-12-819549-9 |

**Do que trata:** a Parte 1 ensina programação em Python do zero (variáveis, funções, laços, objetos) e a Parte 2 traz os métodos numéricos: sistemas lineares, raízes (Newton-Raphson), derivação e integração numérica (trapézio, Simpson) e equações diferenciais (Runge-Kutta). Todo o código vem em notebooks Jupyter. É uma boa continuação para quem terminar esta trilha e quiser se aprofundar em **integração numérica** (Módulo 08) e ver **equações diferenciais (EDOs)**, que não aparecem aqui.

### Como citar (ABNT)

* ALVES, Fábio José da Costa; PEREIRA, Cinthia Cunha Maradei. **Cálculo numérico com Python no Google Colaboratory**. Belém: UEPA, 2023. ISBN 978-65-84998-59-9.
* REAMAT. **Cálculo numérico: um livro colaborativo, versão Python**. Porto Alegre: UFRGS, 2020. Disponível em: https://www.ufrgs.br/reamat/CalculoNumerico/livro-py/main.html.
* KONG, Qingkai; SIAUW, Timmy; BAYEN, Alexandre. **Python programming and numerical methods**: a guide for engineers and scientists. London: Academic Press, 2020. ISBN 978-0-12-819549-9.
