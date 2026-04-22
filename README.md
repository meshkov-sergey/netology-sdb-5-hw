# Домашнее задание к занятию «Репликация и масштабирование. Часть 1»
**Выполнил:** Мешков Сергей

---

### Задание 1

**На лекции рассматривались режимы репликации master-slave, master-master, опишите их различия.**

**Master-Slave:**
- **Топология:** Один главный сервер (Master), один или несколько подчиненных (Slave).
- **Запись:** Только Master. Все `INSERT`, `UPDATE`, `DELETE` выполняются исключительно на нем. Slave находятся в режиме `read-only`.
- **Чтение:** Slave обслуживают запросы `SELECT`, разгружая Master.
- **Поток данных:** Однонаправленный. Master записывает изменения в binary log, Slave копирует их в relay log и применяет.
- **Отказоустойчивость записи:** При падении Master запись в БД невозможна до ручного или автоматического переключения (failover).
- **Риск конфликтов:** Отсутствует, так как источник записи только один.
- **Применение:** Системы с преобладанием операций чтения над записью.

**Master-Master:**
- **Топология:** Серверы равноправны. Каждый одновременно является и Master, и Slave для другого.
- **Запись:** Разрешена на любой из узлов. Изменения реплицируются в обе стороны.
- **Чтение:** Обслуживается любым узлом.
- **Поток данных:** Двунаправленный. Каждый сервер пишет в свой binary log и читает relay log партнера.
- **Отказоустойчивость записи:** При падении одного узла второй продолжает принимать запись.
- **Риск конфликтов:** Присутствует. Требуется специальная настройка механизмов разрешения коллизий (например, разные диапазоны `auto_increment_increment` и `auto_increment_offset`).
- **Применение:** Повышенная доступность записи и географически распределенные системы.

**Ключевое различие:** В master-slave запись строго в один узел, конфликты исключены. В master-master запись в любой узел, но требуется разрешение конфликтов.

---

### Задание 2

**Выполните конфигурацию master-slave репликации, примером можно пользоваться из лекции.**

**Окружение:**
- Docker, MySQL 8.0
- Хост-порты: Master — `3308`, Slave — `3309`

**Конфигурация Master (Dockerfile_master, master.cnf, master.sql):**

```dockerfile
# Dockerfile_master
FROM mysql:8.0
COPY ./master.cnf /etc/mysql/conf.d/my.cnf
COPY ./master.sql /docker-entrypoint-initdb.d/start.sql
ENV MYSQL_ROOT_PASSWORD=rootpassword
CMD ["mysqld"]
```

```ini
# master.cnf
[mysqld]
server-id = 1
log-bin = mysql-bin
binlog-format = ROW
```

```sql
-- master.sql
CREATE USER 'repl'@'%' IDENTIFIED BY 'slavepass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
```

**Конфигурация Slave (Dockerfile_slave, slave.cnf, slave.sql):**

```dockerfile
# Dockerfile_slave
FROM mysql:8.0
COPY ./slave.cnf /etc/mysql/conf.d/my.cnf
COPY ./slave.sql /docker-entrypoint-initdb.d/start.sql
ENV MYSQL_ROOT_PASSWORD=rootpassword
CMD ["mysqld"]
```

```ini
# slave.cnf
[mysqld]
server-id = 2
read-only = 1
```

```sql
-- slave.sql
CHANGE REPLICATION SOURCE TO
SOURCE_HOST='mysql_master',
SOURCE_USER='repl',
SOURCE_PASSWORD='slavepass',
SOURCE_SSL=0;
START REPLICA;
```

**Запуск контейнеров:**

```bash
docker build -t mysql_master -f Dockerfile_master .
docker build -t mysql_slave -f Dockerfile_slave .
docker network create replication
docker run --name mysql_master --net replication -p 3308:3306 -d mysql_master
docker run --name mysql_slave --net replication -p 3309:3306 -d mysql_slave
```

**Исправление аутентификации (MySQL 8.0 использует caching_sha2_password):**

```sql
-- На Master
ALTER USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'slavepass';
FLUSH PRIVILEGES;
```

```bash
# На Slave
docker exec -it mysql_slave mysql -uroot -prootpassword -e "STOP REPLICA; START REPLICA;"
```

**Статус репликации на Slave:**

![Статус репликации](img/slave_status.png)

**Статус Master:**

![Статус Master](img/master_status.png)

**Тестирование репликации:**

*Создание данных на Master:*
```sql
CREATE DATABASE test_db;
USE test_db;
CREATE TABLE test_table (id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO test_table VALUES (1, 'Master Record');
SELECT * FROM test_table;
```

*Проверка на Slave:*
![Результат репликации на Slave](img/slave_select.png)

**Вывод:** Master-Slave репликация настроена успешно. Данные, записанные на Master, автоматически появляются на Slave. Статус репликации показывает `Slave_IO_Running: Yes` и `Slave_SQL_Running: Yes`, ошибки отсутствуют.

### Файлы конфигурации

- [Dockerfile_master](mysql-replication-master-slave/Dockerfile_master)
- [Dockerfile_slave](mysql-replication-master-slave/Dockerfile_slave)
- [master.cnf](mysql-replication-master-slave/master.cnf)
- [master.sql](mysql-replication-master-slave/master.sql)
- [slave.cnf](mysql-replication-master-slave/slave.cnf)
- [slave.sql](mysql-replication-master-slave/slave.sql)
