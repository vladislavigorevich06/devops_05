
# Лабораторная работа L05: Ansible - Advanced

## Цель работы

Изучить продвинутые возможности Ansible: работу с переменными, циклами (`loop`), условиями (`when`), шаблонами Jinja2, отладкой (`debug`), обработкой ошибок и системой управления секретами Ansible Vault. Дополнительно — автоматизация сканирования сети с помощью Nmap.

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
```
<img width="850" height="222" alt="image" src="https://github.com/user-attachments/assets/8c238f69-2ef9-49e8-8211-e11ea04461f4" />


### 2. Запуск плейбука

При запуске использовался флаг `--ask-vault-pass`:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
```

Ansible выполнил установку пакетов, вывел отладочную информацию (включая пароль), сгенерировал HTML-страницу из шаблона Jinja2 и проигнорировал заведомо ложную ошибку (`/bin/false`).
<img width="974" height="424" alt="image" src="https://github.com/user-attachments/assets/e32d8523-d599-455a-9a54-c55cf5b7902b" />


*Результат выполнения:* `PLAY RECAP` показал `ok=7 changed=3 failed=0 ignored=1`.

### 3. Проверка доступности хостов

```bash
ansible scanners -i inventory_nmap.ini -m ping
```
<img width="969" height="121" alt="image" src="https://github.com/user-attachments/assets/b13464b6-7894-4862-ac23-dd088acd3733" />

### 4. Сканирование по файлу



```bash
ansible-playbook -i inventory_nmap.ini playbook_nmap.yml -K
```

Ansible устанавливает Nmap на управляемом хосте, копирует файл с целями (`targets.txt`) и запускает проверку TCP-порта 80. Результаты сохраняются с помощью `register` и выводятся с помощью `debug`. В ходе сканирования был обнаружен открытый порт `80/tcp open http` (работающий Nginx).
<img width="974" height="317" alt="image" src="https://github.com/user-attachments/assets/11350287-96b6-4974-8e33-84d0588e45c6" />


*Результат выполнения:* `PLAY RECAP` показал `ok=5 changed=0 failed=0`.

### 5. Сканирование в цикле

```bash
ansible-playbook -i inventory_nmap.ini playbook_nmap_loop.yml -K
```

Список целей считывается с помощью `lookup('file', 'targets.txt').splitlines()`. Сканирование выполняется отдельно для каждой цели посредством `loop`.
<img width="974" height="213" alt="image" src="https://github.com/user-attachments/assets/dd5c30eb-102f-450b-9e9f-35399be9181a" />



*Результат выполнения:* `PLAY RECAP` показал `ok=4 changed=0 failed=0`.

### 6. Результат работы шаблона

Веб-сервер отдает страницу, в которую подставлены переменные (имя хоста и секретный пароль).

<img width="490" height="139" alt="image" src="https://github.com/user-attachments/assets/47763f55-bceb-4eee-b39e-8614d3be0b4d" />


---
## Вывод

В ходе лабораторной работы были успешно освоены продвинутые функции Ansible: работа с Vault, шаблонизация Jinja2, обработка ошибок. Также был автоматизирован процесс сетевого сканирования с помощью Nmap (как с использованием файла-списка, так и с применением циклов `loop`).
```

