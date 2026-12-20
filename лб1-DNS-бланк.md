<!--
Бланк звіту до лабораторної роботи «DNS».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Коментарі такого вигляду в GitHub не відображаються; видаляти їх не обов'язково.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота. DNS

| Поле | Значення |
|---|---|
| ПІБ |Сопран Олександр Олександрович|
| Група |F2|
| Ідентифікатор (`sNN`) |s30|
| Дата виконання |19.12.2026|
| Середовище |GitHub Codespaces|
| Версія `dig` | <!-- перший рядок виводу команди dig -v у терміналі стенда --> |

## Параметри варіанта

<!-- Переписати з картки stand/cards/sNN.md. -->

| Параметр | Значення |
|---|---|
| `$TTL`, с |120|
| TTL запису SOA, с |15|
| Поле `minimum` SOA, с |30|
| Псевдонім (CNAME на `www`) |blog|
| Другий хост і його TTL, с |canary, 25|
| Пріоритет MX |25|
| Токен TXT |0488c7da|
| Ім'я для завдання 5 |new-hxhsl.s30.lab|

## Завдання 1. Складові URI

### 1.1. Розбір

<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 |http|-|www.s30.lab	|80|/search/media|limit=67&sort=x|summary|
| 2 |http|-|blog.s30.lab|80|/media/|limit=%D0%BA%D0%B8%D1%97%D0%B2|-|
| 3 |http|user:pass|canary.s30.lab|80|/search|-|top|
| 4 |https|-|www.s30.lab|4443|/search/../media|-|-|
| 5 |mailto|-|-|-|admin@s30.lab|subject=search|-|

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 |www.s30.lab|www.s30.lab|/search/media?limit=67&sort=x|
| 2 |blog.s30.lab|blog.s30.lab|/media/?limit=%D0%BA%D0%B8%D1%97%D0%B2|
| 3 |canary.s30.lab|canary.s30.lab|/search|
| 4 |www.s30.lab|www.s30.lab:4443|/search/../media (curl без --path-as-is надішле /media)|
| 5 |-|-|-|

Декодоване значення параметра URI 2: %D0%BA = к, %D0%B8 = и, %D1%97 = ї, %D0%B2 = в. КИЇВ

Чому URI 5 не має складової host, хоча містить символ `@`: після mailto немає //. А за RFC 3986 складова authority починається лише з //. Тому все після схеми до ? є path а @ — звичайний символ шляху. admin@s30.lab — адреса пошти а не userinfo та host

### 1.2. Перевірка (після завдання 3)

<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->

```text
$ curl -v 'http://www.s30.lab/search/media?limit=67&sort=x#summary'
> GET /search/media?limit=67&sort=x HTTP/1.1
> Host: www.s30.lab
> User-Agent: curl/8.5.0
> Accept: */*
server: web-a
Host: www.s30.lab
request URI: /search/media?limit=67&sort=x
path: /search/media
query: limit=67&sort=x
client: 10.53.1.1

$ curl -v 'http://blog.s30.lab:80/media/?limit=%D0%BA%D0%B8%D1%97%D0%B2'
> GET /media/?limit=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: blog.s30.lab
> User-Agent: curl/8.5.0
> Accept: */*
server: web-a
Host: blog.s30.lab
request URI: /media/?limit=%D0%BA%D0%B8%D1%97%D0%B2
path: /media/
query: limit=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1

$ curl -v 'http://user:pass@canary.s30.lab/search#top'
* Server auth using Basic with user 'user'
> GET /search HTTP/1.1
> Host: canary.s30.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
server: web-b
Host: canary.s30.lab
request URI: /search
path: /search
query: 
client: 10.53.1.1
```

Значення заголовка `Authorization` і результат декодування:

```text
echo 'dXNlcjpwYXNz' | base64 -d
root@ns-s30:/# echo 'dXNlcjpwYXNz' | base64 -d
user:passroot@ns-s30:/# 
```

URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:

