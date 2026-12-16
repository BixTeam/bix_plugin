---
name: bix-relatorio-vendas
description: "Gera relatórios de vendas no ERP Flex: histórico por departamento, impacto de ofertas e descontos, mix vs preço e quedas de margem. Use quando a pergunta envolver como foi o mês, tendência de vendas, resultado de promoções, mix de departamentos, descontos concedidos ou comparativo mês a mês."
---

# Relatório de Vendas

## Quando usar esta skill

- "Como foi o mês de outubro?"
- "Qual a tendência de margem dos últimos 6 meses?"
- "A promoção valeu a pena?"
- "Qual departamento perde mais com desconto?"
- "Por que a margem da loja X é diferente?"
- "Quanto de desconto foi dado no caixa?"
- "Compare este mês com o mesmo mês do ano passado"
- "Evolução de venda por departamento"
- "Quais meses foram bons/ruins em vendas?"
- "Qual loja pratica margem pior no mesmo departamento?"

## Ferramentas por tipo de pergunta

### Histórico mensal por departamento ou loja
Use `kpis_historico_departamento`. Retorna série de até 24 meses com venda, CMV, margem (R$ e %),
compra, compra/venda %, cupons e ticket médio, cada um com variação vs mês anterior (`var_ant`) e
vs mesmo mês do ano anterior (`var_aa`).
- Parâmetros: `mes` (mês final da série), `meses` (janela, padrão 13), `unidade` (omitido = rede),
  `departamento` (omitido = todos).
- Usa meses civis (não calendário fiscal 4-5-4). Para comparação fiscal alinhada a semanas,
  use `metric_vendas` com `indicador`.

### Resultado de promoções (valeu a pena?)
Use `resultado_promocao`. Compara a margem (R$) dos dias EM oferta com os dias SEM oferta do mesmo
produto. Veredicto: `valeu` (margem incremental > R$ 1.000), `nao_vale` ou `indeterminado`.
- Use para: "a oferta valeu?", "qual promoção deu prejuízo?", "volume compensou a queda de margem?"
- Agrupa por `departamento` (padrão), `produto` ou `loja`.

### Participação de oferta e desconto no caixa
Use `oferta_desconto_loja`. Retorna % de oferta na venda, margem dos itens em oferta e % de desconto
concedido no caixa por loja.
- **Atenção:** Padaria Própria, Cozinha e Hortifruti concentram ~73% de todo o desconto da rede sendo
  apenas ~18% do faturamento. Nesses departamentos o desconto é remarcação de produção própria
  (excesso de produção), não liberalidade do caixa. Tabacaria também usa desconto no caixa, não oferta.
- Suporta comparação temporal com `indicador` (MTD, MES, SEMANA, R13, YTD…) — retorna período atual
  E comparação com ano anterior já pronta; siga o campo `leitura` da resposta.

### Decomposição de margem: é mix ou é preço?
Use `margem_efeito_mix_preco`. Para cada loja, separa quanto da diferença de margem em relação à rede
vem do MIX (a loja vende proporcionalmente mais de departamentos com margem diferente) e quanto vem do
PREÇO (a loja pratica margem diferente nos mesmos departamentos).
- Use para: "por que a loja X tem margem diferente?", "é problema de mix ou de gestão?", "qual loja
  desconta mais do que a rede nos mesmos departamentos?"
- `incluirPadariaPropria`: false por padrão — a padaria usa custo de transferência que distorce a
  comparação entre lojas.

### Diagnóstico de queda de um produto
Use `diagnostico_queda_vendas`. Decompõe queda de venda em efeito volume (menos unidades) e efeito
preço (ticket unitário mais baixo). Compara com mesmo período do ano anterior.

## Regras de análise

- **Variação correta:** compare sempre o mesmo período do ano anterior. Para meses civis use
  `kpis_historico_departamento` (campo `var_aa`). Para períodos fiscais (semanas completas) use
  `metric_vendas` com `indicador`.
- **Margem incremental de oferta:** o campo `margem_incremental` já indica se a promoção compensou.
  Não recalcule manualmente.
- **Desconto ≠ oferta cadastrada:** Padaria, Cozinha, Hortifruti e Tabacaria praticam desconto sem
  oferta cadastrada — `part_oferta_pct = 0` não significa ausência de promoção nesses departamentos.
- **Efeito mix vs efeito preço:** sempre apresente os dois ao explicar diferença de margem entre lojas.

## Combinações úteis

- `kpis_historico_departamento` + `margem_efeito_mix_preco`: tendência de margem + causa da diferença
  entre lojas.
- `resultado_promocao` + `oferta_desconto_loja`: resultado financeiro das promoções + visão de
  participação e desconto.
- `diagnostico_queda_vendas` + `kpis_historico_departamento`: contexto histórico da queda.
