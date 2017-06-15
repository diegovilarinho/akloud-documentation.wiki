# Admin

## Criando uma nova Oferta

`POST ../api/admin/offers`

Cria uma nova oferta.

### Exemplo de Request para criação de uma nova oferta.

```javascript
{
	"name": "Oferta de curso de banco de dados relacionais",
	"description": "asdasdasdasdasdasdasdasdasdasdasdsad",
	"price": 235.45,
	"begin_date": null,
	"end_date": null,
	"publish_datetime": null,
	"publish_type": 4,
	"review_user": 13,
	"classrooms": [
		{
			"name": "Turma 1",
			"description": "<p>Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>",
			"modality": 1,
			"workload": 40,
			"max_users": 60,
			"begin_date": null,
			"end_date": null,
			"locale": null,
			"products": [18, 31] //Ids dos produtos desta turma
		},
		{
			"name": "Turma 2",
			"description": "<p>Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>",
			"modality": 1,
			"workload": 40,
			"max_users": 60,
			"begin_date": null,
			"end_date": null,
			"locale": null,
			"products": [18, 31] //Ids dos produtos desta turma
		}
	]
}
```

## Listagem de Ofertas

`GET ../api/admin/offers`

`GET ../api/admin/offers?include=classrooms`

Lista todas as ofertas disponíveis. Para listar as ofertas buscando também os dados das turmas e produtos da mesma basta utilizar a query `include=classrooms`.

## Para visualização de detalhes de uma oferta

`GET  ../api/admin/offers/{offer_id}`

Mostra os detalhes de uma oferta específica. Este endpoint não tem variações pois o mesmo já apresenta por padrão os dados de turmas e produtos da oferta.

## Para a atualização de uma oferta

`PUT ../api/admin/offers/{offer_id}`

É importante destacar que o recurso de `PUT` de ofertas apresenta uma difereça na estrutura da requisição em relação ao `POST`, que é a presença dos `ids` das turmas que fazem parte da oferta.

### Exemplo de request para update de uma oferta.

```javascript
{
	"name": "Oferta de curso de banco de dados relacionais",
	"description": "asdasdasdasdasdasdasdasdasdasdasdsad",
	"price": 235.45,
	"begin_date": null,
	"end_date": null,
	"publish_datetime": null,
	"publish_type": 4,
	"review_user": 13,
	"classrooms": [
      {
        "id": 62,
        "name": "Turma 1",
        "resume": null,
        "description": "<p>Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>",
        "locale": null,
        "workload": 30,
        "max_users": 50,
        "begin_date": null,
        "end_date": null,
        "modality": 1,
        "visibility": null,
        "cover_image": null,
        "products": [18,31 ]
      },
      {
        "id": 63,
        "name": "Turma 2",
        "resume": null,
        "description": "<p>Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>",
        "locale": null,
        "workload": 50,
        "max_users": 200,
        "begin_date": null,
        "end_date": null,
        "modality": 1,
        "visibility": null,
        "cover_image": null,
        "products": [18]
      }
    ]
}
```

## Considerações importantes

- Para todos os endpoints citados acima é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.