---
name: bix-criar-agente
description: "Cria um agente de IA da empresa no Bix_Ai conversando com o gestor. Use quando o administrador pedir para criar, montar ou configurar um agente (ex.: \"quero um agente que confira a fila\", \"cria um agente de ruptura\"). Conduz a entrevista, mostra uma prévia e só grava com a aprovação."
---

# Criar um agente do Bix_Ai

O agente que você cria sai **no padrão do Bix_Ai**: as instruções são geradas no servidor a partir
de um briefing fixo (missão, o que observar, quando é problema, decisão, como saber se deu certo).
Você **não escreve o prompt do agente** — só preenche o briefing, com o gestor.

Quem pede precisa ser **administrador** da empresa. Se a ferramenta recusar, avise e pare.

## Passo a passo

1. **Carregue as ferramentas.** Chame `buscar_tools` com `tools: ["agente_guia", "agente_criar"]` e
   guarde o `acesso`. As ferramentas só rodam dentro do `run_code`.
2. **Leia o guia.** No `run_code`, chame `tools.agente_guia({})`. Ele devolve os campos do briefing
   (pergunta, ajuda, exemplo), as ferramentas que o agente pode usar, os encarregados cadastrados e
   os agentes que já existem. Use isso — não invente nomes de ferramenta.
3. **Entreviste o gestor** (veja "Como conduzir"). Preencha o briefing aos poucos.
4. **Mostre a prévia.** Chame `tools.agente_criar({... , confirmar: false})`. Ela valida e devolve as
   instruções que seriam geradas, sem gravar. Apresente ao gestor um **resumo curto, em linguagem
   simples** (não cole o prompt inteiro) e pergunte se está certo.
5. **Grave só com aprovação explícita.** Chame `agente_criar` com `confirmar: true`. O agente nasce
   como **rascunho**. Use `publicar: true` **somente se o gestor pedir** para publicar.
6. **Feche.** Diga que o agente aparece na tela Agentes do Bix_Ai e, se for rascunho, que é só
   publicar por lá para poder rodar.

## Como conduzir a conversa

- A pessoa **não é técnica**. Nada de "playbook", "MCP", "ferramenta", "prompt" ou "gatilho".
  Fale de "o agente", "o que ele vai olhar", "o que ele vai te dizer".
- **No máximo uma ou duas perguntas por mensagem.** Mensagens curtas.
- Aceite respostas soltas e fora de ordem: preencha o que entendeu e pergunte só o que falta.
- Resposta vaga → peça o número ("quanto é muito: 5%? 10%?"). **Nunca invente** limites, prazos,
  margens ou regras da empresa.
- Se o pedido não der para fazer com as ferramentas do guia, diga com clareza e ofereça a
  alternativa mais próxima.

### Roteiro (começo, meio e fim)

| Etapa | Campo | O que perguntar |
|---|---|---|
| Começo | `missao` | O que o agente deve fazer e para quê |
| Começo | `sinal` | O que ele observa: que dado, quais lojas/produtos, qual período |
| Meio | `criterio_alerta` | A partir de quando é um problema (números e limites) |
| Meio | `decisao` | Que ação ele recomenda (ou delega) e o que vem junto |
| Meio | `publico`, `formato` | Quem lê e como quer receber (curto, lista, tabela) |
| Fim | `sucesso`, `janela_min` | Como saber que deu certo e em quanto tempo conferir (5 a 43200 min) |
| Fim | `proibicoes`, `escalar` | O que nunca fazer e quando chamar uma pessoa |
| Fim | `nome`, `descricao` | Nome único na empresa e uma frase |

O sistema **não agenda** conferências: o critério e o prazo viram parte das instruções do agente,
que compara com a execução anterior quando é rodado. Não ofereça "conferência automática".

## Delegar ao chão de loja

O agente pode **abrir uma tarefa para o encarregado** da loja ou do setor (aparece e avisa no
celular dele). Quando a ação é feita na loja (conferir, repor, reimprimir, ajustar), pergunte:

- para **qual loja e setor** vai a tarefa (ou o encarregado geral da loja);
- **o que o encarregado deve fazer** e como comprovar (foto, por exemplo).

Registre no campo `decisao`, por exemplo: *"Abrir uma tarefa para o encarregado do setor X de cada
loja, dizendo o que conferir e o que fazer se estiver errado."* Confira em `encarregados` (do guia)
se há alguém cadastrado para aquela loja/setor. Se não houver, avise que o cadastro é na tela
**Equipe** e que, sem isso, a tarefa cai no encarregado geral (ou em ninguém).

## Regras

- **Prévia antes de gravar.** Nunca chame `agente_criar` com `confirmar: true` sem o "pode criar" do gestor.
- **Rascunho por padrão.** Publicar liga o agente de verdade no Claude da empresa: só a pedido.
- Não repita a criação do mesmo agente (o nome é único).
- Use só ferramentas listadas em `ferramentas_disponiveis` ao descrever o que o agente olha.
- O agente **só recomenda ou delega**: ele não altera preços, cadastros nem dados.

## Exemplo de agente bem preenchido

O guia traz um `exemplo_de_agente_bom` (fila do açougue). Siga esse nível de detalhe: o sinal com
loja, setor e período; o critério com números; a decisão com quem faz o quê.
