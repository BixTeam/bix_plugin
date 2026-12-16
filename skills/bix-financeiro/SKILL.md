---
name: bix-financeiro
description: "Acessa dados financeiros e contábeis no ERP Flex: balancete, DRE, razão analítico de contas, pendências financeiras, lançamentos bancários e conciliação. Use quando a pergunta envolver resultado econômico, lucro, despesas, saldo de contas, DRE, balanço, lançamentos bancários, pendências a pagar/receber ou conciliação bancária. Acesso restrito a admin e owner."
---

# Financeiro e Contabilidade

Dados financeiros e contábeis são sensíveis — acesso restrito a **admin e owner**. As tools desta
skill retornam dados direto do plano de contas gerencial e do banco financeiro.

## Quando usar esta skill

- "DRE do ano"
- "Quanto lucrei este trimestre?"
- "Quais meses foram deficitários?"
- "Evolução do EBITDA mês a mês"
- "Despesas operacionais do ano"
- "Balancete de março"
- "Saldo da conta de caixa"
- "Detalhe dos lançamentos da conta de estoque"
- "Por que a conta X subiu?"
- "Pendências a pagar do fornecedor Y"
- "Quanto temos a receber?"
- "Extrato bancário do mês"
- "Conciliação do banco Z"
- "Simular o lucro real"

## Ferramentas por tipo de pergunta

### DRE (Demonstrativo de Resultado)
Use `dre_contabil`. Monta o DRE completo anual mês a mês com subtotais: Receita Bruta, Deduções,
Receita Líquida, CMV, Lucro Bruto, Despesas Operacionais, EBITDA e Resultado.
- Parâmetros: `ano` (AAAA, obrigatório).
- Para margem bruta de mercadoria por loja use `margem_loja` (via `run_erp_sql`).
- Para detalhar uma conta específica do DRE use `razao_conta` com o código da conta.

### Balancete gerencial
Use `balancete_gerencial`. Para cada conta do plano gerencial retorna: saldo inicial, total de
débitos, total de créditos e saldo final, com conferência de equilíbrio.
- Parâmetros: `mes` (AAAA-MM, obrigatório).
- Para detalhar de onde vêm os lançamentos de uma conta use `razao_conta`.

### Razão analítico de uma conta
Use `razao_conta`. Lista todos os lançamentos de uma conta no mês: data, documento de origem,
histórico, débito e crédito. Use para conciliar ou investigar variação de saldo.
- Parâmetros: `conta` (código da conta, obrigatório — vem do `balancete_gerencial` ou `dre_contabil`),
  `mes` (AAAA-MM, obrigatório).

### Pendências financeiras (a pagar / a receber)
Use `pendencias_financeiras`. Lista títulos em aberto por fornecedor ou cliente, com vencimento,
valor e situação. Não-owners veem apenas as contas de Créditos com Fornecedores (filtro padrão);
owners veem tudo.
- Parâmetros: `tipo` (P = pagar, R = receber, omitido = ambos).

### Lançamentos bancários
Use `lancamentos_bancarios`. Retorna o extrato de lançamentos do banco no período, com data,
descrição, valor e saldo.

### Conciliação bancária
Use `conciliacao_bancaria`. Confronta o saldo bancário com os lançamentos registrados no ERP,
apontando diferenças não conciliadas.

### Simulação de Lucro Real (IRPJ/CSLL)
Use `lucro_real_apuracao`. Simula IRPJ e CSLL pelo lucro real, acumulado no ano, a partir da DRE
contábil. **Antes de executar, pergunte ao usuário:** quais unidades compõem a entidade fiscal,
quais contas são indedutíveis e se há ajustes de adição/exclusão. Não substitui a contabilidade
oficial.

## Regras de análise

- **Acesso restrito:** se o usuário não for admin ou owner, as tools contábeis retornam erro.
  Oriente-o a solicitar acesso ao owner da empresa.
- **Código de conta:** o `razao_conta` exige o código da conta, que vem do `balancete_gerencial`
  ou do `dre_contabil`. Se o usuário citar apenas o nome da conta, use o balancete para localizar
  o código primeiro.
- **Pendências de não-owner:** usuários admin veem apenas contas de Créditos com Fornecedores
  (`CONTAS_PENDFIN_PADRAO`). Owners veem todas as contas de pendências.
- **DRE vs margem de mercadoria:** `dre_contabil` é o resultado contábil completo; `painel_operacoes_loja`
  e `kpis_historico_departamento` mostram margem bruta de mercadoria (ERP operacional). Os dois podem
  diferir por lançamentos de ajuste contábil.

## Combinações úteis

- `dre_contabil` + `razao_conta`: resultado do ano + investigação de uma linha específica.
- `balancete_gerencial` + `razao_conta`: saldo do mês + rastreamento dos lançamentos que compõem.
- `lancamentos_bancarios` + `conciliacao_bancaria`: extrato + conferência de divergências.
- `pendencias_financeiras` + `lancamentos_bancarios`: o que deve ser pago vs o que já foi lançado.
