# Лекция 6: Инфраструктура как Код (IaC) и управление конфигурациями

## Часть 1. Теоретическая часть

### 1.1. Что такое Infrastructure as Code (IaC)?

**IaC (Infrastructure as Code)** — это подход к управлению и предоставлению (provisioning) вычислительной инфраструктуры через машинно-читаемые конфигурационные файлы, а не через ручную настройку физических серверов или интерактивные интерфейсы.

**Ключевое определение:**
> **Provisioning** (предоставление ресурсов) — процесс выделения и настройки вычислительных ресурсов (серверов, сетей, хранилищ) под конкретные задачи.

**Аналогия из жизни:**
Представьте, что вы управляете сетью теплиц. Раньше вы ходили между ними с термометром и вручную крутили вентили, настраивая температуру и влажность. Это долго, подвержено ошибкам и зависит от вашего настроения. Теперь вы пишете **рецепт**: «В теплице №1 должно быть 22°C и 60% влажности, в теплице №2 — 25°C и 70%». Автоматическая система читает этот рецепт и поддерживает заданные параметры круглосуточно, одинаково и предсказуемо. IaC — это и есть такой «рецепт» для серверов.

**Зачем это нужно:**
- **Воспроизводимость** — одинаковый результат при каждом запуске
- **Версионность** — инфраструктуру можно хранить в Git
- **Аудит** — видно, кто и что изменил
- **Скорость** — развёртывание за минуты вместо дней
- **Масштабируемость** — управление 1000 серверов так же просто, как одного

```mermaid
flowchart LR
    A[Ручная настройка] -->|Традиционный подход| B[Серверы]
    C[Код в Git] -->|IaC подход| D[Автоматическое развёртывание]
    D --> B
    
    style A fill:#ffcccc
    style C fill:#ccffcc
    style D fill:#cce5ff
```

**Описание диаграммы:** Диаграмма сравнивает два подхода к управлению инфраструктурой. Красная зона — традиционный ручной подход, где администратор напрямую настраивает серверы. Зелёная и синяя зоны — подход IaC, где сначала код попадает в Git (систему контроля версий), затем автоматически разворачивается на серверы. Это обеспечивает предсказуемость и отслеживаемость изменений.

### 1.2. Декларативный vs Императивный подход

Это фундаментальное различие в парадигмах описания инфраструктуры.

**Определения:**

| Подход | Суть | Пример | Аналогия |
|--------|------|--------|----------|
| **Императивный** | Описывает **как** достичь цели — последовательность команд | Bash-скрипт: «создай папку, скопируй файл, перезапусти сервис» | Рецепт с пошаговой инструкцией: «нарежь лук, обжарь 5 минут, добавь морковь» |
| **Декларативный** | Описывает **что** должно получиться — конечное состояние | YAML-файл: «на сервере должен быть Python 3.11 и запущен Docker» | Фотография готового блюда — повар сам решает, как его приготовить |

**Пример императивного подхода (bash):**
```bash
#!/bin/bash
apt-get update
apt-get install -y docker.io
systemctl start docker
mkdir -p /opt/myapp
cp config.yml /opt/myapp/
docker run -d --name myapp myimage:latest
```

**Проблема:** Если запустить скрипт дважды, он сломается (папка уже существует, контейнер уже запущен). Скрипт не идемпотентен.

**Пример декларативного подхода (Ansible):**
```yaml
- hosts: all
  tasks:
    - name: Docker установлен
      apt:
        name: docker.io
        state: present
    - name: Контейнер запущен
      docker_container:
        name: myapp
        image: myimage:latest
        state: started
```

**Преимущество:** Запускайте этот код хоть 100 раз — результат всегда будет одинаковым. Ansible сам проверит, что уже сделано, и выполнит только недостающие шаги.

**Ключевой термин — идемпотентность:**
> **Идемпотентность** — свойство операции, при котором повторное её выполнение даёт тот же результат, что и однократное. В контексте IaC — сколько бы раз вы ни запустили плейбук, система придёт в одно и то же состояние.

```mermaid
flowchart TD
    A[Запуск скрипта] --> B{Состояние уже достигнуто?}
    B -->|Да - Императивный| C[Ошибка или дублирование]
    B -->|Да - Декларативный| D[Ничего не делаем]
    B -->|Нет| E[Выполняем изменения]
    E --> F[Целевое состояние]
    D --> F
    
    style C fill:#ffcccc
    style D fill:#ccffcc
    style F fill:#cce5ff
```

