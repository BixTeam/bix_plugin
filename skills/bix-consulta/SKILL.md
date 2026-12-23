---
name: bix-consulta
description: "Responde perguntas sobre o varejo da empresa com os dados do ERP Flex pelo conector Bix_Ai — vendas, faturamento, margem, estoque, ruptura, compras, financeiro, fila de atendimento. Use sempre que a pessoa perguntar números do negócio (ex.: \"quanto vendemos ontem por loja?\", \"o que está em ruptura na loja 2?\", \"margem do mês\")."
---

# Consultar o negócio pelo Bix_Ai

Os dados vêm do conector MCP **Bix_Ai**. As consultas são **somente leitura** e respeitam o papel e o
escopo de tabelas de quem está conectado. O dia corrente pode estar incompleto.

## Como consultar

1. **Descubra as ferramentas.** Chame `buscar_tools` com a pergunta (ou com `tools: ["nome"]`). Ela
   devolve a documentação das ferramentas, as regras de negócio que valem para a pergunta e a chave
   `acesso`.
2. **Execute.** As ferramentas de consulta só rodam dentro do `run_code`, passando o `acesso`. Só as
   ferramentas lidas no passo 1 ficam liberadas; precisando de outra, volte ao `buscar_tools`.
3. **Responda** com os números e diga o período e as lojas considerados.

## Regras

- **Faturamento/vendas:** use a métrica canônica `metric_vendas`; não recalcule com SQL livre.
- **Comparações:** compare com os **mesmos dias da semana** do ano anterior, não com a mesma data.
- Use as definições do glossário que vêm com o `buscar_tools` (o que entra em cada número, qual data
  vale) em vez de supor o significado de um indicador.
- Não invente número. Se a consulta falhar ou o escopo não permitir, diga isso e o que faltou.
- Nunca grave nada por esta skill: ela só lê. Para salvar painel, delegar tarefa ou criar agente,
  use as skills `bix-painel`, `bix-delegar-tarefa` e `bix-criar-agente`.
