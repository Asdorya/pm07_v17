# ПМ.07 · Вариант 17 · Ремонт компьютерной техники

СУБД: MariaDB 10.6. ОС: Ubuntu Server 22.04. Базы: pm07_v17, pm07_v17_restore.
Таблицы: devices, requests, parts (служебная access_probe).

## Файлы
- input.sql — исходные данные варианта
- grants.sql — создание баз, пользователей и прав (пароли-заглушки CHANGE_ME_…)
- run.sh — скрипт: проверка журнала ошибок на ERROR/CRASH, замер elapsed_ms
- config.env.example — пример параметров (скопировать в config.env)
- client.cnf.example — шаблон парольного профиля (положить в auth/client.cnf, chmod 600)
- variant-17-error.log, check17-hit.log — входные журналы для проверки

## Запуск
1. mkdir -p auth; создать auth/client.cnf по шаблону со СВОИМ паролем; chmod 600 auth/client.cnf
2. cp config.env.example config.env; указать ERROR_LOG
3. bash ./run.sh; echo $?; tail -n 8 logs/run.log

## Расписание (cron)
0 3 * * * /bin/bash "$HOME/pm07/run.sh" >> "$HOME/pm07/logs/cron.log" 2>&1  (ежедневно в 03:00)

## Ожидаемый результат
Код 0; в logs/run.log пара START/END, WARN при совпадениях (строки в out/error-matches.txt),
INFO "Совпадений нет" при чистом журнале; ERROR и код 1, если файла журнала нет.
Дополнение: в журнале строка elapsed_ms=<миллисекунды>.
