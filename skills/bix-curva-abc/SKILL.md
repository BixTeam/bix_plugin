---
name: bix-curva-abc
description: "Classifica produtos por importância (curva ABC) no ERP Flex, por loja/departamento ou na rede inteira por Seção. Use quando a pergunta envolver quais produtos são A/B/C, ranking por venda, os 20% que fazem 80% das vendas, itens de baixo giro para reduzir mix ou classificação por importância."
---

# Curva ABC de Produtos

## Quando usar esta skill

- "Quais são os produtos A do açougue?"
- "Curva ABC do departamento X na loja Y"
- "Os 20% de produtos que fazem 80% das vendas"
- "Quais itens são C (baixo giro)?"
- "Ranking de produtos por venda"
- "Quais produtos posso reduzir do mix?"
- "Faixa A1 do frios"
- "Curva ABC de toda a empresa (rede inteira)"
- "Curva consolidada de todas as lojas"

## Classificação ABC

A curva usa **9 faixas**: A1, A2, A3 (os mais vendidos), B1, B2, B3, C1, C2, C3 (os de menor saída).
A classificação é relativa ao universo escolhido (departamento ou Seção), não à loja inteira.

## Ferramentas por tipo de pergunta

### Curva por loja e departamento
Use `curva_abc`. Dentro de cada loja + departamento, ordena produtos por venda (R$) decrescente,
acumula % de participação e classifica nas 9 faixas A1–C3.
- Parâmetros: `unidade` (001–004, **obrigatório**), `departamento` (**obrigatório**), `periodo`
  (AAAA-MM, padrão = mês corrente).
- Devolve para cada produto: código, descrição, venda R$, % de participação, participação acumulada
  e faixa ABC.
- A curva é relativa ao departamento (não ao total da loja): um produto A1 do açougue é um dos mais
  vendidos do açougue, não necessariamente de toda a loja.
- Para cobertura de estoque em dias por produto use `estoque_cobertura` (bix-estoques).

### Curva da rede inteira (todas as lojas, por Seção)
Use `curva_abc_rede`. Soma todas as lojas (001–004) e agrupa por **Seção** (nível 2 de
`grupos.grup_classificacao`), classificando nas 9 faixas.
- Parâmetros: `periodo` (AAAA-MM, padrão = corrente), `secao` (filtro opcional).
- Devolve todos os produtos sem limite de linhas: `prod_codigo`, `produto`, `secao_nome`,
  `grupo_codigo`, `venda`, `qtde`, `cmv`, `custo_venda`, `lucro`, `fat_oferta`, `pct_acumulado`, `curva`.
- Diferença do `curva_abc`: não fragmenta por loja, usa Seção (não departamento) como unidade de
  análise e cobre toda a rede de uma vez.

## Regras de análise

- **Sempre informe loja E departamento** ao usar `curva_abc` — a tool exige os dois.
- **Seção vs departamento:** `curva_abc_rede` usa Seção (agrupamento mais amplo); `curva_abc` usa
  departamento (granularidade mais fina). Para comparar, considere que uma Seção pode conter vários
  departamentos.
- **Faixas A1 são os mais críticos:** produtos A1 e A2 merecem atenção prioritária em ruptura e
  reposição. Produtos C3 são candidatos a redução de mix.
- **% acumulado de referência:** A1+A2+A3 geralmente concentram 70–80% da venda do departamento.
  B e C juntos formam a cauda longa.
- **Período:** a curva ABC é calculada no período informado (mês). Um produto pode ser A em dezembro
  (sazonalidade) e C em fevereiro. Para tendência, compare a curva em meses diferentes.
- **Cruzamento com estoque:** produto A sem estoque = ruptura crítica (use `estoque_ruptura`).
  Produto C com muito estoque = capital imobilizado (use `estoque_parado`).

## Combinações úteis

- `curva_abc` + `estoque_ruptura` (bix-estoques): identificar itens A em ruptura — perda crítica.
- `curva_abc` + `estoque_parado` (bix-estoques): identificar itens C com estoque — candidatos a ação.
- `curva_abc_rede` + `compra_venda_produto` (bix-comprador): itens A da rede com sobrecompra.
