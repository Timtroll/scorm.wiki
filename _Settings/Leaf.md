# Setting Right Panel - Редактирование / создание элементов

## Структура данных
```
[
  "id": 2,
  "data":[
    {
      "name": "fullDebugMode",
      "label": "режим обновления",
      "placeholder": "",
      "readOnly": 0,
      "required": 1,
      "mask": "[0..9\\w ]+",
      "type":        "InputNumber",
      "selected": [],
      "value": ""
    }, {
      "name": "fullDebugMode",
      "label": "режим обновления",
      "placeholder": "",
      "readOnly": 0,
      "required": 1,
      "mask": "[0..9\\w ]+",
      "type":        "InputNumber",
      "selected": [],
      "value": ""
    },

    ***
  ]
]

```
| Ключ | Тип | Описание | Значение по умолчанию |
|---|---|---|---|
| id | Number | ID документа | - |
| parent | Number | ID родителя | `1` |
| name | String | Системное наименование поля | - |
| label | String | Расшифровка поля | - |
| placeholder | String | Плейсхолдер для поля | - |
| readOnly | Number | Название | 0 |
| required | Number | Название | 0 |
| mask | String | Маска поля | - |
| type | String | Тип поля | InputText |
| selected | Array | Массив данных для списка | - |
| value | String | Значение поля | - |

## ЗАПРОСЫ

#### Прототип
`*/proto_leaf` - прототип для добавлениястроки (все поля)
* запрос - `{ parent: 22 }`
* ответ - `{}`

#### Список полей
`*/edit` - список полей для фолдера
* запрос - `{ id: 22 }`
* ответ:
```
{
    "data": {
        "folder": 0,
        "id": 10,
        "parent": 1,
        "tabs": [
            {
                "fields": [
                    {
                        "name": "name9"
                    },
                    {
                        "placeholder": "placeholder"
                    },
                    {
                        "readonly": 0
                    },
                    {
                        "required": 0
                    },
                    {
                        "status": 0
                    }
                ],
                "label": "Основное"
            },
            {
                "fields": [
                    {
                        "label": "label9"
                    },
                    {
                        "mask": "mask"
                    },
                    {
                        "selected": []
                    },
                    {
                        "type": "InputSelect"
                    },
                    {
                        "value": "value"
                    }
                ],
                "label": "Дополнительные поля"
            }
        ]
    },
    "status": "ok"
}
```

#### Добавить / Сохраненить
`*/save` - список фолдеров/настроек по id парента (id 0 - корневые фолдеры, folder 0 - список детей)
запрос:
```
{
   'id'          : 2,
   'parent'      : 1,
   'name'        : 'name2',
   'label'       : 'label2',
   'placeholder' : 'placeholder',
   'type'        : 'InputSelect',
   'mask'        : 'mask',
   'value'       : 'value',
   'selected'    : '[]',
   'readonly'    : 0,
   'status'      : 1
}
```
ответ:
```
{
  "status": "ok",
  "id": 22
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Удалить
`*/delete` - удаление фолдера
* запрос - `{ id: 22 }`
* ответ:
```
{
  "status": "ok",
  "id": 22
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```