**Описание диаграммы:** Диаграмма показывает разницу между императивным и декларативным подходами при повторном запуске. Императивный скрипт при повторном запуске либо упадёт с ошибкой, либо создаст дубликаты. Декларативный инструмент проверит текущее состояние и, если цель уже достигнута, просто ничего не сделает.

### 1.3. Инструменты IaC: обзор ландшафта

Все инструменты IaC можно разделить на две большие категории:

```mermaid
mindmap
  root((IaC инструменты))
    Provisioning
      Terraform
      CloudFormation
      Pulumi
    Configuration Management
      Ansible
      Chef
      Puppet
      SaltStack
```

**Описание диаграммы:** Инструменты IaC делятся на две категории. **Provisioning-инструменты** (Terraform, CloudFormation) создают саму инфраструктуру — виртуальные машины, сети, базы данных. **Configuration Management-инструменты** (Ansible, Chef) настраивают уже созданные серверы — устанавливают пакеты, копируют файлы, запускают сервисы.

| Инструмент | Язык | Подход | Агент | Применение |
|------------|------|--------|-------|------------|
| **Terraform** | HCL | Декларативный | Нет | Создание облачной инфраструктуры |
| **Ansible** | YAML | Декларативный | Нет (SSH) | Настройка серверов |
| **Chef** | Ruby | Декларативный | Да | Настройка серверов (enterprise) |
| **Puppet** | Puppet DSL | Декларативный | Да | Настройка серверов (enterprise) |
| **Pulumi** | Python/Go/TS | Императивный | Нет | Создание облачной инфраструктуры |

**Почему Ansible так популярен?**
1. **Не требует агентов** — работает через обычный SSH
2. **Простой синтаксис** — YAML читают даже не-программисты
3. **Огромное сообщество** — тысячи готовых модулей
4. **Идемпотентность из коробки**

### 1.4. Архитектура Ansible

**Определения ключевых терминов Ansible:**

- **Control Node (управляющий узел)** — машина, с которой запускается Ansible. На ней установлен сам Ansible.
- **Managed Node (управляемый узел)** — сервер, которым управляет Ansible. На нём нужен только Python и SSH-доступ.
- **Inventory (инвентарь)** — файл со списком управляемых серверов.
- **Playbook (плейбук)** — YAML-файл с описанием желаемого состояния.
- **Play (плей)** — одна «игра» внутри плейбука — набор задач для группы хостов.
- **Task (задача)** — конкретное действие (установить пакет, скопировать файл).
- **Module (модуль)** — переиспользуемый блок кода, выполняющий задачу (`apt`, `copy`, `service`).
- **Handler (обработчик)** — специальная задача, которая запускается только по уведомлению (например, перезапуск сервиса после изменения конфига).

```mermaid
flowchart LR
    subgraph ControlNode[Control Node]
        A[Ansible Engine]
        B[Inventory]
        C[Playbooks]
    end
    
    subgraph ManagedNodes[Managed Nodes]
        D[Server 1<br/>Python + SSH]
        E[Server 2<br/>Python + SSH]
        F[Server 3<br/>Python + SSH]
    end
    
    A -->|SSH| D
    A -->|SSH| E
    A -->|SSH| F
    C --> A
    B --> A
    
    style ControlNode fill:#e1f5fe
    style ManagedNodes fill:#fff3e0
```

**Описание диаграммы:** Архитектура Ansible. Слева — управляющий узел с движком Ansible, инвентарём (список серверов) и плейбуками (описание задач). Справа — управляемые серверы, на которых нужны только Python и SSH-доступ. Ansible подключается по SSH, передаёт модули, выполняет их и собирает результаты.

### 1.5. Реальные кейсы использования IaC

**Кейс 1: Etsy**
Etsy (крупнейший маркетплейс хендмейда) использует IaC для воссоздания всего своего продакшен-окружения. В случае катастрофы они могут поднять всю инфраструктуру за **часы**, а не недели. Все конфигурации хранятся в Git, и любой инженер может развернуть копию продакшена для тестирования.

**Кейс 2: Netflix**
Netflix использует Spinnaker (инструмент CD) + Terraform для управления тысячами микросервисов. Каждый новый сервис разворачивается одинаково, а откат на предыдущую версию происходит в один клик.

