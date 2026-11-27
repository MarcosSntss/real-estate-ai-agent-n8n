# Real Estate AI Agent for WhatsApp Leads

Workflows n8n para qualificação de leads imobiliários recebidos via WhatsApp, recomendação de imóveis com IA, registro em planilhas e follow-up automatizado.

## O Que Demonstra

- Webhook para receber mensagens da Evolution API
- Normalização de nome, telefone e mensagem
- Consulta de memória e catálogo de imóveis no Google Sheets
- Montagem de prompt estruturado para OpenAI
- Classificação de intenção, urgência, score e status do funil
- Resposta automática para o cliente via WhatsApp
- Notificação de corretor para leads quentes
- Registro de eventos, leads e follow-ups

## Arquivos Principais

- `workflow-v2-profissional.json`: versão principal com memória, catálogo, scoring e follow-up
- `workflow-followup-v2.json`: workflow de follow-up para leads pendentes
- `workflow.json`: versão inicial simplificada
- `planilha-modelo.md` e `abas-v2.md`: estrutura esperada das abas no Google Sheets
- `imoveis-exemplo.csv` e `dados-teste.json`: dados de exemplo para teste

## Configuração Necessária

Configure no n8n:

- Credenciais do Google Sheets
- Credenciais ou headers da Evolution API
- Chave da OpenAI
- ID da planilha
- Número comercial padrão
- Link de agendamento

## Segurança

Este repositório foi preparado para portfólio. Chaves, endpoints, telefones e dados reais foram removidos ou substituídos por placeholders.
