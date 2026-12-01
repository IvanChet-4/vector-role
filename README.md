Role Name
=========

vector-role

Requirements
------------

Ansible >= 2.16.3

Role Variables
--------------


Переменная	| Значение по умолчанию	| Назначение |
| -------------- | ------------- | -----------------------------------|
| vector_version	| "0.34.1"	| Версия Vector, которая будет скачана и установлена (подставляется в vector_url).|
|vector_config_dir	|"/etc/vector"	| Директория на сервере, куда Ansible положит конфигурационный файл Vector (например, vector.yaml или vector.toml из папки templates/).|
|vector_data_dir	|"/var/lib/vector" |	Рабочая директория Vector для хранения буферов, чекпоинтов чтения логов и служебных файлов состояния.|
|vector_clickhouse_url	|"http://localhost:8123"  | Адрес и HTTP-порт сервера ClickHouse, куда Vector будет отправлять собранные логи (подставляется в шаблон конфига в секцию sinks).|
|vector_clickhouse_db	|"logs"	|Имя базы данных в ClickHouse для записи логов.|
|vector_clickhouse_table	|"access_logs"	|Имя таблицы внутри этой базы данных, куда попадут события.|
|vector_url|"https://timber.io{{ vector_version }}/vector_{{ vector_version }}-1_amd64.deb"|Составная ссылка|

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
