[TOC]

# Протокол сообщений между интерфейсами Webrtc (учитель-ученик)


#### /messages/
```javascript
[
    {
        type     => 'command/info',
        to       => [ <user-id>/<class-id>/ ],
        to_all   => 1/0,
        mes_uid  => 123,
        priority => 1,
        content  => '123',
        action   => 'save',
        parameters   => {
           url => '',
        },
        pub_time => '2020-04-04 12:00:00'/'' 
    }
]
```

#### WebSocket lesson command:
показ экрана
```javascript
{
    hires   => on,
    audio   => on,
    content => 'video'/'canvas'/'screen'
}

{
    hires   => off,
    audio   => off,
    content => 'video'
}
````
---------------------
#### оценка юзера
/set_ball
```javascript
{
    to     => <user-id>,
    ball   => 1..5,
    lesson => <lesson-id>
}
```
после - шлем юзеру
```javascript
{
    to     => <user-id>,
    ball   => 1..5,
}
```
---------------------
#### опрос
```javascript
1. учитель (начало опроса)
    WS
    { 
        to => <class_id>,
        command => 'start_interview',
        interview_id => <interview_id>
    }
```
#####  ученик (начало опроса)
       на сервер /interview/get

```javascript
    { 
        id => <interview_id>
    }
```
#####  ученик (середина опроса)
    на сервер /interview/answer
```javascript
    { 
        interview_id => <interview_id>,
        answer       => 'мой ответ',
        user_id      => <user_id>
    }
```

#####  учитель (конец опроса)
    WS
```javascript
    { 
        to => <class_id>,
        command => 'stop_interview',
        interview_id => <interview_id>
    }
```
#####  ученик (конец опроса) автоматом
    на сервер /interview/answer
```javascript
    { 
        interview_id => <interview_id>,
        answer       => 'мой ответ',
        user_id      => <user_id>
    }
```

#####  учитель (публикация опроса)
    WS
```javascript
    { 
        to => <class_id>,
        command => 'public_interview',
        interview_id => <interview_id>
    }
```
#####  ученик (конец опроса) автоматом
    на сервер /interview/result
```javascript
    { 
        interview_id => <interview_id>,
        result => [
            {
                answer       => 'мой ответ',
                user_id      => <user_id>
            },
            {
                answer       => 'мой ответ',
                user_id      => <user_id>
            }
        ]
    }
```

#####  учитель (коррекция оценки)
    на сервер /interview/edit
```javascript    { 
        interview_id => <interview_id>,
        to           => <user-id>,
        ball         => 1/0,
        lesson       => <lesson-id>
    }
```