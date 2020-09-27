[TOC]
# Установка и настройка STUN/TURN сервера на Ubuntu 18.04

Видеоконференции на основе WebRTC требуют специального сервер, который отвечает за ретрансляцию трафика между одноранговыми узлами, -  TURN сервер (Traversal Using Relay NAT) который реализует протокол для ретрансляции сетевого трафика.

## Требования

- Ubuntu (желательно18.04).
- Публичный IP сервера (например 209.126.124.122).
- Доступ к DNS записям, так как вам нужно будет создать 2 поддомена (в нашем случае домен будет freee.su).
- SSL-сертификаты для поддоменов (желательно сертификат с подстановочным знаком, например `*.freee.su`). Без безопасного протокола реализация вашего сервера не будет завершена, и после его использования в ваших проектах WebRTC с HTTPS он не будет работать, так что получите бесплатный сертификат LetsEncrypt.

## Установка coturn

Для реализации собственного сервера STUN/TURN можно использовать Coturn - это бесплатная реализация с открытым исходным кодом сервера для VoIP и WebRTC (rfc5766-turn-server https://code.google.com/p/rfc5766-turn-server/). Coturn использует rfc5766-turn-server в качестве стартового и добавляет к нему новые расширенные функции.

Обязательно обновите репозиторий apt-get до последней версии:

```bash
sudo apt-get -y update
```

Далее устанавливаем сервер:

```bash
sudo apt-get install coturn
```

Перед тем, как редактировать настройки, остановите Coturn:

```batch
systemctl stop coturn
```

Дополнительную информацию ы найдете [в официальной репе Github](https://github.com/coturn/coturn).

## Enable coturn

После установки вам нужно включить сервер TURN в конфигурационном файле coturn. Для этого раскомментируйте свойство `TURNSERVER_ENABLED` в файле `/etc/default/coturn`. Например так:

```batch
nano /etc/default/coturn
```

свойство должно выглядеть так:

```ini
TURNSERVER_ENABLED=1
```

Не забудьте сохранить изменения.

## Делаем бэкап настроек и создаем ноый конфиг файл

Теперь, когда сервер включен, вам нужно изменить файл конфигурации в соответствии с вашими потребностями. Обязательно сделайте резервную копию исходного файла конфигурации, в котором перечислены все возможные варианты. Для этого используйте следующую команду :

```bash
# Move the original turnserver configuration file to a backup in the same directory
mv /etc/turnserver.conf /etc/turnserver.conf.original
```

Теперь можно перейти к созданию файла конфигурации в том же каталоге:

```bash
nano /etc/turnserver.conf
```

Вставьте в него такое содержимое:

```ini
# /etc/turnserver.conf

# STUN server port is 3478 for UDP and TCP, and 5349 for TLS.
# Allow connection on the UDP port 3478
listening-port=3478
# and 5349 for TLS (secure)
tls-listening-port=5349

# Require authentication
fingerprint
lt-cred-mech

# We will use the longterm authentication mechanism, but if
# you want to use the auth-secret mechanism, comment lt-cred-mech and 
# uncomment use-auth-secret
# Check: https://github.com/coturn/coturn/issues/180#issuecomment-364363272
#The static auth secret needs to be changed, in this tutorial
# we'll generate a token using OpenSSL
# use-auth-secret
# static-auth-secret=replace-this-secret
# ----
# If you decide to use use-auth-secret, After saving the changes, change the auth-secret using the following command:
# sed -i "s/replace-this-secret/$(openssl rand -hex 32)/" /etc/turnserver.conf
# This will replace the replace-this-secret text on the file with the generated token using openssl. 

# Specify the server name and the realm that will be used
# if is your first time configuring, just use the domain as name
server-name=freee.su
realm=freee.su

# Important: 
# Create a test user if you want
# You can remove this user after testing
user=guest:somepassword

total-quota=100
stale-nonce=600

# Path to the SSL certificate and private key. In this example we will use
# the letsencrypt generated certificate files.
cert=/usr/local/psa/var/modules/letsencrypt/etc/live/freee.su/cert.pem
pkey=/usr/local/psa/var/modules/letsencrypt/etc/live/freee.su/privkey.pem

# Specify the allowed OpenSSL cipher list for TLS/DTLS connections
cipher-list="ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384"

# Specify the process user and group
proc-user=turnserver
proc-group=turnserver
```



Эта базовая конфигурация, которая покрывает для большинство потребностей, однако, если вам нужно настроить что-то еще, читайте [официальную документацию](https://github.com/coturn/coturn/wiki/turnserver). Не забывайте, что в этом случае мы включили в файл тестового пользователя, чтобы только протестировать сервер TURN, однако вы можете удалить его и создать позже с помощью `turnadmin`.

## Делаем поддомены stun/turn в DNS записях вашего DNS менеджера

Теперь создадим пару поддоменов для сервера, где будет работать STUN / TURN. Потребуется создать 2 новые A записи, назовет их turn и stun, и укажем внешний IP-адрес сервера:

![Создание поддоменов STUN/TURN DNS записи на примере GoDaddy Domain](./dns.png)

После регистрации поддоменов и небольшого ожидания обновления DNS записей, можем перейти к следующему шагу..

## Создаем юзера с помощью turnadmin

[Turnadmin](https://github.com/coturn/coturn/wiki/turnadmin) входит в стандартный пакет coturn, это приложение является инструментом администрирования TURN, который позволяет вам управлять пользователями вашего STUN / TURN сервера. Клиентам потребуются учетные данные для подключения к серверу, и поэтому вы можете зарегистрировать их следующим образом:

```batch
sudo turnadmin -a -u USERNAME -r REALM -p PASSWORD
```

Например, чтобы создать тестового пользователя, запустим следующую команду (имя пользователя brucewayne, домен freee.su и пароль 12345):

```batch
sudo turnadmin -a -u brucewayne -r freee.su -p 12345
```

Обратите внимание, что ранее мы создали одного пользователя в файле `/etc/turnserver.conf` с простым текстом, установив имя пользователя как `guest` с паролем `somepassword`.

## Запуск coturn сервера

После создания пользователей и правильной настройки coturn вы сможете запустить службу, чтобы клиенты могли подключиться к ней, запускаем сервис  помощью следующей команды:

```batch
systemctl start coturn
```

Статус сервиса смотрим так:

```batch
systemctl status coturn
```

## Проверка TURN/STUN сервера

Проверить работоспособность сервера сожно с помощью этого сервиса - [Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/). Этот инструмент представляет собой страницу WebRTC и тестирует функциональность STUN / TURN сервера в обычной реализации WebRTC. Страница создает PeerConnection с указанными ICEServers (который будет содержать информацию о нашем сервере), а затем начинает сбор кандидатов для сеанса с одним аудиопотоком. По мере сбора кандидатов они отображаются в текстовом поле ниже вместе с указанием, когда сбор кандидатов завершен.

```bash
stun:stun.freee.su:5349

turn:turn.freee.su:5349
```

URI заполняем согласно шаблона `protocol: domain: port`, т.е - форма будет заполнена так:

![Stun/Turn server test Trickle ICE WebRTC](./ice1.png)

Затем в нижней части страницы запустите тест, нажав кнопку «Gather candidates»:

![Test TURN/STUN server online](./ice2.png)

Вы получите примерно такой ответ:

![Result Testing WebRTC Trickle ICE Servers](./ice3.png)

Вполне возможно вы получите ошибку в большинстве браузеров, но не отчаивайтесь, в просто повторно запускайте тест, снова нажимая Gather candidates, в результате вы должны получить положительный ответ от вашего STUN/TURN сервера (в противном случае проверьте конфиг, порты, наличие ssl сертификата etc ).

## Примечания

- Не забудьте открыть на сервере порты 5349 и 3478.
- Если сервер за NAT, например Amazon EC2, сконфигурируйте внешний IP, [как описано на Stack Overflow](https://stackoverflow.com/a/32113146/4241030).