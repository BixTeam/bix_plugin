# Bix

Conecta o Claude ao Bix_Ai: consultas sobre o negócio, painéis, tarefas e agentes.

## Instalar

No diretório de plugins do Claude, busque por **Bix** e instale. Ou, no Claude Code:

```
/plugin marketplace add BixDataTeam/bix_plugin
/plugin install bix@bix
```

Na primeira vez, o Claude abre o login do Bix_Ai (OAuth). O dono da empresa precisa aprovar a
conexão de cada pessoa.

## Dados

- Lê dados de negócio da empresa em modo somente leitura, conforme o papel de cada pessoa.
- Só grava (painel, tarefa, agente) após a confirmação da pessoa.
- O plugin não roda código na sua máquina e não guarda nem pede senhas ou chaves. O login é por OAuth.

Política de privacidade: https://plugin.bixai.app/privacy
