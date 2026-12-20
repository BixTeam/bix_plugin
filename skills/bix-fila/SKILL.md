---
name: bix-fila
description: "Consulta o Bix Fila: fila de atendimento em tempo real, histórico, métricas de atendimento por guichê, NPS e senhas. Use quando perguntarem sobre a fila, tempo de espera, volume de atendimentos, desistências ou NPS da empresa."
---

# Consultar o Bix Fila

Os dados do Bix Fila ficam separados dos dados do ERP. As ferramentas têm o prefixo `fila_`.

## Ferramentas disponíveis

| Ferramenta | Quando usar |
|---|---|
| `fila_painel_agora` | Fila em tempo real: quem aguarda, guichês livres, espera atual |
| `fila_painel_graficos` | Volume e espera ao longo do tempo (gráficos do dashboard) |
| `fila_painel_operadores` | Métricas de atendimento por guichê: volume e tempo médio |
| `fila_painel_nps` | NPS e satisfação |
| `fila_consultar_atendimentos` | Indicadores de atendimento por período |
| `fila_listar_senhas` | Senhas individuais com detalhe |
| `fila_listar_unidades` | Lojas, setores e operadores cadastrados (use para saber os ids) |
| `fila_senha_operador` | PIN de um operador específico |
| `fila_senha_setor` | PIN de um setor específico |

## Como consultar

1. Chame `buscar_tools` com a pergunta (ou com `tools: ["fila_painel_agora"]` etc.) e guarde
   o `acesso`.
2. Se a empresa tiver mais de uma loja, chame `fila_listar_unidades` primeiro para saber o
   `id_loja` correto.
3. No `run_code`, chame a ferramenta com os filtros pedidos (loja, período, operador).
4. Responda com os números e diga a loja e o período considerados.

## Período

As ferramentas de painel aceitam `periodo`: `hoje`, `7d` ou `30d`. Para período personalizado,
use `data_inicio` e `data_fim` (AAAA-MM-DD). Padrão: hoje.

## Regras

- Dados do Fila são só leitura. Para criar alertas de fila, use a skill `bix-alertas`.
- Se a empresa não tiver o Bix Fila, a ferramenta devolve erro de vínculo — avise a pessoa.
- Não grave nada pelo Fila sem a skill específica para isso.
