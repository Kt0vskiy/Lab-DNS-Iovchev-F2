[Лаб DNS.md](https://github.com/user-attachments/files/36256197/DNS.md)
# Lab-DNS-Iovchev-F2<!--
Бланк звіту до лабораторної роботи «DNS».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Коментарі такого вигляду в GitHub не відображаються; видаляти їх не обов'язково.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота. DNS

| Поле | Значення |
|---|---|
| ПІБ |Іовчев Артем Вікторович |
| Група | ІПЗ-2.01 |
| Ідентифікатор (`sNN`) | s08 |
| Дата виконання | 11.12.2026 |
| Середовище | GitHub Codespaces |
| Версія `dig` |DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |

## Параметри варіанта

<!-- Переписати з картки stand/cards/sNN.md. -->

| Параметр | Значення |
|---|---|
| `$TTL`, с | 60 с |
| TTL запису SOA, с |20 с |
| Поле `minimum` SOA, с |20 с |
| Псевдонім (CNAME на `www`) | `10.53.0.80`|
| Другий хост і його TTL, с | `10.53.0.80`|
| Пріоритет MX | пріоритет 25, `mail` |
| Токен TXT |`"lab-token=43b83313"` |
| Ім'я для завдання 5 | `new-uvcfg.s08.lab`|

## Завдання 1. Складові URI

### 1.1. Розбір

<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->

| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http| -|www.s08.lab | 80 |/reports/search |from=87&page=x# | results|
| 2 | http| -|status.s08.lab | 80|/search |from=%D0%BA%D0%B8%D1%97%D0%B2 | -|
| 3 | http| -|edge.s08.lab |80 |/reports |- | section-2|
| 4 | https| user:pass	| www.s08.lab|8443 |/reports/../search |- | -|
| 5 | mailto| -| -| -|admin@s08.lab |subject=reports | -|

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.s08.lab|www.s08.lab |/reports/search?from=87&page=x#results` |
| 2 |status.s08.lab |status.s08.lab:80 |/search/?from=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 |edge.s08.lab | edge.s08.lab|/reports#section-2|
| 4 | www.s08.lab| www.s08.lab:8443|/reports/../search |
| 5 |- | -| -|

Декодоване значення параметра URI 2: ?from=%D0%BA%D0%B8%D1%97%D0%B2 — це слово «київ», закодоване у форматі URL Encoding (UTF-8).

Чому URI 5 не має складової host, хоча містить символ `@`: Тому що URI 5 використовує схему mailto:, у якій адреса електронної пошти (admin@s08.lab) є частиною path, а не host. Символ @ тут розділяє ім'я користувача та домен поштової адреси.

### 1.2. Перевірка (після завдання 3)

<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->

```
URL 1: http://www.s08.lab/reports/search?from=87&page=x#results
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.s08.lab (10.53.0.80) port 80
> GET /reports/search?from=87 HTTP/1.1
> Host: www.s08.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:00:22 GMT
< Content-Type: text/plain
< Content-Length: 124
< Connection: keep-alive
< 
server: web-a
Host: www.s08.lab
request URI: /reports/search?from=87
path: /reports/search
query: from=87
client: 10.53.1.1
* Connection #0 to host www.s08.lab left intact


URL 2: http://status.s08.lab:80/search/?from=%D0%BA%D0%B8%D1%97%D0%B2
> GET /search/?from=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: status.s08.lab
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:03:08 GMT
< Content-Type: text/plain
< Content-Length: 157
< Connection: keep-alive
< 
server: web-a
Host: status.s08.lab
request URI: /search/?from=%D0%BA%D0%B8%D1%97%D0%B2
path: /search/
query: from=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1
* Connection #0 to host status.s08.lab left intact


URL 3: http://user:pass@edge.s08.lab/reports#section-2
> GET /reports HTTP/1.1
> Host: edge.s08.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Fri, 11 Dec 2026 12:03:51 GMT
< Content-Type: text/plain
< Content-Length: 96
< Connection: keep-alive
< 
server: web-b
Host: edge.s08.lab
request URI: /reports
path: /reports
query: 
client: 10.53.1.1
* Connection #0 to host edge.s08.lab left intact
```

Значення заголовка `Authorization` і результат декодування:

```
echo dXNlcjpwYXNz | base64 -d
user:pass
```

URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:

```
Запит не вдається на етапі TCP-з'єднання. Ім'я домену успішно перетворилося на IP-адресу 10.53.0.80, але під час спроби підключення до порту 8443 сервер відхилив з'єднання. Це підтверджує повідомлення connect to 10.53.0.80 port 8443 failed: Connection refused. До етапу TLS запит не дійшов.
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний | /search| /search|
| `--path-as-is` |/reports/../search |/search |

Розбіжності між URI та тим, що отримав сервер, і їх пояснення:
Розбіжності виникають через обробку URL клієнтом та сервером. У першому випадку фрагмент після символу # не передається серверу, оскільки він використовується лише браузером. У другому випадку кириличний текст у параметрі запиту передається в URL-кодуванні. У третьому випадку облікові дані передаються через заголовок Authorization у форматі Base64. У четвертому випадку curl нормалізує шлях самостійно, а параметр --path-as-is дозволяє передати початковий шлях, який потім нормалізує сервер nginx.

## Завдання 2. Проходження ієрархії вручну

```
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 31499
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a484836d159d70bb010000006b1bd36555a6789bcc89d798 (good)
;; QUESTION SECTION:
;ns.s08.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 179 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:41:41 UTC 2026
;; MSG SIZE  rcvd: 111

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 45165
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a484836d159d70bb010000006b1bd36555a6789bcc89d798 (good)
;; QUESTION SECTION:
;dig.                           IN      A

;; AUTHORITY SECTION:
.                       60      IN      SOA     a.root-servers.net. hostmaster.nic.lab. 1796804740 1800 900 604800 60

;; Query time: 80 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:41:41 UTC 2026
;; MSG SIZE  rcvd: 131

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 46201
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a484836d159d70bb010000006b1bd36555a6789bcc89d798 (good)
;; QUESTION SECTION:
;ns.s08.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 81 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:41:41 UTC 2026
;; MSG SIZE  rcvd: 111

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 60913
;; flags: qr aa rd; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a484836d159d70bb010000006b1bd36555a6789bcc89d798 (good)
;; QUESTION SECTION:
;dig.                           IN      A

;; AUTHORITY SECTION:
.                       60      IN      SOA     a.root-servers.net. hostmaster.nic.lab. 1796804740 1800 900 604800 60

;; Query time: 80 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:41:41 UTC 2026
;; MSG SIZE  rcvd: 131

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 60489
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a484836d159d70bb010000006b1bd36555a6789bcc89d798 (good)
;; QUESTION SECTION:
;ns.s08.lab.                    IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 79 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Fri Dec 11 10:41:41 UTC 2026
;; MSG SIZE  rcvd: 111
```

| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR|qr |0 | 1|2 |
| 10.53.0.3 | NOERROR|qr |0 |1 |2 |
| 10.53.1.1 | NOERROR| qr| 0| 1| 2|

Вивід `dig ns.sNN.lab A +trace`:

```
;; global options: +cmd
.                       86400   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 321 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 111 bytes from 10.53.0.2#53(a.root-servers.net) in 79 ms

s08.lab.                3600    IN      NS      ns.s08.lab.
;; Received 97 bytes from 10.53.0.3#53(ns1.nic.lab) in 80 ms

ns.s08.lab.             60      IN      A       10.53.1.1
s08.lab.                60      IN      NS      ns.s08.lab.
;; Received 97 bytes from 10.53.1.1#53(ns.s08.lab) in 1 ms
```

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 sNN.lab NS +norec` |3600 |ні | AUTHORITY |
| `dig @10.53.1.1 sNN.lab NS +norec` |60 |так | AUTHORITY |

1. Які відповіді є відсиланнями і за якими ознаками це визначено?
Відсиланнями є відповіді від серверів 10.53.0.2 та 10.53.0.3, оскільки вони містять запис NS у секції AUTHORITY, але не містять відповідей у секції ANSWER. Це означає, що сервери вказують на інший DNS-сервер, який відповідає за потрібну зону.

2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було?
Запис у секції ADDITIONAL містить IP-адресу DNS-сервера ns1.nic.lab (10.53.0.3). Він потрібен, щоб клієнт міг одразу звернутися до цього сервера. Якби цього запису не було, довелося б виконувати додатковий DNS-запит для визначення його IP-адреси.

3. Яка з двох копій запису NS є авторитативною і чому?
Авторитативною є копія запису NS на сервері 10.53.1.1, оскільки у відповіді присутній прапорець aa (Authoritative Answer). Це означає, що сервер є авторитетним для відповідної DNS-зони. Копія на сервері 10.53.0.3 є неавторитативною, оскільки прапорець aa відсутній.

## Завдання 3. Заповнення власної зони

Вивід `zone-reload`:

```
zone s08.lab/IN: loaded serial 2026120901
OK
zone reload up-to-date
```

<!-- Шість запитів до 10.53.1.1 з +norec, по одному на кожен рядок таблиці картки. -->

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A |NOERROR |так | 1 | 60 | так |
| псевдонім CNAME |NOERROR | так | 1 | 60 | так |
| `mail` A |NOERROR |так |1 | 60 | так|
| `@` MX |NOERROR | так | 1 |60 | так |
| `@` TXT | NOERROR| так | 1 | 60 | так |
| другий хост A | NOERROR| так | 1 | 60 | ні |

Порівняння відповідей резолвера та власного сервера:

```
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> status.s08.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12506
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;status.s08.lab.                        IN      A

;; ANSWER SECTION:
status.s08.lab.         60      IN      CNAME   www.s08.lab.
www.s08.lab.            60      IN      A       10.53.0.80

;; Query time: 41 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Fri Dec 11 11:41:12 UTC 2026
;; MSG SIZE  rcvd: 77

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 status.s08.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 13091
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: e7a803553c60476c010000006b1be1bbac9021b646a0547d (good)
;; QUESTION SECTION:
;status.s08.lab.                        IN      A

;; ANSWER SECTION:
status.s08.lab.         60      IN      CNAME   www.s08.lab.
www.s08.lab.            60      IN      A       10.53.0.80

;; AUTHORITY SECTION:
s08.lab.                60      IN      NS      ns.s08.lab.

;; ADDITIONAL SECTION:
ns.s08.lab.             60      IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 11:42:51 UTC 2026
;; MSG SIZE  rcvd: 138

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> s08.lab MX
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 493
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;s08.lab.                       IN      MX

;; ANSWER SECTION:
s08.lab.                60      IN      MX      25 mail.s08.lab.

;; Query time: 1 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Fri Dec 11 11:43:14 UTC 2026
;; MSG SIZE  rcvd: 57

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 s08.lab MX +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 39114
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: fcdee0a854cb3e1b010000006b1be1e9bce2c0e81c9ec680 (good)
;; QUESTION SECTION:
;s08.lab.                       IN      MX

;; ANSWER SECTION:
s08.lab.                60      IN      MX      25 mail.s08.lab.

;; AUTHORITY SECTION:
s08.lab.                60      IN      NS      ns.s08.lab.

;; ADDITIONAL SECTION:
mail.s08.lab.           60      IN      A       10.53.0.80
ns.s08.lab.             60      IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 11:43:37 UTC 2026
;; MSG SIZE  rcvd: 134
```

| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a |qr aa |2(CNAME, A)|0 |1 | 60|
| псевдонім через 10.53.1.1 | qr aa|2(CNAME, A) |1(NS) | 2(A) | 60|
| MX через resolver-a |qr rd ra |1(MX) |0 |1 | 60|
| MX через 10.53.1.1 |qr aa |1(MX) | 1(NS) |3(A) | 60 |

Пояснення відмінностей:

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:

```
dns_master_load: /lab/zone/s08.lab.zone:21: s08.lab: CNAME and other data
zone s08.lab/IN: loading from master file /lab/zone/s08.lab.zone failed: CNAME and other data
zone s08.lab/IN: not loaded due to errors.
```

1. Який TTL має кожен запис зони і звідки це значення взято? 
Кожен запис зони має TTL 60 секунд. Це значення взято з налаштувань зони та підтверджується виводом DNS-запитів.

2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому?
Секція ANSWER містить два записи: CNAME та A. Перший вказує, що псевдонім status.s08.lab є посиланням на www.s08.lab, а другий містить IP-адресу цього хоста — 10.53.0.80.

3. Чому запис CNAME неможливо розмістити для імені `@`?
Запис CNAME неможливо розмістити для імені @, оскільки він не може співіснувати з іншими записами для того самого доменного імені. Коренева назва зони вже містить службові записи, зокрема SOA та NS, тому використання CNAME для @ порушувало б правила DNS.

## Завдання 4. TTL і видимість змін

Два запити з інтервалом 5 с:

```
root@ns-s08:/# dig www.s08.lab +noall +answer
www.s08.lab.            60      IN      A       10.53.0.80

root@ns-s08:/# dig www.s08.lab +noall +answer
www.s08.lab.            34      IN      A       10.53.0.80
```

**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка:
Формула часу появи нової адреси: t = R, де R — залишок TTL у кеші на момент зміни DNS-запису. Резолвер продовжуватиме повертати стару IP-адресу 10.53.0.80, доки не закінчиться час життя запису в кеші. За результатами вимірювань TTL зменшився з 60 до 34 секунд. Найбільша можлива затримка дорівнює початковому TTL запису — 60 секунд.

Перевірка, що сервер до `zone-reload` повертає стару адресу:

```
dig @10.53.1.1 www.s08.lab +norec +short 
10.53.0.80
```

Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):

