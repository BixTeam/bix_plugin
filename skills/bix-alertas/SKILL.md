---
name: bix-alertas
description: "Cria ou ajusta alertas automáticos no Bix_Ai — tanto os prontos (fila demorada, tela do BixTV fora do ar) quanto alertas personalizados com qualquer condição. Use quando a pessoa pedir para 'criar um alerta', 'me avisa quando', 'configurar uma regra de aviso' ou 'monitorar' algo."
---

# Criar ou ajustar alertas no Bix_Ai

Alertas são avaliados automaticamente (a cada 15 min, hora ou diariamente) e aparecem na tela
**Alertas**. O WhatsApp só está ativo se a empresa ligou; confirme com a pessoa antes de prometer.

Quem pede precisa ser **administrador**. Se a ferramenta recusar, avise e pare.

## Dois tipos de alerta

### Alertas prontos (`alerta_salvar`)

Para condições já conhecidas do Bix Fila e BixTV:

| Tipo | O que monitora |
|---|---|
| `fila_sla` | Fila demorada (tempo de espera acima de um limite) |
| `desistencia_hora` | Volume de desistências por hora |
| `tv_tela_fora_do_ar` | Tela do BixTV sem sinal |
| `tv_campanha_vencida` | Campanha com data vencida ainda ativa |

Use `alerta_opcoes` antes para saber os tipos disponíveis, as lojas e os ids de pessoas.

### Alertas personalizados (`alerta_livre_salvar`)

Para qualquer outra condição (vendas abaixo do esperado, ruptura em determinado setor, etc.).
Você escreve o código que verifica a condição. Consulte os dados com `buscar_tools` e `run_code`
antes de escrever o código do alerta.

## Passo a passo

### Alerta pronto

1. Chame `buscar_tools` com `tools: ["alerta_opcoes", "alerta_salvar"]` e guarde o `acesso`.
2. No `run_code`, chame `tools.alerta_opcoes({})` para ver tipos, lojas e ids de pessoas.
3. Pergunte à pessoa: qual condição, qual loja (ou todas), quem deve ser avisado, qual limite.
4. Com `confirmar: false`, chame `alerta_salvar` para gerar a **prévia**. Mostre o resumo em
   linguagem simples (sem termos técnicos) e pergunte se está certo.
5. Com aprovação, chame `alerta_salvar` com `confirmar: true`. Diga onde ver: tela **Alertas**.

### Alerta personalizado

1. Chame `buscar_tools` com `tools: ["alerta_opcoes", "alerta_livre_salvar"]` e guarde o `acesso`.
2. Use `alerta_opcoes` para os ids de pessoas.
3. Use `buscar_tools` e `run_code` para confirmar que os dados pedidos existem e que a consulta
   retorna o que você espera (teste antes de montar o código do alerta).
4. Escreva o `codigo`: função async que retorna `{ avisos: [...] }`. Lista vazia = nada a avisar.
   - Calcule datas dinamicamente (`new Date(Date.now() - 3*3600e3).toISOString().slice(0,10)` = hoje em Brasília).
   - `chave` identifica o problema sem hora ou número; `mensagem` traz os números e o que fazer.
5. Com `confirmar: false`, chame `alerta_livre_salvar`. Mostre à pessoa: a condição em português,
   quando o alerta confere, quem é avisado e o que sairia agora — nunca o código.
6. Com aprovação, chame com `confirmar: true`.

## Ajustar ou desligar um alerta

Passe `id` (do `alerta_opcoes`) e só o que muda. Para desligar: `ativo: false`.

## Regras

- **Prévia antes de gravar.** Nunca chame com `confirmar: true` sem o "pode criar" ou "pode salvar"
  da pessoa.
- Não invente lojas, limites nem pessoas: use só o que veio do `alerta_opcoes`.
- O alerta notifica pelo app da empresa. Não prometa WhatsApp sem confirmar que está ativo.
- Só administradores criam alertas.
