обновляем списки
```
apt-get update
```
### Установка Glaber сервера
#### Создание базы данных

В процессе установки Glaber сервера должна быть создана база данных Glaber, PostgreSQL

В репозитории [p10](https://www.altlinux.org/P10) на данный момент поддерживается несколько версий PostgreSQL. В данной статье мы будем использовать версию postgresql 16.

Установить PostgreSQL, дополнительную утилиту fping и Glaber сервер для :
ставим пакеты postgresql16-server fping glaber-server-pgsql
```
apt-get install postgresql16-server fping
rpm -i glaber-server-pgsql-{версия}
```
Подготовить к запуску и настроить службы PostgreSQL:\
создать системные базы данных: 
```
/etc/init.d/postgresql initdb
```
включить по умолчанию и запустить службу: 
```
systemctl enable --now postgresql
```
Создать базу данных Glaber:
создать пользователя glaber (пароль необходимо запомнить) и базу данных glaber (под правами root):
```
su - postgres -s /bin/sh -c 'createuser --no-superuser --no-createdb --no-createrole --encrypted --pwprompt glaber'

su - postgres -s /bin/sh -c 'createdb -O glaber glaber'
```
Инициализиурем базу:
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
Добавить Glaber server в автозапуск и запустить его: 
```
systemctl enable --now glaber-server
```
