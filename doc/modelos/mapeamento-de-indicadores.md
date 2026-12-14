# Mapeamento de indicadores

| Painel | Indicador | Definição | Fórmula | Banco | Tabela | Campos de medida | Campos de dimensão | Meta | Frequência |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Financeiro | Faturamento | Soma do valor dos pedidos faturados | `soma(valor_pedido)` | erp | pedidos | valor_pedido | data_pedido, categoria | <meta> | diária |
| Financeiro | Margem líquida | Lucro líquido sobre a receita | `soma(lucro_liquido) / soma(receita)` | erp | resultado | lucro_liquido, receita | mes, unidade | <meta> | mensal |