```text
$ curl -v 'https://www.s30.lab:4443/search/../media'
* Host www.s30.lab:4443 was resolved.
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:4443...
* connect to 10.53.0.80 port 4443 from 10.53.1.1 port 44478 failed: Connection refused
* Failed to connect to www.s30.lab port 4443 after 1 ms: Couldn't connect to server
curl: (7) Failed to connect to www.s30.lab port 4443 after 1 ms: Couldn't connect to server
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний |/media|/media|
| `--path-as-is` |/search/../media|/media|

Розбіжності між URI та тим, що отримав сервер, і їх пояснення: 

## Завдання 2. Проходження ієрархії вручну

```text
root@ns-s30:/# dig @10.53.0.2 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.2 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4262
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d725464ab5bf8a41010000006b26bb3e410696eff96a8013 (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 81 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Sat Dec 19 17:13:34 UTC 2026
;; MSG SIZE  rcvd: 111

root@ns-s30:/# dig @10.53.0.3 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 13440
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ded7111504b3773f010000006b26bb4384170697f588dba0 (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; AUTHORITY SECTION:
s30.lab.                3600    IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
ns.s30.lab.             3600    IN      A       10.53.1.1

;; Query time: 81 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Sat Dec 19 17:13:39 UTC 2026
;; MSG SIZE  rcvd: 97

root@ns-s30:/# dig @10.53.1.1 ns.s30.lab A +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.s30.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20081
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 6467ab0bbc12c766010000006b26bb4826602611bf44cfee (good)
;; QUESTION SECTION:
;ns.s30.lab.                    IN      A

;; ANSWER SECTION:
ns.s30.lab.             120     IN      A       10.53.1.1

;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sat Dec 19 17:13:44 UTC 2026
;; MSG SIZE  rcvd: 97
```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 |NOERROR|qr|0|1 NS lab|1 A|
| 10.53.0.3 |NOERROR|qr|0|1 NS|1 A|
| 10.53.1.1 |NOERROR|qr|1 A|1 NS|0|

Вивід `dig ns.sNN.lab A +trace`:

```text
root@ns-s30:/# dig ns.s30.lab A +trace

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.s30.lab A +trace
;; global options: +cmd
.                       85383   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 0 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 81 ms

s30.lab.                3600    IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 41 ms

ns.s30.lab.             120     IN      A       10.53.1.1
s30.lab.                120     IN      NS      ns.s30.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s30.lab) in 0 ms
```

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 sNN.lab NS +norec` |3600|ні qr|AUTHORITY|
| `dig @10.53.1.1 sNN.lab NS +norec` |120|так qr aa|ANSWER|

1. Які відповіді є відсиланнями і за якими ознаками це визначено? - 
Відсилання: 10.53.0.2 і 10.53.0.3
Ознаки: ANSWER порожній, в AUTHORITY є NS, немає aa, в ADDITIONAL є адреса сервера

2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було? - Запис в ADDITIONAL дає адресу сервера ns.s30.lab усередині зони s30.lab яку сервер сам обслуговує, тож без адреси резолвер не зміг би до нього звернутись

3. Яка з двох копій запису NS є авторитативною і чому? - Авторитативна копія 10.53.1.1 - аа, запис у секції ANSWER, і сервер сам є власником зони. Копія на TLD є лише делегуванням, вона без aa і лежить в AUTHORIT

## Завдання 3. Заповнення власної зони

Вивід `zone-reload`:

```text
root@ns-s30:/# zone-reload
zone s30.lab/IN: loaded serial 2026121902
OK
zone reload queued
```

<!-- Шість запитів до 10.53.1.1 з +norec, по одному на кожен рядок таблиці картки. -->

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A |NOERROR|так|10.53.0.80|120|так|
| псевдонім CNAME |NOERROR|так|www.s30.lab|120|так|
| `mail` A |NOERROR|так|10.53.0.80|120|так|
| `@` MX |NOERROR|так|25 mail.s30.lab|120|так|
| `@` TXT |NOERROR|так|"lab-token=0488c7da"|120|так|
| другий хост A |NOERROR|так|10.53.0.81|25|так|

Порівняння відповідей резолвера та власного сервера:

```text
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> blog.s30.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52442
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;blog.s30.lab.                  IN      A

;; ANSWER SECTION:
blog.s30.lab.           120     IN      CNAME   www.s30.lab.
www.s30.lab.            120     IN      A       10.53.0.80

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sat Dec 19 18:18:31 UTC 2026
;; MSG SIZE  rcvd: 75

root@ns-s30:/# dig @10.53.1.1 blog.s30.lab +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 blog.s30.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 37308
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d674eed4098612c4010000006b26ca7c6decdcd753d6e68a (good)
;; QUESTION SECTION:
;blog.s30.lab.                  IN      A

;; ANSWER SECTION:
blog.s30.lab.           120     IN      CNAME   www.s30.lab.
www.s30.lab.            120     IN      A       10.53.0.80

;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
ns.s30.lab.             120     IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sat Dec 19 18:18:36 UTC 2026
;; MSG SIZE  rcvd: 136

root@ns-s30:/# dig s30.lab MX

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> s30.lab MX
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 9036
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;s30.lab.                       IN      MX

;; ANSWER SECTION:
s30.lab.                120     IN      MX      25 mail.s30.lab.

;; Query time: 3 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Sat Dec 19 18:18:40 UTC 2026
;; MSG SIZE  rcvd: 57

root@ns-s30:/# dig @10.53.1.1 s30.lab MX +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 s30.lab MX +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 22395
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 3130120d7529af11010000006b26ca845d8ae01f49d2064a (good)
;; QUESTION SECTION:
;s30.lab.                       IN      MX

;; ANSWER SECTION:
s30.lab.                120     IN      MX      25 mail.s30.lab.

;; AUTHORITY SECTION:
s30.lab.                120     IN      NS      ns.s30.lab.

;; ADDITIONAL SECTION:
mail.s30.lab.           120     IN      A       10.53.0.80
ns.s30.lab.             120     IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Sat Dec 19 18:18:44 UTC 2026
;; MSG SIZE  rcvd: 134
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a |qr rd ra|2 CNAME A|0|0|120|
| псевдонім через 10.53.1.1 |qr aa|2 CNAME A|1 NS|1 A|120|
| MX через resolver-a |qr rd ra|1 MX|0|0|120|
| MX через 10.53.1.1 |qr aa|1 MX|1 NS|2 A, A|120|

Пояснення відмінностей:

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:

```text
root@ns-s30:/# zone-check
dns_master_load: /lab/zone/s30.lab.zone:22: s30.lab: CNAME and other data
zone s30.lab/IN: loading from master file /lab/zone/s30.lab.zone failed: CNAME and other data
zone s30.lab/IN: not loaded due to errors.
```

1. Який TTL має кожен запис зони і звідки це значення взято? - 120 с у всіх, окрім canary. Значення береться з $TTL 120

2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому? - Два записи. Тому що резолвер і сервер віддають увесь ланцюжок, щоб клієнту не потрыбно було робити додатковий запит

3. Чому запис CNAME неможливо розмістити для імені `@`? - Запис CNAME каже, що ім'я є псевдонімом іншого імені, тому за RFC 1034 і RFC 2181 воно не може мати жодних інших записів.

## Завдання 4. TTL і видимість змін

Два запити з інтервалом 5 с:

```text
root@ns-s30:/# dig www.s30.lab +noall +answer
www.s30.lab.            120     IN      A       10.53.0.80
root@ns-s30:/# sleep 5
root@ns-s30:/# dig www.s30.lab +noall +answer
www.s30.lab.            115     IN      A       10.53.0.80
```

**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка: 120с

Перевірка, що сервер до `zone-reload` повертає стару адресу:

```text
root@ns-s30:/# dig @10.53.1.1 www.s30.lab +norec +short
10.53.0.80
```

Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):

```text
root@ns-s30:/# date +%T; dig www.s30.lab +noall +answer
18:46:03
www.s30.lab.            120     IN      A       10.53.0.80
root@ns-s30:/# zone-reload; date +%T; dig @10.53.1.1 www.s30.lab +norec +short
zone s30.lab/IN: loaded serial 2026121903
OK
zone reload queued
18:46:35
10.53.0.81
```

Очікуваний час появи нової адреси (підставити R у формулу): Між кроками 4 і 5 минуло 32 с. R = 120 − 32 = 88. Очікуваний час: 18:46:35 + 88 с = 18:48:03

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):

```text
18:46:35 10.53.0.80
18:46:37 10.53.0.80
...
18:48:01 10.53.0.80
18:48:03 10.53.0.80
18:48:05 10.53.0.81
```

Цикил запускав двічі. випадково прожав ctr + c

Рядок `server:` з відповіді `curl`: 
root@ns-s30:/# curl http://www.s30.lab/
server: web-b
Host: www.s30.lab
request URI: /
path: /
query: 
client: 10.53.1.1

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
|18:46:35|18:48:03|18:48:05|90|88|

1. Чим пояснюється розбіжність між прогнозом і виміряним значенням? - Спочатку я очікував до 120 с, але після zone-reload (18:46:35) минуло 32 с. Тому R на момент зміни дорівнював 88 с, а не 120

2. Якою була б найбільша можлива затримка для цього запису і за яких умов? - 120. Вона буде, якщо zone-reload виконати одразу після того, як резолвер закешував запис 

3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с? - знизити TTL запису до малого значення і зачекати, поки старі кеші спливуть. Потім змінити адресу. Після стабілізації TTL знову підвищити

## Завдання 5. Негативне кешування

**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення: 15с

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`:

```text
root@ns-s30:/# dig @10.53.1.1 new-hxhsl.s30.lab +norec

;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 18061
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; QUESTION SECTION:
;new-hxhsl.s30.lab.             IN      A

;; AUTHORITY SECTION:
s30.lab.                15      IN      SOA     ns.s30.lab. admin.s30.lab. 2026121903 3600 600 86400 30

;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
```

Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):

