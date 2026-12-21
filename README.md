# Практическая работа №6. Роли Ansible и GitHub Actions

## Цель работы

Развернуть три виртуальных сайта nginx с помощью одной роли Ansible и настроить автоматическую проверку кода в GitHub Actions.

Работа состоит из двух частей:

- **Развёртывание:** Ansible запускается на управляющей VM и настраивает nginx на целевой VM.
- **CI:** GitHub Actions выполняет тестовые команды и проверяет код Ansible. Развёртывание на целевую VM из GitHub Actions не выполняется.

## 1. Среда выполнения

| Параметр | Значение |
|---|---|
| Гипервизор | VirtualBox |
| Операционная система VM | Ubuntu 24.04 |
| Управляющая VM | `devops-lab`, `192.168.150.3` |
| Целевая VM | `devops-node2`, `192.168.150.4` |
| Пользователь | `runner` |
| Общая сеть | `DevOpsNat`, `192.168.150.0/24` |
| Каталог проекта | `/home/runner/devops_lab6` |
| Целевая группа Ansible | `web` |
| Роль | `nginx_vhosts` |
| Виртуальные сайты | `mehmat.test`, `fizfak.test`, `etis.test` |
| Адрес веб-сервера | `192.168.150.4:80` |

## 2. Подготовка репозитория и проверка подключения

Репозиторий `devops_lab6` создан на GitHub и клонирован на управляющую VM. Работа выполнялась в ветке `main`.

![Клонирование репозитория](<screenshots/Клонирование репозитория.PNG>)

В [`inventory.ini`](inventory.ini) группа `web` содержит один узел — `devops-node2`. Для подключения к нему использован SSH-ключ из практики №4. Сам ключ хранится вне репозитория.

С управляющей VM выполнены проверки:

```bash
ansible-inventory -i inventory.ini --graph
ansible web -i inventory.ini -m ansible.builtin.ping
ansible web -i inventory.ini --become \
  -m ansible.builtin.command -a 'whoami'
```

Ответ `pong` проверяет выполнение модуля Ansible на целевой VM. Вывод `root` подтверждает, что Ansible может повысить привилегии для настройки nginx.

![Inventory и проверка SSH](<screenshots/Inventory и SSH.PNG>)

## 3. Устройство роли

Плейбук [`site.yml`](site.yml) передаёт список сайтов роли [`nginx_vhosts`](roles/nginx_vhosts/). Одна роль обрабатывает все три сайта, поэтому задачи и шаблоны не дублируются.

| Файл | Назначение |
|---|---|
| [`tasks/main.yml`](roles/nginx_vhosts/tasks/main.yml) | Обеспечивает наличие nginx, создаёт каталоги сайтов, развёртывает страницы и конфигурации, включает сайты и запускает службу. |
| [`templates/vhost.conf.j2`](roles/nginx_vhosts/templates/vhost.conf.j2) | Формирует отдельный блок `server` с собственными `server_name` и `root` для каждого сайта. |
| [`templates/index.html.j2`](roles/nginx_vhosts/templates/index.html.j2) | Формирует страницу с именем сайта в заголовке `<h1>`. |
| [`handlers/main.yml`](roles/nginx_vhosts/handlers/main.yml) | Проверяет конфигурацию командой `nginx -t`, затем выполняет reload nginx. |

Для каждого сайта создаётся свой каталог `/var/www/ansible-lab6/<имя_сайта>/` и свой файл конфигурации в `/etc/nginx/sites-available/`. Сайт включается через символическую ссылку в `/etc/nginx/sites-enabled/`.

Обработчики запускаются при изменении конфигураций или ссылок. При изменении только статической HTML-страницы reload не требуется.

## 4. Проверка и развёртывание

