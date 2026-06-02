# Sequência de Cauchy — Convergência para √2

Cálculo e visualização da **Sequência de Cauchy** definida pela relação de recorrência:

$$x_{n+1} = \frac{x_n + 2/x_n}{2}, \quad x_0 = 1$$

Esta sequência é matematicamente equivalente ao **método de Newton-Raphson** aplicado à função $f(x) = x^2 - 2$, convergindo rapidamente para $\sqrt{2}$.

---

## Descrição

A cada iteração, o valor $x_n$ se aproxima de $\sqrt{2} \approx 1.41421356\ldots$ com convergência quadrática — ou seja, o número de casas decimais corretas dobra a cada passo. A partir de $n \approx 6$, o valor já coincide com a precisão de ponto flutuante de 64 bits.

O programa calcula 100 iterações, exporta os dados e exibe um painel com dois gráficos: a convergência completa e um zoom nos primeiros 15 passos, onde a transição é mais visível.

---

## Requisitos

- Python 3.8+
- NumPy
- Matplotlib

Instale as dependências com:

```bash
pip install numpy matplotlib
```

---

## Como executar

```bash
python sequencia_cauchy.py
```

O terminal imprimirá o valor convergido e a comparação com `numpy.sqrt(2)`:

```
Arquivo 'Sequência de Cauchy.dat' gerado.
Valor convergido: x(100) = 1.414213562373095
sqrt(2)         = 1.414213562373095
```

---

## Parâmetros

| Parâmetro | Valor padrão | Descrição |
|-----------|-------------|-----------|
| `N` | 100 | Número de iterações |
| `x0` | 1.0 | Valor inicial da sequência |

---

## Saídas

| Arquivo | Conteúdo |
|---------|----------|
| `Sequência de Cauchy.dat` | Índice `n` e valor `x(n)` com 15 casas decimais (compatível com XMGRACE) |
| `cauchy.png` | Painel com dois gráficos: convergência completa e zoom nos primeiros 15 passos |

---

## Fundamentos Matemáticos

A relação de recorrência vem da aplicação do método de Newton-Raphson a $f(x) = x^2 - 2$:

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} = x_n - \frac{x_n^2 - 2}{2x_n} = \frac{x_n + 2/x_n}{2}$$

A convergência é **quadrática**: o erro $e_n = |x_n - \sqrt{2}|$ satisfaz $e_{n+1} \approx e_n^2 / (2\sqrt{2})$, o que garante convergência extremamente rápida mesmo partindo de $x_0 = 1$.

---

## Estrutura do Projeto

```
sequencia_cauchy/
├── sequencia_cauchy.py       # Script principal
├── Sequência de Cauchy.dat   # Dados gerados
├── cauchy.png                # Gráfico gerado
└── README.md
```
