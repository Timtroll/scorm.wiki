# inputComponents типы полей, которые используются в системе

## Структура данных
```
[
    {
      value: 'InputText',
      label: 'Текстовое поле'
    }, {
      value: 'InputNumber',
      label: 'Число'
    }, {
      value: 'inputDateTime',
      label: 'Дата и время'
    }, {
      value: 'InputTextarea',
      label: 'Текстовая область'
    }, {
      value: 'InputCKEditor',
      label: 'Текстовый редактор - CKEditor'
    }, {
      value: 'InputBoolean',
      label: 'Чекбокс'
    }, {
      value: 'InputRadio',
      label: 'Радио кнопки'
    }, {
      value: 'InputSelect',
      label: 'Выпадающий список'
    }, {
      value: 'InputDoubleList',
      label: 'Массив значений'
    }, {
      value: 'InputCode',
      label: 'Редактор кода'
    }
]
```
| Тип | Описание | Значение по умолчанию |
|---|---|---|
| Number | ID документа | - |

## ЗАПРОСЫ

#### Список полей
`/settings/inputs - типы полей, которые используются в системе` - типы полей, которые используются в системе
* запрос - ``
* ответ - `[{value: 'InputCode', label: 'Редактор кода'},...]`

