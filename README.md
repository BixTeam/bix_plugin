# Plugin Bix_Ai

Empacota o conector MCP do Bix_Ai (`https://plugin.bixai.app/plugin`) e as skills que ensinam o
Claude a usá-lo.

| Skill | Para quê |
|---|---|
| `bix-consulta` | Perguntas sobre vendas, margem, estoque, financeiro (somente leitura) |
| `bix-painel` | Salvar painéis vivos |
| `bix-delegar-tarefa` | Delegar tarefas aos encarregados das lojas |
| `bix-criar-agente` | Criar agentes da empresa (admin) |

## Instalar

Pelo diretório de plugins do Claude (busque por "Bix_Ai"). Para testar localmente a partir deste
repositório:

```
git clone https://github.com/BixDataTeam/bix_plugin
claude --plugin-dir ./bix_plugin
```

Na primeira vez, o Claude abre o login do Bix_Ai (OAuth). O dono da empresa precisa aprovar a
conexão de cada pessoa. Para validar: `claude plugin validate . --profile directory`.

## Dados que o plugin envia e recebe

O plugin não contém código que rode na sua máquina: são skills em texto e a configuração do
conector remoto. Tudo o que ele faz passa pelo conector `https://plugin.bixai.app/plugin`.

- **O que o conector lê:** dados de negócio da empresa no ERP Flex (vendas, margem, estoque,
  financeiro) e, se a empresa usar, filas de atendimento e telas de loja. As consultas ao ERP são
  **somente leitura**, e cada pessoa só vê o que o seu papel e o escopo de tabelas permitem.
- **O que pode gravar:** só as ferramentas de escrita, sempre chamadas após a confirmação da
  pessoa: salvar um painel, delegar uma tarefa a um encarregado e criar um agente da empresa
  (administradores).
- **Para onde vão os dados:** os resultados das consultas voltam ao Claude (Anthropic) para compor
  a resposta. O serviço roda em Cloudflare e Supabase; alguns recursos usam a API da Anthropic e o
  Google (Gemini, para busca semântica e transcrição de áudio). Avisos por WhatsApp, quando a
  empresa os ativa, passam pela Meta.
- **Conta e acesso:** é preciso uma conta no Bix_Ai, e o dono da empresa aprova a conexão de cada
  pessoa. O login é feito por OAuth; o plugin **não guarda nem pede senhas ou chaves**.
- **Política de privacidade:** https://plugin.bixai.app/privacy
- **Documentação:** https://plugin.bixai.app/docs