```
date +%T; dig www.s08.lab +noall +answer. 
12:30:09

www.s08.lab.            60      IN      A       10.53.0.80

zone-reload; date +%T
zone s08.lab/IN: loaded serial 2026120902
OK
zone reload queued
12:41:40

dig @10.53.1.1 www.s08.lab +norec +short
10.53.0.81
```

Очікуваний час появи нової адреси (підставити R у формулу):
T(очік) = T(фікс) + R = 12:30:09 + 60 с = 12:31:09

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):

```
while true; do echo "$(date +%T) $(dig +short www.s08.lab)"; sleep 2; done
12:49:16 10.53.0.81
12:49:18 10.53.0.81
12:49:20 10.53.0.81
12:49:23 10.53.0.81
12:49:25 10.53.0.81
12:49:27 10.53.0.81
12:49:29 10.53.0.81
12:49:31 10.53.0.81
12:49:33 10.53.0.81
12:49:35 10.53.0.81


```

Рядок `server:` з відповіді `curl`:server: web-b

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
|12:41:40 | 12:31:09| 12:49:16| 0 | 60|

1. Чим пояснюється розбіжність між прогнозом і виміряним значенням?
Розбіжність між прогнозом і виміряним значенням пояснюється тим, що цикл спостереження було запущено із запізненням, коли нова IP-адреса вже з'явилася в кеші резолвера. Тому точний час появи нової адреси визначити не вдалося.

