---
name: bix-painel
description: "Cria e salva um painel (dashboard) vivo com os dados do Bix_Ai, que a empresa abre na tela Painéis. Use quando a pessoa pedir para \"salvar um painel\", \"montar um dashboard\" ou \"deixar isso atualizado todo dia\" com números do ERP."
---

# Salvar um painel no Bix_Ai

Painéis salvos são **vivos por padrão**: o Bix_Ai roda uma *receita* todo dia às 6h (Brasília) e pelo
botão Atualizar, e troca os números. Se a atualização falhar, ficam os números anteriores.

## Passo a passo

1. Consulte os dados com a skill `bix-consulta` e confirme com a pessoa o que o painel mostra.
2. Escreva a **receita**: o código do `run_code` que devolve os dados do painel. Ela é testada ao
   salvar e só pode chamar ferramentas de leitura.
3. **Formato.**
   - *Painel de dados:* a receita devolve o painel no formato de `apresentar_resultado`.
   - *Artefato HTML:* chame `artefato_guia` **antes** de escrever o HTML e siga o padrão visual
     (`<body class="bix">`, sem fonte nem cor próprias). O HTML lê os números de `window.BIX_DADOS`
     e a receita devolve esse objeto.
4. Mostre à pessoa o que será salvo e **só chame `persistir_dashboard` com o ok dela**. Passe a
   receita em `atualizar_com`. Use `estatico: true` apenas se pediram um retrato fixo.
5. Diga onde achar: tela **Painéis**.

Só administradores removem painéis.