**Кейс 3: Стартап на 5 разработчиков**
Даже маленькая команда выигрывает от IaC:
- Новый разработчик получает рабочее окружение за 15 минут
- Тестовое окружение идентично продакшену
- Можно легко переехать из одного облака в другое

### 1.6. Жизненный цикл инфраструктуры с IaC

```mermaid
sequenceDiagram
    participant Dev as Разработчик
    participant Git as Git-репозиторий
    participant CI as CI/CD Pipeline
    participant IaC as IaC инструмент
    participant Infra as Инфраструктура
    
    Dev->>Git: Пушит изменения в playbook
    Git->>CI: Триггерит pipeline
    CI->>CI: Валидация синтаксиса
    CI->>CI: Тесты (molecule, kitchen)
    CI->>IaC: Запуск ansible-playbook
    IaC->>Infra: Применяет конфигурацию
    Infra-->>IaC: Отчёт о состоянии
    IaC-->>CI: Результат выполнения
    CI-->>Dev: Уведомление об успехе/ошибке
```

**Описание диаграммы:** Последовательность действий при изменении инфраструктуры. Разработчик вносит изменения в код, пушит в Git. CI/CD-пайплайн автоматически проверяет синтаксис, запускает тесты и применяет изменения к инфраструктуре. В конце разработчик получает уведомление. Это и есть **GitOps** — подход, при котором Git является единственным источником истины для инфраструктуры.

---

## Часть 2. Практическая работа

### Задание 6.1: Установка Ansible и создание первого плейбука

Поскольку Google Colab работает в изолированном контейнере, мы будем использовать **локальное подключение** (`connection: local`). Это отличный способ изучить синтаксис Ansible без необходимости поднимать отдельные виртуальные машины.

> **Важно:** В реальном проекте вы бы подключались по SSH к удалённым серверам. Локальное подключение используется только для обучения.

```python
# -*- coding: utf-8 -*-
"""
Практическая работа 6: Infrastructure as Code с Ansible
========================================================
Цель: Научиться разворачивать Python-приложение с помощью Ansible.

В этом ноутбуке мы:
1. Установим Ansible
2. Создадим простое Flask-приложение
3. Напишем Ansible-плейбук для его развёртывания
4. Запустим плейбук и проверим результат
"""

# Шаг 1: Установка Ansible
# В Google Colab это делается через pip
import subprocess
import sys

def install_package(package):
    """Устанавливает Python-пакет через pip."""
    subprocess.check_call([sys.executable, "-m", "pip", "install", "-q", package])

print("Устанавливаем Ansible...")
install_package("ansible")

# Проверяем версию
result = subprocess.run(["ansible", "--version"], capture_output=True, text=True)
print(result.stdout.split('\n')[0])  # Первая строка с версией
```

### Задание 6.2: Создание структуры проекта

```python
import os
from pathlib import Path

# Создаём структуру проекта
project_dir = Path("/content/iac_practice")
app_dir = project_dir / "app"
templates_dir = project_dir / "templates"
playbooks_dir = project_dir / "playbooks"
inventory_dir = project_dir / "inventory"

for directory in [app_dir, templates_dir, playbooks_dir, inventory_dir]:
    directory.mkdir(parents=True, exist_ok=True)
    print(f"Создана директория: {directory}")

print("\nСтруктура проекта:")
print("""
iac_practice/
├── app/                  # Наше Python-приложение
│   └── app.py
├── templates/            # Шаблоны конфигураций (Jinja2)
│   └── app.service.j2
├── playbooks/            # Ansible-плейбуки
│   └── deploy.yml
└── inventory/            # Инвентарь серверов
    └── hosts.ini
""")
```

### Задание 6.3: Создание простого Flask-приложения

```python
# Создаём простое Flask-приложение
app_code = '''"""
Простое Flask-приложение для демонстрации IaC.
"""
from flask import Flask, jsonify
import datetime
import socket

app = Flask(__name__)

@app.route("/")
def index():
    """Главная страница с информацией о сервере."""
    return jsonify({
        "message": "Привет от IaC-практики!",
        "hostname": socket.gethostname(),
        "timestamp": datetime.datetime.now().isoformat(),
        "deployed_by": "Ansible"
    })

@app.route("/health")
def health():
    """Эндпоинт для проверки здоровья (healthcheck)."""
    return jsonify({"status": "healthy"}), 200

if __name__ == "__main__":
    # Запускаем на порту 5000
    app.run(host="0.0.0.0", port=5000)
'''

# Сохраняем код приложения
app_file = project_dir / "app" / "app.py"
app_file.write_text(app_code)
print(f"Приложение создано: {app_file}")

# Создаём requirements.txt
requirements = """Flask==3.0.0
"""
req_file = project_dir / "app" / "requirements.txt"
req_file.write_text(requirements)
print(f"Requirements созданы: {req_file}")
```

