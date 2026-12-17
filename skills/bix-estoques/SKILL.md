---
name: bix-estoques
description: "Analisa a saúde do estoque no ERP Flex: dias de cobertura, produtos parados sem giro, ruptura (falta na gôndola), excesso e quando acionar um plano de ação. Use quando a pergunta envolver estoque parado, ruptura, cobertura em dias, sobreestoque ou saúde do inventário."
---

# Análise de Estoque

## Quando usar esta skill

- "Quantos dias de estoque temos?"
- "O que está em falta (ruptura)?"
- "Quais produtos estão parados há mais de 30 dias?"
- "Qual loja está com estoque alto/baixo?"
- "Onde tem excesso de estoque?"
- "Qual a cobertura por produto?"
- "O comprador X tem itens parados?"
- "Quando devo acionar um plano de ação?"

## Ferramentas por tipo de pergunta

### Dias de cobertura da loja/rede
Use `dias_estoque`. Retorna estoque a custo ÷ CMV do mês ÷ dias, por loja e na rede.
Semáforo padrão: verde = 24–27 dias. Mês corrente usa estoque atual; meses fechados usam o
balanço de fechamento.

### Ruptura (produto zerado ou negativo)
Use `estoque_ruptura` para o percentual de ruptura e a lista de itens em falta, ordenados por
perda estimada (os que mais custam estarem zerados ficam no topo).
Para agrupar por comprador, curva ABC ou loja, use `ruptura_cubo`.

### Produtos parados sem giro
Use `estoque_parado`. Lista itens com estoque positivo e sem venda há 30 dias ou mais, com
última venda, última compra, estoque a custo, comprador e fornecedor.

### Excesso de estoque
Use `estoque_excesso` para ver o valor em excesso acima da cobertura de referência (padrão 30
dias). Visão resumo: total por loja, departamento e comprador. Visão itens: até 3.000 produtos
com curva ABC.

### Cobertura por produto
Use `estoque_cobertura` para ver quantos dias de estoque cada produto tem, baseado na venda
média dos últimos 90 dias. Ideal para identificar itens em risco antes de zero.

### Evolução mensal do estoque
Use `compra_cmv_estoque` para ver a série histórica (até 24 meses) de compra, CMV e estoque a
custo. Identifica se o estoque está crescendo, estável ou caindo.

## Regras de análise

- **Dias saudáveis:** entre 24 e 27 dias, a referência padrão do semáforo. Acima de 30 dias,
  investigue excesso por produto com `estoque_excesso`. Abaixo de 20 dias, verifique ruptura.
- **Priorizar a ruptura:** apresente os itens pela perda estimada em R$/dia — os mais críticos
  primeiro.
- **Parado ≠ ruptura:** produto parado tem estoque e não vende; produto em ruptura não tem
  estoque. São problemas opostos.
- **Plano de ação:** quando um produto tem estoque parado E está em curva A ou B, é candidato
  imediato a plano de ação (negociar devolução, promoção ou transferência de loja).
- **Nunca calcule dias de estoque manualmente:** use sempre `dias_estoque` para garantir a
  fórmula oficial (estoque 1 + estoque 2 ÷ CMV ÷ dias do mês).
