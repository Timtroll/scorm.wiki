## inputComponents типы полей, которые используются в системе

Типы данных, для отображения на frontend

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


# NavTree - Навигационное Дерево
JSON дерева - [NavTree.json](https://github.com/Timtroll/scorm/blob/master/lib/Freee/Mock/navTree.json)

## Структура данных
```
[{
  "folder": 1,
  "id": 3,
  "keywords": "режим обновления список",
  "label": "Scorm",
  "opened": 1,
  "children": [
    {
      "folder": 0,
      "id": 301,
      "keywords": "режим обновления список доступных редакторов",
      "label": "Лекции",
      "opened": 0,
      "children": [],
      "table": {}
    }, {
      "folder": 0,
      "id": 102,
      "keywords": "",
      "label": "Настройки",
      "opened": 1,
      "children": [],
      "table": {
        "settings": { *** },
        "header": [ *** ],
        "body": [ *** ]
      }
    },
  ]}, {
    "component": "Settings",
    "folder": 1,
    "id": 3,
    "keywords": "",
    "label": "Scorm",
    "opened": 0,
    "children": [
      {
        "component": "",
        "folder": 0,
        "id": 301,
        "keywords": "а",
        "label": "Лекции",
        "opened": 0,
        "children": []
      }
    ]
  }
  ***
]
```
| Ключ | Тип | Описание | Значение по умолчанию |
|---|---|---|---|
| id | Number | ID документа | - |
| folder | Boolean | 1 - Имеет дочерние элеиенты, 0 - нет | `1` |
| keywords | String | Ключевые слова | - |
| label | String | Название | - |
| opened | Boolean | Активный (открытый) элемент дерева. Все родители также должны иметь `"opened": 1` | `0` |
| children | Array | Массив дочерних элементов c аналогичной структурой | `[]` |
| table | Object | Таблица активного элемента смотри - [json](Table.json) и [Описание](Table.md) | `{}` |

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


# Table

JSON таблицы - [Table.json](https://github.com/Timtroll/scorm/blob/master/lib/Freee/Mock/Table.json)
## Структура данных
```
{
  "settings": {},
  "header":   [],
  "body":     []
}
```
| Ключ | Тип | Описание |
|---|---|---|
| settings | Object | Настройки таблицы |
| header | Array | Шапка таблицы |
| body | Array | Содержимое таблицы |

## SETTINGS - Настройки таблицы
```
"settings": {
  "readOnly":  1,
  "parent":    101,
  "variableType":  0,
  "sort":      {
    "name":  "id",
    "order": "asc"
  },
  "page":      {
    "current_page": 2,
    "per_page":     15,
    "total":        50
  }
},
```

| Ключ | Тип | Описание | Значение по умолчанию |
|---|---|---|---|
| readOnly | Number | Таблица доступна для редактирования | 1 |
| parent | Number | ID Родителя | - |
| variableType | Number/String | Название ключа поля, в котором, можно менять тип поля | 0 |
| sort | Object | Настройки сортировки | - |
| sort.name | String | Имя поля для сортировки | id |
| sort.order | String | Направление сортировки `asc`, `desc` | asc |
| page | Object | Настройки пагинации | - |
| page.current_page | Number | Текущая страница | - |
| page.per_page | Number | Количество элементов на странице | - |
| page.total | Number | Всего элементов | - |

## HEADER - Шапка таблицы
### вариант - 1
```
"header":   [
  {
    "key":         "name",
    "label":       "Название",
    "show":        1,
    "inline":      0
  },{
    "key":         "label",
    "label":       "Расшифровка",
    "show":        1,
    "inline":      0
  },{
    "key":         "mask",
    "label":       "Маска",
    "show":        0,
    "inline":      0
  },{
    "key":         "value",
    "label":       "Значение",
    "show":        1,
    "inline":      0
  }
  ***
},
```
| Ключ | Тип | Описание | Значение по умолчанию |
|---|---|---|---|
| key | String | Ключ поля | - |
| label | String | Расшифровка поля | - |
| readOnly | Number | Разрешено редактирование полей колонки | 1 |
| required | Number | Поля колонки обязательны для заполнения | 0 |
| show | Number | Показать колонку в таблице | 1 |
| inline | Number | Разрешено инлайн редактирование колонки (только InputBoolean) | 0 |

## BODY - Контент таблицы
```
"body":     [
  {
    "id":         1011,
    "name":        "fullDebugMode",
    "label":       "Число",
    "mask":        "[0..9\\w ]+",
    "value":       "",
  },{
    "id":         1011,
    "name":        "fullDebugMode",
    "label":       "Число",
    "mask":        "[0..9\\w ]+",
    "value":       "",
  }
]
```

| Ключ | Тип | Описание | Значение по умолчанию |
|---|---|---|---|
| id | Number | ID строки | - |
| data | Array | Список ячеек строки | - |
| data.name | String | Ключ поля | - |
| data.label | String | Название поля  | - |
| data.placeholder | String | Текст в placeholder поля  | - |
| data.mask | RegExp | RegExp для поля | - |
| data.value | -- | Значение поля | - |
| data.type | String | Тип поля учитывается если `header.variable = 1` | InputText |
| data.selected | Array | Список значений для поля (только InputSelect). Имеет больший приоритет, чем `header.selected` | - |



## ЗАПРОСЫ

#### Method POST `/settings/get_tree` - получить дерево без листьев (только фолдеры)

* ответ:

```
{
"status" : "ok",
"list" : [
    {
     "component": "Settings",
     "folder": 1,
     "id": 3,
     "keywords": "режим обновления доступных редакторов",
     "label": "Scorm",
     "opened": 0,
     "children": [
       {
         "component": "",
         "folder": 0,
         "id": 301,
         "keywords": "режим обновления доступных редакторов",
         "label": "Лекции",
         "opened": 0,
         "children": []
       }
     ]
   }
 ]
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/get_folder` - получить данные фолдера

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | text | ID фолдера | Только цифры > 0 |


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

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/add_folder` - создание группы настроек

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| parent | int4 | ID родителя (фолдера) | Только цифры >= 0 |
| name | varchar | Название поля | Только латинские буквы и цифры |
| label | varchar | Описание поля для отображения | Буквы, цифры, знаки препинания и т.п. |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 ( по умолчанию ) или 0 |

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
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 ( по умолчанию ) или 0 |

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

#### Method POST `/settings/proto_folder` - прототип фолдера настроек


#### Method POST `/settings/add` - добавление настройки

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| parent | int4 | ID родителя (фолдера) | Только цифры > 0 |
| placeholder | text | Текст-подсказка | Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| type | varchar | Тип поля согласно inputComponents | Только латинские буквы ( по умолчанию пустая строка ) |
| mask | varchar | Маска прав доступа | Битовая маска > 0 ( по умолчанию пустая строка ) |
| value | varchar | Значение поля или массив массивов для InputDoubleList| Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| selected | varchar | Массив значений для InputSelect  | Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| required | int4 | Признак - обязательность поля | 1 или 0 ( по умолчанию ) |
| readonly | int4 | Признак - только для чтения (для фронтэнда) | 1 или 0 ( по умолчанию ) |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 ( по умолчанию ) или 0 |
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

#### Method POST `/settings/proto_leaf` - прототип настройки

#### Method POST `/settings/edit` - получение данных о настройке

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки или фолдера | Только цифры > 0 |

* ответ:
```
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
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/save` - сохранение настройки

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки | Только цифры > 0 |
| parent | int4 | ID родителя (фолдера) | Только цифры > 0 |
| placeholder | text | Текст-подсказка | Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| type | varchar | Тип поля согласно inputComponents | Только латинские буквы ( по умолчанию пустая строка ) |
| mask | varchar | Маска прав доступа | Битовая маска > 0 ( по умолчанию пустая строка ) |
| value | varchar | Значение поля или массив массивов для InputDoubleList| Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| selected | varchar | Массив значений для InputSelect  | Буквы, цифры, знаки препинания и т.п. ( по умолчанию пустая строка ) |
| required | int4 | Признак - обязательность поля | 1 или 0 ( по умолчанию ) |
| readonly | int4 | Признак - только для чтения (для фронтэнда) | 1 или 0 ( по умолчанию ) |
| status | int4 | Статус поля (1 - включено, 0 - выключено) | 1 ( по умолчанию ) или 0 |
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

#### Method POST `/settings/get_leafs` - выбираем листья ветки дерева

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID фолдера | Только цифры > 0 |

* ответ:
```
{
"list": {
  "settings": {
    "readonly": 1,
    "parent": 10,
    "variableType": 0,
    "massEdit": 1,
    "sort": {
      "name": "id",
      "order": "asc"
    },
    "page": {
      "current_page": 1,
      "per_page": 10,
      "total": 12
    }
  },
  "header": [
    {
      "key": "number",
      "label": "Число",
      "readonly": 0,
      "required": 1,
      "show": 1,
      "inline": 0
    }
  ],
  "body": [
    {
      "id": 103,
      "data": [
          {
           "name": "list",
           "label": "Массив значений",
           "placeholder": "list",
           "mask": "",
           "type": "InputDoubleList",
           "typeVariable" : 1,
           "value": [["1", "Пн"], ["2", "Вт"], ["3", "Ср"]],
           "selected": []
         }
       ]
     }
   ]
 },
"status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/settings/toggle` - включение/отключение поля в строке настройки

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки или фолдера | Только цифры > 0 |
| fieldname | varchar | Название поля | required или readonly или status |
| value | int4 | Новое значение поля | 1 или 0 |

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

#### Method POST `/settings/delete` - удаление настройки или фолдера

* запрос:

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID настройки или фолдера | Только цифры > 0 |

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





#### Прототип фолдера
`*/proto_folder` - прототип для добавления строки (все поля)
* запрос - `{ parent: 22 }`
* ответ - `{}`

#### Список полей
`*/edit_tab` - список полей для фолдера
* запрос - `{ id: 22 }`
* ответ - `{}`

#### Список фолдеров
`*/get_list` - список фолдеров/настроек по id парента (id 0 - корневые фолдеры, folder 0 - список детей)
* запрос - `{ id: 22 }`
* ответ - `{}`


#### Добавить / Сохраненить
`*/save_tab` - добавление/сохранение фолдера

* запрос - `{ id: 22 }`
* ответ - `{status: ok/fail, message:"причина ошибки"}`

#### Удалить
`*/delete_tab` - удаление фолдера
* запрос - `{ id: 22 }`
* ответ - `{status: ok/fail, message:"причина ошибки"}`

#### Прототип листа
*/proto_leaf - прототип для добавлениястроки (все поля)

    запрос - { parent: 22 }
    ответ - {}


1. `*/*_get` - Получить таблицу
запрос
`{ id: 99, parent: 22 }`

ответ (описание выше)

2. `*/*_get_proto` - Получить прототип строки
`{ parent: 22 }`

ответ
```
{
  "name":        "fullDebugMode",
  "label":       "Число",
  "placeholder": "Number",
  "mask":        "[0..9\\w ]+",
  "type":        "InputNumber",
  "value":       "",
  "selected":    []
}
```

3. `*/*_add` - Добавить строку таблицы
запрос:
```{
  "parent":       22,
  "name":        "fullDebugMode",
  "label":       "Число",
  "placeholder": "Number",
  "mask":        "[0..9\\w ]+",
  "type":        "InputNumber",
  "value":       "",
  "selected":    []
}
```
ответ
```{status: ok/fail, message:"причина ошибки"}```

4. `*/*_save` - Сохранить строку таблицы
запрос:
```{
  "id":          999,
  "parent":       22,
  "name":        "fullDebugMode",
  "label":       "Число",
  "placeholder": "Number",
  "mask":        "[0..9\\w ]+",
  "type":        "InputNumber",
  "value":       "",
  "selected":    []
}
```
ответ
```{status: ok/fail, message:"причина ошибки"}```


5. `*/*_save_mass` - Сохранить значение поля у нескольких строк таблицы
запрос:
```
[
  {
    "id":          999,
    "parent":       22,
    "name":        "fullDebugMode" - поле, которое изменено (может быть несколько полей)
  },
  {
    "id":          888,
    "parent":       22,
    "name":        "fullDebugMode" - поле, которое изменено (может быть несколько полей)
  }
]
```
ответ
```{status: ok/fail, message:"причина ошибки"}```

6. `*/*_delete` - Удалить строку таблицы
запрос:
```{
  "id":          999,
  "parent":       22
}
```
ответ
```{status: ok/fail, message:"причина ошибки"}```




