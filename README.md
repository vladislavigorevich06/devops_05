# Лабораторная работа L05: Ansible - Advanced

## Цель работы

Изучить продвинутые возможности Ansible: работу с переменными, циклами (`loop`), условиями (`when`), шаблонами Jinja2, отладкой (`debug`), обработкой ошибок и системой управления секретами Ansible Vault.

## Структура проекта

* `playbook.yml` — главный сценарий (использует `vars_files`).
* `vault/secrets.yml` — зашифрованный файл с паролем (Ansible Vault).
* `roles/webserver/templates/index.html.j2` — шаблон Jinja2.
* `roles/webserver/tasks/main.yml` — задачи с использованием `loop`, `debug`, `ignore_errors`.
* `inventory.ini` — инвентарь для основной части.
* `inventory_nmap.ini` — инвентарь для сканирования (группа `scanners`).
* `playbook_nmap.yml` — плейбук для сканирования по файлу с целями.
* `playbook_nmap_loop.yml` — плейбук для сканирования в цикле.
* `targets.txt` — список целей для Nmap.

## Ход выполнения

### 1. Создание зашифрованного файла (Vault)

С помощью команды `ansible-vault create` был создан файл с секретом. Внутри файла `vault/secrets.yml` хранится переменная:
```yaml
secret_password: "1234"
2. Запуск плейбука
При запуске использовался флаг --ask-vault-pass:

bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
Ansible выполнил установку пакетов, сгенерировал HTML-страницу из шаблона Jinja2 (подставив секрет из Vault) и проигнорировал заведомо ложную ошибку (/bin/false), благодаря директиве ignore_errors: true. В конце сработал handler для перезапуска Nginx.

Результат: PLAY RECAP показал ok=7 changed=3 failed=0 ignored=1.

3. Проверка доступности хостов
bash
ansible scanners -i inventory_nmap.ini -m ping
4. Сканирование по файлу
bash
ansible-playbook -i inventory_nmap.ini playbook_nmap.yml -K
Ansible устанавливает Nmap на управляемом хосте, копирует файл с целями (targets.txt) и запускает проверку TCP-порта 80. Результаты сохраняются с помощью register и выводятся с помощью debug. В ходе сканирования был обнаружен открытый порт 80/tcp open http (работающий Nginx).

5. Сканирование в цикле
bash
ansible-playbook -i inventory_nmap.ini playbook_nmap_loop.yml -K
Список целей считывается с помощью lookup('file', 'targets.txt').splitlines(). Сканирование выполняется отдельно для каждой цели посредством loop.

6. Результат работы шаблона
Веб-сервер отдает страницу, в которую подставлены переменные (имя хоста и секретный пароль).

<!-- ВСТАВЬ СЮДА СВОЙ СКРИНШОТ БРАУЗЕРА -->
