#### Method POST `/settings/proto_folder` - прототип фолдера настроек

* запрос - `{ parent: 22 }`
* ответ - `{}`


#### Method POST `/settings/proto_leaf` - прототип настройки

    запрос - { parent: 22 }
    ответ - {}


`*/*_get_proto` - Получить прототип строки
`{ parent: 22 }`

##### ответ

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