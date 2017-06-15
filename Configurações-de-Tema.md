# Admin

## Criando Temas padrão

`POST ../api/admin/themes/default`

A primeria coisa que deve ser feita é criar os dois temas padrão, um customizável e outro não. Para isso basta fazer um post no endpoint acima, passando na requisição as configurações padrão dos respectivos temas, como propõe a estrutura abaixo.

```javascript
{
	"not_customizable": {
		"typography": "{\"testando API2\": \"testando api2...\"}",
		"font_colors": "{\"testando API2\": \"testando api2...\"}",
		"link_colors": "{\"testando API2\": \"testando api2...\"}",
		"theme_colors": "{\"testando API2\": \"testando api2...\"}"	
	},
	"customizable": {
		"typography": "{\"testando API\": \"testando api...\"}",
		"font_colors": "{\"testando API\": \"testando api...\"}",
		"link_colors": "{\"testando API\": \"testando api...\"}",
		"theme_colors": "{\"testando API\": \"testando api...\"}"	
	}
}
```

## Para a listagem de Temas

`GET ../api/admin/themes`

Lista todos os temas disponíveis com suas respectivas configurações.

## Para visualização de detalhes de um tema

`GET  ../api/admin/themes/{theme_id}`

Mostra as configurações de um tema específico.

## Para a atualização das configurações de um tema

`PUT ../api/admin/themes/{theme_id}`

```javascript
{
	"typography": "{\"testando API UPDATED\": \"testando api UPDATED...\"}",
	"font_colors": "{\"testando API UPDATED\": \"testando api UPDATED...\"}",
	"link_colors": "{\"testando API UPDATED\": \"testando api UPDATED...\"}",
	"theme_colors": "{\"testando API UPDATED\": \"testando api UPDATED...\"}"	
}
```

## Considerações importantes

- Para todos os endpoints citados abaixo é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.

# Portal

## Para visualização de detalhes de um tema

`GET  ../api/app/theme/settings`

Nesse momento apenas os dados do tema default são apresentados.
