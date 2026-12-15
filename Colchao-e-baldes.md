# Colchão e baldes

O projeto contém parâmetros padrão para organizar alocações em diferentes níveis de queda (*drawdown*).

## Parâmetros padrão identificados

| Queda de referência | Alocação |
|---:|---:|
| 15% | 15% |
| 25% | 25% |
| 35% | 30% |
| 50% | 30% |

Os percentuais são parâmetros padrão definidos no código. Eles representam uma regra de planejamento configurável, não uma previsão de mercado nem uma recomendação de compra.

## Interpretação

Drawdown é a queda percentual em relação a uma referência de preço ou pico. Antes de interpretar qualquer nível, confira qual preço-base e janela temporal a implementação utiliza. Não presuma que o nível seja calculado a partir da máxima histórica sem confirmar a lógica da versão.
