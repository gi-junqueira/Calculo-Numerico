# 🔍 Módulo 04 · Raízes de equações: Bisseção, Ponto Fixo e Newton

[⬅ Estabilidade](../03-estabilidade/README.md) · [🏠 Início](../README.md) · [Próximo ➡ Sistemas lineares](../05-sistemas-lineares/README.md)

## Teoria em 2 minutos

Achar $x$ tal que $f(x)=0$, quando não existe fórmula pronta (por exemplo, $\cos x = x$).

| Método | Ideia | Precisa de | Velocidade |
|---|---|---|---|
| **Bisseção** | $f(a)$ e $f(b)$ com sinais opostos ⇒ existe raiz (Bolzano); corta o intervalo ao meio | $f$ contínua e troca de sinal | lenta, mas **sempre** converge |
| **Ponto fixo** | reescrever como $x=g(x)$ e iterar $x_{k+1}=g(x_k)$ | $\lvert g'(x)\rvert<1$ perto da raiz | linear |
| **Newton** | seguir a reta tangente: $x_{k+1}=x_k-\dfrac{f(x_k)}{f'(x_k)}$ | derivada e um bom chute inicial | **quadrática** (dobra os dígitos certos) |
| **Secantes** | Newton trocando $f'$ pela inclinação entre os dois últimos pontos | dois chutes iniciais | quase tão rápida quanto Newton |

🏛️ **Curiosidade:** o **método babilônico** para $\sqrt a$, $x_{k+1}=\tfrac12\left(x_k+\tfrac{a}{x_k}\right)$, tem quase 4 mil anos e é exatamente o método de Newton aplicado a $x^2-a$.

## 📘 Aulas da professora

> 📘 As **aulas** são o material da professora da disciplina. Os originais estão em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp).

| Aula | Assunto | Minha resolução | Abrir |
|---|---|---|:-:|
| [Aula 05 · TVI, Bolzano e Bisseção](aulas/aula05_tvi_bolzano_bissecao.ipynb) | Teorema do Valor Intermediário, Bolzano, atividades no GeoGebra, algoritmo da bisseção, número de iterações, testes das hipóteses | — *sem resolução no repositório* · veja a bisseção do [Módulo 09](../09-python-na-literatura/da_folha_ao_livro.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/04-raizes-de-equacoes/aulas/aula05_tvi_bolzano_bissecao.ipynb) |
| [Aula 07 · Ponto fixo e método babilônico](aulas/aula07_ponto_fixo_babilonico.ipynb) | aproximações sucessivas, $\sqrt 2$, $\sqrt 5$ e $\sqrt{81}$, critérios de parada, convergência × divergência, escolha de $\lambda$ | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/04-raizes-de-equacoes/aulas/aula07_ponto_fixo_babilonico.ipynb) |
| [Aula 08 · Newton e Secantes](aulas/aula08_newton_secantes.ipynb) | dedução pela tangente, implementação, convergência, secantes, comparação, babilônico como caso de Newton | — *sem resolução no repositório* | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gi-junqueira/Calculo-Numerico/blob/main/04-raizes-de-equacoes/aulas/aula08_newton_secantes.ipynb) |

> ✍️ Ainda não há resolução minha para estas aulas. A bisseção aparece resolvida no [Módulo 09](../09-python-na-literatura/README.md), reproduzindo o exemplo de um livro.

## 💡 A grande sacada

Na bisseção, o erro cai pela **metade** a cada passo. No Newton, o número de **dígitos corretos dobra**. Mas o Newton pode divergir com um chute ruim, e a bisseção nunca diverge.

## 🧩 Desafio

Calcule $\sqrt{10}$ pelo método babilônico começando de $x_0=1$ e de $x_0=100$. Quantas iterações cada um leva até 10 casas decimais?
