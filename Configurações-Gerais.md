# Admin

## Atualizando as Configurações Gerais do A-kloud
`PUT ../api/admin/settings`

Atualiza as configurações gerais do A-kloud. Hoje essas configurações são constituídas apenas do e-mail de envio dos formulários do portal.

### Exemplo de requisição de atualização das configurações gerais do A-kloud
```javascript
{
	"form_sender_email": "contato@diegovilarinho.com.br"
}
```

## Para a Visualização das Configurações Gerais do A-kloud
`GET ../api/admin/settings`