### Задание 6.4: Создание Ansible-инвентаря

**Инвентарь (Inventory)** — это файл со списком серверов, которыми будет управлять Ansible.

```python
# Создаём инвентарь для локального подключения
inventory_content = """# Инвентарь серверов для Ansible
# Формат: [группа]
#         хост параметры

[local]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3

[webservers]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3

# Пример для удалённых серверов (закомментировано):
# [production]
# web1.example.com ansible_user=deploy ansible_ssh_private_key_file=~/.ssh/id_rsa
# web2.example.com ansible_user=deploy
"""

inventory_file = inventory_dir / "hosts.ini"
inventory_file.write_text(inventory_content)
print(f"Инвентарь создан: {inventory_file}")
print("\nСодержимое инвентаря:")
print(inventory_content)
```

### Задание 6.5: Создание шаблона systemd-сервиса (Jinja2)

**Шаблон (Template)** в Ansible — это файл с переменными, которые подставляются при развёртывании. Ansible использует движок Jinja2.

```python
# Создаём шаблон systemd-сервиса
service_template = """[Unit]
Description={{ app_name }} - Flask Application
After=network.target

[Service]
Type=simple
User={{ app_user }}
WorkingDirectory={{ app_dir }}
ExecStart={{ python_path }} {{ app_dir }}/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
"""

template_file = templates_dir / "app.service.j2"
template_file.write_text(service_template)
print(f"Шаблон сервиса создан: {template_file}")
print("\nШаблон с переменными Jinja2:")
print(service_template)
print("\nПеременные {{ app_name }}, {{ app_user }} и др. будут подставлены Ansible")
```

### Задание 6.6: Написание Ansible-плейбука

Это **ключевой файл** всей практики. Плейбук описывает желаемое состояние системы.

```python
# Создаём Ansible-плейбук
playbook_content = """---
# Плейбук для развёртывания Flask-приложения
# Запуск: ansible-playbook -i inventory/hosts.ini playbooks/deploy.yml

- name: Развёртывание Flask-приложения
  hosts: webservers           # К какой группе серверов применять
  become: yes                 # Использовать sudo для привилегированных операций
  gather_facts: yes           # Собрать информацию о системе (OS, Python и т.д.)
  
  # Переменные, которые можно переопределить при запуске
  vars:
    app_name: "flask_iac_app"
    app_user: "root"          # В Colab мы root
    app_dir: "/opt/flask_app"
    python_path: "/usr/bin/python3"
    app_port: 5000
  
  tasks:
    # Задача 1: Установка системных зависимостей
    - name: Установка системных пакетов
      apt:
        name:
          - python3
          - python3-pip
          - python3-venv
        state: present
        update_cache: yes
      tags: [setup]
    
    # Задача 2: Создание директории приложения
    - name: Создание директории приложения
      file:
        path: "{{ app_dir }}"
        state: directory
        mode: '0755'
      tags: [deploy]
    
    # Задача 3: Копирование кода приложения
    - name: Копирование кода приложения
      copy:
        src: "../app/"
        dest: "{{ app_dir }}/"
        mode: '0644'
      tags: [deploy]
    
    # Задача 4: Установка Python-зависимостей
    - name: Установка Python-зависимостей
      pip:
        requirements: "{{ app_dir }}/requirements.txt"
        executable: pip3
      tags: [deploy]
    
    # Задача 5: Развёртывание systemd-сервиса из шаблона
    - name: Развёртывание systemd-сервиса
      template:
        src: "../templates/app.service.j2"
        dest: "/etc/systemd/system/{{ app_name }}.service"
        mode: '0644'
      notify: Перезапуск сервиса    # Уведомляем handler
      tags: [config]
    
    # Задача 6: Запуск и включение сервиса
    - name: Запуск и включение сервиса
      systemd:
        name: "{{ app_name }}"
        state: started
        enabled: yes
        daemon_reload: yes
      tags: [deploy]
    
    # Задача 7: Проверка работоспособности
    - name: Ожидание запуска приложения
      wait_for:
        port: "{{ app_port }}"
        timeout: 30
      tags: [verify]
    
    - name: Проверка health-эндпоинта
      uri:
        url: "http://localhost:{{ app_port }}/health"
        status_code: 200
      register: health_check
      tags: [verify]
    
    - name: Вывод результата
      debug:
        msg: "Приложение успешно развёрнуто! Status: {{ health_check.status }}"
      tags: [verify]
  
  # Handlers - задачи, выполняемые только при уведомлении
  handlers:
    - name: Перезапуск сервиса
      systemd:
        name: "{{ app_name }}"
        state: restarted
        daemon_reload: yes
"""

playbook_file = playbooks_dir / "deploy.yml"
playbook_file.write_text(playbook_content)
print(f"Плейбук создан: {playbook_file}")
print("\nСтруктура плейбука:")
print("""
├── vars:        Переменные (что настраиваем)
├── tasks:       Задачи (последовательность действий)
│   ├── apt:     Установка пакетов
│   ├── file:    Создание директорий
│   ├── copy:    Копирование файлов
│   ├── pip:     Установка Python-пакетов
│   ├── template: Развёртывание из шаблона
│   ├── systemd: Управление сервисами
│   ├── wait_for: Ожидание доступности
│   └── uri:     HTTP-запросы для проверки
└── handlers:    Обработчики (перезапуск при изменениях)
""")
```

