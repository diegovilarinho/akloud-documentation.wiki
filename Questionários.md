# Admin

## Listando os Tipos de Questionários e Tipos de Questões

`GET ../api/admin/basics/types/questionnaire`

`GET ../api/admin/basics/types/question`

### Tipos de Questionários

```javascript
{
  "quesionnaire_types" => [
    {
      "id": 1,
      "name": "exam",
    },
    {
      "id": 2,
      "name": "excercise",
    },
    {
      "id": 3,
      "name": "feedback",
    },
    {
      "id": 4,
      "name": "research",
    }
  ]
}
```

### Tipos de Questões

```javascript
{
  "question_types" => [
    {
      "id": 1,
      "name": "assertive",
    },
    {
      "id": 2,
      "name": "multiple choice",
    },
    {
      "id": 3,
      "name": "free text",
    },
    {
      "id": 4,
      "name": "upload",
    }
  ]
}
```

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
      "order": 0,
      "description": "Work and Code Vestibulum ac diam sit amet quaming vehicularis elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 3,
      "punctuation": 3,
      "graded_after_submit": true,
      "answers": [
        {
          "content": null
        }
      ]
    },
    { 
      "order": 1,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 2,
      "punctuation": 2,
      "graded_after_submit": true,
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
      "order": 2,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 1,
      "punctuation": 1,
      "graded_after_submit": true,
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
      "order": 3,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 1,
      "punctuation": 1,
      "graded_after_submit": true,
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
      "order": 4,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 4,
      "punctuation": 3,
      "graded_after_submit": false,
      "answers": [
        {
          "content": null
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

Caso queria excluir uma questão de um determinado formulário, primeiro faça um `DELETE` no endpoint abaixo antes de fazer `PUT` no endpoint de atualização de questionário.

*Endpoint para exclusão de um questão de um questionário específico*

`DELETE ../api/admin/questionnaires/{questionnaire_id}/questions/{question_id}`

*Endpoint para atualização de dados de um questionário específico*

`PUT  ../api/admin/questionnaires/{questionnaire_id}`

### Exemplo de request para update de um questionário.

```javascript
{
  "name": "Exame Mensal do Curso de Modelagem de dados",
  "type": 1,
  "questions": [
    {
      "id": 6,
      "order": 0,
      "description": "Work and Code Vestibulum ac diam sit amet quaming vehicularis elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 3,
      "punctuation": 3,
      "graded_after_submit": true,
      "answers": [
        {
          "content": null
        }
      ]
    },
    { 
    "id": 7,
    "order": 1,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 2,
      "punctuation": 2,
      "graded_after_submit": true,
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
      "id": 9,
      "order": 2,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 1,
      "punctuation": 1,
      "graded_after_submit": true,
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
      "id": 10,
      "order": 3,
      "description": "Vestibulum ac diam sit amet quam vehicula elementum sed sit amet dui. Cras ultricies ligula sed magna dictum porta. Vivamus suscipit tortor eget felis porttitor volutpat. Curabitur non nulla sit amet nisl tempus convallis quis ac lectus. Mauris blandit aliquet elit, eget tincidunt nibh pulvinar a. Sed porttitor lectus nibh. Curabitur aliquet quam id dui posuere blandit. Curabitur arcu erat, accumsan id imperdiet et, porttitor at sem. Pellentesque in ipsum id orci porta dapibus. Proin eget tortor risus.",
      "tip": "asdasdasdasdasdasdasdasdasdadfsdgfhyretwrfasdvcbnmh,kyturewf",
      "type": 4,
      "punctuation": 3,
      "graded_after_submit": false,
      "answers": [
        {
          "content": null
        }
      ]
    }
  ]
}
```

## Considerações importantes

- Para todos os endpoints citados acima é obrigatório que o usuário esteja devidamente logado no painel admin, ou seja, o mesmo deverá apresentar no `HEADER` das requisições um `token de acesso` e um `akloud_account_id` válidos.