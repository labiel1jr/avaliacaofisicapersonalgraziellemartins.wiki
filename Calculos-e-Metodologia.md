# Cálculos e Metodologia

Todos os cálculos rodam no navegador (JavaScript puro), sem chamadas a servidores externos.

## IMC (Índice de Massa Corporal)

```
IMC = peso (kg) ÷ altura (m)²
```

| Faixa | Classificação |
|---|---|
| < 18,5 | Abaixo do peso |
| 18,5 – 24,9 | Peso normal |
| 25,0 – 29,9 | Sobrepeso |
| 30,0 – 34,9 | Obesidade grau I |
| 35,0 – 39,9 | Obesidade grau II |
| ≥ 40,0 | Obesidade grau III |

## RCQ (Relação Cintura-Quadril)

```
RCQ = cintura ÷ quadril
```

| Sexo | Baixo risco | Risco moderado | Risco alto |
|---|---|---|---|
| Masculino | < 0,90 | 0,90 – 0,99 | ≥ 1,00 |
| Feminino | < 0,80 | 0,80 – 0,84 | ≥ 0,85 |

## Percentual de gordura corporal — Método da Marinha dos EUA

Fórmula métrica (cm), requer altura, cintura, pescoço e sexo (mulheres também precisam do quadril).

**Homens:**
```
%G = 495 / (1,0324 − 0,19077 × log10(cintura − pescoço) + 0,15456 × log10(altura)) − 450
```

**Mulheres:**
```
%G = 495 / (1,29579 − 0,35004 × log10(cintura + quadril − pescoço) + 0,22100 × log10(altura)) − 450
```

Se os dados forem insuficientes ou incoerentes (por exemplo, cintura menor que o pescoço), o site informa que o cálculo não pôde ser feito, em vez de mostrar um número inválido.

### Classificação do % de gordura

| Faixa (homens) | Faixa (mulheres) | Classificação |
|---|---|---|
| < 6% | < 14% | Muito baixo |
| 6–13% | 14–20% | Atlético |
| 14–17% | 21–24% | Bom |
| 18–24% | 25–31% | Aceitável |
| ≥ 25% | ≥ 32% | Elevado |

## Massa gorda e massa magra

```
Massa gorda = peso × (%G ÷ 100)
Massa magra = peso − massa gorda
```

## Risco pela circunferência de cintura

| Sexo | Desejável | Aumentado | Muito aumentado |
|---|---|---|---|
| Masculino | < 94 cm | 94–101 cm | ≥ 102 cm |
| Feminino | < 80 cm | 80–87 cm | ≥ 88 cm |

## Estimativa de evolução

O site calcula o ritmo mensal de variação (massa gorda ou peso, dividido pelo número de meses entre as duas avaliações) e projeta, de forma linear, quantos meses faltariam para atingir a faixa saudável de IMC ou de % de gordura. Essa projeção é sempre apresentada como estimativa — o texto do relatório deixa isso explícito, já que o ritmo real tende a desacelerar com o tempo.

## Nota geral (0 a 10)

Calculada somando/subtraindo pontos a partir de uma base de 5, considerando:
- Ritmo de perda de gordura ou de peso por mês;
- Variação de massa magra;
- Variação de cintura e de RCQ;
- Número de circunferências musculares em aumento.

O resultado final é limitado entre 0 e 10.

## Limitações

- As fórmulas usadas (Marinha dos EUA, RCQ, IMC) são métodos de estimativa amplamente utilizados, mas não substituem exames de composição corporal como bioimpedância, DEXA ou dobras cutâneas.
- O site nunca inventa dados: quando falta uma medida necessária para um cálculo, ele informa isso explicitamente em vez de estimar.