2. Якою була б найбільша можлива затримка для цього запису і за яких умов?
Найбільша можлива затримка становить 60 секунд, оскільки це початкове значення TTL запису. Така затримка можлива, якщо зміна адреси відбулася одразу після того, як резолвер закешував старий запис.

3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с?
Якщо TTL становить 86 400 секунд (24 години), перед перенесенням сервісу потрібно заздалегідь зменшити TTL, дочекатися завершення старого періоду кешування, а потім змінити IP-адресу. Після перенесення потрібно перевірити роботу сервісу та за потреби повернути TTL до початкового значення.

## Завдання 5. Негативне кешування

**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення: T(neg) = min(20, 20) = 20 с

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`: 

```
; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 new-uvcfg.s08.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 50405
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 2f4511e13d16b3dd010000006b1bf4cf3ae7d705b9155ed2 (good)
;; QUESTION SECTION:
;new-uvcfg.s08.lab.             IN      A

;; AUTHORITY SECTION:
s08.lab.                20      IN      SOA     ns.s08.lab. admin.s08.lab. 2026120902 3600 600 86400 20

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Fri Dec 11 13:04:15 UTC 2026
;; MSG SIZE  rcvd: 119
```

Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):

```
date +%T; dig  new-uvcfg.s08.lab
13:10:23

