# Bix

Conecta o Claude ao Bix_Ai: consultas sobre o negócio, painéis, tarefas e agentes.

## Instalar

No diretório de plugins do Claude, busque por **Bix** e instale.

Na primeira vez, o Claude abre o login do Bix_Ai (OAuth). O dono da empresa precisa aprovar a
conexão de cada pessoa.

## Dados

- Lê dados de negócio da empresa em modo somente leitura, conforme o papel de cada pessoa.
- Só grava (painel, tarefa, agente) após a confirmação da pessoa.
- Consulta no servidor do Bix_Ai a lista de ferramentas, o glossário de indicadores e os parâmetros da
  empresa (por exemplo, a tolerância de peso adotada no self-checkout). O modo de trabalhar de cada
  skill está escrito nos arquivos deste repositório.
- O plugin não roda código na sua máquina e não guarda nem pede senhas ou chaves. O login é por OAuth.

Política de privacidade: https://plugin.bixai.app/privacy
