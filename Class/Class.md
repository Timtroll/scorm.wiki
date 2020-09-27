# Урок

#### Method POST `/lesson_users/lesson_users` - Список учителя и учеников класса

**запрос:**

| Поле | Тип | Описание | Значение |
|---|---|---|---|
| uid | UID | ID урока | UID |

**ответ:**

```json
{
   "list": [
   		//// УЧИТЕЛЬ ////
   		{
        "id": 34,
        "surname": "Шестаков",
        "name": "Сергей",
        "patronymic": "Петрович",
        "place": "Москва",
        "timezone": 3,
        "status": 1,
        "avatar": 1556,
        "email": "email@yu.ru",
        "phone": 79338765643,
        "groups": [3,1], 
        "role": "teacher"
      },
      
      //// УЧЕНИКИ ////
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