### Проверка синтаксиса и целевой VM

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
```

В списке целей — один узел: `devops-node2`.

![Проверка синтаксиса и списка целей](<screenshots/Синтаксис и целевая ВМ.PNG>)

### Первый запуск

```bash
ansible-playbook -i inventory.ini site.yml
```

nginx уже был установлен. Роль создала каталоги, страницы и конфигурации для трёх сайтов, затем включила их. Обработчик проверки конфигурации завершился успешно, после чего nginx перечитал настройки.

```text
devops-node2 : ok=9  changed=5  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

`changed=5` — это четыре задачи, изменившие состояние целевой VM, и обработчик reload. Это не количество созданных файлов.

![Первый запуск роли, обработчики и PLAY RECAP](<screenshots/Развёртывание и handlers.PNG>)

### Повторный запуск

Тот же плейбук запущен повторно без изменения исходных файлов. Сводка повторного запуска приведена на скриншоте. Показатель `changed` позволяет проверить, пришлось ли роли снова менять уже настроенную машину.

![Сводка повторного запуска](<screenshots/Повторный запуск.PNG>)

## 5. Проверка трёх сайтов

С управляющей VM выполнены HTTP-запросы на один адрес — `192.168.150.4:80`. В каждом запросе менялось значение заголовка `Host`:

```bash
for site in mehmat.test fizfak.test etis.test; do
  printf '\n=== %s ===\n' "$site"
  curl -fsS --max-time 5 -H "Host: $site" http://192.168.150.4/ \
    | grep -F "<h1>$site</h1>"
done
```

| Заголовок `Host` | Полученный заголовок страницы |
|---|---|
| `mehmat.test` | `<h1>mehmat.test</h1>` |
| `fizfak.test` | `<h1>fizfak.test</h1>` |
| `etis.test` | `<h1>etis.test</h1>` |

Три разных заголовка подтверждают, что nginx выбирает нужный виртуальный сайт по имени из запроса, хотя IP-адрес и порт одинаковые. Для проверки не требовалось менять DNS или файл `hosts`.

![Ответы трёх виртуальных сайтов](<screenshots/Проверка трёх сайтов.PNG>)

## 6. GitHub Actions

В каталог `.github/workflows/` добавлены два сценария:

| Workflow | Назначение |
|---|---|
| [`DevOps course - first workflow`](.github/workflows/devops_course_pipeline.yml) | Выполняет тестовые команды, в том числе `uptime`, `pwd` и `whoami`, на runner GitHub. |
| [`Ansible lint`](.github/workflows/lint.yml) | Загружает код репозитория и запускает `ansible-lint` для `site.yml` и роли `nginx_vhosts`. |

Зафиксированы три успешных запуска в ветке `main`:

| Коммит | Workflow | Результат |
|---|---|---507cd72` | `DevOps course - first workflow` №2 | Успешно, 10 с |
| `507cd72` | `Ansible lint` №1 | Успешно, 25 с |

![Пробный workflow на GitHub](<screenshots/Пробный workflow GitHub.PNG>)

![Успешный запуск ansible-lint](<screenshots/Успешный ansible lint.PNG>)

Успешный запуск линтера подтверждает прохождение проверки кода в CI. Работу nginx на целевой VM подтверждают отдельно: сводка Ansible и ответы трёх сайтов.

## 7. Итог

На `devops-node2` одной ролью Ansible развёрнуты три виртуальных сайта nginx. Первый запуск завершился без ошибок, конфигурация прошла проверку и была перечитана nginx. Каждый сайт вернул свой заголовок при запросе с соответствующим `Host`. Оба сценария GitHub Actions успешно отработали.

## Структура репозитория

```text
devops_lab6/
├── .github/
│   └── workflows/
│       ├── devops_course_pipeline.yml
│       └── lint.yml
├── roles/
│   └── nginx_vhosts/
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           ├── index.html.j2
│           └── vhost.conf.j2
├── screenshots/
├── .gitignore
├── inventory.ini
├── site.yml
└── README.md
```

Приватные SSH-ключи, пароли и парольные фразы в репозиторий не добавляются.
