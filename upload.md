## ЗАПРОСЫ

1. `/upload/` - Загрузить файл, добавить запись в таблицу
запрос:
```{
  "description": "some description about file ?1!",
  "upload":     {
                      "filename":     "filename.extension",
                      "asset":        {
                                              "content":     "file"
                                      }
                }
}
```
ответ
```{status: ok/fail, message:"причина ошибки"}```

2. `/upload/search/` - Получить запись о файле по id или по имени файла ( приоритет id)

`{ id: 22 }`

`{ filename: "name" }`

`{
      { id: 22 }
      { filename: "name" }
}`

ответ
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


{status: fail, message:"причина ошибки"}
```

3. `/upload/search/` - Удалить файл и запись о нём
запрос:
```
{
  "id":          22,
}
```
ответ
```{status: ok/fail, message:"причина ошибки"}```