### Задание 6.7: Запуск плейбука

```python
import subprocess

def run_command(cmd, cwd=None):
    """Запускает команду и выводит результат."""
    print(f"\nВыполняем: {cmd}")
    print("=" * 60)
    result = subprocess.run(
        cmd, 
        shell=True, 
        cwd=cwd or project_dir,
        capture_output=True, 
        text=True
    )
    print(result.stdout)
    if result.stderr:
        print("STDERR:", result.stderr)
    print("=" * 60)
    return result

# Сначала проверим синтаксис плейбука
print("Проверка синтаксиса плейбука...")
run_command("ansible-playbook -i inventory/hosts.ini playbooks/deploy.yml --syntax-check")
```

```python
# Теперь запускаем плейбук
print("Запуск плейбука развёртывания...")
result = run_command("ansible-playbook -i inventory/hosts.ini playbooks/deploy.yml -v")

# Проверяем результат
if result.returncode == 0:
    print("\nПлейбук выполнен успешно!")
else:
    print(f"\nОшибка выполнения. Код: {result.returncode}")
```

### Задание 6.8: Проверка результата

```python
import requests
import time

# Даём приложению время запуститься
time.sleep(2)

print("Проверяем развёрнутое приложение...")

try:
    # Проверяем главный эндпоинт
    response = requests.get("http://localhost:5000/")
    print(f"\nGET / (статус: {response.status_code})")
    print(response.json())
    
    # Проверяем healthcheck
    response = requests.get("http://localhost:5000/health")
    print(f"\nGET /health (статус: {response.status_code})")
    print(response.json())
    
    print("\nПриложение успешно развёрнуто через IaC!")
except Exception as e:
    print(f"Ошибка: {e}")
```

### Задание 6.9: Демонстрация идемпотентности

Запустим плейбук ещё раз — Ansible должен понять, что всё уже сделано.

```python
print("Повторный запуск плейбука (демонстрация идемпотентности)...")
print("Ожидаем, что Ansible НЕ будет выполнять задачи повторно.\n")

result = run_command("ansible-playbook -i inventory/hosts.ini playbooks/deploy.yml")

print("\nАнализ результата:")
print("""
Если в выводе вы видите 'ok' вместо 'changed' для большинства задач —
это означает, что Ansible обнаружил, что система уже в нужном состоянии,
и не стал выполнять изменения. Это и есть ИДЕМПОТЕНТНОСТЬ.

Ключевые статусы задач:
  ok      - задача выполнена, состояние не изменилось
  changed - задача выполнена, состояние изменилось
  skipped - задача пропущена (по условию)
  failed  - задача завершилась с ошибкой
""")
```

### Задание 6.10: Альтернатива на Python (Fabric)

Для тех, кто хочет увидеть императивный подход к автоматизации через SSH:

