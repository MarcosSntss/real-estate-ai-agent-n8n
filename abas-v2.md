# Modelo das abas para a versao profissional

Crie uma planilha Google com estas abas.

## `Imoveis`

```text
codigo
status
finalidade
tipo
cidade
bairro
valor
condominio
iptu
quartos
suites
vagas
area_m2
descricao_curta
diferenciais
link_anuncio
corretor_responsavel
whatsapp_corretor
```

## `Leads`

```text
lead_id
recebido_em
nome
telefone
mensagem
intencao
cidade
bairro
orcamento
quartos
vagas
urgencia
status_funil
score
imoveis_sugeridos
resumo_corretor
proxima_acao
origem
lgpd
```

## `Conversas`

```text
data
telefone
nome
direcao
mensagem
resumo_estado
status_funil
score
lead_id
```

## `Followups`

```text
followup_id
criado_em
executar_em
telefone
nome
status
motivo
mensagem_base
lead_id
tentativas
ultimo_envio
```

## `Eventos`

```text
data
telefone
tipo
detalhe
lead_id
payload
```
