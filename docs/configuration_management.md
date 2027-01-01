## 24 Управление конфигурациями (Configuration Management) и IaC

!!! abstract ""
    [Ansible](#241-ansible) | [Шаблонизатор Jinja2](#242-шаблонизатор-jinja2) | [Ansible Molecule](#243-ansible-molecule) | [AWX](#244-awx) | [Terraform / OpenTofu](#245-terraform-opentofu)

Управление конфигурациями (*Configuration Management*) и подход *Infrastructure as Code* (IaC) позволяют декларативно описывать состояние серверов, сетевых устройств и облачной инфраструктуры, обеспечивая идемпотентность и повторяемость развёртывания.

---

### 24.1 Ansible

**Ansible** — безагентная система управления конфигурациями и оркестрации на базе Python. Подключение к управляемым узлам выполняется по стандартному протоколу SSH (для Linux/Unix) или WinRM (для Windows).

#### 24.1.1 Установка и настройка

Для установки требуется Python только на управляющем узле (*Control Node*); на целевых хостах (*Managed Nodes*) достаточно наличия Python 3 и SSH-сервера.

!!! example "Установка Ansible"
    **# apt update && apt install -y ansible**        - Debian / Astra Linux / Ubuntu  
    **# dnf install -y ansible-core**                         - RHEL / РЕД ОС / Fedora  
    **# pkg install -y py311-ansible**                        - FreeBSD  
    **$ pipx install --include-deps ansible**                 - Установка актуальной версии в изолированное окружение пользователя  
    **$ ansible --version**                                   - Проверить версию Ansible, путь к конфигу и версию Python  

Приоритет поиска конфигурационного файла `ansible.cfg`:

1. Переменная окружения `ANSIBLE_CONFIG`
2. `./ansible.cfg` (в текущем рабочем каталоге — рекомендуемый способ для проектов)
3. `~/.ansible.cfg` (в домашнем каталоге пользователя)
4. `/etc/ansible/ansible.cfg` (глобальный файл по умолчанию)

!!! note "Минимальный пример `ansible.cfg` в каталоге проекта"
    ```ini
    [defaults]
    inventory = ./inventory.ini
    remote_user = admin
    host_key_checking = False
    retry_files_enabled = False
    interpreter_python = auto_silent

    [privilege_escalation]
    become = True
    become_method = sudo
    become_user = root
    ```

#### 24.1.2 Инвентарь (Inventory)

Инвентарь описывает список управляемых хостов, их группировку и переменные. Поддерживаются форматы INI и YAML.

!!! note "Пример файла `inventory.ini`"
    ```ini
    [webservers]
    web01.example.com ansible_host=192.168.10.11
    web02.example.com ansible_host=192.168.10.12

    [dbservers]
    db01.example.com ansible_host=192.168.10.21

    [prod:children]
    webservers
    dbservers

    [prod:vars]
    ansible_ssh_private_key_file=~/.ssh/id_ed25519
    ntp_server=ntp.example.com
    ```

!!! example "Проверка и просмотр инвентаря"
    **$ ansible-inventory --graph**                           - Вывести дерево групп и хостов  
    **$ ansible-inventory --list**                            - Вывести весь инвентарь и переменные в формате JSON  
    **$ ansible-inventory --host web01.example.com**          - Показать все переменные, применённые к конкретному хосту  

---

### 24.2 Шаблонизатор Jinja2

**Jinja2** — мощный современный шаблонизатор для Python, который является неотъемлемой частью Ansible (через модуль `ansible.builtin.template`), а также широко используется в Docker, Kubernetes (Helm/Kustomize) и скриптах автоматизации для динамической генерации конфигурационных файлов.

#### 24.2.1 Основной синтаксис Jinja2

* `{{ variable }}` — вывод значения переменной или результата выражения.
* `{% statement %}` — управляющие конструкции (циклы, условия, макросы).
* `{# comment #}` — комментарий в шаблоне (не попадает в итоговый файл).

#### 24.2.2 Переменные и фильтры

Фильтры изменяют вывод переменных с помощью символа конвейера (`|`).

```jinja2
{# Вывод переменной с фильтром по умолчанию и приведением к верхнему регистру #}
ServerName {{ hostname | default('localhost') | upper }}

{# Работа со списками и словарями #}
Имя администратора: {{ admin.name }}
Количество ядер CPU: {{ ansible_processor_vcpus | int }}
```

Популярные фильтры Jinja2 / Ansible:
* `default(val)` — значение по умолчанию, если переменная не задана.
* `to_nice_json` / `to_nice_yaml` — красивое форматирование структур данных.
* `basename` / `dirname` — извлечение путей файлов.
* `regex_replace` — замена по регулярному выражению.
* `d` / `defined` / `undefined` — проверка существования переменных.

#### 24.2.3 Условия (`{% if %}`)

Позволяют управлять включением блоков конфигурации в зависимости от переменных хоста или группы.

```jinja2
# Конфигурация службы SSH
Port 22
PermitRootLogin {% if environment_type == 'prod' %}no{% else %}yes{% endif %}

{% if ansible_os_family == "Debian" %}
# Настройки для Debian / Ubuntu / Astra Linux
PackageCacheLimit 4096
{% elif ansible_os_family == "RedHat" %}
# Настройки для RHEL / РЕД ОС
PackageCacheLimit 8192
{% else %}
# Настройки по умолчанию
PackageCacheLimit 2048
{% endif %}
```

#### 24.2.4 Циклы (`{% for %}`)

Используются для обхода списков и словарей (например, при генерации записей виртуальных хостов, брандмауэра или пулов upstream).

```jinja2
# Список доверенных подсетей (сгенерировано через Jinja2)
{% for subnet in allowed_subnets %}
allow from {{ subnet }};
{% endfor %}

# Генерация upstream-серверов Nginx из списка в словаре
upstream backend_cluster {
    {% for server in backend_servers %}
    server {{ server.ip }}:{{ server.port }} weight={{ server.weight | default(1) }}{% if server.backup | default(false) %} backup{% endif %};
    {% endfor %}
}
```

Внутри циклов доступны полезные специальные переменные (локальные свойства):
* `loop.index` — индекс текущей итерации (начиная с 1).
* `loop.first` / `loop.last` — булевы флаги первого и последнего элементов.
* `loop.revindex` — обратный отсчет до конца цикла.

#### 24.2.5 Макросы (`{% macro %}`)

Макросы в Jinja2 работают аналогично функциям в языках программирования и позволяют избежать дублирования кода шаблонов.

```jinja2
{# Определение макроса для генерации параметров брандмауэра #}
{% macro fw_rule(port, proto="tcp", action="ACCEPT") %}
-A INPUT -p {{ proto }} --dport {{ port }} -j {{ action }}
{% endmacro %}

# Использование макроса
{{ fw_rule(80) }}
{{ fw_rule(443) }}
{{ fw_rule(53, proto="udp") }}
```

#### 24.2.6 Практический пример: Шаблон конфигурации `nginx.conf.j2`

Ниже представлен реальный шаблон конфигурации Nginx, использующий переменные Ansible, условия и циклы Jinja2:

```jinja2
user nginx;
worker_processes {{ ansible_processor_vcpus | default(1) }};
pid /run/nginx.pid;

events {
    worker_connections {{ nginx_worker_connections | default(1024) }};
    use epoll;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;

    # Логирование
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log {{ nginx_access_log_path | default('/var/log/nginx/access.log') }} main;
    error_log {{ nginx_error_log_path | default('/var/log/nginx/error.log') }} warn;

    {% if nginx_enable_gzip | default(true) %}
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
    {% endif %}

    server {
        listen {{ nginx_listen_port | default(80) }};
        server_name {{ nginx_server_name | default('localhost') }};

        root {{ nginx_web_root | default('/var/www/html') }};
        index index.html index.htm;

        location / {
            try_files $uri $uri/ =404;
        }

        {% if nginx_enable_status | default(false) %}
        location /nginx_status {
            stub_status;
            allow 127.0.0.1;
            deny all;
        }
        {% endif %}
    }
}
```

---

### 24.3 Ansible Molecule

**Molecule** — фреймворк для автоматизированного тестирования ролей и плейбуков Ansible в изолированных средах (Docker, Podman, Vagrant, облачные инстансы) перед выкаткой в продакшен.

!!! example "Установка и инициализация"
    **$ pipx install molecule molecule-plugins[docker]**      - Установить Molecule с драйвером Docker (или `[podman]`)  
    **$ molecule init role acme.nginx --driver-name docker**  - Создать новую роль с готовым сценарием тестирования `default`  

!!! example "Жизненный цикл тестирования роли"
    **$ molecule test**                                       - Запустить полный цикл: линтинг, создание контейнера, применение роли, тест идемпотентности, проверку и удаление  
    **$ molecule converge**                                   - Применить тестируемую роль к поднятому инстансу  
    **$ molecule idempotence**                                - Повторно прогнать роль и убедиться, что `changed=0`  
    **$ molecule verify**                                     - Запустить проверочные тесты (Ansible `assert` или `Testinfra`)  
    **$ molecule destroy**                                    - Удалить тестовые инстансы и очистить временные файлы  

---

### 24.4 AWX

**AWX** — веб-интерфейс, REST API и движок планирования задач для Ansible (открытая upstream-версия *Red Hat Ansible Automation Platform*). Позволяет централизованно управлять инвентарями, учётными данными, правами доступа (RBAC) и запускать плейбуки по расписанию или через вебхуки Git.

---

### 24.5 Terraform / OpenTofu

**Terraform** (и его полностью открытый форк **OpenTofu** с идентичным синтаксисом HCL) — инструмент декларативного управления инфраструктурой (*Infrastructure as Code*). В отличие от Ansible, который настраивает ОС и ПО внутри серверов, Terraform отвечает за создание и изменение самой инфраструктуры: виртуальных машин, сетей, балансировщиков, DNS-записей и баз данных.

!!! note "Пример описания ресурса (`main.tf`)"
    ```hcl
    terraform {
      required_providers {
        local = {
          source  = "hashicorp/local"
          version = "~> 2.5"
        }
      }
    }

    variable "env_name" {
      type    = string
      default = "prod"
    }

    resource "local_file" "app_config" {
      filename = "${path.module}/config_${var.env_name}.ini"
      content  = "environment = ${var.env_name}\n"
    }

    output "config_path" {
      value = local_file.app_config.filename
    }
    ```

!!! example "Базовый рабочий процесс"
    **$ terraform init**                                      - Инициализировать рабочий каталог, скачать провайдеры и модули  
    **$ terraform fmt -recursive**                            - Автоматически отформатировать все `.tf`-файлы  
    **$ terraform validate**                                  - Проверить синтаксис и согласованность  
    **$ terraform plan -out=tfplan**                          - Сформировать план изменений  
    **$ terraform apply tfplan**                              - Применить план изменений  
    **$ terraform destroy**                                   - Удалить всю инфраструктуру  