```text
root@ns-s30:/# date +%T; dig new-hxhsl.s30.lab
19:03:44
;; status: NXDOMAIN
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
s30.lab.                15      IN      SOA     ns.s30.lab. admin.s30.lab. 2026121903 3600 600 86400 30
root@ns-s30:/# zone-reload; date +%T; dig @10.53.1.1 new-hxhsl.s30.lab +norec +short
zone s30.lab/IN: loaded serial 2026121904
OK
zone reload queued
19:03:44
10.53.0.80
```

Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):

```text
19:03:44 status: NXDOMAIN
19:03:46 status: NXDOMAIN
19:03:58 status: NXDOMAIN
19:04:00 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
|19:03:44|19:03:44|19:04:00|16|15|

<!-- Якщо завдання повторювалося з іншим ім'ям (new2-…), зазначити це й причину. -->

1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували? - За RFC 2308 негативна відповідь (NXDOMAIN) супроводжується SOA зони в AUTHORITY, і саме він задає час кешування меншим з TTL цього SOA і поля minimum. Запис A запитуваного імені не існує, тож власного TTL у нього немає

2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть. - Збігається, у відповіді сервера TTL = 15. А minimum = 30 не використовується, бо менше береться 15

3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити? - Він перевіряє ім'я до створення запису, отримує NXDOMAIN, резолвер кешує його на 15 с. Після створення перевірка знову поверне NXDOMAIN із кешу, хоча запис вже існує, і скрипт помилково вважатиме розгортання невдалим. Для виправлення можно перевіряти напряму на авторитативному сервері яку кеш не зачіпає, або не робити перевірку до створення

## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні |лише власний сервер|жодних серверів|
| B: нове ім'я в зоні `lab.` |лише TLD 10.53.0.3|жодних серверів|
| C: ім'я в неіснуючому TLD |лише root 10.53.0.2|жодних серверів|
| D: `www.sNN.lab` після перезапуску резолвера |root, TLD, власний сервер|жодних серверів|

Вивід вимірювань:

```text

