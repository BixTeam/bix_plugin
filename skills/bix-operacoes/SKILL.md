---
name: bix-operacoes
description: "Painel operacional da loja no ERP Flex: resumo de venda, margem e ruptura do mês, projeção de fechamento e vendas do dia em tempo real. Use quando o gerente de operações perguntar sobre como está a loja hoje, o fechamento do mês, projeção de vendas ou o ritmo de vendas hora a hora."
---

# Painel de Operações da Loja

## Quando usar esta skill

- "Como está a loja hoje?"
- "Como foi o mês?"
- "Resumo da operação da rede"
- "Qual loja está melhor/pior este mês?"
- "Quero ver o painel geral para a reunião gerencial"
- "Quanto vamos fechar o mês?"
- "Vai bater a meta?"
- "Quanto vendemos até agora?"
- "Qual a projeção desta semana?"
- "Quanto vendemos hoje?"
- "Como está o caixa agora?"
- "Qual loja está vendendo mais hoje?"
- "Ritmo de vendas hora a hora"

## Ferramentas por tipo de pergunta

### Resumo executivo do mês (painel da loja)
Use `painel_operacoes_loja`. Num único resultado entrega por loja (ou por departamento quando uma loja
é selecionada): venda do mês, variação vs mês anterior e vs mesmo mês do ano anterior, margem %,
perda (EPE) em R$ e %, número de cupons/clientes, ticket médio e % de ruptura.
- Parâmetros: `mes` (AAAA-MM, padrão = corrente), `unidade` (omitido = rede por loja; informado = por
  departamento daquela loja).
- Para série histórica de vários meses use `kpis_historico_departamento`.
- Para dados ao vivo de hoje use `vendas_dia_ao_vivo`.

### Projeção de fechamento do mês
Use `projecao_vendas_mes`. Calcula os dias restantes e estima a venda usando a média histórica de cada
dia da semana (segunda a domingo) do mesmo mês do ano anterior para cada loja.
- Devolve: venda realizada até hoje, venda projetada para os dias restantes, fechamento estimado e
  comparação com o mesmo mês do ano anterior (R$ e %).
- Parâmetros: `unidade` (omitido = rede).
- Para o valor realizado hoje em tempo real use `vendas_dia_ao_vivo`.

### Vendas do dia em tempo real (caixa ao vivo)
Use `vendas_dia_ao_vivo`. Lê direto o banco do caixa (PDV) com dados até o momento atual.
- Devolve: venda acumulada (R$), comparação com o mesmo dia da semana no ano anterior, ritmo por hora
  do dia, produtos mais vendidos nas últimas horas e visão por loja.
- **Restrição:** disponível apenas para usuários owner (dados do caixa em andamento).
- Os dados vêm do banco do PDV, separado do ERP principal — mais recentes, mas sem histórico longo.
- Para o mês completo fechado use `metric_vendas` ou `kpis_historico_departamento`.
- Para projeção do fechamento use `projecao_vendas_mes`.

## Regras de análise

- **Painel do mês vs ao vivo:** `painel_operacoes_loja` consolida do ERP e pode ter defasagem de
  fechamento de caixa. `vendas_dia_ao_vivo` é mais recente mas incompleto (dia em andamento).
- **Comparação correta:** sempre apresente a variação contra o mesmo mês do ano anterior. O painel
  já traz `var_aa` calculado — não recalcule manualmente.
- **Perda (EPE):** é a quebra de estoque registrada no fechamento de caixa. Departamentos de produção
  própria costumam concentrar a maior parte; compare sempre % de perda sobre venda, não o valor absoluto.
- **Ruptura no painel:** o % de ruptura do `painel_operacoes_loja` é pontual (posição atual).
  Para análise detalhada de quais produtos estão zerados use `estoque_ruptura` da skill bix-estoques.
- **Projeção:** a estimativa usa dias da semana do ano anterior — feriados e datas atípicas podem
  distorcer. Informe ao usuário se o período tem feriado relevante.

## Combinações úteis

- `vendas_dia_ao_vivo` + `projecao_vendas_mes`: "quanto vendemos hoje e quanto vamos fechar?"
- `painel_operacoes_loja` + `kpis_historico_departamento`: resumo do mês + contexto histórico.
- `painel_operacoes_loja` com `unidade` informada: visão por departamento de uma loja específica.
