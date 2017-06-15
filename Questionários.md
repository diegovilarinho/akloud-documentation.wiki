# Admin

## Criando um Novo Questionário

`POST ../api/admin/questionnaires`

Cria um novo questionário.

### Exemplo de Request para criação de um novo questionário.

```javascript
{
  "name": "Exame Mensal do Curso de Modelagem de dados",
  "type": 1,
  "questions": [
    {
      "description": "Work and Code Vestibulum ac diam sit amet quaming vehicularis elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 3,
      "punctuation": 2,
      "answers": [
        {
          "content": null,
          "graded_after_submit": true,
          "submit_for_revision": false
        }
      ]
    },
    { 
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 2,
      "punctuation": 2,
      "answers": [
        {
          "content": "asdfagadfgsdfgsdghsghs",
          "is_correct": true
        },
        {
          "content": "dgfhfghjhgjfgh",
          "is_correct": true
        },
        {
          "content": "sdfhyjkfgdscvxbngfhdtgsrfaed",
          "is_correct": true
        },
        {
          "content": "dsfghjryetwafsdvfghr",
          "is_correct": true
        }
      ]
    },
    {
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 1,
      "punctuation": 1,
      "answers": [
        {
          "content": "asdfagadfgsdfgsdghsghs",
          "is_correct": false
        },
        {
          "content": "dgfhfghjhgjfgh",
          "is_correct": true
        },
        {
          "content": "sdfhyjkfgdscvxbngfhdtgsrfaed",
          "is_correct": false
        },
        {
          "content": "dsfghjryetwafsdvfghr",
          "is_correct": false
        }
      ]
    },
    { 
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 1,
      "punctuation": 1,
      "answers": [
        {
          "content": "asdfagadfgsdfgsdghsghs",
          "is_correct": false
        },
        {
          "content": "dgfhfghjhgjfgh",
          "is_correct": false
        },
        {
          "content": "sdfhyjkfgdscvxbngfhdtgsrfaed",
          "is_correct": true
        },
        {
          "content": "dsfghjryetwafsdvfghr",
          "is_correct": false
        }
      ]
    }, 
    {
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 4,
      "punctuation": 3,
      "answers": [
        {
          "content": null,
          "graded_after_submit": false,
          "submit_for_revision": true
        }
      ]
    }
  ]
}
```

## Listagem de Questionários

`GET ../api/admin/questionnaires`

Lista todos os questionários disponíveis com os dados de suas respectivas questões e respostas.

## Para visualização de detalhes de um questionário

`GET  ../api/admin/questionnaires/{questionnaire_id}`

Mostra os detalhes de um questionário específico.

## Para a atualização de um questionário

`PUT ../api/admin/questionnaires/{questionnaire_id}`

Atualiza os dados de um questionário específico.

### Exemplo de request para update de um questionário.

```javascript
{
  "name": "Exame Mensal do Curso de Modelagem de dados",
  "type": 1,
  "questions": [
      {
        "id": 178,
        "description": "Work and Code Vestibulum ac diam sit amet quaming vehicularis elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
        "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
        "punctuation": 2,
        "type": 3,
        "answers": [
          {
            "id": 491,
            "content": null,
	        "graded_after_submit": true,
	        "submit_for_revision": false
          }
        ]
      },
      {
        "id": 179,
        "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
        "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
        "punctuation": 2,
        "type": 2,
        "answers": [
          {
            "id": 492,
            "content": "asdfagadfgsdfgsdghsghs",
            "is_correct": true
            
          },
          {
            "id": 493,
            "content": "dgfhfghjhgjfgh",
            "is_correct": true
          },
          {
            "id": 494,
            "content": "asdasdasdasdasdasdasdasd",
            "is_correct": true
          },
          {
            "id": 495,
            "content": "fhgjkfdsghjkfdsfghjkgfd",
            "is_correct": true
          }
        ]
      },
      {
        "id": 180,
        "is_required": false,
        "name": null,
        "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
        "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
        "punctuation": 1,
        "type": 1,
        "answers": [
          {
            "id": 496,
            "content": "dsfghjryetwafsdvfghr",
            "is_correct": false
          },
          {
            "id": 497,
            "content": "dsfghjryetwafsdvfghr",
            "is_correct": true
          },
          {
            "id": 498,
            "content": "dsfghjryetwafsdvfghr",
            "is_correct": false
          },
          {
            "id": 499,
            "content": "dsfghjryetwafsdvfghr",
            "is_correct": false
          }
        ]
      },
      {
        "id": 181,
        "is_required": false,
        "name": null,
        "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
        "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
        "punctuation": 1,
        "type": 1,
        "answers": [
          {
            "id": 500,
            "content": "asdfagadfgsdfgsdghsghs",
            "is_correct": false
          },
          {
            "id": 501,
            "content": "asdfagadfgsdfgsdghsghs",
            "is_correct": false
          },
          {
            "id": 502,
            "content": "asdfagadfgsdfgsdghsghs",
            "is_correct": false
          },
          {
            "id": 503,
            "content": "asdfagadfgsdfgsdghsghs",
            "is_correct": true
          }
        ]
      },
      {
        "id": 182,
        "is_required": false,
        "name": null,
        "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
        "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
        "punctuation": 3,
        "type": 4,
        "answers": [
          {
            "id": 504,
            "content": null,
            "graded_after_submit": false,
            "submit_for_revision": true
          }
        ]
      }
    ]
}
```

## Considerações importantes

- Para todos os endpoints citados acima é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.