```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A |41|0|TLD 10.53.0.3, потім власний 10.53.1.1|
| B |41|0|TLD 10.53.0.3|
| C |80|0|root 10.53.0.2|
| D |402|0|root 3 запити, TLD, власний сервер|

Значення `time_namelookup` з `curl` після перезапуску резолвера:

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```text
root (10.53.0.2):
19-Dec-2026 19:29:20.128 client 10.53.0.53#32736 (.): query: . IN NS
19-Dec-2026 19:29:20.209 client 10.53.0.53#58315 (a.root-servers.net): query: a.root-servers.net IN A
19-Dec-2026 19:29:20.289 client 10.53.0.53#34957 (www.s30.lab): query: www.s30.lab IN A

TLD (10.53.0.3):
19-Dec-2026 19:29:20.409 client 10.53.0.53#17344 (www.s30.lab): query: www.s30.lab IN A

власний сервер (10.53.1.1):
19-Dec-2026 19:29:20.450 client 10.53.0.53#57088 (www.s30.lab): query: www.s30.lab IN A
```

1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.

2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?

3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:
resolver-a - після зупинки сервера й спливання TTL резолвер піде до недоступного, та імовірно видасть таймаут. Займе 25 с
resolver-b - віддасть прострочену адресу з малим TTL. Займе 30 с


Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```text
root@ns-s30:/# dig @10.53.0.53 canary.s30.lab +noall +answer
canary.s30.lab.         25      IN      A       10.53.0.81
root@ns-s30:/# dig @10.53.0.54 canary.s30.lab +noall +answer
canary.s30.lab.         25      IN      A       10.53.0.81
root@ns-s30:/# named-stop; date +%T
17:15:47
```

Запити із заміром часу (крок 5):

```text
root@ns-s30:/# sleep 35; date +%T
17:16:22
root@ns-s30:/# time dig @10.53.0.53 canary.s30.lab +tries=1 +timeout=30
;; communications error to 10.53.0.53#53: timed out
;; no servers could be reached
real    0m30.051s

