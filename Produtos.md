# Admin

## Criando um Novo Produto

`POST ../api/admin/products`

Cria um novo produto.

### Exemplo de Request para criação de um novo produto.

```javascript
{
  "name": "Curso de Férias",
  "description": "<p>Crieee uma descrição rica para o seu produto</p>",
  "resume": "Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
  "objectives": "Descrição dos objetivos do produto educativo",
  "audience": "Público-alvo",
  "program_content": "Conteúdo programático do produto educativo",
  "certification_type": "Descrição do tipo de certificação do produto educativo",
  "requirements": "Lista de pré-requisitos do produto educativo",
  "workload": "30hrs",
  "cover_image": 9,
  "certificate": 1,
  "medias": [22,26,32] // Ids das medias deste produto
}
```

## Listagem de Produtos

`GET ../api/admin/products`

Lista todos os produtos disponíveis com os dados de seus respectivos conteúdos(medias).

## Para visualização de detalhes de um produto

`GET  ../api/admin/products/{product_id}`

Mostra os detalhes de um produto específico.

## Para a atualização de um produto

`PUT ../api/admin/products/{product_id}`

Atualiza os dados de um produto específico.

### Exemplo de request para update de um produto.

```javascript
{
  "name": "[Atualizado] Curso de Férias",
  "description": "<p>Crieee uma descrição rica para o seu produto</p>",
  "resume": "Olhakd lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
  "objectives": "Descrição dos objetivos do produto educativo",
  "audience": "Público-alvo",
  "program_content": "Conteúdo programático do produto educativo",
  "certification_type": "Descrição do tipo de certificação do produto educativo",
  "requirements": "Lista de pré-requisitos do produto educativo",
  "workload": "30hrs",
  "cover_image": 9,
  "certificate": 1,
  "medias": [22,45,12] // Ids das medias deste produto
}
```

## Considerações importantes

- Para todos os endpoints citados acima é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.