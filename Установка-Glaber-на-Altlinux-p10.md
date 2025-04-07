## Установка Glaber сервера
### 1. Создание базы данных
В процессе установки Glaber сервера должна быть создана база данных Glaber в PostgreSQL\
В репозитории `[p10](https://www.altlinux.org/P10)` на данный момент поддерживается несколько версий PostgreSQL. В данном руководстве используется версия postgresql 16.\
Пакеты glaber для Altlinux находятся в репозитории `https://glaber.io/3.5/repo-testing/rpm/altlinux/`\
Устанавливаем репозиторий либо скачиваем пакеты вручную, и обновляем списки.
```
apt-get update
```
Устанавливаем PostgreSQL, дополнительную утилиту fping и Glaber сервер. Ставим пакеты postgresql16-server fping glaber-server-pgsql
```
apt-get install postgresql16-server fping
rpm -i glaber-server-pgsql-{версия}
```
#### Подготовка к запуску и настройка службы PostgreSQL
Создаем системную базу данных 
```
/etc/init.d/postgresql initdb
```
Включаем по умолчанию и запускаем службу
```
systemctl enable --now postgresql
```
Создаем базу данных Glaber, пользователя glaber (пароль необходимо запомнить) и базу данных glaber (под правами root)
```
su - postgres -s /bin/sh -c 'createuser --no-superuser --no-createdb --no-createrole --encrypted --pwprompt glaber'

su - postgres -s /bin/sh -c 'createdb -O glaber glaber'
```
Инициализиурем базу
```
zcat /usr/share/doc/glaber-server-pgsql-{версия}/create.sql.gz | psql glaber glaber
```
### Настройка сервера
Прописываем пользователя и пароль к БД в файле /etc/glaber/glaber_server.conf (пользователь glaber, пароль тот, который был задан)
```
nano /etc/glaber/glaber_server.conf
```
```
DBHost=localhost
DBName=glaber
DBUser=glaber
DBPassword=Пароль
```
Добавим `glaber-server` в автозапуск и запустим его
```
systemctl enable --now glaber-server
```
### Настройка фронтенда
Ставим необходимые пакеты php
```
apt-get install nginx nginx-common nginx-core
```
> [!Note] Начиная с версии php 8.0, пакеты модулей именуются следующим образом:\
> php<мажорная>.<минорная версии>-<имя модуля> \
в данном руководстве используется последняя доступная версия, 8.2
```
apt-get install php8.2-gd php8.2-libs php8.2-mbstring php8.2-mysqli php8.2-openssl php8.2-pgsql php8.2-sockets php8.2-xmlreader php8.2-curl php8.2-ldap php8.2-fpm-fcgi
```
Настраиваем php
```
nano /etc/php/8.2/fpm-fcgi/php.ini
```
Ставим значения:
```
memory_limit = 512M
post_max_size = 64M
max_execution_time = 300
upload_max_filesize = 32M
max_input_time = 300
```
Прописываем часовой пояс. Вместо `Asia/Yekaterinburg` вписываем ваш часовой пояс.
```
date.timezone = Asia/Yekaterinburg
```
### Установка nginx
```
apt install nginx nginx-common nginx-core
```
#### Устанавливаем пакеты фронтенда для glaber
```
rpm -i glaber-web-{версия} 
rpm -i glaber-web-deps-php{версия} 
rpm -i glaber-web-pgsql-php{версия} 
rpm -i glaber-nginx-conf-php{версия}
```
### Настраиваем фронтенд
```
nano /etc/nginx/nginx.conf
```
В блоке `http` прописываем
```
client_max_body_size 32M;
```
#### Настройка сайта
```
nano /etc/nginx/conf.d/glaber.conf
```
В блоке `server` прописываем порт и адрес сервера
```
listen 80;
server_name glaber.yourcompany.loc glaber;
```
Исправляем расположение сокет файла
```
fastcgi_pass unix:/run/php8.2-fpm/php8.2-fpm.sock;
```
Удаляем ссылку на стандартный сайт, чтобы вместо заглушки Nginx у нас загружалась страничка Glaber
```
unlink /etc/nginx/sites-enabled/default
```
Создаем файл maintenance.inc.php
```
touch /usr/share/glaber/conf/maintenance.inc.php
```
В этой же папке находится пример файла конфигурации сервера, копируем его
```
cp /usr/share/glaber/conf/zabbix.conf.php.example /user/share/glaber/conf/zabbix.conf.php
```
Редактируем файл следующим образом:\
Указываем тип базы, имя пользователя и пароль 
```
$DB['TYPE'] = 'POSTGRESQL';
$DB['USER'] = 'glaber';
$DB['PASSWORD'] = 'ваш пароль';
```
Перезапускаем php
```
systemctl restart php8.2-fpm
```
Базовая настройка завершена теперь проверяем что все работает, заходим на веб интерфейс по `localhost`, должна открываться страничка с логином и паролем.\
Стандартный логин: `Admin`, стандартный пароль `zabbix`
## Установка clickhouse
```
su -
apt-get install clickhouse-client clickhouse-server
systemctl enable --now clickhouse-server.service
```
Открываем конфиг пользователей
```
nano /etc/clickhouse-server/users.xml
```
Прописываем пароль для пользователя default
```
<password>пароль</password>
```
Переходим в корневую папку и создаем файл базы данных
```
cd /
touch history.sql
```
В содержимое history.sql вставить следующее
```
CREATE DATABASE glaber;
CREATE TABLE glaber.history_dbl (   day Date, 
                                itemid UInt64, 
                                clock DateTime, 
                                hostname String,
                                itemname String,
                                ns UInt32,
                                value Float64
                            ) ENGINE = MergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + INTERVAL 6 MONTH;

--                           
CREATE TABLE glaber.history_uint (   day Date, 
                                itemid UInt64, 
                                clock DateTime, 
                                hostname String,
                                itemname String,
                                ns UInt32,
                                value UInt64 
                            ) ENGINE = MergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + INTERVAL 6 MONTH;

CREATE TABLE glaber.history_str (   day Date, 
                                itemid UInt64, 
                                clock DateTime, 
                                hostname String,
                                itemname String,
                                ns UInt32,
                                value String 
                            ) ENGINE = MergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + INTERVAL 6 MONTH;

--
CREATE TABLE glaber.history_log (   day Date, 
                                itemid UInt64, 
                                clock DateTime, 
                                logeventid UInt64,
                                source  String,
                                severity Int16,
                                hostname String,
                                itemname String,
                                ns UInt32,
                                value String
                            ) ENGINE = MergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + INTERVAL 6 MONTH;

--
CREATE TABLE glaber.trends_dbl
(
    day Date,
    itemid UInt64,
    clock DateTime,
    value_min Float64,
    value_max Float64,
    value_avg Float64,
    count UInt32,
    hostname String,
    itemname String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + toIntervalMonth(24)
SETTINGS index_granularity = 8192;

--
CREATE TABLE glaber.trends_uint
(
    day Date,
    itemid UInt64,
    clock DateTime,
    value_min UInt64, 
    value_max UInt64,
    value_avg UInt64,
    count UInt32,
    hostname String,
    itemname String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (itemid, clock)
TTL day + toIntervalMonth(24)
SETTINGS index_granularity = 8192;
```
Запускаем клиент
```
clickhouse-client --password --multiquery < history.sql
```
Вводим пароль
### 9.1 Тюнинг Clickhouse
Создаём дополнительные файлы настройки с отключением лишних штук.\
Задаём ограничение времени хранения логов
```
nano /etc/clickhouse-server/config.d/query_log.xml
```
```
<yandex>
    <query_log replace="1">
    <database>system</database>

    <table>query_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <engine>
          ENGINE = MergeTree
          PARTITION BY event_date
          ORDER BY (event_time)
          TTL event_date + interval 90 day
          SETTINGS ttl_only_drop_parts=1
        </engine>
    </query_log>
</yandex>
```
Отключаем thread log
```
nano /etc/clickhouse-server/config.d/disable_query_thread_log.xml
```
```
<yandex>
    <query_thread_log remove="1"/>
</yandex>
```
Отключаем встроенные метрики Clickhouse если хотим мониторить его параметры внешним мониторингом
```
nano /etc/clickhouse-server/config.d/disable_metric_logs.xml
```
```
<yandex>
  <metric_log remove="1" />
  <asynchronous_metric_log remove="1" />
</yandex>
```
Отключаем part_log
```
nano /etc/clickhouse-server/config.d/part_log.xml
```
```
<yandex>
    <part_log remove="1" />
</yandex>
```
Включаем log queries (в новых версиях Clickhouse включен по-умолчанию)
```
nano /etc/clickhouse-server/users.d/log_queries.xml
```
```
<yandex>
  <profiles>
    <default>
      <log_queries>1</log_queries>
    </default>
  </profiles>
</yandex>
```
Запись данных на диск сразу в отсортированном виде
```
nano /etc/clickhouse-server/users.d/enable_on_disk_operations.xml
```
```
<yandex>
  <profiles>
    <default>
      <max_bytes_before_external_group_by>2000000000</max_bytes_before_external_group_by>
      <max_bytes_before_external_sort>2000000000</max_bytes_before_external_sort>
     </default>
  </profiles>
</yandex>
```
### Настройка glaber для clickhouse
```
nano /etc/glaber/glaber_server.conf
```
Прописываем пароль для БД
```
HistoryModule=clickhouse;{"url":"http://127.0.0.1:8123", "username":"default", "password":"ваш пароль", "dbname":"glaber", "disable_reads":100, "timeout":10 }
```
Создаем директорию кеша метрик и раздаем права на неё
```
mkdir /tmp/vcdump/
chmod 777 /tmp/vcdump/
chown -R glaber:glaber /tmp/vcdump/
```
Пингеру Glaber нужны дополнительные права на запуск
```
mkdir /usr/sbin/glbmap
chmod +s /usr/sbin/glbmap
```
## Финал
Удаляем файл конфигурации
```
rm /usr/share/glaber/conf/zabbix.conf.php
```
Перезапускаем все установленные сервисы
```
clickhouse restart
service postgresql restart
service nginx restart
service php8.1-fpm restart
service glaber-server restart
service glaber-agent restart
```
Заходим в веб интерфейс и завершаем настройку.