root@ns-s30:/# time dig @10.53.0.53 canary.s30.lab +tries=1 +timeout=30
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 20886
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; Query time: 39 msec
real    0m0.061s

root@ns-s30:/# time dig @10.53.0.54 canary.s30.lab +tries=1 +timeout=30
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 55433
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
canary.s30.lab.         30      IN      A       10.53.0.81
;; Query time: 1799 msec
real    0m1.822s
```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший |тайм-аут|Немає|0m30.051s|
| resolver-a, другий |SERVFAIL|Немає|0m0.061s|
| resolver-b |NOERROR|10.53.0.81, TTL 30|0m1.822s|

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```text
root@ns-s30:/# named-start
root@ns-s30:/# date +%T; while true; do echo "$(date +%T) $(dig @10.53.0.53 canary.s30.lab +short +tries=1 +timeout=3)"; sleep 2; done
17:18:19
17:18:19 10.53.0.81
17:18:21 10.53.0.81
17:18:23 10.53.0.81
```

Перевірка після завдання (`dig @10.53.1.1 sNN.lab SOA +norec +short`):

```text
root@ns-s30:/# dig @10.53.1.1 s30.lab SOA +norec +short
ns.s30.lab. admin.s30.lab. 2026121904 3600 600 86400 30
```

### Постмортем

1. Що сталося: Авторитативний сервер s30.labбуло зупиненоnamed-stop о 17:15:47. Потім було запущено знову командою named-start. Точний час не зафіксував. Приблизно між 17:16 до 17:18
2. Вплив на клієнтів resolver-a і resolver-b: Клієнти resolver-a після спливання TTL не отримали адреси. Перший запит завис з таймаутом. Другий повернув SERVFAIL. А resolver-b отримали застарілу адресу з TTL 30
3. Хронологія з виміряним часом:
17:15:47 зупинка сервера
17:16:22 закінчився sleep 35
17:16:22–17:16:52 тайм-аут першого запиту до resolver-a
17:16:52 SERVFAIL від resolver-a
17:16:54 відповідь resolver-b
17:18:19 перша успішна відповідь resolver-a після запуску
4. Чому кеш допоміг або не допоміг:
У resolver-a TTL запису спливе, а нових даних взяти ніде, кеш недопоміг.
У resolver-b працює serve-stale прострочений запис віддається, поки авторитативний сервер недоступний, кеш допоміг
5. Що слід змінити:
Додати другий авторитативний сервер в іншій мережі. Налаштувати моніторинг доступності сервера

1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL? - Це короткий TTL для прострочених даних. Значення 30 с

2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу. - Вони різнятся. Перший завершився тайм-аутом за 30,05 с. Другий повернув SERVFAIL за 0,06 с.

3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу? - -

4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4. - коли адреса вже змінилася, а резолвер усе ще віддає стару. У завданні 4 клієнти бачили стару адресу до 120 с через TTL

## Фінальний файл зони

<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->

```text
$TTL 120
@     15 IN SOA ns.s30.lab. admin.s30.lab. (
            2026121904 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            30         ; minimum
        )
@     IN NS ns.s30.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----

www     IN A      10.53.0.81
blog    IN CNAME  www
mail    IN A      10.53.0.80
@       IN MX     25 mail
@       IN TXT    "lab-token=0488c7da"
canary  25 IN A   10.53.0.81
new-hxhsl IN A 10.53.0.80
root@ns-s30:/# 
```

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:
У завданні 7 - Я очікував миттєву відповідь зі застарілого кешу, а вона зайняла 1,8 с і мала TTL 30

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося: 
перший запит до resolver-a завершився тайм-аутом за 30,05 с (no servers could be reached), а другий одразу повернув SERVFAIL за 0,06 с (Query time: 39 msec)ю. Я не зрозумів чому відповідь змінилася між двома запитами


## Декларація використання ШІ

Використовувалися інструменти ШІ: Так - Claude sonnet 5.5

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 |Claude|Я тобі скинув методичку, поясни по кроково що вводити та поясни що воно робить|Послідовність вводу команд|
| 2 |Claude|Шо тут писати (Перед цим закинув скріншот)|формули завдання 4|
| 3 |Claude|real звідки взяти (Теж скрріншот)|завдання 7|
