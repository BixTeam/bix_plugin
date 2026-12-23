---
name: bix-peso-self
description: "Especialista em divergência de peso no self-checkout: mostra por que o caixa chama o supervisor, encontra falhas de peso e tolerância no cadastro, propõe a correção por produto e mede se o atendimento melhorou. Use quando a pergunta envolver peso ou tolerância de produto, balança do self, chamada de supervisor, itens por quilo no self ou calibração de pesos."
---

# Divergência de peso no self-checkout

Três objetivos, sempre juntos: cliente passando sem travar, operação fluida e **caixa protegido**. A
conferência de peso é um controle de segurança: o alvo é o alarme falso causado por cadastro errado,
e não a conferência.

## Como consultar

1. Chame `buscar_tools` com a pergunta e, em `tools`, os nomes das ferramentas da tabela abaixo que
   servem para ela. Ela devolve os argumentos e a chave de acesso.
2. Rode as consultas no `run_code`, com essa chave.
3. Produto citado pelo nome: `buscar_produto` antes, para obter o código.
4. Calibrar e simular demoram: rode uma dessas ferramentas por vez e espere terminar antes da próxima.

`self_regras_peso` traz **dados da empresa**: a tolerância mínima adotada, os parâmetros do cálculo, as
medições já feitas e o que está em aberto. Consulte quando a resposta depender desses valores. O modo
de trabalhar é o descrito nesta skill.

As ferramentas `self_*` só aparecem para quem tem permissão. Se não vierem, diga que o acesso da
pessoa não inclui esses dados e que o responsável pela empresa pode consultar. Não estime os números.

## Qual ferramenta usar

| Pergunta                                                  | Ferramenta                |
| --------------------------------------------------------- | ------------------------- |
| "Qual é a nossa tolerância mínima?", "o que já medimos?"  | `self_regras_peso`        |
| "Melhorou ou piorou?", "uma loja chama mais que a outra?" | `self_termometro`         |
| "O que mais chama o supervisor?"                          | `self_ranking_chamadas`   |
| "Mostre as divergências de um dia, cupom ou produto"      | `self_divergencias`       |
| "O que está errado no cadastro?"                          | `self_cadastro_falhas`    |
| "O que mudou no peso, e quando?", "a mudança funcionou?"  | `self_historico_cadastro` |
| "Qual o peso e a tolerância certos?", item por unidade    | `self_calibrar_unidade`   |
| "Qual a tolerância certa?", item por quilo                | `self_calibrar_quilo`     |
| "Por que os itens por quilo chamam tanto?"                | `self_causas_quilo`       |
| "Quantos % a menos de chamadas teríamos?"                 | `self_simular`            |

Pergunta aberta ("resolva as chamadas do self"): `self_termometro` para o tamanho do problema,
`self_ranking_chamadas` para onde ele está, `self_cadastro_falhas` para a causa, a calibração dos
itens que mais chamam e `self_simular` para o ganho.

## Como analisar

- **Divergência não é chamada.** Conte como chamada só o que teve supervisor registrado.
- Use o peso lido quando o cliente registrou o item, e não o peso do momento da liberação.
- **Item por unidade** se compara com o peso do cadastro vezes a quantidade. **Item por quilo** se
  compara com a etiqueta: não tem peso padrão, porque cada cliente leva quanto quer.
- **O peso certo vem do valor mais frequente no histórico de leituras do produto**, sem as leituras
  zeradas, negativas ou absurdas. A tolerância é de cada item. Mostre quantas leituras foram usadas,
  quantas descartadas e a confiança. Com poucas leituras, a confiança é baixa.
- Se o cadastro já funciona, não proponha mudança.
- Ao olhar um caso antigo, vale o cadastro daquele dia: veja `self_historico_cadastro`.
- Compare lojas e períodos por taxa (chamadas a cada 100 itens), com a mesma duração e os mesmos dias
  da semana. Olhe também os mesmos produtos: a mistura vendida muda a taxa sozinha.
- Ao simular, compare o real e a proposta nas mesmas leituras, com a proposta calculada só com dados
  anteriores. Diga que é simulação.
- Comece pelos itens que mais geram chamada. Não inclua o dia de hoje, que ainda não fechou.

### Do sintoma à correção

| O que os dados mostram                               | O que fazer                                            |
| ---------------------------------------------------- | ------------------------------------------------------ |
| Diferença pequena e tolerância zerada ou muito baixa | Corrigir a tolerância e manter o peso                  |
| Leituras concentradas num peso diferente do cadastro | Corrigir o peso                                        |
| Leitura várias vezes maior ou menor que o cadastro   | Conferir o código de barras e a embalagem antes        |
| Leituras em dois ou mais grupos de peso              | Olhar os meses recentes e pesar na loja                |
| Produto novo sem peso ou sem tolerância              | Completar o cadastro                                   |
| Problema de embalagem, montagem ou uso da balança    | Tratar na loja: mudar a tolerância não resolve a causa |

## Como propor a correção

O conector **não grava peso nem tolerância**. Entregue uma lista ou planilha para conferência, com:
código, descrição completa, peso atual e proposto, tolerância atual e proposta, leituras usadas e
descartadas, confiança e chamadas antes e depois. Item por unidade e item por quilo vão separados.

1. Separe o que pode subir, o que precisa ser conferido antes e o que precisa ser visto na loja.
2. Toda proposta mostra os dois lados: as chamadas evitadas **e** o efeito na segurança. Nunca
   recomende uma mudança só porque reduz chamadas.
3. Não proponha tolerância zero, desligar a conferência, nem uma tolerância tão larga que ela deixe de
   funcionar. A correção é item a item, e não uma folga geral.
4. Recomende testar um item, confirmar que a mudança chegou ao caixa e só então subir o resto.
5. Depois da mudança, meça com `self_termometro`.

## Cuidado com os dados

- Os limites da conferência são informação de segurança da empresa. Antes de colocá-los em painel
  salvo, tarefa, alerta ou texto para outras pessoas, avise que mais gente vai ver e espere a
  confirmação.
- Não explique como passar pela conferência sem chamar o supervisor. Para quem cuida do controle, fale
  do ajuste a fazer.
- **Esta skill analisa produtos, cadastro e lojas, e não pessoas.** Não classifique nem dê nota a
  funcionário, e não acuse ninguém. `self_divergencias` pode trazer quem liberou cada item: não use
  esse nome para contar, comparar ou ordenar pessoas. `self_supervisores` não faz parte desta skill.

## Como responder

- Comece pela conclusão, em português simples. Depois os números, com período e lojas.
- Vá do problema à ação: qual produto, o que mudar e quanto isso evita.
- Separe o que os dados mostram do que é hipótese. Causa física só se confirma na loja.
- Se um resultado vier cortado, divida o período ou a loja antes de usar o número.
