# DIO Agent especializado em análise de vulnerabilidades (AppSec)

## 1. Objetivo

Especializar o DIO Agent para atuar como assistente de análise de vulnerabilidades de aplicações. O agente deve compreender o contexto, explicar o risco, avaliar impacto e probabilidade, sugerir correções e validar a correção em código de laboratório.

Repositório base: https://github.com/digitalinnovationone/dio-agent

## 2. Escopo

O projeto propõe adicionar:
- uma skill `vulnerability-analysis`;
- um arquivo de conhecimento `agent/knowledge/security-basics.md`;
- orientações de segurança à persona em `agent/persona.md`;
- uma entrada para a skill na tabela de `AGENTS.md`.

A estrutura exata deve ser conferida no repositório base antes de criar ou editar arquivos.

## 3. SQL Injection

SQL Injection ocorre quando dados fornecidos pelo usuário são incorporados diretamente a uma consulta SQL, permitindo que a entrada altere a lógica da consulta.

### Exemplo conceitual vulnerável

```python
# Exemplo didático: NÃO usar em produção.
query = "SELECT * FROM users WHERE username = '" + username + "'"
```

O problema é misturar instruções SQL e dados recebidos. A entrada pode ser interpretada como parte do comando.

### Correção: consulta parametrizada

```python
# Exemplo ilustrativo com a API de parâmetros do SQLite.
cursor.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,)
)
```

O parâmetro é enviado separadamente da instrução SQL, impedindo que a entrada seja interpretada como parte da sintaxe SQL. A sintaxe de marcador pode variar conforme o driver utilizado.

## 4. Critérios de análise do agente

Antes de sugerir comandos ou mudanças, o agente deve perguntar:
1. Qual aplicação, linguagem, framework e banco de dados estão envolvidos?
2. O código e o ambiente pertencem ao usuário ou há autorização explícita?
3. Qual é o comportamento observado e qual é o resultado esperado?
4. Existem dados sensíveis ou ambiente de produção envolvidos?

O relatório deve conter:
- resumo da vulnerabilidade;
- evidência no código;
- impacto potencial;
- probabilidade e condições necessárias;
- severidade justificada;
- correção recomendada;
- validação da correção;
- limitações e pontos que precisam de confirmação.

## 5. Conteúdo sugerido para `agent/knowledge/security-basics.md`

```markdown
# Fundamentos de segurança

## Vulnerabilidade
Fraqueza em software, configuração, processo ou controle que pode ser explorada.

## Ameaça
Circunstância ou agente capaz de causar dano.

## Risco
Combinação da probabilidade de um evento e do impacto que ele pode causar.

## Tríade CIA
- Confidencialidade: somente pessoas autorizadas acessam a informação.
- Integridade: a informação permanece correta e não é alterada indevidamente.
- Disponibilidade: sistemas e dados estão acessíveis quando necessários.

## Boas práticas
- Validar entradas e usar consultas parametrizadas.
- Aplicar menor privilégio.
- Manter dependências atualizadas.
- Não registrar segredos em logs ou repositórios.
- Testar correções em ambiente controlado.
- Solicitar contexto e autorização antes de recomendar testes.
```

## 6. Rascunho de skill `skills/vulnerability-analysis/SKILL.md`

```markdown
---
name: vulnerability-analysis
description: Analisa vulnerabilidades de aplicações com foco em contexto, impacto, severidade, correção e validação defensiva.
---

# Análise de vulnerabilidades

1. Solicite contexto da aplicação, tecnologia, ambiente e autorização.
2. Não presuma que um sistema é próprio ou autorizado.
3. Identifique a fraqueza e a evidência concreta no código ou configuração.
4. Explique o impacto sobre confidencialidade, integridade e disponibilidade.
5. Avalie probabilidade e severidade, justificando a classificação.
6. Recomende uma correção específica e segura.
7. Sugira validação em ambiente de teste.
8. Não oriente exploração de sistemas de terceiros, persistência, exfiltração ou evasão.
9. Declare incertezas e peça informações quando faltarem evidências.
10. Apresente o resultado em formato consistente.
```

## 7. Modelo de relatório

| Campo | Conteúdo |
|---|---|
| Vulnerabilidade | SQL Injection (quando confirmada) |
| Ativo afetado | Aplicação de laboratório |
| Evidência | Trecho de código ou configuração |
| Impacto | A preencher após análise |
| Probabilidade | A justificar |
| Severidade | A justificar |
| Correção | Consulta parametrizada e controles complementares |
| Validação | Reexecutar testes seguros e confirmar o comportamento esperado |

## 8. Checklist de implementação

- [ ] Clonar ou baixar o repositório oficial.
- [ ] Ler o README e confirmar os requisitos atuais do Hermes.
- [ ] Conferir a estrutura real de pastas.
- [ ] Criar a skill e seu README explicativo.
- [ ] Criar o arquivo de conhecimento.
- [ ] Atualizar a persona.
- [ ] Registrar a skill em `AGENTS.md`.
- [ ] Testar com aplicação local de laboratório.
- [ ] Registrar perguntas de contexto e análise do agente.
- [ ] Adicionar capturas reais e instruções de execução.
- [ ] Revisar se todos os caminhos citados existem.

## 9. Status

Este documento é uma base de projeto e um roteiro de implementação. Não afirma que o Hermes foi instalado, que o agente foi executado ou que os arquivos foram integrados ao repositório oficial. Essas etapas devem ser realizadas e evidenciadas pelo autor.

## 10. Referências

- DIO Agent: https://github.com/digitalinnovationone/dio-agent
- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- OWASP SQL Injection Prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- MITRE ATT&CK: https://attack.mitre.org/
