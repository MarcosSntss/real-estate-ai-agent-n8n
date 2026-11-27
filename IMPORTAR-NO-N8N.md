# Como importar e configurar no n8n

## 1. Importar o workflow

1. Abra sua instancia do n8n.
2. Entre em `Workflows`.
3. Clique em `Import from file`.
4. Para a versao profissional, importe este arquivo primeiro:

```text
workflow-v2-profissional.json
```

5. Importe tambem o workflow de follow-up:

```text
workflow-followup-v2.json
```

6. Salve os workflows importados.

## 2. Criar a planilha Google

Crie uma planilha com estas abas:

```text
Imoveis
Leads
Conversas
Followups
Eventos
```

Use os cabecalhos do arquivo:

```text
abas-v2.md
```

Depois copie o ID da planilha. Ele fica na URL:

```text
https://docs.google.com/spreadsheets/d/ID_DA_PLANILHA/edit
```

## 3. Configurar os nodes Google Sheets

No workflow principal, abra estes nodes e configure a credencial do Google:

```text
Ler memoria
Ler imoveis
Salvar memoria cliente
Salvar lead
Registrar evento
Salvar follow-up
Salvar memoria agente
```

No workflow de follow-up, configure:

```text
Ler follow-ups
Registrar evento follow-up
```

O ID da planilha fica no node `Configurar V2` e no node `Configurar follow-up`.

## 4. Configurar Evolution API, OpenAI e corretor

Abra o node:

```text
Configurar V2
```

Troque estes valores:

```js
sheetId: 'COLE_AQUI_O_ID_DA_PLANILHA',
evoBaseUrl: 'https://SUA-EVOLUTION-API.com',
evoInstance: 'SUA_INSTANCIA',
evoApiKey: 'SUA_EVOLUTION_API_KEY',
numeroComercialPadrao: '5511999999999',
openAiApiKey: 'SUA_OPENAI_API_KEY',
openAiModel: 'gpt-4.1-mini',
nomeImobiliaria: 'Sua Imobiliaria',
linkAgendamento: 'https://calendly.com/sua-imobiliaria/visita'
```

No workflow de follow-up, abra `Configurar follow-up` e repita:

```js
sheetId: 'COLE_AQUI_O_ID_DA_PLANILHA',
evoBaseUrl: 'https://SUA-EVOLUTION-API.com',
evoInstance: 'SUA_INSTANCIA',
evoApiKey: 'SUA_EVOLUTION_API_KEY'
```

## 5. Testar

1. Abra o node `Receber mensagem WhatsApp`.
2. Clique em `Test step` ou `Listen for test event`.
3. Envie o JSON do arquivo:

```text
dados-teste.json
```

Se estiver tudo certo, o fluxo deve:

- ler os imoveis;
- gerar resposta com IA;
- registrar o lead;
- avisar o corretor se o lead for quente;
- responder o cliente pela Evolution API.

## 6. Ativar em producao

Ative o workflow e use este endpoint na Evolution API:

```text
https://SEU_N8N/webhook/agente-imobiliaria-v2
```

No evento de mensagens recebidas da Evolution, configure esse webhook.

Ative tambem o workflow:

```text
Agente IA Imobiliaria - Follow-up V2
```