```python
# Устанавливаем Fabric - библиотеку для SSH-автоматизации
install_package("fabric")

fabric_script = '''"""
Императивный подход к автоматизации через Fabric.
Fabric использует SSH для выполнения команд на удалённых серверах.

В отличие от Ansible, это ИМПЕРАТИВНЫЙ подход:
мы описываем ПОСЛЕДОВАТЕЛЬНОСТЬ действий, а не целевое состояние.
'''

fabric_script += '''
"""
from fabric import Connection
from invoke import Context

# Для локального запуска используем локальный контекст
def deploy_local():
    """Развёртывание на локальной машине (для демонстрации)."""
    c = Context()  # Локальный контекст вместо Connection('host')
    
    print("Шаг 1: Установка зависимостей...")
    c.run("apt-get update -qq", hide=True)
    c.run("apt-get install -y -qq python3 python3-pip", hide=True)
    
    print("Шаг 2: Создание директории...")
    c.run("mkdir -p /opt/fabric_app")
    
    print("Шаг 3: Копирование файлов...")
    c.run("cp -r /content/iac_practice/app/* /opt/fabric_app/")
    
    print("Шаг 4: Установка Python-пакетов...")
    c.run("pip3 install -q -r /opt/fabric_app/requirements.txt")
    
    print("Готово!")

if __name__ == "__main__":
    deploy_local()
'''

fabric_file = project_dir / "deploy_fabric.py"
fabric_file.write_text(fabric_script)
print(f"Fabric-скрипт создан: {fabric_file}")

# Запускаем
result = subprocess.run(
    ["python3", str(fabric_file)],
    capture_output=True,
    text=True
)
print("\nРезультат выполнения Fabric:")
print(result.stdout)
```

---

## Часть 3. Сравнительный анализ

### Ansible vs Fabric

```mermaid
graph TB
    subgraph Ansible[Ansible - Декларативный]
        A1[Описываем СОСТОЯНИЕ]
        A2[Идемпотентность из коробки]
        A3[Модули для всего]
        A4[Богатый инвентарь]
    end
    
    subgraph Fabric[Fabric - Императивный]
        B1[Описываем КОМАНДЫ]
        B2[Нужна ручная проверка]
        B3[Только SSH-команды]
        B4[Простой код на Python]
    end
    
    A1 --> C[Когда использовать?]
    B1 --> C
    C --> D[Ansible: продакшен, сложные системы]
    C --> E[Fabric: быстрые скрипты, прототипы]
    
    style Ansible fill:#cce5ff
    style Fabric fill:#fff4e6
```

**Описание диаграммы:** Сравнение Ansible и Fabric. Ansible описывает желаемое состояние системы и идемпотентен — подходит для продакшена. Fabric описывает последовательность команд — проще для понимания, но требует ручной проверки состояний.

---

## Задания для самостоятельной работы

### Задание 1 (базовое)
Модифицируйте плейбук так, чтобы он:
- Устанавливал Nginx как reverse proxy
- Настраивал Nginx для проксирования запросов на Flask-приложение
- Открывал порт 80

### Задание 2 (продвинутое)
Добавьте в плейбук:
- Ротацию логов через logrotate
- Мониторинг через простой healthcheck-скрипт
- Резервное копирование конфигурации

### Задание 3 (исследовательское)
Изучите документацию по модулю `docker_container` в Ansible и перепишите плейбук так, чтобы приложение запускалось в Docker-контейнере вместо systemd-сервиса.

---

## Ключевые выводы

1. **IaC превращает инфраструктуру в код** — её можно версионировать, тестировать и ревьюить
2. **Декларативный подход лучше императивного** для инфраструктуры — он идемпотентен и предсказуем
3. **Ansible** — отличный инструмент для начала: простой синтаксис, нет агентов, огромное сообщество
4. **Идемпотентность** — ключевое свойство IaC-инструментов: повторный запуск не ломает систему
5. **Git + IaC = GitOps** — современный подход к управлению инфраструктурой

---

## Дополнительные материалы

- [Официальная документация Ansible](https://docs.ansible.com/)
- [Ansible для DevOps (книга)](https://www.ansible.com/resources/ebooks/ansible-devops)
- [Molecule — тестирование Ansible-ролей](https://molecule.readthedocs.io/)
- [Terraform для сравнения](https://developer.hashicorp.com/terraform/docs)
