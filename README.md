Лабораторная работа L05: Ansible - Advanced
Цель работы
Изучить продвинутые возможности Ansible: работу с переменными, циклами (loop), условиями (when), шаблонами Jinja2, отладкой (debug), обработкой ошибок и системой управления секретами Ansible Vault. Дополнительно — автоматизация сканирования сети с помощью Nmap.

Структура проекта
playbook.yml — главный сценарий (использует vars_files для Vault).

vault/secrets.yml — зашифрованный файл с паролем (Ansible Vault).

roles/webserver/templates/index.html.j2 — шаблон Jinja2.

roles/webserver/tasks/main.yml — задачи с использованием loop, debug, ignore_errors.

inventory_nmap.ini — инвентарь для сканирования (группа scanners).

playbook_nmap.yml — плейбук для сканирования по файлу с целями.

playbook_nmap_loop.yml — плейбук для сканирования в цикле.

targets.txt — список целей для Nmap.

Ход выполнения
1. Создание зашифрованного файла (Vault)
С помощью команды ansible-vault create vault/secrets.yml был создан файл с секретом secret_password: "1234".

2. Запуск основного плейбука
При запуске использовался флаг --ask-vault-pass:

bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
Ansible выполнил установку пакетов, вывел отладочную информацию (включая секрет из Vault), сгенерировал HTML-страницу из шаблона Jinja2 и проигнорировал заведомо ложную ошибку (/bin/false), благодаря модулю ignore_errors: true.
Результат выполнения: ok=7 changed=3 failed=0 ignored=1.

3. Проверка доступности хостов для Nmap
bash
ansible scanners -i inventory_nmap.ini -m ping
4. Сканирование по файлу
bash
ansible-playbook -i inventory_nmap.ini playbook_nmap.yml -K
Ansible устанавливает Nmap на управляемом хосте, копирует файл с целями (targets.txt) и запускает проверку TCP-порта 80. Результаты сохраняются с помощью register и выводятся с помощью debug. В ходе сканирования был обнаружен открытый порт 80/tcp (работающий Nginx).
Результат выполнения: ok=5 changed=0 failed=0.

5. Сканирование в цикле
bash
ansible-playbook -i inventory_nmap.ini playbook_nmap_loop.yml -K
Список целей считывается с помощью lookup('file', 'targets.txt').splitlines(). Сканирование выполняется отдельно для каждой цели посредством loop.
Результат выполнения: ok=4 changed=0 failed=0.

6. Результат работы шаблона
Веб-сервер (Nginx) отдает страницу, в которую подставлены переменные (имя хоста и секретный пароль из Vault).
(Сюда вставь скриншот браузера, где написано Server: localhost и Secret: 1234)

Вывод
В ходе лабораторной работы были успешно освоены продвинутые функции Ansible: работа с Vault, шаблонизация Jinja2, обработка ошибок. Также был автоматизирован процесс сетевого сканирования с помощью Nmap (как с использованием файла-списка, так и с применением циклов loop).
