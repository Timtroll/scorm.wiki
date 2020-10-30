[TOC]
# /class - слушатели (класс)



#### Method POST `/class/flows` - Учебные потоки (группы одного уровня (года) обучения)

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| id | int4 | ID класса | только цифры |

**ответ:**

```json
{
   "list": [
      {
        "id": 35,
        "surname": "Шестаков",
        "name": "Сергей",
        "patronymic": "Петрович",
        "place": "Москва",
        "timezone": 3,
        "status": 1,
        "avatar": 1556,
        "email": "email@yu.ru",
        "phone": 79338765643,
        "groups": [4], 
        "role": "student"
      },
      ***
  ],
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/class/users - Список учеников класса

**запрос:**

| Поле | Тип  | Описание  | Значение     |
| ---- | ---- | --------- | ------------ |
| id   | int4 | ID класса | только цифры |

**ответ:**

```json
{
   "list": [
      {
        "id": 35,
        "surname": "Шестаков",
        "name": "Сергей",
        "patronymic": "Петрович",
        "place": "Москва",
        "timezone": 3,
        "status": 1,
        "avatar": 1556,
        "email": "email@yu.ru",
        "phone": 79338765643,
        "groups": [4], 
        "role": "student"
      },
      ***
  ],
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

#### Method POST `/class/users - Список учеников класса

**запрос:**

| Поле | Тип  | Описание  | Значение     |
| ---- | ---- | --------- | ------------ |
| id   | int4 | ID класса | только цифры |

**ответ:**

```json
{
   "list": [
      {
        "id": 35,
        "surname": "Шестаков",
        "name": "Сергей",
        "patronymic": "Петрович",
        "place": "Москва",
        "timezone": 3,
        "status": 1,
        "avatar": 1556,
        "email": "email@yu.ru",
        "phone": 79338765643,
        "groups": [4], 
        "role": "student"
      },
      ***
  ],
  "status": "ok"
}

{
  "status": "fail",
  "message":"причина ошибки"
}
```

