## inputComponents типы полей, которые используются в системе

1. Типы данных, для отображения на frontend

| Тип | Описание |
|---|---|
| InputText | Текстовое поле |
| InputNumber | Число |
| inputDateTime | Дата и время |
| InputTextarea | Текстовая область |
| InputCKEditor | Текстовый редактор - CKEditor |
| InputBoolean | Чекбокс |
| InputRadio | Радио кнопки |
| InputSelect | Выпадающий список |
| InputDoubleList | Массив значений |
| InputCode | Редактор кода |

## ЗАПРОСЫ

#### Method POST `/settings/get_tree` - получить дерево без листьев (только фолдеры)

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки | Только цифры > 0 |
| parent | int4 | ID родителя (фолдера) | Только цифры > 0 |
| placeholder | text | Текст-подсказка  (не касается фолдеров) | Буквы, цифры, знаки препинания и т.п.  |
| type | varchar | Тип поля согласно inputComponents (не касается фолдеров) | Только латинские буквы |
| mask | varchar | Маска прав доступа | Битовая маска > 0 |
| value | varchar | Значение поля или массив массивов для InputDoubleList| Буквы, цифры, знаки препинания и т.п. |
| selected | varchar | Массив значений для InputSelect  | Буквы, цифры, знаки препинания и т.п. |
| required | int4 | Признак - обязательность поля (не касается фолдеров) | 1 или 0 |
| readonly | int4 | Признак - только для чтения (для фронтэнда) | 1 или 0 |
| folder | int4 | Признак фолдера (1 - фолдер, 0 - листочек) | 1 или 0 |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 или 0 |
| name | varchar | Название поля | Только латинские буквы и цифры |
| label | varchar | Описание поля для отображения | Буквы, цифры, знаки препинания и т.п. |

Стоит изменить логику заполнения массива и масива смассивов!!!

* ответ:

```
{
  "status" : "ok",
  "list" : [
  {
    "component": "Settings",
    "folder": 1,
    "id": 1,
    "keywords": "режим обновления список доступных редакторов",
    "label": "CMS",
    "opened": 0,
    "children": [
      {
        "component": "",
        "folder": 0,
        "id": 101,
        "keywords": "режим обновления список доступных редакторов",
        "label": "Ядро",
        "opened": 0,
        "children": []
      },
      {
        "component": "",
        "folder": 0,
        "id": 102,
        "keywords": "",
        "label": "Настройки",
        "opened": 1,
        "children": [],
        "table": {
          "settings": {},
          "header": [],
          "body": []
        }
      },
      {
        "component": "",
        "folder": 0,
        "id": 103,
        "keywords": "",
        "label": "Страницы сайта",
        "opened": 0,
        "children": []
      }
    ]
  },
  {
    "component": "Settings",
    "folder": 1,
    "id": 3,
    "keywords": "режим обновления список доступных редакторов",
    "label": "Scorm",
    "opened": 0,
    "children": [
      {
        "component": "",
        "folder": 0,
        "id": 301,
        "keywords": "режим обновления список доступных редакторов",
        "label": "Лекции",
        "opened": 0,
        "children": []
      }
    ]
  }
]};
```

#### Method POST `/settings/get_folder` - получить данные фолдера

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | text | ID фолдера | Только цифры > 0, обязательное поле |


* ответ:

```
{
    "data": {
        "folder": 1,
        "id": 1,
        "label": "Ядро",
        "mask": "",
        "name": "core",
        "parent": 0,
        "placeholder": "",
        "readonly": 0,
        "required": 0,
        "selected": "",
        "status": 1,
        "type": "",
        "value": ""
    },
    "status": "ok"
}
```

#### Method POST `/settings/add_folder` - создание группы настроек

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| parent | int4 | ID родителя (фолдера) | Только цифры >= 0 |
| name | varchar | Название поля | Только латинские буквы и цифры |
| label | varchar | Описание поля для отображения | Буквы, цифры, знаки препинания и т.п. |

* ответ:

```
{
    "id": 1,
    "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/save_folder` - сохранить группу настроек

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки | Только цифры > 0 |
| parent | int4 | ID родителя (фолдера) | Только цифры >= 0 |
| name | varchar | Название поля | Только латинские буквы и цифры |
| label | varchar | Описание поля для отображения | Буквы, цифры, знаки препинания и т.п. |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 или 0 |

* ответ:

```
{
    "id": 1,
    "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/get_leafs` - выбираем листья ветки дерева

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID фолдера | Только цифры > 0 |

* ответ:
```
{
    "list": {
        "body": [
            {
                "folder": 0,
                "id": 2,
                "label": "label2",
                "mask": "mask",
                "name": "name2",
                "parent": 1,
                "placeholder": "placeholder",
                "readonly": 0,
                "required": 0,
                "selected": "[]",
                "status": 1,
                "type": "InputCKEditor",
                "value": "value"
            },
            {
                "folder": 0,
                "id": 3,
                "label": "label3",
                "mask": "mask",
                "name": "name3",
                "parent": 1,
                "placeholder": "",
                "readonly": 0,
                "required": 0,
                "selected": "[]",
                "status": 1,
                "type": "InputText",
                "value": "value"
            }
        ],
        "settings": {
            "editable": 1,
            "massEdit": 0,
            "page": {
                "current_page": 1,
                "per_page": 100,
                "total": 9
            },
            "removable": 1,
            "sort": {
                "name": "id",
                "order": "asc"
            }
        }
    },
    "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/add` - добавление настройки

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| parent | int4 | ID родителя (фолдера) | Только цифры > 0 |
| placeholder | text | Текст-подсказка  (не касается фолдеров) | Буквы, цифры, знаки препинания и т.п.  |
| type | varchar | Тип поля согласно inputComponents (не касается фолдеров) | Только латинские буквы |
| mask | varchar | Маска прав доступа | Битовая маска > 0 |
| value | varchar | Значение поля или массив массивов для InputDoubleList| Буквы, цифры, знаки препинания и т.п. |
| selected | varchar | Массив значений для InputSelect  | Буквы, цифры, знаки препинания и т.п. |
| required | int4 | Признак - обязательность поля (не касается фолдеров) | 1 или 0 |
| readonly | int4 | Признак - только для чтения (для фронтэнда) | 1 или 0 |
| folder | int4 | Признак фолдера (1 - фолдер, 0 - листочек) | 1 или 0 |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 или 0 |
| name | varchar | Название поля | Только латинские буквы и цифры |
| label | varchar | Описание поля для отображения | Буквы, цифры, знаки препинания и т.п. |

* ответ:
```
{
  "status": "ok",
  "id": "22"
}
{
  "status": "fail",
  "message": "причина ошибки"
}
```

