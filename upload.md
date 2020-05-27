## ЗАПРОСЫ

1. `/upload/` - Загрузить файл, добавить запись в таблицу

запрос:
```
| Поле | Тип | Описание | Значение |
|---|---|---|---|
| Choose File | File | Загружаемый файл | Файл |
| Description | String | Описание загружаемого файла | До 256 букв и цифр |
```
ответ:
```
{
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

2. `/upload/search/` - Получить запись о файле по id или по имени файла ( приоритет id), хотя бы одно из полей обязательно

запрос:
```
| Поле | Тип | Описание | Значение |
|---|---|---|---|
| Id | Number | Id загруженного файла | До 9 цифр |
| Filename | String | Имя загруженного файла | 48 букв и цифр, можно добавить расширение |
```
ответ:
```
{
  "data":
  {
    "description":      "some description about file ?1!",
    "extension":        "svg",
    "filename":         "bMLryezYQWaEi2z22X4mwC8Gma1L0k7flVWCsMCrYAyzwgAa",
    "flags":            0,
    "id":               22,
    "mime":             "",
    "order":            0,
    "path":             "local",
    "size":             973,
    "title":            "eye-slash-solid.svg",
    "type":             ""
  },
  "status":"ok"
}


{
  "status": "fail",
  "message":"причина ошибки"
}
```

3. `/upload/delete/` - Удалить файл и запись о нём

запрос:
```
| Поле | Тип | Описание | Значение |
|---|---|---|---|
| Id | Number | Id загруженного файла | До 9 цифр, обязательно |
```
ответ:
```
{
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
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