---
name: bix-etiquetas
description: "Confere as etiquetas de preço impressas contra o preço do PDV e entrega a lista do que reimprimir, por loja. Use quando pedirem para conferir etiquetas, preço de gôndola ou preço diferente no caixa."
---

# Conferência de etiquetas de preço

Entregue ao gestor a lista do que precisa ser reimpresso ou corrigido na loja.

## Passo a passo

1. Tenha o `acesso`: se veio de uma pergunta com `buscar_tools`, use o que veio junto; se não,
   chame `buscar_tools` com `tools: ["etiquetas_divergentes"]`.
2. No `run_code`, chame `tools.etiquetas_divergentes` com:
   - `desde`: a data pedida, no formato AAAA-MM-DD. Sem data pedida, 7 dias atrás.
   - `unidade`: o código da loja pedida (ex.: "001"). Sem loja pedida, não envie: a conta cobre
     todas as lojas da empresa, e a resposta deve dizer isso.
3. Responda em português simples:
   - o período conferido, quantas etiquetas foram conferidas e quantas divergem;
   - por loja, os itens com preço da etiqueta, preço do PDV e diferença, começando pelas maiores;
   - separe os casos em que o caixa cobra **mais** do que a etiqueta (PDV maior): são os mais
     urgentes, porque o cliente paga acima do anunciado;
   - os produtos que se repetem entre lojas, se houver.

## Cuidados

- Não conte linhas por conta própria: use `produtos`, `caixa_cobra_mais` e `etiqueta_maior` de cada
  loja. Se mostrar só parte da lista, o que falta é o total menos o que você mostrou.
- Cite a data de impressão só como está em `impressa_em` de cada item.
- Não suponha causas (promoção encerrada, balança, cadastro): os dados não mostram o motivo.
- A diferença é etiqueta menos PDV: valor negativo significa caixa cobrando mais.
- O ERP guarda só a última impressão de cada etiqueta.
- Se `detalhe_cortado` vier verdadeiro, avise que a lista está incompleta.
- Não grave nada nem avise ninguém sem o usuário pedir.
