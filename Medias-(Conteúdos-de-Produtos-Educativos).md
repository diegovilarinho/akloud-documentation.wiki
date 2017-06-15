# Admin

## Criando uma nova Media (Menos do tipo *Exame*)

`POST ../api/admin/medias`

Cria uma nova media de qualquer tipo, menos exame.

### Exemplo de Request para criação de uma nova media.

```javascript
{
	"name": "Arquitetura de bancos de dados relacionais",
	"description": "Torne-se um mestre Jedi da modelagem de bancos de dados relacionais",
	"type": 1, // 1 - Rich Text, 2 - Video, 3 - Exam
	"content": "<h1>HTML Ipsum Presents</h1><p><strong>Pellentesque habitant morbi tristique</strong> senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. <em>Aenean ultricies mi vitae est.</em> Mauris placerat eleifend leo. Quisque sit amet est et sapien ullamcorper pharetra. Vestibulum erat wisi, condimentum sed, <code>commodo vitae</code>, ornare sit amet, wisi. Aenean fermentum, elit eget tincidunt condimentum, eros ipsum rutrum orci, sagittis tempus lacus enim ac dui. <a href=\"#\">Donec non enim</a> in turpis pulvinar facilisis. Ut felis.</p><h2>Header Level 2</h2><ol><li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li><li>Aliquam tincidunt mauris eu risus.</li></ol><blockquote><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida. Curabitur massa. Donec eleifend, libero at sagittis mollis, tellus est malesuada tellus, at luctus turpis elit sit amet quam. Vivamus pretium ornare est.</p></blockquote><h3>Header Level 3</h3><ul><li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li><li>Aliquam tincidunt mauris eu risus.</li></ul><pre><code>#header h1 a {display: block;width: 300px;height: 80px;}</code></pre>"
}
```

## Criando uma nova Media do tipo `Exame`

`POST ../api/admin/medias`

Cria uma nova media do tipo `Exame`. A diferença desta é que no `content` da requisição é enviado o `id` de um questionário.

### Exemplo de Request para criação de uma nova media do tipo `Exame`.

```javascript
{
	"name": "Arquitetura de bancos de dados relacionais",
	"description": "Torne-se um mestre Jedi da modelagem de bancos de dados relacionais",
	"type": 3,
	"content": 2, // Id do questionário
	"repeat": null,
	"progress_min_punctuation": 0.80
}
```

## Listagem de Medias

`GET ../api/admin/medias`

Lista todas as medias disponíveis.

## Reordenação de Medias

`GET ../api/admin/medias/reorder`

Reordena as medias segundo o campo `order` contido em sua tabela.

### Exemplo de Request para reordenação de medias.

```javascript
{
	"medias": [22,23,24] // Ids das Medias na exata ordem que elas devem ser dispostas
}
```

## Para visualização de detalhes de uma media

`GET  ../api/admin/medias/{media_id}`

Mostra os detalhes de uma media específica.

## Para a atualização de uma media

`PUT ../api/admin/medias/{media_id}`

### Exemplo de request para update de uma media.

```javascript
{
	"name": "Arquitetura de bancos de dados relacionais",
	"description": "Torne-se um mestre Jedi da modelagem de bancos de dados relacionais",
	"type": 1,
	"content": "<h1>HTML Ipsum Presents</h1><p><strong>Pellentesque habitant morbi tristique</strong> senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. <em>Aenean ultricies mi vitae est.</em> Mauris placerat eleifend leo. Quisque sit amet est et sapien ullamcorper pharetra. Vestibulum erat wisi, condimentum sed, <code>commodo vitae</code>, ornare sit amet, wisi. Aenean fermentum, elit eget tincidunt condimentum, eros ipsum rutrum orci, sagittis tempus lacus enim ac dui. <a href=\"#\">Donec non enim</a> in turpis pulvinar facilisis. Ut felis.</p><h2>Header Level 2</h2><ol><li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li><li>Aliquam tincidunt mauris eu risus.</li></ol><blockquote><p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida. Curabitur massa. Donec eleifend, libero at sagittis mollis, tellus est malesuada tellus, at luctus turpis elit sit amet quam. Vivamus pretium ornare est.</p></blockquote><h3>Header Level 3</h3><ul><li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li><li>Aliquam tincidunt mauris eu risus.</li></ul><pre><code>#header h1 a {display: block;width: 300px;height: 80px;}</code></pre>"
}
```

## Considerações importantes

- Para todos os endpoints citados acima é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.