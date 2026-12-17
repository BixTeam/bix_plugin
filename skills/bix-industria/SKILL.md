---
name: bix-industria
description: "Analisa a operação da Indústria (unidade de produção própria) no ERP Flex: transferências para as lojas, escoamento pós-transferência e movimentos de compra/consumo/venda da unidade industrial. Use quando a pergunta envolver transferência de mercadoria da indústria para as lojas, perdas na transferência, escoamento de produtos transferidos ou movimentos de compra e consumo da indústria."
---

# Operação da Indústria

A **Indústria** é a unidade de produção própria da empresa, separada das lojas de varejo. Produz e transfere mercadoria
(padaria, cozinha, frios, etc.) para as lojas. Tem seu próprio ciclo: compra insumo de fornecedor
externo, produz internamente e transfere para as lojas, que registram recebimento e eventualmente
devolvem ou perdem o produto.

## Quando usar esta skill

- "Quanto a indústria transferiu para as lojas?"
- "Qual loja recebeu mais da indústria?"
- "O que a indústria comprou de fornecedor?"
- "Quanto a indústria vendeu?"
- "Consumo interno da indústria"
- "Qual produto está encalhando após a transferência?"
- "Quanto do que foi transferido foi vendido (escoamento)?"
- "Perda de produto transferido na loja"
- "Devolução para a indústria"
- "Movimentos da indústria no período"

## Ferramentas por tipo de pergunta

### Transferências entre indústria e lojas
Use `transferencia_industria`. Classifica e totaliza (valor, quantidade, ICMS/PIS/COFINS) por tipo de
movimento: envio da indústria, recebimento na loja, devolução à indústria e perda por evento na loja.
- Suporta comparação temporal com `indicador` (MTD, MES, SEMANA, R13, YTD…) — retorna período atual
  E comparação com ano anterior já pronta; siga o campo `leitura` da resposta.
- Use para: "quanto a indústria enviou este mês?", "devolução da loja X para a indústria",
  "total de perdas no recebimento", "envio vs devolução por produto".

### Escoamento pós-transferência (encalhe na loja)
Use `escoamento_perda_transferencia`. Por produto de uma loja, calcula: % de escoamento (vendido ÷
recebido da indústria) e perda estimada (quantidade não vendida × preço médio de venda).
- Use para: "o que foi transferido e está parado?", "qual produto da padaria não está saindo?",
  "quais itens transferidos têm baixo escoamento?", "perda estimada por encalhe na loja".
- Parâmetros: loja e período obrigatórios.
- **Diferença de `transferencia_industria`:** esta tool foca na conversão em venda após o
  recebimento; aquela foca nos volumes de transferência em si.

### Movimentos de compra, consumo e venda da indústria
Use `classificacao_movimento_industria`. Agrupa todos os lançamentos da unidade industrial em
compra/venda/consumo/devolução/outro por código de documento e tipo, com totais de valor e quantidade.
- Inclui COMPRA de insumo de fornecedor externo (não só transferência para loja).
- Suporta comparação temporal com `indicador` — retorna comparação com ano anterior já pronta.
- Use para: "o que a indústria comprou de fornecedor?", "consumo interno de matéria-prima",
  "quanto a indústria comprou e quanto produziu (vendeu/transferiu)?".

## Regras de análise

- **Transferência ≠ escoamento:** transferência é o volume enviado/recebido; escoamento é quanto
  desse volume se converteu em venda. Um produto pode ter alta transferência e baixo escoamento
  (encalhe na loja).
- **Perda no recebimento vs perda de escoamento:** perda por evento na loja (campo de
  `transferencia_industria`) é a perda registrada no recebimento. Perda de escoamento
  (`escoamento_perda_transferencia`) é a perda estimada pelo que ficou encalhado sem vender.
- **Comparação temporal:** use sempre `indicador` ao comparar períodos — nunca compare meses civis
  de tamanhos diferentes. Siga o campo `leitura` da resposta para a interpretação correta.
- **Produção própria:** departamentos de produção própria podem ajustar o preço do excesso com
  desconto no caixa em vez de oferta cadastrada. Baixo escoamento nesses itens pode indicar
  superprodução, não problema de qualidade.

## Combinações úteis

- `transferencia_industria` + `escoamento_perda_transferencia`: volumes enviados + conversão em venda.
- `escoamento_perda_transferencia` + `estoque_parado` (bix-estoques): itens transferidos e parados.
- `classificacao_movimento_industria` + `transferencia_industria`: visão completa da operação
  industrial (insumos comprados, produzido, transferido, devolvido).