;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 27791
;; AUTHORITY SECTION:
s08.lab.                20      IN      SOA     ns.s08.lab. admin.s08.lab. 2026120902 3600 600 86400 20

zone-reload; date +%T 
zone s08.lab/IN: loaded serial 2026120903
OK
zone reload up-to-date
13:28:10

dig @10.53.1.1 new-uvcfg.s08.lab +norec +short
10.53.0.80

```

Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):

```
while true; do echo "$(date +%T) $(dig new-….s08.lab +noall +comments | grep -o 'status: [A-Z]*')"; sleep 2; done
13:30:11 status: NXDOMAIN
13:30:13 status: NXDOMAIN
...
13:30:31 status: NXDOMAIN
13:30:33 status: NOERROR

```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
| 13:10:23| 13:28:10|13:33:33 |23 | 20|

<!-- Якщо завдання повторювалося з іншим ім'ям (new2-…), зазначити це й причину. -->

1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували?
Оскільки запитуваного запису не існує, він не має власного TTL. Тому тривалість негативного кешування визначається параметрами SOA запису відповідної зони.

2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть.
TTL у секції AUTHORITY становить 20 секунд і відповідає значенню MINIMUM у SOA. Виміряне значення склало 23 секунди, що близьке до прогнозованого часу з урахуванням інтервалу перевірки та похибки вимірювання.

3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити?
Після створення запису скрипт може отримати NXDOMAIN, оскільки resolver-a ще зберігає негативну відповідь у кеші. Для вирішення проблеми можна зменшити негативний TTL заздалегідь, очистити кеш DNS-сервера або дочекатися завершення часу негативного кешування.

## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні |Авторитетний сервер s08.lab | Кеш resolver-a|
| B: нове ім'я в зоні `lab.` | TLD-сервер lab| Кеш resolver-a|
| C: ім'я в неіснуючому TLD | Root-сервер| Кеш resolver-a|
| D: `www.sNN.lab` після перезапуску резолвера | Авторитетний сервер s08.lab|Кеш resolver-a |

Вивід вимірювань:

```
 A=y$RANDOM.s08.lab; dig $A | grep 'Query time'; dig $A | grep 'Query time' 
