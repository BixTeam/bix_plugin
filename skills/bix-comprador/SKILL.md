---
name: bix-comprador
description: "Analisa o desempenho do comprador no ERP Flex: venda, margem, compra, compra×venda e quedas por produto no período fiscal 4-5-4, comparado ao mesmo período do ano anterior. Use quando a pessoa perguntar sobre o desempenho de um comprador, oportunidades de repasse, sobrecompra ou sobre o cockpit de compras."
---

# Cockpit do Comprador

A análise do comprador usa o **calendário fiscal 4-5-4** — os meses têm 4, 5 ou 4 semanas completas,
não dias de calendário. Sempre compare o período atual com o **mesmo período fiscal do ano anterior**
(mesmas semanas, mesmos dias da semana), nunca com o mês do calendário.

## Quando usar esta skill

- "Como está o comprador X este mês?"
- "Qual comprador está com margem mais baixa?"
- "Onde tem sobrecompra?"
- "O comprador está comprando mais do que vende?"
- "Quais produtos do comprador X caíram?"
- "Oportunidade de repasse no departamento Y?"
- "Resumo de todos os compradores da rede"

## Como consultar

1. Chame `buscar_tools` com a pergunta e guarde o `acesso`.
2. Para o resumo de todos os compradores: use `cockpit_comprador` sem filtro de comprador — retorna
   venda, margem %, compra, compra/venda % e lista de quedas de cada comprador.
3. Para detalhar um comprador específico: chame `cockpit_comprador` com o comprador — retorna o
   resumo mais os produtos com queda (efeito volume e efeito preço separados), os produtos com
   sobrecompra crítica e os maiores desvios de custo entre lojas.
4. Para compra × venda por produto (sobrecompra, encalhe, desestocando): use
   `compra_venda_produto` com o departamento ou comprador.

## Regras de análise

- **Período:** o mês fiscal começa e termina em semanas completas. Para o mês corrente, use apenas
  os dias já decorridos e compare com os mesmos dias do ano anterior.
- **Margem saudável:** o `cockpit_comprador` já indica se a margem está acima ou abaixo da meta.
  Não calcule margem manualmente.
- **Queda de venda:** o cockpit decompõe em efeito volume (menos unidades vendidas) e efeito preço
  (ticket unitário mais baixo). Cite os dois ao explicar uma queda.
- **Sobrecompra:** classifique como `sobrecompra_critica` (compra muito acima da venda) ou
  `sobrecompra_leve`. O excesso em R$ mostra o capital imobilizado.
- **Repasse de custo:** quando o custo subiu e o preço não acompanhou, chame `repasse_custo_produto`
  para quantificar a margem perdida e os produtos que ainda não repassaram.
- **Variação ano anterior:** sempre apresente a variação percentual contra o mesmo período fiscal
  do ano anterior — nunca compare dois meses de calendário diferentes.

## Combinações úteis

- Cockpit + `compra_venda_produto`: visão completa de um comprador (resultado + posição de compra).
- Cockpit + `repasse_custo_produto`: identifica queda de margem por custo não repassado.
- Cockpit + `diagnostico_queda_vendas`: aprofunda a análise de queda de um produto específico.
