# ЗАПРОСЫ

#### Method POST `/routes/save` - Сохранить информацию о роуте

??? Требует доработки

##### запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | text | Id группы | До 9 цифр, обязательное поле |
| list | text | Вывод списка | 0 или 1, обязательное поле |
| add | text | Добавление элемента | 0 или 1, обязательное поле |
| edit | text | Редактирование | 0 или 1, обязательное поле |
| delete | text | Удаление | 0 или 1, обязательное поле |
| status | text | Активность роута | 0 или 1, обязательное поле |

##### ответ:

```json
{
  "id": "123",
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/routes/toggle` - Поменять права на доступ к роуту (add/edit/delete/list/status)

##### запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | text | Id роута | До 9 цифр, обязательно |
| fieldname | Название поля | обязательно |add/edit/delete/list/status|
| value | text | Активность роута | 0 или 1, обязательное поле |

##### ответ:

```json
{
  "id": "123",
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/routes/edit` - Получение данных о роуте

##### запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | text | Id роута | До 9 цифр, обязательно |

##### ответ:

```json
{
    "data"  : {
        "id"    : 1,
        "parent": 1,
        "label" : "label",
        "name"  : "name",
        "list"  : 0,
        "add"   : 0,
        "edit"  : 0,
        "delete": 0,
        "status": 1
    }
    "status': "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/routes` - Вывод списка роутов в виде объекта
| Поле | Тип | Описание | Значение |
|---|---|---|---|
| parent | text | Id группы родителя | До 9 цифр, обязательно |

##### ответ:

```json
{
    "list": {
        "body": [
            {
                "add": 0,
                "delete": 0,
                "edit": 0,
                "id": "1",
                "label": "/agreement/approve",
                "list": 0,
                "name": "approve",
                "parent": 1,
                "status": 0
            },
            {
                "add": 0,
                "delete": 0,
                "edit": 0,
                "id": "2",
                "label": "/settings/get_leafs",
                "list": 0,
                "name": "get_leafs",
                "parent": 1,
                "status": 1
            }
        ],
        "settings": {
            "editable": 0,
            "massEdit": 0,
            "page": {
                "current_page": 1,
                "per_page": 100,
                "total": 56
            },
            "removable": 0,
            "sort": {
                "name": "name",
                "order": "asc"
            }
        }
    },
    "status": "ok"
}
```