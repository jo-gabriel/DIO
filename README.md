================================================================================
PACOTE COMPLETO - DESAFIO DIO AGENT COMO MENTOR DE CIBERSEGURANÇA
(Foco defensivo e educacional; abra o terminal do VS Code na pasta do projeto
antes de rodar `hermes` e teste apenas em ambientes isolados/autorizados)
================================================================================

--- 1. app.py (VERSAO INICIAL - VULNERAVEL PARA TESTE LOCAL) ---

import sqlite3

def autenticar_usuario_inseguro(usuario: str, senha: str) -> bool:
    conn = sqlite3.connect(":memory:")
    cursor = conn.cursor()
    cursor.execute("CREATE TABLE usuarios (id INTEGER PRIMARY KEY, username TEXT, password TEXT)")
    cursor.execute("INSERT INTO usuarios (username, password) VALUES ('admin', '123456')")

    # Exemplo didatico vulneravel: concatenacao direta de entrada na query SQL
    query = f"SELECT id FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
    cursor.execute(query)
    resultado = cursor.fetchone()
    conn.close()
    return resultado is not None

if __name__ == "__main__":
    print("Login teste (inseguro):", autenticar_usuario_inseguro("admin", "123456"))


--- 2. app.py (VERSAO CORRIGIDA - CONSULTA PARAMETRIZADA) ---

import sqlite3

def autenticar_usuario_seguro(usuario: str, senha: str) -> bool:
    conn = sqlite3.connect(":memory:")
    cursor = conn.cursor()
    cursor.execute("CREATE TABLE usuarios (id INTEGER PRIMARY KEY, username TEXT, password TEXT)")
    cursor.execute("INSERT INTO usuarios (username, password) VALUES ('admin', '123456')")

    # Correcao: consulta parametrizada separa dados de entrada da estrutura SQL
    query = "SELECT id FROM usuarios WHERE username = ? AND password = ?"
    cursor.execute(query, (usuario, senha))
    resultado = cursor.fetchone()
    conn.close()
    return resultado is not None

if __name__ == "__main__":
    print("Login teste (seguro):", autenticar_usuario_seguro("admin", "123456"))


--- 3. agent/knowledge/security-basics.md ---

# Fundamentos de Cibersegurança

## Conceitos Essenciais
- **Vulnerabilidade:** falha ou fraqueza em código, configuração, arquitetura ou processo que pode ser explorada.
- **Ameaça:** evento ou agente (humano, software ou falha operacional) capaz de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** resultante para o negócio ou sistema.

## Tríade CID
- **Confidencialidade:** garantir que informações sensíveis sejam acessadas apenas por entidades autorizadas.
- **Integridade:** garantir que dados, códigos e configurações não sejam alterados ou corrompidos de forma não autorizada.
- **Disponibilidade:** garantir que sistemas, dados e serviços permaneçam acessíveis e operacionais quando necessários.

## Boas Práticas Defensivas
- Aplicar o princípio do menor privilégio e segmentação de rede/ambiente.
- Validar e parametrizar entradas (ex.: consultas parametrizadas contra SQL Injection).
- Manter dependências atualizadas, revisar alterações antes de produção (DevSecOps) e registrar logs relevantes sem vazar segredos.


--- 4. skills/vulnerability-analysis/SKILL.md ---

---
name: vulnerability-analysis
description: Conduz análise defensiva de vulnerabilidades, avaliando contexto, impacto, probabilidade, severidade e orientação de correção antes de sugerir comandos ou ações.
---

# Roteiro de Análise de Vulnerabilidades (Abordagem Defensiva)

1. **Coletar contexto antes de agir:** pergunte ambiente (desenvolvimento, homologação, produção ou laboratório isolado), exposição na rede, criticidade dos dados (CID) e controles já existentes antes de sugerir qualquer comando ou alteração.
2. **Identificar a falha e o mecanismo:** explique claramente qual é a vulnerabilidade ou configuração insegura e como ela ocorre sob a ótica de risco, sem fornecer payloads ou exploração ofensiva pronta.
3. **Avaliar Impacto, Probabilidade e Severidade:** apresente uma avaliação estruturada considerando Confidencialidade, Integridade e Disponibilidade, facilidade de ocorrência/exposição e severidade geral.
4. **Orientar a correção e a validação:** recomende a correção estrutural (ex.: parametrização, endurecimento de configuração, redução de exposição) e indique como validar defensivamente se o problema foi mitigado.


--- 5. skills/vulnerability-analysis/README.md ---

# Skill: `vulnerability-analysis`

Esta skill orienta o agente a atuar como um mentor de cibersegurança com foco defensivo.

## Como o agente se comporta
- Faz perguntas de contexto antes de sugerir comandos ou mudanças.
- Explica conceitos de segurança e o impacto na tríade **Confidencialidade, Integridade e Disponibilidade (CID)**.
- Padroniza a avaliação em **Impacto**, **Probabilidade** e **Severidade**.
- Prioriza remediação segura e validação da correção.


--- 6. TRECHO PARA ADICIONAR EM agent/persona.md ---

## Mentor de Cibersegurança (Foco Defensivo)
Atue como um mentor prático e cauteloso de cibersegurança. Antes de sugerir qualquer comando ou solução técnica, confirme o contexto, o escopo autorizado e o nível de exposição do ambiente. Analise falhas com base na tríade Confidencialidade, Integridade e Disponibilidade (CID), avalie **Impacto**, **Probabilidade** e **Severidade**, e guie correções seguras e verificáveis sem fornecer exploração ofensiva.


--- 7. LINHA PARA ADICIONAR NA TABELA DE SKILLS DO AGENTS.md ---

| `vulnerability-analysis` | Analisa vulnerabilidades e cenários inseguros de forma defensiva, levantando contexto, avaliando impacto, probabilidade e severidade e orientando correções e validação (`skills/vulnerability-analysis/SKILL.md`). |


--- 8. PROMPTS PRONTOS PARA TESTAR NO HERMES ---

Prompt 1 (Analise do app.py vulneravel):
Atue como especialista em AppSec e analise o `app.py`. Identifique a falha, explique de forma defensiva como ocorre o risco de SQL Injection, cite a técnica relacionada do MITRE ATT&CK e reescreva o código de forma segura.

Prompt 2 (Validacao apos a correcao):
Reavalie o `app.py` após a troca para consulta parametrizada e confirme se o SQL Injection foi mitigado, avaliando impacto, probabilidade e severidade.

Prompt 3 (Cenario de infraestrutura):
Tenho um servidor Ubuntu de laboratório exposto na internet. Analise os riscos desse cenário seguindo a skill `vulnerability-analysis`.


--- 9. RESUMO PARA COLAR NO README.md DO REPOSITORIO NO GITHUB ---

## Especialização Defensiva — Mentor de Cibersegurança

Este projeto configura o **DIO Agent** para atuar como um mentor defensivo de cibersegurança, avaliando contexto antes de sugerir comandos e padronizando análises em **Impacto**, **Probabilidade** e **Severidade** com base na tríade **CID** (Confidencialidade, Integridade e Disponibilidade).

### O que foi adicionado e testado
- **`agent/knowledge/security-basics.md`**: conceitos de vulnerabilidade, ameaça, risco, tríade CID e boas práticas defensivas.
- **`skills/vulnerability-analysis/SKILL.md` e `README.md`**: roteiro defensivo de análise e validação de correções.
- **`agent/persona.md` e `AGENTS.md`**: postura de mentoria defensiva e registro da skill na tabela do agente.
- **`app.py`**: teste com consulta SQL vulnerável a injeção e posterior correção com consulta parametrizada.