;; Query time: 40 msec
;; Query time: 0 msec

 B=x$RANDOM.lab; dig $B | grep 'Query time'; dig $B | grep 'Query time'                 
;; Query time: 40 msec
;; Query time: 1 msec

 C=x$RANDOM.zz$RANDOM; dig $C | grep 'Query time'; dig $C | grep 'Query time'  
;; Query time: 80 msec
;; Query time: 0 msec

dig www.s08.lab | grep 'Query time'; dig www.s08.lab | grep 'Query time'
;; Query time: 1 msec
;; Query time: 1 msec

 curl -so /dev/null -w '%{time_namelookup}\n' http://www.s08.lab/              
0.001795
```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A | 40| 0|TLD (10.53.0.3) → s08 (10.53.1.1)|
| B | 40| 1|TLD (10.53.0.3)|
| C | 80| 0|	Root (10.53.0.2) |
| D | 1| 1|s08 (10.53.1.1) |

Значення `time_namelookup` з `curl` після перезапуску резолвера: 
команда на перезапуск резолвера не працювала, тому залишається 0.001795

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```
 $ docker compose -f stand/compose.yaml exec root tail /var/log/named/queries.log
11-Dec-2026 10:41:41.634 client @0x74e34806ac88 10.53.1.1#33057 (dig): query: dig IN A +E(0)K (10.53.0.2)
11-Dec-2026 10:41:41.715 client @0x74e34806ac88 10.53.1.1#33377 (ns.s08.lab): query: ns.s08.lab IN A -E(0)K (10.53.0.2)
11-Dec-2026 10:50:31.252 client @0x74e340000e98 10.53.0.53#41574 (.): query: . IN NS -E(0)DC (10.53.0.2)
11-Dec-2026 10:50:31.332 client @0x74e34806ac88 10.53.0.53#51093 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
11-Dec-2026 10:50:31.412 client @0x74e340000e98 10.53.0.53#54134 (.): query: . IN NS -E(0)DC (10.53.0.2)
11-Dec-2026 10:50:31.508 client @0x74e34806ac88 10.53.1.1#45784 (ns.s08.lab): query: ns.s08.lab IN A -E(0)DK (10.53.0.2)
11-Dec-2026 10:50:31.589 client @0x74e340000e98 10.53.0.53#48461 (ns1.nic.lab): query: ns1.nic.lab IN A -E(0)DC (10.53.0.2)
11-Dec-2026 12:00:22.645 client @0x74e34806ac88 10.53.0.53#11205 (www.s08.lab): query: www.s08.lab IN A -E(0)DC (10.53.0.2)
11-Dec-2026 12:00:22.645 client @0x74e349293968 10.53.0.53#24505 (www.s08.lab): query: www.s08.lab IN AAAA -E(0)DC (10.53.0.2)
11-Dec-2026 13:56:36.921 client @0x74e340000e98 10.53.0.53#32681 (x7495.zz19167): query: x7495.zz19167 IN A -E(0)DC (10.53.0.2)

