# ЗАПРОСЫ

#### Method POST `/auth/login` - вход в систему

**запрос:**

| Поле     | Тип  | Описание            | Значение                                                 |
| -------- | ---- | ------------------- | -------------------------------------------------------- |
| login    | text | e-mail пользователя | е-mail который не содержит кириллицы                     |
| password | text | пароль              | Букы и цифры, знак подчеркивания и некоторые спецчимволы |

**ответ:**

```javascript
{
    "data":{
	"token":"82b023eadac2c025f136053079a74580c6ff0127703b19984b39a1aa022b6fe6",
        "profile": {
      		"id": 1,
      		"login": "admin",
      		"permission": 0,
    	}
   },
    "status":"ok"
}
или
{
  "status": "fail",
  "message":"причина ошибки"
}
```



#### Method POST `/auth/config` - получение конфигурации

**ответ:**

```
{
    "config": {
        "wssWebRTC"   = "https://scorm-rtc-multi-server.herokuapp.com:443/",
        "wssEvent"    = "wss://freee.su/api/channel",
        "stunServer"  = "stun:stun.freee.su:5349",
        "turnServer"  = {
            "urls":       "turn:turn.freee.su:5349",
            "credential": "12345",
            "username":   "brucewayne"
        }
    },
    "profile": {
        "id": 34,
        "surname": "Шестаков",
        "name": "Сергей",
        "patronymic": "Петрович",
        "place": "Москва",
        "country": "RU",
        "timezone": 3,
        "birthday": ,
        "status": 1,
        "avatar": "https://freee.su/images/ava.jpg",
        "email": "email@yu.ru",
        "phone": 79338765643,
        "role": "student",
        "groups": [3,4]
    }
}
```



#### Method POST `/auth/logout` - выход из системы

Поля не передаются, зато удаляется кука sessions

#### 