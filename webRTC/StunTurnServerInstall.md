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

This will install the coturn TURN project in your server, a free open source implementation of TURN and STUN server. Be sure to stop the service after installing the package with the following command, as it will be automatically started once the installation finishes:

```batch
systemctl stop coturn
```



You will be able now to follow up the rest of the tutorial. For more information about the coturn project, be sure to visit [the official repository at Github](https://github.com/coturn/coturn) to check the documentation.

## Enable coturn

After the installation, you will need to enable the TURN server in the configuration file of coturn. To do this, uncomment the `TURNSERVER_ENABLED` property in the `/etc/default/coturn` file. You can use nano to edit the file from the terminal:

```batch
nano /etc/default/coturn
```



Be sure that the content of the file has the property uncommented, just like this:

```ini
TURNSERVER_ENABLED=1
```



Save the changes and proceed with the next step.

## Делаем бэкап настроек и создаем ноый конфиг файл

Now that the turn server is enabled, you need to modify the configuration file according to your needs. Be sure to backup the original configuration file that lists all the possible options of coturn, in case you need to restore in other ocassion. You can use the following command to do that:

```bash
# Move the original turnserver configuration file to a backup in the same directory
mv /etc/turnserver.conf /etc/turnserver.conf.original
```

This will basically rename the file. Then, proceed to create the configuration file in the same directory:

```bash
nano /etc/turnserver.conf
```

And paste the following content on it:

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



This basic configuration usually works for most of the needs, however in case that you need to configure something else, be sure to [visit the official docs of the configuration properties here](https://github.com/coturn/coturn/wiki/turnserver). Don't forget that in this case, we included a test user in the file to test the TURN server later, however you are free to remove it and create it later with `turnadmin`.

Till this point, everything that we need to configure on our server should be done.

## Делаем поддомена stun/turn в DNS записях вашего DNS менеджера

As we mentioned at the beginning of the article, you need to own some domain where the STUN/TURN server will be hosted. You will need to create 2 new A records using turn and stun as host respectively pointing to the public IP of your server:

![Создание поддоменов STUN/TURN DNS записи в GoDaddy Domain](./dns.png)

Our registrar is GoDaddy and they offer the DNS management system, so we created them easily with a form. After registering the subdomains and waiting the proper time so they can be found with a DNS lookup, you can proceed with the next step.

## Создаем юзера с помощью turnadmin

[Turnadmin](https://github.com/coturn/coturn/wiki/turnadmin) comes included in the default package of coturn, this application is a TURN relay administration tool that allows you to manage the users of your turn/stun server. Clients will need credentials in order to connect to your turn server, so you can register them like this:

```batch
sudo turnadmin -a -u USERNAME -r REALM -p PASSWORD
```



For example, to create a test user i would run the following command (username brucewayne, realm freee.su and password 12345):

```batch
sudo turnadmin -a -u brucewayne -r freee.su -p 12345
```



Note that we created previously a single user on the `/etc/turnserver.conf` file with plain text setting the username as `guest` and password `somepassword`.

## Запуск coturn сервера

After creating the users and configuring coturn properly, you will be able to start the service so clients can connect to it. Proceed with the initialization of the service with the following command:

```batch
systemctl start coturn
```



This will start the service of coturn in the server. You can check the status of the service with the following command:

```batch
systemctl status coturn
```

## Проверка TURN/STUN сервера

Fortunately, there's an awesome online tool that allows you to check the functionality of STUN/TURN servers. This tool is [Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/), a WebRTC page project that tests the trickle ICE functionality in a regular WebRTC implementation. It creates a PeerConnection with the specified ICEServers (which will contain the information of our recently implemented server), and then starts candidate gathering for a session with a single audio stream. As candidates are gathered, they are displayed in the text box below, along with an indication when candidate gathering is complete.

To get started open the tool website in a new browser tab and start filling the ICE servers form. In the form you will need to provide the STUN or TURN URI respectively with the credentials (only for the TURN server) like this:

```bash
stun:stun.freee.su:5349

turn:turn.freee.su:5349
```



As you can see the URI's follow the pattern of the `protocol:domain:port`. The form would be filled like this:

![Stun/Turn server test Trickle ICE WebRTC](./ice1.png)

Then on the bottom of the page in the ICE options, run the test pressing the Gather candidates button:

![Test TURN/STUN server online](./ice2.png)

Вы получите примерно такой ответ:

![Result Testing WebRTC Trickle ICE Servers](./ice3.png)

Вполне возможно вы получите ошибку в большинстве браузеров, но не отчаивайтесь, в просто повторно запускайте тест, снова нажимая Gather candidates, в результате вы должны получить положительный ответ от вашего STUN/TURN сервера (в противном случае проверьте конфиг, порты, наличие ssl сертификата etc ).

## Примечания

- Не забудьте открыть на сервере порты 5349 и 3478.
- Если сервер за NAT, например Amazon EC2, сконфигурируйте внешний IP, [как описано на Stack Overflow](https://stackoverflow.com/a/32113146/4241030).