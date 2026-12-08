---
name: bix-delegar-tarefa
description: "Delega uma tarefa ao encarregado de uma loja ou setor pelo Bix_Ai (aparece no celular dele em /campo, com aviso push). Use quando a pessoa pedir para \"pedir ao encarregado\", \"delegar\", \"mandar a loja conferir\" algo."
---

# Delegar tarefa a encarregado

`tarefa_delegar` **cria um registro de verdade e avisa uma pessoa**. Chamar duas vezes cria duas
tarefas. Por isso, confirme antes.

## Passo a passo

1. Chame `buscar_tools` com `tools: ["encarregados_listar", "tarefa_delegar"]` e liste os
   encarregados com `encarregados_listar` (dentro do `run_code`). A loja vai **exatamente como
   listada** (ex.: "Loja 1"); o setor é opcional (sem encarregado do setor, vai para o geral da loja).
2. Monte a tarefa: `titulo` (uma linha) e `orientacao` (o que fazer, onde, até quando e como
   comprovar). Se for para uma pessoa específica, informe `encarregado` (nome ou e-mail).
3. **Mostre o resumo** (quem recebe, loja, setor, texto) e pergunte se pode enviar.
4. Só então chame `tarefa_delegar`. Depois, diga quem recebeu; o andamento aparece na tela Tarefas.

Não invente prazos nem regras da empresa: se faltar informação, pergunte.