$ docker compose -f stand/compose.yaml exec tld tail /var/log/named/queries.log
11-Dec-2026 10:50:31.792 client @0x79dc9406ac88 10.53.1.1#55816 (ns.s08.lab): query: ns.s08.lab IN A -E(0)DK (10.53.0.3)
11-Dec-2026 10:50:31.833 client @0x79dc9406ac88 10.53.0.53#37912 (ns.s08.lab): query: ns.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 11:41:12.579 client @0x79dc8c005268 10.53.0.53#30254 (status.s08.lab): query: status.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:00:22.726 client @0x79dc8c005268 10.53.0.53#30108 (www.s08.lab): query: www.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:00:22.726 client @0x79dc8c0077d8 10.53.0.53#18238 (www.s08.lab): query: www.s08.lab IN AAAA -E(0)DC (10.53.0.3)
11-Dec-2026 12:45:49.020 client @0x79dc8c0077d8 10.53.0.53#53117 (www.sNN.lab): query: www.sNN.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 12:46:22.244 client @0x79dc9406ac88 10.53.0.53#64228 (www.s08.lab): query: www.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 13:10:23.732 client @0x79dc8c0077d8 10.53.0.53#59535 (new-uvcfg.s08.lab): query: new-uvcfg.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 13:53:36.338 client @0x79dc8c0077d8 10.53.0.53#23721 (y1146.s08.lab): query: y1146.s08.lab IN A -E(0)DC (10.53.0.3)
11-Dec-2026 13:55:25.399 client @0x79dc9406ac88 10.53.0.53#11931 (x19689.lab): query: x19689.lab IN A -E(0)DC (10.53.0.3)



```

1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.
Root-сервер вносить приблизно 80 мс затримки (рядок C), TLD-сервер — приблизно 40 мс (рядок B). Окрему затримку власного авторитетного сервера визначити не вдалося, оскільки вимірювання в рядку A включає звернення і до TLD, і до сервера s08.

2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?
Резолвер уже має в кеші інформацію про делегування зони s08.lab, тому може звернутися до відомого авторитетного сервера, не починаючи пошук із root. Однак у наших журналах для A зафіксовано звернення і до TLD, і до s08.

3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?
Під час першого відкриття сторінки браузеру потрібно знайти IP-адреси п'яти доменів. Це збільшує час завантаження, особливо якщо DNS-записи відсутні в кеші. При повторному відкритті сторінка може завантажуватися швидше завдяки кешуванню DNS-записів.

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:

Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```
dig @10.53.0.53 www.s08.lab +noall +answer
www.s08.lab.            60      IN      A       10.53.0.81

dig @10.53.0.54 www.s08.lab +noall +answer
www.s08.lab.            60      IN      A       10.53.0.81

named-stop; date +%T
14:31:52
```

Запити із заміром часу (крок 5):

```
dig @10.53.0.53 edge.s08.lab +noall +answer
edge.s08.lab.           60      IN      A       10.53.0.81

dig @10.53.0.54 edge.s08.lab +noall +answer
edge.s08.lab.           60      IN      A       10.53.0.81

named-stop; date +%T
18:53:56

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 edge.s08.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached

real    0m30.046s
user    0m0.005s
sys     0m0.005s


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 edge.s08.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 45253
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;edge.s08.lab.                  IN      A

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Fri Dec 11 18:57:12 UTC 2026
;; MSG SIZE  rcvd: 41


real    0m0.021s
user    0m0.006s
sys     0m0.004s


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.54 edge.s08.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 40243
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;edge.s08.lab.                  IN      A

;; ANSWER SECTION:
edge.s08.lab.           30      IN      A       10.53.0.81

