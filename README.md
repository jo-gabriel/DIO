1. Preparar o ambiente
- Instale o Hermes conforme a documentação do repositório base (https://github.com/digitalinnovationone/dio-agent) e baixe o projeto com git clone ou Download ZIP.
- Abra o terminal do VS Code exatamente na pasta raiz do projeto antes de rodar o hermes.

2. Testar e corrigir o app.py
- Crie um app.py de login montando SQL por concatenação de string (apenas para teste local/educacional).
- Peça ao agente (como especialista em AppSec) para apontar a falha, explicar o risco/mecanismo de forma defensiva, citar a técnica do MITRE ATT&CK e reescrever o código.
- Substitua pela consulta parametrizada e peça nova análise para confirmar que o SQL Injection foi mitigado.

3. Criar a especialização defensiva no repositório
- Crie agent/knowledge/security-basics.md com vulnerabilidade, ameaça, risco, tríade CID (Confidencialidade, Integridade e Disponibilidade) e boas práticas.
- Crie skills/vulnerability-analysis/SKILL.md com o roteiro defensivo (perguntar contexto antes de sugerir comandos, avaliar impacto, probabilidade e severidade, e orientar correção e validação).
- Crie skills/vulnerability-analysis/README.md explicando a skill para leitura humana.
- Adicione um trecho em agent/persona.md com a postura de mentor de cibersegurança defensiva.
- Adicione uma linha na tabela de skills do AGENTS.md apontando para vulnerability-analysis.
