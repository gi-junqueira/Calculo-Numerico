<div align="center">

# 🔢 Cálculo Numérico na Prática

### Uma trilha para aprender a matéria com Python, do primeiro erro de arredondamento ao livro

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![Colab](https://img.shields.io/badge/roda%20no-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Módulos](https://img.shields.io/badge/módulos-10-8A2BE2)
![Idioma](https://img.shields.io/badge/idioma-português-009C3B)

*"O computador nunca dá a resposta exata. O cálculo numérico ensina a saber **o quanto** ela está errada."*

</div>

---

## 🗺️ O mapa da trilha

Cada parada é um módulo com **teoria em 2 minutos**, as **📘 aulas da professora**, as **✍️ minhas resoluções** (quando existem) e um **🧩 desafio**. Comece do 00 e siga as setas.

```mermaid
flowchart LR
    A["🧭 00<br/>Comece aqui"] --> B["🎯 01<br/>Erros<br/>numéricos"]
    B --> BN["🔟 02<br/>Bases<br/>numéricas"]
    BN --> C["💥 03<br/>Estabilidade"]
    BN --> R["🔍 04<br/>Raízes de<br/>equações"]
    R --> D["🧮 05<br/>Sistemas lineares<br/>(Gauss, LU, Cholesky)"]
    D --> E["🔁 06<br/>Métodos iterativos<br/>(Gauss-Seidel, SOR)"]
    E --> F["📈 07<br/>Interpolação"]
    F --> I["∫ 08<br/>Integração<br/>numérica"]
    C & I --> G["📚 09<br/>Python na<br/>literatura"]

    style A fill:#e8f4fd,stroke:#2b7bb9
    style B fill:#fdecea,stroke:#c0392b
    style BN fill:#fdecea,stroke:#c0392b
    style C fill:#fef5e7,stroke:#d68910
    style R fill:#fef9e7,stroke:#b7950b
    style D fill:#eafaf1,stroke:#1e8449
    style E fill:#eafaf1,stroke:#1e8449
    style F fill:#f4ecf7,stroke:#7d3c98
    style I fill:#f4ecf7,stroke:#7d3c98
    style G fill:#fdf2e9,stroke:#ba4a00
```

| # | Módulo | Pergunta que ele responde | 📘 Aulas | ✍️ Minhas resoluções |
|:-:|---|---|:-:|:-:|
| 00 | [🧭 **Comece aqui**](00-comece-aqui/README.md) | O que é cálculo numérico e como usar este repositório? | — | — |
| 01 | [🎯 **Erros numéricos**](01-erros-numericos/README.md) | Quanto erro um arredondamento causa, e como ele se propaga num nanocateter? | 2 | ✅ 1 |
| 02 | [🔟 **Bases numéricas**](02-bases-numericas/README.md) | Por que `0.1 + 0.2` não dá `0.3`? | 1 | — |
| 03 | [💥 **Estabilidade**](03-estabilidade/README.md) | Por que uma simulação de fluido "explode"? | — | ✅ 1 |
| 04 | [🔍 **Raízes de equações**](04-raizes-de-equacoes/README.md) | Como achar $x$ com $f(x)=0$? Bisseção, ponto fixo ou Newton? | 3 | — |
| 05 | [🧮 **Sistemas lineares**](05-sistemas-lineares/README.md) | Como o computador resolve $A\mathbf{x}=\mathbf{b}$? | 2 | ✅ 1 |
| 06 | [🔁 **Métodos iterativos**](06-metodos-iterativos/README.md) | E se, em vez de eliminar, a gente for chutando e melhorando? | 1 | ✅ 1 |
| 07 | [📈 **Interpolação**](07-interpolacao/README.md) | Como estimar valores entre medições, e quando mais pontos pioram tudo? | 4 | ✅ 2 |
| 08 | [∫ **Integração numérica**](08-integracao-numerica/README.md) | Como calcular uma integral sem primitiva? | 1 | — |
| 09 | [📚 **Python na literatura**](09-python-na-literatura/README.md) | Como as funções básicas de Python viram os métodos de um livro de verdade? | — | ✅ 1 |

> 📘 As **aulas** são o material da professora da disciplina (originais em [rjlobosco/unifesp](https://github.com/rjlobosco/unifesp)). Dentro de cada módulo, a pasta `aulas/` tem as aulas e a pasta `resolucoes/` tem os meus trabalhos. A página do módulo mostra qual resolução corresponde a qual aula.

## 🧰 Qual método usar quando?

| Tenho... | Quero... | Use | Módulo |
|---|---|---|:-:|
| um número com muitas casas | saber quanto perco ao cortar | erro absoluto / relativo | 01 |
| uma simulação que avança no tempo | que ela não exploda | condição $r \le 1/2$ | 03 |
| uma equação $f(x)=0$ | achar a raiz com segurança | Bisseção | 04 · 09 |
| uma equação $f(x)=0$ e sua derivada | achar a raiz rápido | Newton | 04 |
| um sistema pequeno $A\mathbf x=\mathbf b$ | a solução exata (a menos de arredondamento) | Gauss / LU | 05 |
| uma matriz simétrica positiva definida | resolver gastando metade | Cholesky | 05 |
| um sistema grande e diagonal dominante | uma solução boa, gastando pouca memória | Jacobi / Gauss-Seidel / SOR | 06 · 09 |
| poucos pontos medidos | estimar valores intermediários | spline cúbica | 07 |
| uma integral sem primitiva | o valor da área | Simpson 1/3 | 08 |

## 📝 Bônus: cola de Python

Não lembra o que faz `zip`, `map` ou `tabela.head()`? A [**cola de Python**](09-python-na-literatura/cola_python.md) tem as funções que mais usamos na matéria, com exemplo e notas sobre as pegadinhas (tipo `round(2.5) == 2` 😱).

## ▶️ Como rodar

1. Entre na página de um módulo e clique em qualquer botão ![Colab](https://colab.research.google.com/assets/colab-badge.svg).
2. No Colab: **Ambiente de execução → Executar tudo**.
3. Mude os números, quebre as coisas e veja o que acontece. 🔧

<details>
<summary>Prefere rodar no seu computador?</summary>

```bash
git clone https://github.com/gi-junqueira/Calculo-Numerico.git
cd Calculo-Numerico
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook
```
O notebook do Módulo 01 usa a biblioteca **Manim** para a animação; no Colab, a primeira célula instala tudo.
</details>


## 📖 Referências

* ALVES, F. J. C.; PEREIRA, C. C. M. **Cálculo Numérico com Python no Google Colaboratory**. Belém: UEPA, 2023. ISBN 978-65-84998-59-9. [PDF gratuito](https://educapes.capes.gov.br/bitstream/capes/741433/1/Livro%20C%c3%a1lculo%20Num%c3%a9rico%20com%20Python%20Google%20Colab%20F%c3%a1bio%20e%20Cinthia.pdf). *(base do Módulo 09)*
* REAMAT/UFRGS. **Cálculo Numérico: um livro colaborativo, versão Python**. 2020. [Online](https://www.ufrgs.br/reamat/CalculoNumerico/livro-py/main.html).
* BURDEN, R. L.; FAIRES, J. D. **Análise Numérica**. Cengage Learning.

## 👥 Autores

Trabalhos da disciplina de **Cálculo Numérico**, feitos por:

* **Giovanna Maria de Siqueira Junqueira** (RA 185218)
* **Leonardo Tomasela Leal** (RA 170291): Atividade 01, Atividade 02 e Sistemas Lineares
* **Guilherme Miguel Spyrides Leite Ferro** (RA 176466): Atividade 02 e Sistemas Lineares

