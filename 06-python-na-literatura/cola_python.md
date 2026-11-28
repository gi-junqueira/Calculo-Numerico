# 📝 Cola de Python: minha folha, passada a limpo

[⬅ voltar para o Módulo 06](README.md) · [📄 folha original (PDF)](folha_original.pdf)

Esta é a folha que escrevi à mão com as funções de Python que mais uso, agora digitada. Também incluí algumas **notas ✏️** com detalhes que descobri depois de testar.

## 🧰 Funções embutidas (não precisa importar nada)

| Função | O que faz | Exemplo | ✏️ Nota |
|---|---|---|---|
| `len()` | conta o tamanho das coisas | `len([3, 1, 2])` → `3` | |
| `range()` | cria uma sequência de números | `list(range(4))` → `[0, 1, 2, 3]` | o último número não entra |
| `input()` | o usuário fornece uma informação | `n = int(input("n = "))` | sempre devolve texto (`str`) |
| `.append()` | adiciona coisas a uma lista | `v.append(5)` | |
| `.upper()` / `.lower()` | maiúsculas ↔ minúsculas | `"Erro".upper()` → `"ERRO"` | `upper` deixa tudo maiúsculo e `lower` deixa tudo minúsculo |
| `max()` / `min()` | encontram o maior / o menor | `max([3, 7, 2])` → `7` | aceitam `key=` |
| `.sort()` / `sorted()` | ordenam uma lista | `sorted([3, 1, 2])` → `[1, 2, 3]` | `.sort()` muda a própria lista; `sorted()` devolve uma nova |
| `zip()` | une listas | `list(zip([1, 2], ["a", "b"]))` → `[(1,'a'), (2,'b')]` | |
| `any()` | `True` se **pelo menos um** elemento for verdadeiro | `any([0, 0, 1])` → `True` | |
| `all()` | `True` se **todos** os elementos forem verdadeiros | `all([1, 1, 0])` → `False` | |
| `sum()` | soma os valores numéricos de uma lista | `sum([1, 2, 3])` → `6` | |
| `sum(lista, start)` | soma começando de um valor específico | `sum([1, 2], 10)` → `13` | `start` é um **parâmetro** do `sum`, não uma função separada |
| `help()` | mostra os parâmetros e o funcionamento de qualquer função | `help(round)` | |
| `map()` | aplica uma função a todos os itens de uma lista | `list(map(abs, [-1, 2]))` → `[1, 2]` | |
| `filter()` | mantém só os itens que passam num teste | `list(filter(lambda x: x > 0, [-1, 2]))` → `[2]` | |
| `sorted(..., key=)` | ordena com um critério personalizado | `sorted(v, key=abs)` | `key` também é **parâmetro**, não função |
| `lambda` | cria funções anônimas | `quadrado = lambda x: x**2` | |
| `enumerate()` | devolve pares (índice, valor) | `for i, x in enumerate(v):` | |
| `divmod(a, b)` | devolve quociente e resto da divisão | `divmod(17, 5)` → `(3, 2)` | |
| `pow(base, exp, mod)` | potência (com resto opcional) | `pow(2, 10)` → `1024` | |
| `bin()` / `oct()` / `hex()` | inteiro → texto em base 2 / 8 / 16 | `bin(5)` → `'0b101'` | lembra a mudança de base do Módulo 01 |
| `hash()` | devolve o valor *hash* de um objeto | `hash("oi")` | |
| `id()` | devolve a identidade (endereço) de um objeto | `id(v)` | |

### Listas

| Comando | O que faz | Exemplo |
|---|---|---|
| `lista1 + lista2` | concatena (junta) listas | `[1, 2] + [3]` → `[1, 2, 3]` |
| `.pop()` | remove um elemento (por padrão, o último) | `v.pop()` |

## 📂 Arquivos

| Comando | O que faz | ✏️ Nota |
|---|---|---|
| `open("arq.txt", "w")` | abre para **escrever** | cria o arquivo; **se ele já existir, apaga o conteúdo antigo** |
| `open("arq.txt", "r")` | abre para **ler** | `.read()` lê tudo |
| `open("arq.txt", "a")` | abre para **acrescentar** | escreve no fim sem mexer no que já estava lá |
| `.close()` | fecha o arquivo | usando `with open(...) as arq:` ele fecha sozinho |

## 🐼 Tabelas com pandas

```python
# pip install pandas   (no Colab já vem instalado)
import pandas as pd
tabela = pd.DataFrame(dados)
```

| Comando | O que faz |
|---|---|
| `tabela.head(n)` | mostra as primeiras `n` linhas |
| `tabela.tail(n)` | mostra as últimas `n` linhas |
| `tabela.shape` | número de linhas e colunas (é atributo, **sem parênteses**) |
| `tabela.columns` | nome de todas as colunas |

## 🔢 Funções úteis para Cálculo Numérico

| Função | O que faz | ✏️ Nota |
|---|---|---|
| `abs(x)` | valor absoluto (sem sinal) de x | é a base de todo cálculo de **erro**: `abs(exato - aprox)` |
| `round(x, n)` | arredonda x para n casas decimais | ⚠️ `round(2.5)` dá `2` e `round(3.5)` dá `4`: o Python arredonda o 5 para o **par** mais próximo |

### `import math`

| Função | O que faz | ✏️ Nota |
|---|---|---|
| `math.sqrt(x)` | raiz quadrada de x | |
| `math.cbrt(x)` | raiz cúbica de x | só existe no Python 3.11 ou mais novo |
| `math.exp(x)` | $e^x$ | |
| `math.log(x, base)` | logaritmo | sem a base, é o logaritmo natural (ln) |
| `math.sin(x)`, `math.cos(x)`, `math.tan(x)` | funções trigonométricas | em Python é `sin` (não `sen`), e o ângulo vai em **radianos** |
| `math.factorial(n)` | fatorial $n!$ | aparece na série de Taylor |
| `math.comb(n, k)` | coeficiente binomial $\binom{n}{k}$ | |

---
👉 Para ver essas funções trabalhando em métodos numéricos de verdade, abra o notebook [**Da folha ao livro**](da_folha_ao_livro.ipynb).
