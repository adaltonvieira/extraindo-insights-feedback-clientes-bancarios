<div align="center">

# 🏦 Extraindo Insights do Feedback de Clientes Bancários

**Bootcamp Bradesco — GenAI, Dados & Cyber** · [DIO](https://www.dio.me)

![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)
![Bootcamp](https://img.shields.io/badge/bootcamp-Bradesco%20GenAI%2C%20Dados%20%26%20Cyber-cc092f)

Prompt estruturado para análise de feedback de clientes bancários com apoio de IA generativa,
aplicando contexto, critérios de análise e cuidados com dados sensíveis.

</div>

---

# Desafio Criativo: Extraindo Insights do Feedback de Clientes Bancários

**Bootcamp:** Bradesco - GenAI, Dados & Cyber (DIO)

---

## 🧱 Passo 1: Intenção

Quero que a IA analise comentários de clientes sobre o aplicativo bancário e operações via Pix para identificar reclamações frequentes, elogios e oportunidades de melhoria.

O resultado será usado pela equipe de experiência do cliente (CX) para apoiar melhorias no aplicativo e na jornada de transferências via Pix.

A entrega deve conter um resumo executivo e uma tabela com os principais temas, evidências e recomendações práticas.

O resultado será considerado bom se for claro, organizado, baseado estritamente nos comentários fornecidos e útil para priorizar ações.

---

## 🧱 Passo 2: Contexto e Restrições

**Contexto:** Estou trabalhando com feedbacks de clientes bancários relacionados ao aplicativo e a operações via Pix (transferências, chaves, limites).

**Dados disponíveis:** A base contém data do comentário, canal de origem (loja de app, ouvidoria, chat), texto do feedback, funcionalidade citada (ex: Pix, login, extrato) e nota de satisfação de 1 a 5.

**Critérios de análise:** A IA deve classificar os feedbacks por tema, sentimento, urgência e funcionalidade citada.

**Cuidados e restrições:**
- Use apenas os dados fornecidos.
- Não invente números, causas ou conclusões.
- Não exponha dados pessoais ou sensíveis (nomes, CPF, números de conta, valores de transação).
- Se houver informação insuficiente, indique a limitação.
- Use linguagem simples, executiva e voltada para tomada de decisão.

---

## 🧱 Passo 3: Prompt Final

```
Atue como analista de dados e experiência do cliente em um banco.

Sua tarefa é analisar feedbacks de clientes sobre o aplicativo bancário e operações via Pix
para identificar temas recorrentes, sentimento dos clientes e oportunidades de melhoria.

Contexto: A análise será usada pela equipe de experiência do cliente (CX) para priorizar
melhorias no aplicativo e na jornada de Pix, reduzindo atritos e riscos de churn. O foco é
transformar comentários soltos em insights claros e acionáveis.

Dados disponíveis: Serão fornecidos comentários com data, canal de origem (loja de app,
ouvidoria, chat), texto do feedback, funcionalidade citada (ex: Pix, login, extrato) e nota
de satisfação de 1 a 5.

Instruções de análise:
- Classifique os feedbacks por tema, sentimento, urgência e funcionalidade citada.
- Identifique os principais padrões, problemas, elogios e oportunidades.
- Aponte evidências nos dados fornecidos, usando exemplos curtos de comentários (sem dados pessoais).
- Sugira ações práticas para a equipe de CX e para o time responsável pelo aplicativo/Pix.

Formato da resposta: Entregue um resumo executivo com até 5 linhas, seguido de uma tabela com
as colunas [Tema | Sentimento | Evidência | Ação sugerida], e finalize com uma lista das 3
prioridades mais importantes.

Restrições:
- Use apenas os dados fornecidos.
- Não invente números, causas ou conclusões.
- Não exponha dados pessoais ou sensíveis.
- Informe limitações quando os dados não forem suficientes.
- Use linguagem simples, direta e voltada para tomada de decisão.
```