;; Query time: 1801 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Fri Dec 11 18:58:11 UTC 2026
;; MSG SIZE  rcvd: 57


real    0m1.815s
user    0m0.010s
sys     0m0.003s


```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший |timed out | - |30.046 с |
| resolver-a, другий |SERVFAIL | - |0.021 с |
| resolver-b | NOERROR|10.53.0.81, TTL 30 |1.815 с|

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```
named-start; date +%T
18:58:49

while true; do echo "$(date +%T) $(dig @10.53.0.53 edge.s08.lab +short +tries=1 +timeout=3)"; sleep 2; done
18:59:11 10.53.0.81
18:59:13 10.53.0.81

```

Перевірка після завдання (`dig @10.53.1.1 sNN.lab SOA +norec +short`):

```
ns.s08.lab. admin.s08.lab. 2026120903 3600 600 86400 20
```

### Постмортем

1. Що сталося: авторитативний DNS-сервер було зупинено, через що він тимчасово став недоступним.
2. Вплив на клієнтів resolver-a і resolver-b: resolver-a після завершення TTL не зміг отримати відповідь, а resolver-b завдяки serve-stale повернув застарілий запис 10.53.0.81.
3. Хронологія з виміряним часом: сервер зупинено о 18:53:56; після очікування TTL resolver-a отримав таймаут (30.046 с), повторний запит повернув SERVFAIL (0.021 с), resolver-b відповів NOERROR (1.815 с); сервер запущено о 18:58:49, відновлення зафіксовано о 18:59:11.
4. Чому кеш допоміг або не допоміг: кеш resolver-b допоміг зберегти доступність сервісу під час недоступності авторитативного сервера.
5. Що слід змінити: забезпечити резервування авторитативного DNS-сервера, контролювати TTL записів і використовувати механізм serve-stale для підвищення доступності.

1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL?
Запис мав TTL 30 секунд. Це залишковий TTL застарілого запису, який resolver-b повернув із кешу завдяки механізму serve-stale. Він дозволяє тимчасово використовувати кешовані дані, навіть якщо авторитативний сервер недоступний.

2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу.
Перший запит завершився тайм-аутом за 30,046 секунди, а другий повернув SERVFAIL за 0,021 секунди. Можлива причина: під час першого запиту резолвер очікував відповідь від недоступного сервера, а після невдалої спроби запам'ятав проблему та швидко повернув помилку під час повторного запиту.

3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу?
Після запуску авторитативного сервера resolver-a не відразу повторив запит. Йому знадобився час для повторної спроби отримання відповіді. Відновлення успішного розв'язання імені було зафіксовано о 18:59:11, приблизно через 22 секунди після запуску сервера.

4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4.
Serve-stale може зашкодити, якщо DNS-запис змінився або став недійсним, але резолвер продовжує повертати старі дані з кешу. У такому випадку клієнти можуть звертатися до застарілої IP-адреси. Це пов'язано із завданням 4, де перевірялася зміна DNS-записів: використання застарілої інформації може завадити клієнтам отримати доступ до актуального сервера.

## Фінальний файл зони

<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->

```
; Zone s08.lab  ^`^t starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 60
@     20 IN SOA ns.s08.lab. admin.s08.lab. (
            2026120903 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            20         ; minimum
        )
@     IN NS ns.s08.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----
www      IN A           10.53.0.81
status   IN CNAME       www
mail     IN A           10.53.0.80
@        IN MX          25 mail
@        IN TXT         lab-token=43b83313
edge     IN A           10.53.0.81
new-uvcfg    IN A   10.53.0.80
```

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:
Вперше використовував докер. Чомусь він не хотів працювати в стенді `docker compose -f stand/compose.yaml exec root tail /var/log/named/queries.log bash: docker: command not found` , тому довелося виходити з контейнеру та працювати з докером в основному терміналі Codespaces. Після цього повернувся обратно до свого стенду.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <так>

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | Chat GPT | docker compose -f stand/compose.yaml exec root tail /var/log/named/queries.log bash: docker: command not found почему не работает команда|Було застосовано ШІ для розуміння чому не працює докер та як це виправити для продовження работи |
| 2 | Chat GPT | Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. Что имеется ввиду, вставлял в терминал, оно не работает. | Затупил |
