# Лекция №5. CI/CD: строим «завод-автомат» для учебного проекта `todo-api`

**Курс:** Управление изменениями и релизами программных систем
**Тема:** Непрерывная интеграция и непрерывная доставка. Pipeline as Code на GitLab CI.

---

## Содержание

0. Описание лекции
1. Мотивация: почему «ручной сборщик» — это риск для бизнеса
2. Базовые понятия: CI, CD (Delivery), CD (Deployment), Pipeline as Code
3. Архитектура GitLab CI: из чего состоит конвейер
4. Проектируем конвейер для `todo-api`: стадии, ворота качества, теги, окружения
5. Готовим репозиторий: код, тесты и «локальный конвейер» на Python
6. Собираем `.gitlab-ci.yml` по кирпичикам (+ полный файл)
7. Runner'ы на учебном VPS: установка и безопасность
8. Эксплуатация конвейера: отладка и типовые ошибки
9. Связь с управлением изменениями и релизами: gates, traceability, DORA, откат
10. Приложение: тот же конвейер на GitHub Actions
11. Практическая работа №5: задание, критерии, автопроверка
12. Самопроверка, глоссарий, литература, мостик к лекции 6

---

## 0. Паспорт лекции

### 0.1. Место в курсе

| Лекция | Что построили | Роль студента |
| :--- | :--- | :--- |
| Л1–Л2 | Git, ветки, коммиты, `pyproject.toml`, структура проекта | Разработчик |
| Л3 | FastAPI-приложение `todo-api`, модульные тесты `pytest` | Разработчик + тестировщик |
| Л4 | `Dockerfile`, multi-stage сборка, `docker-compose.yml`, скрипт `build_and_push.py` | **Оператор упаковочного станка** |
| **Л5 (сегодня)** | **`.gitlab-ci.yml`, runner'ы, автоматические тесты → сборка → сканирование → деплой на staging → ручной релиз в production** | **Инженер-автоматизатор** |
| Л6+ | Стратегии деплоя (blue-green, canary), feature flags, мониторинг релиза | Release-инженер |

### 0.2. Цели обучения (learning outcomes)

После лекции и практики студент **сможет**:

1. Объяснить разницу между CI, Continuous Delivery и Continuous Deployment и привести пример каждой.
2. Прочитать и написать `.gitlab-ci.yml`: `stages`, `jobs`, `rules`, `needs`, `artifacts`, `cache`, `environment`.
3. Настроить runner (Docker executor + DinD) и понять, где физически выполняется каждая job.
4. Построить сквозной конвейер: `git push` → линтер → тесты → сборка образа → push в Registry → сканирование → автодеплой на staging → smoke-тест → **ручное подтверждение** → production.
5. Выполнить откат релиза через повторный деплой предыдущего иммутабельного тега.
6. Связать элементы пайплайна с процессом управления изменениями: заявка на изменение, ворота качества, авторизация релиза, план отката, трассируемость.

### 0.3. Что должно быть готово после Л4 (чек-лист предусловий)

- [ ] Репозиторий `todo-api` в вашем GitLab (учебный инстанс на VPS).
- [ ] Приложение запускается: `uvicorn app.main:app`.
- [ ] Тесты проходят локально: `pytest`.
- [ ] `Dockerfile` собирает образ, контейнер отвечает на `/health`.
- [ ] Есть `pyproject.toml` с версией и `scripts/build_and_push.py` из Л4.
- [ ] Docker установлен на вашей машине и на учебном VPS.


> **Методика.** Начинайте с боли, а не с инструментов. Студент должен сначала *захотеть* робота, и только потом увидеть YAML. Словаopening-а ниже — готовый скрипт.

---

## 1. Мотивация: почему «ручной сборщик» — это риск для бизнеса

### 1.1. Вступительное слово студентам

> «На прошлой лекции вы научились упаковывать пиццу в идеальную вакуумную коробку — Docker-образ. Но представьте: вы единственный повар в ресторане на 1000 гостей, и рядом ещё 50 поваров, которые каждые пять минут приносят новое тесто. Вы физически не сможете вручную запускать `pytest` и `docker build` на каждое изменение. Вы устанете, забудете тесты — и в продакшен уедет сломанный релиз.
>
> Сегодня мы уволим себя с должности "ручного сборщика" и наймём робота. Мы напишем ему инструкцию — **Pipeline as Code** — и робот (GitLab Runner) будет сам следить за репозиторием: на каждый `git push` прогонять тесты, вызывать ваш Dockerfile из Л4, класть образ в реестр и говорить: "Хозяин, всё готово, можно деплоить". А кнопку "отгрузить в production" мы пока оставим человеку — и я объясню, почему это не трусость, а **управление изменениями**.»

### 1.2. Реальный кейс: Knight Capital, 1 августа 2012

Финансовая компания Knight Capital делала деплой торгового алгоритма **вручную, копированием кода на 8 серверов**. Инженер пропустил один сервер. На нём осталась старая, давно выведенная из эксплуатации функция «Power Peg», которая активировалась по тому же флагу, что и новая логика. Итог:

- за **45 минут** компания потеряла **~440 млн долларов**;
- не было автоматической проверки консистентности серверов;
- не было кнопки отката — вместо него выкатили ещё одну «исправляющую» версию, которая сделала хуже;
- компания фактически перестала существовать как независимая (поглощена конкурентами).

**Вывод для нас:** проблема была не в Docker и не в коде. Проблема была в **процессе доставки изменения**: ручные шаги, отсутствие единого артефакта, отсутствие автоматических ворот качества и плана отката. Именно это лечит CI/CD.

> **Методика.** Спросите аудиторию: «Какой один автоматический шаг мог бы остановить катастрофу?» Ожидаемые ответы: проверка одинаковой версии на всех серверах (иммутабельный артефакт), автоматический smoke-тест после деплоя, kill switch / откат. Запишите ответы на доске — в пункт9 мы вернёмся к ним и покажем, где каждый из них живёт в нашем YAML.

### 1.3. Расширяем аналогию фабрики пицц

Из Л4 у нас есть упаковочный станок. Сегодня достраиваем завод:

| Станция завода | Что делает | Инструмент в Л5 |
| :--- | :--- | :--- |
|  Датчик на проходной | Замечает новое тесто (код) | Триггер: `git push` / Merge Request |
|  ОТК №1: внешний вид | Быстрые дешёвые проверки: форма, запах | Линтер `ruff`, аудит зависимостей `pip-audit` |
|  ОТК №2: лаборатория | Дорогие проверки: состав, вкус | `pytest` + покрытие |
|  Упаковочный цех (Л4!) | Вакуумная упаковка в стандартную коробку | `docker build` + push в Registry |
|  Санитарная инспекция | Ищет заражение в готовой упаковке | Сканер образа `Trivy` |
|  Погрузка и доставка | Отвозит партию в тестовый магазин | Деплой на **staging** |
|  Дегустатор | Пробует пиццу из магазина, а не с конвейера | **Smoke-тест** живого сервиса |
|  Директор | Подписывает накладную на сеть магазинов | **Manual job** → production |
|  Отзыв партии | Возвращает прошлую проверенную партию | **Rollback** предыдущего тега |

Ключевая мысль: **Л4 дала стандарт упаковки. Л5 даёт дисциплину и скорость — стандарт применяется автоматически при каждом изменении, без участия человека.**

### 1.4. Диаграмма: взаимосвязь лекций 4 и 5

```mermaid
flowchart TD
    subgraph L4[" Лекция 4: инструмент упаковки (Docker)"]
        A["Python-код + Dockerfile"] -->|"docker build (вручную или скриптом)"| B["Docker Image"]
        B -->|"docker run (вручную)"| C["Локальный контейнер"]
    end

    subgraph L5["⚙️ Лекция 5: завод-автомат (CI/CD)"]
        D["git push / Merge Request"] --> E["GitLab создаёт Pipeline"]
        E --> F["lint: ruff + pip-audit"]
        F --> G["test: pytest + coverage"]
        G --> H["build: вызывает Dockerfile из Л4"]
        H --> I["scan: Trivy"]
        I --> J["staging: автодеплой + smoke"]
        J --> K["production: manual gate "]
    end

    H -.->|"переиспользует"| A
    B -.->|"тот же артефакт, теперь в Registry"| H

    style L4 fill:#e3f2fd,stroke:#1565c0
    style L5 fill:#e8f5e9,stroke:#2e7d32
```

**Что показано и как читать.** Синий блок — изолированный навык из Л4: человек сам создаёт артефакт (образ). Зелёный блок — оркестрация: пайплайн выступает «дирижёром» и на стадии `build` вызывает ровно те же команды, что студент раньше набирал руками. Пунктирные стрелки — переиспользование: мы **не переписываем** Dockerfile и логику сборки, мы **встраиваем** их в конвейер. Обратите внимание: в Л5 образ не остаётся на ноутбуке — он попадает в Registry (реестр) и travels дальше по стадиям до production.

---

## 2. Базовые понятия: CI, CD (Delivery), CD (Deployment)

Каждый термин ниже определён при первом появлении — так студент может конспектировать, не гугля.

> **CI (Continuous Integration, непрерывная интеграция)** — практика, при которой разработчики часто (минимум ежедневно) вливают изменения в общую ветку, и **каждое вливание автоматически проверяется** сборкой и тестами.
> *Зачем:* ловить конфликты и поломки через минуты, а не через недели. *Пример:* два разработчика независимо поменяли модель `Task`; CI обнаружит несовместимость в день изменения, а не в «интеграционную пятницу» перед релизом.

Историческая справка: термин ввёл Гради Буч в 1990-х, канонизировал Мартин Фаулер (статья «Continuous Integration», 2006). До CI команды жили в режиме **«integration hell»**: недели автономной разработки, потом недели болезненного слияния. Аналогия: 50 поваров весь день лепят пиццы по своим рецептам, а в 18:00 пытаются собрать из этого один банкет — против того, чтобы сверяться каждые 10 минут.

> **CD (Continuous Delivery, непрерывная доставка)** — развитие CI: каждое изменение, прошедшее проверки, **автоматически доводится до состояния «готово к релизу»** (образ в реестре, задеплоенный staging), но кнопку «в production» нажимает человек.
> *Зачем:* релиз становится рутинным бизнес-решением, а не техническим подвигом. *Пример:* наш конвейер сегодня — именно Continuous Delivery.

> **CD (Continuous Deployment, непрерывное развёртывание)** — то же самое, но **и кнопка production автоматическая**: каждое зелёное изменение уезжает пользователям без человека.
> *Зачем:* максимальная скорость при зрелых автотестах и мониторинге. *Пример:* Etsy в начале 2010-х делала десятки деплоев в день; типичный SaaS с feature flags.

| Уровень | Тесты авто | Сборка авто | Деплой staging авто | Деплой production авто | Кто решает о релизе |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CI | ✅ | ✅/– | ❌ | ❌ | человек, вручную, редко |
| Continuous **Delivery** | ✅ | ✅ | ✅ | ❌ (кнопка) | человек, но в один клик |
| Continuous **Deployment** | ✅ | ✅ | ✅ | ✅ | процесс (качество ворот) |

> 🎓 **Методика.** Типичная ошибка студентов — путать два «CD». Дайте мнемонику: **Delivery — «доставили до двери, звонит курьер» (нужно открыть), Deployment — «дверь открыли за вас»**. И подчеркните: в regulated-средах (банки, медицина, наш курс про управление изменениями) почти всегда Delivery — потому что нужен **акт авторизации изменения**.

> **Pipeline (пайплайн, конвейер)** — описанная в коде последовательность автоматических шагов обработки изменения: проверки → сборка → публикация → развёртывание.
> *Пример:* весь наш `.gitlab-ci.yml` — это один пайплайн с шестью стадиями.

> **Pipeline as Code** — принцип хранения конфигурации конвейера в репозитории рядом с кодом (файл `.gitlab-ci.yml`), а не в настройках веб-интерфейса.
> *Зачем:* конвейер версионируется, ревьюится в MR, откатывается вместе с кодом, воспроизводим на другом сервере. *Аналогия:* рецепт конвейера лежит в той же книге, что и рецепт пиццы, а не в голове шеф-повара.

> **YAML (YAML Ain't Markup Language)** — человекочитаемый формат конфигурации на отступах (без табов!).
> *Зачем:* на нём описываются пайплайны GitLab CI, GitHub Actions, docker-compose, Kubernetes. *Пример:* `stages: [lint, test]` — список из двух стадий.

---

## 3. Архитектура GitLab CI: из чего состоит конвейер

### 3.1. Участники системы

> **GitLab Server** — «мозг»: хранит репозиторий, замечает события (`push`, MR, тег, расписание), создаёт пайплайны, раздаёт задания, собирает статусы и отчёты. Сам job'ы **не выполняет**.

> **Runner (раннер)** — «руки»: агент-исполнитель, установленный на какой-то машине (наш учебный VPS, сервер компании, Kubernetes). Опрашивает GitLab, берёт job, выполняет её скрипт, возвращает лог и статус.
> *Аналогия:* GitLab — диспетчер завода, Runner — робот-станок в цехе.

> **Executor (экзекьютор)** — режим, в котором runner выполняет job: `shell` (прямо на хосте), `docker` (каждая job — в свежем контейнере), `kubernetes` (pod на кластер).
> *Зачем:* изоляция и воспроизводимость. Мы будем использовать **два runner'а**: `docker`-executor для проверок/сборки и `shell`-executor с тегом `deploy` для деплоя на VPS.

> **Job (джоба, задание)** — минимальная единица работы: именованный набор команд (`script`) плюс метаданные (стадия, образ, правила запуска, артефакты).
> *Пример:* job `unit-tests` = «в контейнере python:3.12 поставить зависимости и выполнить pytest».

> **Stage (стадия)** — группа job'ов, выполняемых на одном «этаже» конвейера. Job'ы внутри стадии — **параллельно**; следующая стадия — только если предыдущая зелёная (**fail fast**).
> *Пример:* `ruff` и `pip-audit` — обе в стадии `lint`, работают одновременно.

> **Fail fast («падай быстро»)** — принцип: дешёвые и быстрые проверки раньше дорогих; при первом падении конвейер останавливается.
> *Зачем:* обратная связь за 30 секунд (линтер), а не за 10 минут (сборка+скан). *Аналогия:* ОТК проверяет форму пиццы до того, как её 20 минут запекают.

### 3.2. Диаграмма: анатомия нашего пайплайна

```mermaid
flowchart LR
    subgraph PRE[".pre"]
        V["prepare-version<br/>(читает pyproject.toml)"]
    end
    subgraph S1["stage: lint"]
        L1["ruff<br/>(стиль и ошибки)"]
        L2["pip-audit<br/>(уязвимости зависимостей)"]
    end
    subgraph S2["stage: test"]
        T1["unit-tests<br/>(pytest + coverage + junit)"]
    end
    subgraph S3["stage: build"]
        B1["build-image<br/>(docker build + push)"]
    end
    subgraph S4["stage: scan"]
        SC["trivy-scan<br/>(CVE в образе)"]
    end
    subgraph S5["stage: staging"]
        D1["deploy-staging"] -->|"needs"| D2["smoke-staging"]
    end
    subgraph S6["stage: production"]
        P1["deploy-production<br/> manual"] -->|"needs"| P2["smoke-production"]
    end

    V --> S1 --> S2 --> S3 --> S4 --> S5 --> S6

    style PRE fill:#fff8e1,stroke:#f9a825
    style S6 fill:#fce4ec,stroke:#c2185b
```

**Что показано и как читать.** Слева направо — стадии в порядке fail-fast: сначала дешёвые проверки, потом дорогая сборка, потом доставка. Внутри `lint` две job'ы идут параллельно (ромб не нужен — просто две коробки на одном этаже). Жёлтый `.pre` — встроенная «нулевая» стадия GitLab: там мы один раз вычисляем версию и раздаём её всем последующим job'ам. Розовая production-стадия содержит manual job — конвейер дойдёт до неё и **остановится ждать человека**. Пунктир `needs` внутри staging означает: smoke запустится сразу после деплоя, не дожидаясь ничего другого (об этом в пункт3.5).

### 3.3. Артефакты, кеш, переменные — три способа передать данные

> **Artifact (артефакт)** — файл-результат job'ы, который GitLab сохраняет и передаёт дальше по конвейеру или отдаёт людям: отчёты тестов, покрытие, собранный бинарник. Потеря артефакта = потеря результата.
> *Пример:* `reports/junit.xml` — GitLab покажет упавшие тесты прямо в виджете MR.

> **Cache (кеш)** — вспомогательные файлы для **ускорения** повторных запусков: скачанные pip-пакеты, слои сборки. Потеря кеша = только потеря времени, результат не меняется.
> *Пример:* `.cache/pip` — вторая job'а ставит зависимости за 5 секунд вместо 60.

| Критерий | Artifacts | Cache |
| :--- | :--- | :--- |
| Назначение | результат для людей/следующих стадий | ускоритель |
| Можно потерять? | нет, это данные | да, только медленнее |
| Передаётся между job'ами? | да, по стадиям или через `needs` | нет, «лучшая попытка» переиспользовать |
| Виден в UI? | да, скачивается | нет |
| Аналогия фабрики | накладная и сертификат качества партии | склад тары рядом со станком |

> **Переменные окружения CI** — именованные значения, доступные в скриптах job'ы: `$CI_COMMIT_SHA`, `$VERSION`, секреты. Бывают **predefined** (встроены GitLab) и **custom** (Settings → CI/CD → Variables).

Ключевые predefined-переменные, которые используем сегодня:

| Переменная | Что содержит | Где используем |
| :--- | :--- | :--- |
| `CI_COMMIT_SHA` / `CI_COMMIT_SHORT_SHA` | полный / короткий (8 симв.) хеш коммита | тег образа, трассируемость |
| `CI_COMMIT_BRANCH` | имя ветки (пусто в MR-пайплайнах!) | `rules` |
| `CI_PIPELINE_SOURCE` | чем запущен пайплайн: `push`, `merge_request_event`, `schedule`, `web` | `workflow:rules` |
| `CI_REGISTRY`, `CI_REGISTRY_IMAGE` | адрес реестра и путь образа проекта | логин, теги, push |
| `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD` | временные креды job'ы (живут только на время job) | `docker login` |
| `CI_PROJECT_DIR` | путь к склонированному репо внутри job | кеш pip |
| `CI_OPEN_MERGE_REQUESTS` | список открытых MR для ветки | защита от дублей пайплайнов |

> **Masked variable** — переменная, значение которой GitLab вырезает из логов (`[MASKED]`). **Protected variable** — доступна только job'ам на защищённых ветках/тегах (например, `main`).
> *Зачем:* секреты деплоя не утекают в лог и не доступны пайплайнам из произвольных веток. *Пример:* пароль от прод-хоста — masked + protected.

### 3.4. Диаграмма: полный цикл от push до production (sequence)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Разработчик
    participant GL as GitLab Server
    participant RD as Runner (docker executor)
    participant REG as Container Registry
    participant RS as Runner (shell, deploy)
    participant ST as Staging :8080
    participant PR as Production :8000

    Dev->>GL: git push (ветка main)
    GL->>GL: создать pipeline по .gitlab-ci.yml
    GL->>RD: job prepare-version / lint / test
    RD-->>GL: статусы + junit/coverage артефакты
    GL->>RD: job build-image
    RD->>RD: docker build (Dockerfile из Л4)
    RD->>REG: docker push registry/todo-api:0.5.0-abc1234
    GL->>RD: job trivy-scan
    RD->>REG: pull образа, анализ CVE
    GL->>RS: job deploy-staging
    RS->>REG: docker compose pull
    RS->>ST: docker compose up -d --wait
    GL->>RD: job smoke-staging
    RD->>ST: GET /health (ожидаем version=0.5.0)
    ST-->>RD: 200 OK
    GL-->>Dev: pipeline "blocked": ждёт кнопку 
    Dev->>GL: нажимает deploy-production (авторизация релиза)
    GL->>RS: job deploy-production
    RS->>PR: docker compose up -d --wait (тот же тег!)
    GL->>RD: job smoke-production
    RD->>PR: GET /health
    PR-->>RD: 200 OK
    GL-->>Dev: pipeline success 
```

**Что показано и как читать.** Это диаграмма последовательности: время идёт сверху вниз, стрелки — взаимодействия участников. Обратите внимание на три вещи: (1) GitLab только **раздаёт** задания — работают runner'ы; (2) в Registry кладётся **один** образ, и staging, и production берут **один и тот же тег** — мы не пересобираем код между средами (принцип «build once, deploy many»); (3) между смоуком staging и деплоем production есть человеческая пауза — это и есть акт авторизации изменения.
*Аналогия:* диспетчер (GitLab) не стоит у станка; он выдаёт наряды роботам (runner'ам), а партия пиццы (образ) едет в тестовый магазин и в сеть магазинов **одна и та же**, с одинаковым номером партии.

### 3.5. Ещё четыре термина, без которых YAML не прочитать

> **Rules (правила запуска)** — условия, при которых job попадает в пайплайн: `if: $CI_COMMIT_BRANCH == "main"`, `when: manual`, `when: never`.
> *Зачем:* деплой не должен запускаться из чужой ветки; тяжёлые job'ы — только там, где нужны.

> **needs (DAG, directed acyclic graph — направленный ациклический граф)** — явная зависимость job'ы от другой job'ы вместо ожидания всей стадии.
> *Зачем:* ускорение (smoke стартует сразу после своего деплоя) и точная передача артефактов. *Пример:* `smoke-staging: needs: [deploy-staging]`.

> **Environment (окружение)** — именованная цель деплоя в GitLab (`staging`, `production`) с URL, историей деплоев и кнопкой повторного развёртывания.
> *Зачем:* видеть, **какая версия где живёт**, и откатываться в один клик. Это встроенный «журнал изменений сред».

> **resource_group** — мьютекс: гарантирует, что job'ы одной группы не выполняются параллельно.
> *Зачем:* два деплоя в production одновременно ведет к состоянию гонки гонка в итоге ошибки в релизе и конфликты в файлах. *Аналогия:* одна погрузочная рампа — фуры по очереди.

> **DinD (Docker-in-Docker)** — приём, когда job сама собирает Docker-образы: рядом с job-контейнером поднимается сервис-контейнер с Docker-демоном (`docker:dind`), а CLI в job ходит к нему по TLS.
> *Зачем:* runner с docker-executor'ом сам «внутри контейнера», и чтобы собрать образ, нужен демон. Подробности и схема — пункт6.4.

---

## 4. Проектируем конвейер для `todo-api`

### 4.1. Ворота качества (quality gates)

> **Quality gate (ворота качества)** — формализованный критерий, без выполнения которого изменение не проходит дальше по конвейеру.
> *Зачем:* превращает «кажется, код нормальный» в измеримое правило. *Пример:* «покрытие ≥ 80%», «нет CVE уровня HIGH/CRITICAL», «smoke на staging зелёный».

Наши ворота для учебного проекта:

| Стадия | Ворота | Инструмент | Цена проверки |
| :--- | :--- | :--- | :--- |
| lint | стиль и явные ошибки; известные уязвимости зависимостей | `ruff`, `pip-audit` | ~30 сек |
| test | все тесты зелёные, покрытие ≥ 80% | `pytest`, `pytest-cov` | ~1–2 мин |
| build | образ собирается и попадает в Registry с иммутабельным тегом | Docker (Л4) | ~2–3 мин |
| scan | нет HIGH/CRITICAL CVE в образе | `Trivy` | ~1–2 мин |
| staging | сервис поднялся и отвечает правильную версию | `deploy.py` + `smoke_test.py` | ~1 мин |
| production | **человек авторизовал релиз** + smoke | manual job | пауза |

> **Линтер (linter)** — статический анализатор кода без его запуска: ищет неиспользуемые импорты, ошибки типов «на глаз», нарушения стиля. *Пример:* `ruff` найдёт `import os`, который вы забыли удалить, за 0.2 секунды.
> **CVE (Common Vulnerabilities and Exposures)** — публичный каталог известных уязвимостей с идентификаторами вида `CVE-2024-1234`. Сканеры сверяют версии пакетов в образе с этим каталогом.

### 4.2. Версионирование и теги образов

> **SemVer (Semantic Versioning, семантическое версионирование)** — схема `MAJOR.MINOR.PATCH`: ломающие изменения / новая функциональность / исправления. *Пример:* добавили поле `done` — `0.5.0 → 0.6.0`; починили валидацию — `0.5.0 → 0.5.1`.

> **Иммутабельный тег (immutable tag)** — тег образа, который никогда не перезаписывается. *Пример:* `0.5.0-abc1234` (версия + короткий SHA коммита).
> **Почему не `latest`:** `latest` — это «плавающая» наклейка. Если staging и production ссылаются на `latest`, вы не знаете, что именно запущено, и не можете откатиться («откатиться на latest» — бессмыслица). Knight Capital — ровно про это.

Правило курса: **деплоим только тег `версия-хеш`**; тег `версия` пушим для людей; `latest` не используем вовсе.

Трассируемость: коммит `abc1234` → образ `todo-api:0.5.0-abc1234` → запись деплоя в Environment `production`. По любой проблеме в проде мы за минуту отвечаем: «какой код, кто влил, какой MR, кто нажал релиз».

### 4.3. Диаграмма: жизненный цикл изменения (главная диаграмма курса)

```mermaid
flowchart TD
    I["Issue: задача/дефект"] --> BR["Ветка feature/..."]
    BR --> C["Коммиты + локальный прогон<br/>scripts/ci_local.py"]
    C --> MR["Merge Request (заявка на изменение)"]
    MR --> P1{"MR-pipeline:<br/>lint+test зелёные?"}
    P1 -- нет --> FIX["Чиним, новый push"] --> P1
    P1 -- да --> REV{"Ревьюер approve?"}
    REV -- нет --> FIX
    REV -- да --> M["Merge в main"]
    M --> P2["main pipeline:<br/>build → scan → staging → smoke"]
    P2 --> G{"Smoke staging OK?"}
    G -- нет --> FIX
    G -- да --> APPR["Manual gate:<br/>авторизация релиза (аналог CAB)"]
    APPR --> PROD["Деплой production<br/>(тот же тег образа)"]
    PROD --> SM{"Smoke production OK?"}
    SM -- да --> DONE[" Релиз завершён,<br/>запись в Environments"]
    SM -- нет --> RB[" Rollback:<br/>re-deploy предыдущего тега"]
    RB --> DONE

    style APPR fill:#fce4ec,stroke:#c2185b
    style RB fill:#fff3e0,stroke:#e65100
    style DONE fill:#e8f5e9,stroke:#2e7d32
```

**Что показано и как читать.** Это путь одного изменения от идеи до production — и одновременно **процесс управления изменениями**, выраженный в коде. Ромбы — ворота качества и решения. Красный узел — точка авторизации человеком; оранжевый — план отката, который существует **до** релиза, а не придумывается во время пожара. Петля «чиним → новый push» показывает: красная job — это не катастрофа, а штатная обратная связь.
*Аналогия:* заявка на изменение рецепта → дегустационная комиссия (автотесты) → шеф-ревьюер → тестовый магазин → директор подписывает_network-релиз → при жалобах партия отзывается и возвращается прошлая.

> **Методика.** Попросите студентов найти на диаграмме ответы на вопросы из пункт1.2 про Knight Capital: единый артефакт (узел PROD, «тот же тег»), проверка после деплоя (SM), откат (RB). Это связывает мотивацию с инженерией.

### 4.4. Триггеры: когда какой пайплайн запускается

> **Merge Request (MR)** — заявка на слияние ветки в целевую (в GitHub называется Pull Request, PR): место для ревью, обсуждения и автоматических проверок. MR — это **заявка на изменение** в терминах управления изменениями.

```mermaid
gitGraph
    commit id: "base"
    branch feature/validation
    commit id: "feat: validate title"
    commit id: "test: 422 case"
    checkout main
    merge feature/validation id: "MR !12 merged"
    commit id: "bump version" tag: "v0.5.0"
```

**Что показано и как читать.** Ветка `feature/validation` живёт отдельно; на каждый её push (при открытом MR) запускается **MR-pipeline** — только lint+test, без сборки и деплоя. После merge в `main` запускается **полный main-pipeline** вплоть до manual gate. Тег `v0.5.0` — маркер релиза. Правило курса: **в main нельзя пушить напрямую** — только через MR с зелёным пайплайном и approve (настраивается в Settings → Repository → Protected branches и Merge request approvals).

---

## 5. Готовим репозиторий: код, тесты и «локальный конвейер» на Python

### 5.1. Целевая структура репозитория

```text
todo-api/
├── app/
│   ├── __init__.py          # версия из метаданных пакета
│   ├── config.py            # настройки (pydantic-settings)
│   ├── db.py                # SQLite: схема и соединение
│   ├── repository.py        # операции с задачами
│   ├── schemas.py           # Pydantic-модели
│   ├── main.py              # фабрика приложения + /health
│   └── routers/tasks.py     # эндпоинты /tasks
├── tests/
│   ├── conftest.py          # фикстуры: изолированная тестовая БД
│   ├── test_health.py
│   ├── test_tasks_api.py
│   ├── test_repository.py
│   └── test_ci_config.py    # мета-тесты пайплайна (пункт11, автопроверка)
├── scripts/
│   ├── version.py           # единый источник версии
│   ├── build_and_push.py    # из Л4, улучшен: аргументы, теги, --push
│   ├── ci_local.py          # НОВОЕ: локальная эмуляция конвейера
│   ├── deploy.py            # НОВОЕ: деплой через docker compose
│   └── smoke_test.py        # НОВОЕ: проверка живого сервиса
├── Dockerfile               # Л4 (multi-stage)
├── docker-compose.yml       # Л4, параметризован образом и портом
├── .dockerignore
├── pyproject.toml           # единый источник правды: версия, зависимости, настройки
└── .gitlab-ci.yml           # НОВОЕ: конвейер
```

**Методологический принцип Л5:** YAML — тонкий дирижёр, вся содержательная логика — в Python-скриптах. Плюсы: скрипт можно запустить и отладить локально, он одинаково работает в GitLab и GitHub Actions, его можно покрыть тестами. YAML не должен содержать `grep`-хаков.

### 5.2. `pyproject.toml` — единый источник правды

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "todo-api"
version = "0.5.0"                      # ← ЕДИНСТВЕННОЕ место, где живёт версия
description = "Учебный REST API списка задач"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115,<1.0",
    "uvicorn[standard]>=0.30,<1.0",
    "pydantic-settings>=2.4,<3.0",
]

[project.optional-dependencies]
dev = [                                 # ставится как: pip install -e ".[dev]"
    "pytest>=8.2,<9.0",
    "pytest-cov>=5.0",
    "httpx>=0.27",                      # нужен TestClient из FastAPI
    "ruff>=0.6",
    "pip-audit>=2.7",
    "pyyaml>=6.0",                      # для мета-тестов .gitlab-ci.yml
]

[tool.setuptools.packages.find]
include = ["app*"]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]     # ошибки, стиль, импорты, апгрейды, баг-паттерны

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --strict-markers"
junit_family = "xunit2"

[tool.coverage.run]
source = ["app"]
branch = true

[tool.coverage.report]
fail_under = 80                         # ← ворота качества: покрытие не ниже 80%
show_missing = true
```

Пояснения:
- **`-e` (editable install)** — установка пакета в режиме «ссылка на исходники»: код меняется без переустановки. После `pip install -e .` метаданные версии доступны через `importlib.metadata`.
- **`fail_under = 80`** — pytest-cov вернёт ненулевой код выхода, если покрытие ниже порога → job покраснеет → ворота закрыты. Настройка живёт в репозитории, а не в голове преподавателя.

### 5.3. Приложение (компактно, но полностью)

`app/__init__.py`:
```python
"""Версия приложения берётся из метаданных установленного пакета.
Единый источник — pyproject.toml. Требует `pip install -e .` (или установку в Docker)."""
from importlib.metadata import PackageNotFoundError, version

try:
    __version__ = version("todo-api")
except PackageNotFoundError:          # запуск без установки (например, голый git clone)
    __version__ = "0.0.0.dev0"
```

`app/config.py`:
```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Настройки читаются из переменных окружения с префиксом TODO_.
    Пример: TODO_DB_PATH=/data/todo.db"""
    model_config = SettingsConfigDict(env_prefix="TODO_")
    db_path: str = "todo.db"
    api_title: str = "Todo API"


def get_settings() -> Settings:
    return Settings()
```

`app/db.py`:
```python
import sqlite3
from pathlib import Path

SCHEMA = """
CREATE TABLE IF NOT EXISTS tasks (
    id    INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT    NOT NULL,
    done  INTEGER NOT NULL DEFAULT 0
);
"""


def init_db(db_path: str) -> None:
    """Создаёт файл БД и таблицу, если их нет. Идемпотентно."""
    Path(db_path).parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA)


def connect(db_path: str) -> sqlite3.Connection:
    conn = sqlite3.connect(db_path)
    conn.row_factory = sqlite3.Row    # строки как словари: row["title"]
    return conn
```

`app/repository.py`:
```python
import sqlite3


def _to_dict(row: sqlite3.Row) -> dict:
    return {"id": row["id"], "title": row["title"], "done": bool(row["done"])}


def add_task(conn: sqlite3.Connection, title: str) -> dict:
    cur = conn.execute("INSERT INTO tasks (title) VALUES (?)", (title,))
    conn.commit()
    return get_task(conn, cur.lastrowid)


def get_task(conn: sqlite3.Connection, task_id: int) -> dict | None:
    row = conn.execute("SELECT * FROM tasks WHERE id = ?", (task_id,)).fetchone()
    return _to_dict(row) if row else None


def list_tasks(conn: sqlite3.Connection) -> list[dict]:
    rows = conn.execute("SELECT * FROM tasks ORDER BY id").fetchall()
    return [_to_dict(r) for r in rows]


def complete_task(conn: sqlite3.Connection, task_id: int) -> bool:
    cur = conn.execute("UPDATE tasks SET done = 1 WHERE id = ?", (task_id,))
    conn.commit()
    return cur.rowcount > 0
```

`app/schemas.py`:
```python
from pydantic import BaseModel, Field


class TaskCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)   # валидация = часть контракта API


class Task(TaskCreate):
    id: int
    done: bool = False
```

`app/routers/tasks.py`:
```python
from fastapi import APIRouter, Depends, HTTPException, Request

from app import repository
from app.db import connect
from app.schemas import Task, TaskCreate

router = APIRouter(prefix="/tasks", tags=["tasks"])


def get_conn(request: Request):
    """Зависимость (dependency): соединение на время запроса, гарантированно закрывается."""
    conn = connect(request.app.state.settings.db_path)
    try:
        yield conn
    finally:
        conn.close()


@router.post("", response_model=Task, status_code=201)
def create_task(payload: TaskCreate, conn=Depends(get_conn)):
    return repository.add_task(conn, payload.title)


@router.get("", response_model=list[Task])
def get_tasks(conn=Depends(get_conn)):
    return repository.list_tasks(conn)


@router.post("/{task_id}/complete", response_model=Task)
def complete_task(task_id: int, conn=Depends(get_conn)):
    if not repository.complete_task(conn, task_id):
        raise HTTPException(status_code=404, detail="Task not found")
    return repository.get_task(conn, task_id)
```

`app/main.py`:
```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app import __version__
from app.config import Settings, get_settings
from app.db import init_db
from app.routers.tasks import router as tasks_router


def create_app(settings: Settings | None = None) -> FastAPI:
    """Фабрика приложения: позволяет тестам подменять настройки (например, путь к БД)."""
    settings = settings or get_settings()

    @asynccontextmanager
    async def lifespan(app: FastAPI):
        init_db(settings.db_path)      # выполняется при старте (и в TestClient!)
        yield

    app = FastAPI(title=settings.api_title, version=__version__, lifespan=lifespan)
    app.state.settings = settings
    app.include_router(tasks_router)

    @app.get("/health")
    def health():
        """Эндпоинт живости: используется Docker healthcheck'ом и smoke-тестами."""
        return {"status": "ok", "version": __version__}

    return app


app = create_app()   # точка входа для uvicorn app.main:app
```

### 5.4. Тесты: модульные, изолированные, с отдельной тестовой БД

`tests/conftest.py`:
```python
import pytest
from fastapi.testclient import TestClient

from app.config import Settings
from app.main import create_app


@pytest.fixture()
def client(tmp_path):
    """Каждый тест получает СВОЮ тестовую БД todo_tests.db во временном каталоге.
    - tmp_path уникален для каждого теста → полная изоляция и переинициализация;
    - рабочая БД todo.db никогда не трогается тестами;
    - каталог удаляется pytest'ом автоматически."""
    settings = Settings(db_path=str(tmp_path / "todo_tests.db"))
    app = create_app(settings)
    with TestClient(app) as c:   # контекст запускает lifespan → init_db
        yield c
```

`tests/test_health.py`:
```python
def test_health_returns_ok(client):
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"


def test_health_reports_version(client):
    assert client.get("/health").json()["version"]  # непустая строка версии
```

`tests/test_tasks_api.py`:
```python
def test_create_task_returns_201(client):
    r = client.post("/tasks", json={"title": "Купить молоко"})
    assert r.status_code == 201
    body = r.json()
    assert body["title"] == "Купить молоко"
    assert body["done"] is False
    assert body["id"] > 0


def test_list_tasks_contains_created(client):
    client.post("/tasks", json={"title": "Задача A"})
    r = client.get("/tasks")
    assert r.status_code == 200
    assert [t["title"] for t in r.json()] == ["Задача A"]


def test_complete_task(client):
    task_id = client.post("/tasks", json={"title": "Задача B"}).json()["id"]
    r = client.post(f"/tasks/{task_id}/complete")
    assert r.status_code == 200
    assert r.json()["done"] is True


def test_complete_missing_task_returns_404(client):
    assert client.post("/tasks/999/complete").status_code == 404


def test_empty_title_rejected_with_422(client):
    assert client.post("/tasks", json={"title": ""}).status_code == 422
```

`tests/test_repository.py`:
```python
from app.db import connect, init_db
from app.repository import add_task, complete_task, list_tasks


def test_repository_roundtrip(tmp_path):
    db = str(tmp_path / "todo_tests.db")
    init_db(db)
    conn = connect(db)
    try:
        created = add_task(conn, "unit-задача")
        assert created["done"] is False
        assert complete_task(conn, created["id"]) is True
        assert list_tasks(conn)[0]["done"] is True
    finally:
        conn.close()


def test_complete_unknown_id_returns_false(tmp_path):
    db = str(tmp_path / "todo_tests.db")
    init_db(db)
    conn = connect(db)
    try:
        assert complete_task(conn, 12345) is False
    finally:
        conn.close()
```

>  **Методика.** Подчеркните два правила, которые CI сделает обязательными: (1) **отдельная тестовая БД** (`todo_tests.db` во временном каталоге), рабочая БД не трогается никогда; (2) **каждый тест — отдельный файл/функция со своей фикстурой**, без «одного большого теста на всё». В конвейере параллельные job'ы и повторные запуски безжалостно вскрывают скрытые зависимости между тестами.

### 5.5. `scripts/version.py` — версия без grep-хаков

```python
"""Печатает версию проекта из pyproject.toml.
Зачем: в CI нужна переменная VERSION. Парсить TOML регулярками/grep — хрупко
(кавычки, пробелы, несколько полей version). tomllib (Python 3.11+) — надёжно.
Использование:  VERSION=$(python scripts/version.py)"""
import tomllib
from pathlib import Path


def get_version() -> str:
    pyproject = Path(__file__).resolve().parent.parent / "pyproject.toml"
    data = tomllib.loads(pyproject.read_text(encoding="utf-8"))
    return data["project"]["version"]


if __name__ == "__main__":
    print(get_version())
```

### 5.6. `scripts/build_and_push.py` — апгрейд скрипта из Л4

```python
"""Сборка Docker-образа и (опционально) push в реестр.
Л4: скрипт запускался вручную. Л5: тот же скрипт вызывает job build-image.
Логика НЕ дублируется в YAML — YAML лишь передаёт аргументы.

Примеры:
  python scripts/build_and_push.py                          # локально: todo-api:0.5.0 + :<sha>
  python scripts/build_and_push.py --registry registry.example.com/group/todo-api \
      --tag 0.5.0-abc1234 --tag 0.5.0 --push                # как в CI
"""
import argparse
import os
import subprocess
import tomllib
from pathlib import Path


def project_version() -> str:
    pyproject = Path(__file__).resolve().parent.parent / "pyproject.toml"
    return tomllib.loads(pyproject.read_text(encoding="utf-8"))["project"]["version"]


def git_short_sha() -> str:
    """В CI берём готовую переменную, локально — спрашиваем git."""
    if sha := os.environ.get("CI_COMMIT_SHORT_SHA"):
        return sha
    result = subprocess.run(
        ["git", "rev-parse", "--short=8", "HEAD"],
        capture_output=True, text=True, check=True,
    )
    return result.stdout.strip()


def run(cmd: list[str]) -> None:
    """Печатаем команду (видно в логе CI) и выполняем; check=True → падение при ошибке."""
    print("+", " ".join(cmd), flush=True)
    subprocess.run(cmd, check=True)


def main() -> None:
    parser = argparse.ArgumentParser(description="Build (and push) todo-api image")
    parser.add_argument("--registry", default=os.environ.get("CI_REGISTRY_IMAGE", "todo-api"),
                        help="Полный путь образа без тега")
    parser.add_argument("--tag", action="append", dest="tags",
                        help="Тег (можно несколько). По умолчанию: версия и короткий SHA")
    parser.add_argument("--push", action="store_true", help="Пушить после сборки")
    args = parser.parse_args()

    tags = args.tags or [project_version(), git_short_sha()]
    full_refs = [f"{args.registry}:{tag}" for tag in tags]

    # Одна сборка — несколько тегов: docker build -t ref1 -t ref2 .
    build_cmd = ["docker", "build"]
    for ref in full_refs:
        build_cmd += ["-t", ref]
    build_cmd.append(".")
    run(build_cmd)

    if args.push:
        for ref in full_refs:
            run(["docker", "push", ref])

    print("\nГотово. Образы:")
    print("\n".join(full_refs))


if __name__ == "__main__":
    main()
```

### 5.7. `scripts/ci_local.py` — «конвейер на ноутбуке»

Педагогический мост: студент сначала видит конвейер как **Python-программу**, потом понимает, что YAML — то же самое, только исполняется удалённо по событию.

```python
"""Локальная эмуляция CI-конвейера: те же стадии и команды, что в .gitlab-ci.yml.
Зачем: (1) отладка до push; (2) понимание, что pipeline — это просто
упорядоченные команды с fail-fast. Только stdlib — работает в любом venv.

Запуск:  python scripts/ci_local.py            # lint → test → build (без push)
         python scripts/ci_local.py --with-audit
"""
import argparse
import subprocess
import sys
import time
from pathlib import Path

REPORTS = Path("reports")


def stages(with_audit: bool) -> list[tuple[str, list[list[str]]]]:
    """Каждая стадия — имя + список команд. Порядок = порядок ворот качества."""
    py = sys.executable  # тот же интерпретатор, что запустил скрипт (venv-safe)
    result = [
        ("lint", [
            [py, "-m", "ruff", "check", "app", "tests", "scripts"],
            [py, "-m", "ruff", "format", "--check", "app", "tests", "scripts"],
        ]),
        ("test", [
            [py, "-m", "pytest",
             f"--junitxml={REPORTS}/junit.xml",
             "--cov=app", f"--cov-report=xml:{REPORTS}/coverage.xml", "--cov-report=term"],
        ]),
        ("build", [
            [py, "scripts/build_and_push.py"],   # без --push: локальная сборка
        ]),
    ]
    if with_audit:
        result.insert(1, ("audit", [[py, "-m", "pip_audit"]]))
    return result


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--with-audit", action="store_true", help="Добавить pip-audit (нужна сеть)")
    args = parser.parse_args()

    REPORTS.mkdir(exist_ok=True)
    summary: list[tuple[str, str, float]] = []

    for name, commands in stages(args.with_audit):
        print(f"\n{'=' * 60}\n▶ STAGE: {name}\n{'=' * 60}", flush=True)
        start = time.perf_counter()
        for cmd in commands:
            print("+", " ".join(cmd), flush=True)
            code = subprocess.run(cmd).returncode
            if code != 0:  # fail fast — как в GitLab: следующая стадия не начнётся
                elapsed = time.perf_counter() - start
                summary.append((name, "FAILED", elapsed))
                _print_summary(summary)
                return code
        summary.append((name, "ok", time.perf_counter() - start))

    _print_summary(summary)
    return 0


def _print_summary(summary: list[tuple[str, str, float]]) -> None:
    print(f"\n{'STAGE':<12} {'STATUS':<8} {'TIME':>8}")
    for name, status, elapsed in summary:
        print(f"{name:<12} {status:<8} {elapsed:>7.1f}s")


if __name__ == "__main__":
    sys.exit(main())
```

**Соответствие «локальный скрипт → YAML»:**

| `ci_local.py` | Job в `.gitlab-ci.yml` | Отличие |
| :--- | :--- | :--- |
| стадия `lint` | `ruff` | в CI — свежий контейнер и кеш pip |
| стадия `test` | `unit-tests` | в CI — артефакты junit/coverage в UI |
| стадия `build` | `build-image` | в CI — DinD, логин в Registry, `--push` |
| запуск: студент руками | запуск: GitLab по `git push` | **главное отличие Л4→Л5** |

---

## 6. Собираем `.gitlab-ci.yml` по кирпичикам

### 6.1. Каркас: стадии и защита от дублей (`workflow`)

```yaml
stages: [lint, test, build, scan, staging, production]

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"   # MR-пайплайн: да
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never                                        # ветка с открытым MR: не дублировать
    - if: $CI_COMMIT_BRANCH                              # остальные ветки: да
    - if: $CI_COMMIT_TAG                                 # теги: да
```

> **workflow:rules** — фильтр на уровне всего пайплайна: создаётся он вообще или нет.
> *Зачем:* без него push в ветку с открытым MR создаёт **два** пайплайна (branch + MR) — двойная нагрузка на runner и путаница в статусах. Вторая строка — канонический паттерн GitLab «не дублировать».

### 6.2. Шаблон python-job: `extends`, образ, кеш

```yaml
default:
  interruptible: true          # новый push отменяет устаревший пайплайн (экономия runner'а)
  retry:
    max: 2
    when: [runner_system_failure, stuck_or_timeout_failure]   # ретрай только инфраструктурных сбоев, НЕ тестов

.python:                        # скрытый шаблон (имя с точки) — не job, заготовка
  image: python:3.12-slim
  variables:
    PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"   # кеш ОБЯЗАН лежать внутри каталога проекта
    PIP_DISABLE_PIP_VERSION_CHECK: "1"
  cache:
    key:
      files: [pyproject.toml]   # ключ меняется при изменении зависимостей
    paths: [.cache/pip]
  before_script:
    - pip install -e ".[dev]"   # устанавливаем пакет + dev-зависимости; версия доступна через metadata
```

Термины:
> **extends** — наследование job'ы от шаблона (GitLab-нативная альтернатива YAML-якорям): меньше копипасты.
> **interruptible** — job можно автоматически отменить, если пришло более свежее изменение той же ветки. *Аналогия:* робот выбрасывает недоделанную партию, если рецепт уже обновили.
> **retry (typed)** — автоповтор только при сбоях инфраструктуры. Никогда не ретрайте упавшие тесты — это маскировка дефекта («flaky test» — отдельная болезнь, лечится, а не прячется).

### 6.3. Job'ы проверок: lint и test

```yaml
prepare-version:
  stage: .pre                   # встроенная стадия ДО всех остальных
  image: python:3.12-slim
  script:
    - VERSION=$(python scripts/version.py)
    - echo "VERSION=$VERSION" >> build.env
    - echo "IMAGE_TAG=$VERSION-$CI_COMMIT_SHORT_SHA" >> build.env
    - cat build.env
  artifacts:
    reports:
      dotenv: build.env         # переменные из файла автоматически доступны всем следующим job'ам
    expire_in: 1 day

ruff:
  stage: lint
  extends: .python
  script:
    - ruff check app tests scripts
    - ruff format --check app tests scripts

pip-audit:
  stage: lint
  extends: .python
  script:
    - pip-audit                 # сверяет установленные пакеты с базой CVE; exit 1 при находках

unit-tests:
  stage: test
  extends: .python
  script:
    - pytest --junitxml=reports/junit.xml
             --cov=app --cov-report=xml:reports/coverage.xml --cov-report=term
  coverage: '/^TOTAL.+?(\d+\%)$/'      # GitLab вытащит % покрытия из лога
  artifacts:
    when: always                        # ВАЖНО: отчёты нужны и при падении — чтобы видеть, ЧТО упало
    expire_in: 1 week
    paths: [reports/]
    reports:
      junit: reports/junit.xml          # виджет упавших тестов прямо в MR
      coverage_report:
        coverage_format: cobertura
        path: reports/coverage.xml      # подсветка непокрытых строк в diff MR
```

Новые термины:
> **dotenv-артефакт** — файл `KEY=VALUE`, объявленный как `artifacts:reports:dotenv`; GitLab превращает его в переменные окружения для последующих job. *Зачем:* один раз посчитали версию — всеjob'ы знают `$VERSION` и `$IMAGE_TAG`. *Важно:* если у job'ы есть `needs`, dotenv-переменные приходят **только от job'ов, перечисленных в needs** (частая ловушка, см. пункт8).
> **JUnit XML** — стандартный формат отчёта о тестах, понятный всем CI-системам. *Зачем:* GitLab показывает «test 422 failed» в MR без чтения логов.
> **Cobertura** — стандартный формат отчёта покрытия; GitLab подсвечивает непокрытые строки прямо в diff.

### 6.4. Сборка образа: DinD изнутри

```yaml
build-image:
  stage: build
  image: docker:27               # ВНИМАНИЕ: это образ JOB'ы (CLI), а не нашего приложения!
  services:
    - docker:27-dind             # рядом поднимается контейнер с Docker-демоном
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_VERIFY: "1"
    DOCKER_CERT_PATH: "/certs/client"
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - for i in $(seq 1 30); do docker info && break || sleep 1; done   # ждём демон
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - apk add --no-cache python3          # в alpine-образе docker нет Python — ставим для нашего скрипта
    - python3 scripts/build_and_push.py
        --registry "$CI_REGISTRY_IMAGE"
        --tag "$IMAGE_TAG" --tag "$VERSION" --push
  rules:
    - if: $CI_COMMIT_BRANCH == "main"     # собираем и пушим ТОЛЬКО из main
```

```mermaid
flowchart LR
    subgraph HOST["Учебный VPS (runner, docker executor)"]
        subgraph JOB["Job-контейнер: docker:27"]
            CLI["docker CLI + наш build_and_push.py"]
        end
        subgraph SVC["Service-контейнер: docker:27-dind (privileged)"]
            D["dockerd — демон сборки"]
        end
        VOL["Общий том /certs<br/>(TLS-сертификаты)"]
        CLI -- "TLS, tcp://docker:2376" --> D
        VOL --- CLI
        VOL --- SVC
    end
    D -- "docker push" --> REG["GitLab Container Registry<br/>todo-api:0.5.0-abc1234"]

    style SVC fill:#fff3e0,stroke:#e65100
```

**Что показано и как читать.** Job и сервис — два контейнера на одном хосте. Демон живёт в сервисном контейнере (оранжевый), CLI в job-контейнере ходит к нему по TLS через общий том с сертификатами. Демон собирает слои и пушит в Registry.
*Аналогия:* упаковочный станок (демон) стоит в отдельном цехе, оператор (CLI) подаёт команды по защищённой линии, а ключи от цеха лежат в общем сейфе (/certs).

> **Container Registry (реестр контейнеров)** — хранилище Docker-образов с адресацией `registry/группа/проект:тег`. В GitLab встроен, включается в настройках проекта. *Зачем:* единая «полка готовых партий», откуда staging и production забирают один и тот же образ.

**Безопасность и альтернативы DinD:** сервис `dind` требует `privileged = true` у runner'а — это ослабление изоляции, допустимо на учебном доверенном VPS. Альтернативы (определения для кругозора): **socket binding** — проброс `/var/run/docker.sock` хоста в job (проще, но job получает контроль над демоном хоста — ещё опаснее); **Kaniko** — сборка образа без демона, в непривилегированном контейнере (production-практика для Kubernetes). В Л5 используем DinD как самый наглядный.

### 6.5. Сканирование образа

> **Trivy** — open-source сканер уязвимостей (CVE) в образах, файловых системах и зависимостях. *Зачем:* «санитарная инспекция» готовой упаковки: проверяем не только наш код, но и системные библиотеки базового образа.

```yaml
trivy-scan:
  stage: scan
  image:
    name: aquasec/trivy:0.58.0
    entrypoint: [""]            # у образа свой entrypoint — обнуляем, иначе script не выполнится
  variables:
    TRIVY_USERNAME: "$CI_REGISTRY_USER"
    TRIVY_PASSWORD: "$CI_REGISTRY_PASSWORD"
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL --no-progress
        "$CI_REGISTRY_IMAGE:$IMAGE_TAG"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  allow_failure: true           # на старте курса — предупреждение; в пункт11 ужесточим
```

> **allow_failure: true** — job может покраснеть, не заваливая пайплайн (в UI — оранжевый предупреждающий статус). *Зачем:* мягкое внедрение нового ворота качества: сначала команда привыкает чинить находки, потом делаем `false`. Это приём **постепенного ужесточения политики релизов**.

### 6.6. Деплой: `docker-compose.yml`, `deploy.py`, `smoke_test.py`

Параметризованный compose (эволюция файла из Л4):

```yaml
# docker-compose.yml
services:
  api:
    image: "${IMAGE_NAME:?set by scripts/deploy.py}:${IMAGE_TAG:?set by scripts/deploy.py}"
    ports:
      - "${HOST_PORT:-8000}:8000"
    environment:
      TODO_DB_PATH: /data/todo.db
    volumes:
      - todo_data:/data
    restart: unless-stopped
    healthcheck:
      # в slim-образе нет curl — проверяем Python'ом (весь код курса на Python!)
      test: ["CMD", "python", "-c",
             "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health', timeout=3).status==200 else 1)"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  todo_data:
```

`scripts/deploy.py`:
```python
"""Деплой todo-api через docker compose. Вызывается job'ами deploy-staging/production.
Идемпотентен: повторный запуск с тем же тегом ничего не ломает.
Откат = тот же скрипт с предыдущим тегом: --image registry/todo-api:0.4.0-oldsha

Требует: docker login в реестр (делается в job до вызова скрипта),
docker compose v2 (флаг --wait ждёт прохождения healthcheck)."""
import argparse
import subprocess
from pathlib import Path

PORTS = {"staging": "8080", "production": "8000"}   # два окружения на одном учебном VPS


def run(cmd: list[str]) -> None:
    print("+", " ".join(cmd), flush=True)
    subprocess.run(cmd, check=True)


def main() -> None:
    parser = argparse.ArgumentParser(description="Deploy todo-api via docker compose")
    parser.add_argument("--environment", required=True, choices=PORTS)
    parser.add_argument("--image", required=True, help="Полная ссылка: registry/path:tag")
    args = parser.parse_args()

    name, tag = args.image.rsplit(":", 1)

    # Отдельный env-файл и project-name на окружение → staging и production изолированы
    # (свои контейнеры, свои тома, свои порты) даже на одной машине.
    env_file = Path(f".env.{args.environment}")
    env_file.write_text(
        f"IMAGE_NAME={name}\nIMAGE_TAG={tag}\nHOST_PORT={PORTS[args.environment]}\n",
        encoding="utf-8",
    )
    base = ["docker", "compose",
            "--project-name", f"todo-{args.environment}",
            "--env-file", str(env_file),
            "-f", "docker-compose.yml"]

    run(base + ["pull"])                          # тянем ИММУТАБЛЬНЫЙ тег из Registry
    run(base + ["up", "-d", "--wait", "--remove-orphans"])  # --wait = ждём healthcheck
    run(base + ["ps"])
    print(f"\nOK: {args.environment} → {name}:{tag} (порт {PORTS[args.environment]})")


if __name__ == "__main__":
    main()
```

`scripts/smoke_test.py`:
```python
"""Smoke-тест ЖИВОГО сервиса после деплоя: /health отвечает ok и версия совпадает.
Только stdlib → запускается в python:3.12-slim без установки зависимостей.
Код выхода 0 — успех, 1 — провал (валит job'у).

> Smoke-тест («дымовой») — минимальная проверка «включили — дым не пошёл»:
> сервис жив, отвечает, версия та. Не заменяет функциональные тесты!
> Аналогия: дегустатор пробует пиццу ИЗ МАГАЗИНА, а не半成品 с конвейера."""
import argparse
import json
import sys
import time
import urllib.request


def fetch_health(base_url: str, timeout: float = 3.0) -> dict:
    with urllib.request.urlopen(f"{base_url}/health", timeout=timeout) as resp:
        return json.loads(resp.read().decode("utf-8"))


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--base-url", required=True)          # http://host:8080
    parser.add_argument("--expected-version", default=None)   # $VERSION из CI
    parser.add_argument("--timeout", type=float, default=60)  # общий бюджет ожидания
    parser.add_argument("--interval", type=float, default=2)
    args = parser.parse_args()

    deadline = time.monotonic() + args.timeout
    attempt = 0
    while time.monotonic() < deadline:
        attempt += 1
        try:
            body = fetch_health(args.base_url)
            if body.get("status") != "ok":
                raise ValueError(f"status={body.get('status')!r}")
            if args.expected_version and body.get("version") != args.expected_version:
                raise ValueError(
                    f"версия {body.get('version')!r} != ожидаемой {args.expected_version!r}"
                )
            print(f"OK (попытка {attempt}): {body}")
            return 0
        except Exception as exc:
            # показываем прогресс: студент видит, что скрипт ждёт, а не завис
            print(f"попытка {attempt}: ещё не готово ({exc}); жду {args.interval}s", flush=True)
            time.sleep(args.interval)

    print(f"FAIL: сервис {args.base_url} не прошёл smoke за {args.timeout}s", file=sys.stderr)
    return 1


if __name__ == "__main__":
    sys.exit(main())
```

Job'ы деплоя и смоука:

```yaml
deploy-staging:
  stage: staging
  tags: [deploy]                # едет на shell-runner на VPS (см. пункт7)
  environment:
    name: staging
    url: http://$STAGING_HOST:8080
  resource_group: staging       # не более одного деплоя staging одновременно
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - python3 scripts/deploy.py --environment staging --image "$CI_REGISTRY_IMAGE:$IMAGE_TAG"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

smoke-staging:
  stage: staging
  needs: ["deploy-staging", "prepare-version"]  # ← prepare-version обязателен: иначе $VERSION пуст!
  image: python:3.12-slim
  script:
    - python scripts/smoke_test.py --base-url "http://$STAGING_HOST:8080" --expected-version "$VERSION"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-production:
  stage: production
  tags: [deploy]
  environment:
    name: production
    url: http://$STAGING_HOST:8000
  resource_group: production
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - python3 scripts/deploy.py --environment production --image "$CI_REGISTRY_IMAGE:$IMAGE_TAG"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual               кнопка: конвейер ждёт человека
  allow_failure: false          # manual + false → пайплайн "blocked", релиз явно авторизуется

smoke-production:
  stage: production
  needs: ["deploy-production", "prepare-version"]
  image: python:3.12-slim
  script:
    - python scripts/smoke_test.py --base-url "http://$STAGING_HOST:8000" --expected-version "$VERSION"
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

`STAGING_HOST` — custom-переменная проекта (Settings → CI/CD → Variables), например `192.168.x.x` или домен учебного VPS. Не секрета — можно без маски; пароль реестра нам не нужен как custom-переменная: GitLab выдаёт временные `CI_REGISTRY_*` на каждую job.

### 6.7. Полный `.gitlab-ci.yml` (сводка)

Все фрагменты выше — это и есть полный файл; порядок в нём: `stages` → `workflow` → `default` → `.python` → `prepare-version` → `ruff` → `pip-audit` → `unit-tests` → `build-image` → `trivy-scan` → `deploy-staging` → `smoke-staging` → `deploy-production` → `smoke-production`. Соберите его в репозитории именно в таком порядке и прогоните через **CI Lint** (Build → Pipeline editor → вкладка Validate) — встроенный валидатор синтаксиса и симуляции правил.

> **Методика.** Не давайте студентам готовый файл целиком «под копирку». Раздайте его **с тремя дырами** (например, вырезаны `rules` у build, `needs` у smoke, `when: manual` у prod) и попросите восстановить по диаграмме пункт4.3. Это проверяет понимание, а не копипасту. Мета-тесты из пункт11 сразу покажут, что восстановлено неверно.

---

## 7. Runner'ы на учебном VPS: установка и безопасность

### 7.1. Runner №1: docker executor (проверки и сборка)

Создайте runner в UI: **Admin Area → CI/CD → Runners → New instance runner**, теги: `docker`, включите «Run untagged jobs» (чтобы job'ы без `tags` тоже попадали на него). Получите токен аутентификации вида `glrt-...` (старые registration-token'ы устарели — используем новый поток).

```bash
# На учебном VPS (Docker уже установлен с Л4):
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest

docker exec -it gitlab-runner gitlab-runner register \
  --url https://gitlab.ваш-домен/ \
  --token glrt-ВАШ_ТОКЕН \
  --executor docker \
  --docker-image python:3.12-slim \
  --description "course-docker-runner"
```

Затем в `/srv/gitlab-runner/config/config.toml` включите DinD:

```toml
[[runners]]
  name = "course-docker-runner"
  executor = "docker"
  [runners.docker]
    image = "python:3.12-slim"
    privileged = true                 # необходимо для docker:dind
    volumes = ["/cache", "/certs/client"]   # /certs/client — общий том TLS для DinD
```

Перезапустите: `docker restart gitlab-runner`.

### 7.2. Runner №2: shell executor с тегом `deploy`

Создайте в UI runner с тегом `deploy`, отметьте **Protected** (job'ы только с защищённых веток — у нас `main` защищена). На VPS:

```bash
# установка пакета gitlab-runner (официальный репозиторий GitLab)
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt install gitlab-runner

sudo gitlab-runner register \
  --url https://gitlab.ваш-домен/ \
  --token glrt-ТОКЕН_DEPLOY \
  --executor shell \
  --description "course-deploy-runner"

sudo usermod -aG docker gitlab-runner   # доступ к Docker без sudo
sudo systemctl restart gitlab-runner
# на хосте также нужны: python3, docker compose plugin (проверьте: docker compose version)
```

**Почему shell, а не SSH?** В Л5 мы сознательно упрощаем инфраструктуру: деплоим на тот же VPS, где живёт runner, — меньше движущихся частей (ключи, known_hosts, файрволы). Деплой на удалённые хосты по SSH/Ansible — тема следующих лекций. При этом **обратите внимание студентов на риск**: shell-executor выполняет команды прямо на хосте, поэтому такой runner обязан быть *protected* и с *тегом*, иначе любая job из любой ветки получит доступ к хосту. Это мини-урок по принципу наименьших привилегий.

---

## 8. Эксплуатация конвейера: отладка и типовые ошибки

### 8.1. Как читать упавшую job

1. Откройте pipeline → нажмите красную job → лог. Каждая команда `script` echoed с `$` — найдите **последнюю** выполненную и её вывод.
2. Смотрите **exit code** в конце («ERROR: Job failed: exit code 1»). Ненулевой код = провал; наши скрипты осознанно возвращают 1 при провале ворот.
3. Артефакты job'ы (кнопка Browse) — junit/coverage даже при `when: always`.
4. Вкладка **Pipelines → Edit / CI Lint** — проверка YAML и симуляция `rules` без запуска.

### 8.2. Таблица типовых ошибок (раздайте студентам как чек-лист)

| Симптом в логе | Причина | Лечение |
| :--- | :--- | :--- |
| `docker: command not found` | job выполняется в `python:3.12-slim` — там нет Docker CLI | образ **job'ы** ≠ образ приложения; для сборки `image: docker:27` + `services: dind` |
| `python3: not found` в build-image | образ `docker:27` — alpine без Python | `apk add --no-cache python3` |
| `Cannot connect to the Docker daemon` / TLS errors | DinD не настроен: нет privileged, тома `/certs/client`, переменных `DOCKER_HOST/DOCKER_CERT_PATH` | пункт6.4 + config.toml пункт7.1; дождитесь демона циклом `docker info` |
| Два пайплайна на один push | branch + MR дублируются | `workflow:rules` с `$CI_OPEN_MERGE_REQUESTS → never` (пункт6.1) |
| `$VERSION` пуст в smoke | у job есть `needs`, и в них нет `prepare-version` | добавьте источник dotenv в `needs` (пункт6.6) |
| Job висит `pending` | нет runner'а с нужным тегом / runner offline / protected-runner, а ветка не protected | проверьте теги, статус runner'а, protected-настройки |
| Деплой уехал из feature-ветки | у deploy-job нет `rules` | `rules: if: $CI_COMMIT_BRANCH == "main"` |
| Отчёт тестов не виден при падении | артефакты не загружаются при failed job | `artifacts: when: always` |
| Кеш не работает | пути вне `$CI_PROJECT_DIR` или ключ не задан | `PIP_CACHE_DIR` внутри проекта + `key: files: [pyproject.toml]` |
| YAML «invalid» | табы вместо пробелов; строка с `:` без кавычек; многострочная команда без переноса | CI Lint; кавычьте строки с `:`; переносы строк в `script` склеиваются пробелом |
| `permission denied` docker на shell-runner | пользователь `gitlab-runner` не в группе docker | `usermod -aG docker gitlab-runner` + рестарт сервиса |
| В проде «не та версия» | деплой тега `latest` или пересборка между средами | только иммутабельный `версия-хеш`, один образ на все среды |
| Секрет виден в логе | `echo $PASSWORD` или пароль аргументом командной строки | masked-переменные; `--password-stdin`; никогда не echo секреты |
| pip-audit краснит lint на чужой уязвимости | транзитивная зависимость с CVE | обновите версию в `pyproject.toml` (это и есть работа ворота качества!) |

### 8.3. Ускорение конвейера (правило «обратная связь < 10 минут»)

- **Порядок стадий по цене** (fail fast): линтер 30 сек → тесты 2 мин → сборка 3 мин.
- **Кеш pip** с ключом по `pyproject.toml`.
- **needs** — не ждать всю стадию ради одной зависимости.
- **interruptible + auto-cancel redundant pipelines** (Settings → CI/CD) — устаревшие пайплайны отменяются.
- **rules** — тяжёлые job'ы только в main; MR гоняет лишь lint+test.

---

## 9. Связь с управлением изменениями и релизами

Это сердце курса: CI/CD — не «модная автоматизация», а **исполняемая политика управления изменениями**.

### 9.1. Соответствие элементов пайплайна процессу change management

| Элемент процесса управления изменениями | Реализация в нашем конвейере |
| :--- | :--- |
| Заявка на изменение (RFC / Change Request) | **Merge Request** с описанием и связанным issue |
| Оценка риска и ревью | Approvals + обязательный зелёный MR-pipeline |
| Ворота качества / критерии приёмки | lint, тесты, покрытие ≥ 80%, Trivy, smoke |
| Авторизация релиза (в ITIL — Change Authority, часто CAB) | **manual job** `deploy-production` на protected-ветке |
| Разделение обязанностей (segregation of duties) | автор MR ≠ тот, кто нажимает релиз (настройки approvals) |
| Единый проверенный артефакт | иммутабельный тег `версия-хеш`, build once — deploy many |
| Журнал изменений и трассируемость | commit → MR → pipeline → image tag → запись в Environments |
| План отката (rollback plan) | re-deploy предыдущего тега из истории Environments |
| Пострелизный контроль (PIR) | smoke-production + (Л6+) мониторинг метрик релиза |

> **CAB (Change Advisory Board)** — совещательный орган, авторизующий значимые изменения в классическом ITIL. *Аналогия:* директор, подписывающий отгрузку партии в сеть магазинов. Наш manual job — это «CAB из одного клика», но с полным протоколом: кто, когда, какой артефакт.

### 9.2. Откат: делаем учебную тревогу

**Rollback (откат)** — возврат среды на предыдущий проверенный артефакт. Ключевая мысль: откат — это **не новая сборка**, а **повторный деплой старого immutable-тега**. Поэтому он занимает секунды и предсказуем.

Процедура в GitLab: **Operate → Environments → production** → в истории деплоев找到 предыдущий успешный → кнопка **Re-deploy** (повторит ту job с её переменными, включая старый `$IMAGE_TAG`). Локальный эквивалент для понимания:

```bash
python scripts/deploy.py --environment production \
  --image registry.ваш-домен/group/todo-api:0.4.0-oldsha1
```

> **Методика.** Обязательно проведите **rollback drill** на практике (пункт11, шаг 10): задеплойте «плохую» версию (например, временно сломайте `/health`), дождитесь красного smoke, откатитесь через UI, убедитесь в зелёном смоуке. Студент должен потрогать откат руками до того, как ему понадобится в бою. Вернитесь к Knight Capital: у них плана отката не было — у ваших студентов он теперь есть.

### 9.3. DORA: как мерить эффект конвейера

> **DORA (DevOps Research and Assessment)** — исследовательская программа (ныне Google Cloud), выделившая четыре ключевые метрики эффективности доставки ПО (книга «Accelerate»).

| Метрика | Определение | Как наш конвейер её улучшает |
| :--- | :--- | :--- |
| **Deployment Frequency** (частота деплоев) | как часто релизим в production | релиз = кнопка, а не событие; можно релизить ежедневно |
| **Lead Time for Changes** (время от коммита до прода) | длительность пути изменения | автопроверки и автодеплой staging убирают ручные ожидания |
| **Change Failure Rate** (доля неуспешных изменений) | % релизов, вызвавших инцидент | ворота качества отсекают дефекты до прода |
| **MTTR / Failed Deployment Recovery Time** (время восстановления) | как быстро чиним прод после неудачного релиза | откат предыдущего тега за минуты |

Аналогия фабрики: частота отгрузок, время «тесто→полка», доля бракованных партий, скорость отзыва партии. Завод-автомат улучшает все четыре — и это **измеримо**, что важно для защиты практики перед «бизнесом» (преподавателем).

### 9.4. Кейс-предостережение: CrowdStrike, 19 июля 2024

Обновление контент-конфигурации сенсора Falcon ушло **одновременно на все машины без поэтапной раскатки** — ~8,5 млн Windows-машин ушли в BSOD, авиация и медицина встали. Формально это был «не код, а контент» — и именно поэтому он обошёл все ворота качества релизного конвейера.

**Уроки для нашего курса:** (1) любое изменение, влияющее на прод, — это изменение, и оно обязано проходить ворота; (2) даже зелёный пайплайн не гарантирует безопасность без **постепенной раскатки** (canary, кольца) — этим займёмся в Л6; (3) откат должен быть отрепетирован. Постоянный контраст: делала десятки мелких деплоев в день с мгновенным откатом — маленькие частые изменения **безопаснее** редких больших.

---

## 10. Приложение: тот же конвейер на GitHub Actions (для кругозора и пет-проектов)

| GitLab CI | GitHub Actions | Смысл |
| :--- | :--- | :--- |
| `.gitlab-ci.yml` | `.github/workflows/*.yml` | pipeline as code |
| stage | job + `needs` | в GH нет стадий, граф строится needs'ами |
| job | job | единица работы |
| runner (свой) | runner (hosted `ubuntu-latest` или self-hosted) | исполнитель |
| `image:` | `runs-on` + `container:` / `setup-python` | среда job'ы |
| `rules` | `on:` + `if:` | триггеры и условия |
| `artifacts` | `actions/upload-artifact` | результаты |
| `cache` | `actions/cache` | ускоритель |
| Registry | GHCR (`ghcr.io`) | реестр |
| manual job | Environment **required reviewers** | авторизация релиза |
| Environments | Environments | среды и история |

Мини-эквивалент (наши Python-скрипты переезжают без изменений — payoff принципа «логика в скриптах»):

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: pip }
      - run: pip install -e ".[dev]"
      - run: ruff check app tests scripts
      - run: pytest --junitxml=reports/junit.xml --cov=app --cov-report=term

  build:
    if: github.ref == 'refs/heads/main'
    needs: checks
    runs-on: ubuntu-latest
    permissions: { packages: write, contents: read }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          VERSION=$(python scripts/version.py)
          python scripts/build_and_push.py \
            --registry ghcr.io/${{ github.repository }} \
            --tag "$VERSION-${GITHUB_SHA::8}" --tag "$VERSION" --push

  deploy-staging:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: [self-hosted, deploy]
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: python3 scripts/deploy.py --environment staging --image ghcr.io/${{ github.repository }}:$(python3 scripts/version.py)-${GITHUB_SHA::8}
```

---

## 11. Практическая работа №5: «Завод-автомат для todo-api»

### 11.1. Задание (пошагово, достаточно для самостоятельного выполнения)

**Шаг 1.** Обновите репозиторий до состояния пункт 5: `pyproject.toml`, приложение, модульные тесты, скрипты `version.py`, `build_and_push.py`, `ci_local.py`. Убедитесь: `pip install -e ".[dev]"` и `python scripts/ci_local.py` проходят локально (build — с запущенным Docker).

**Шаг 2.** Проверьте/поднимите runner'ы (пункт 7): docker-executor (run untagged) и shell-executor с тегом `deploy` (protected). В проекте заведите переменную `STAGING_HOST`. Защитите ветку `main` (Settings → Repository → Protected branches: push — nobody, merge — maintainers).

**Шаг 3.** Создайте `.gitlab-ci.yml` поэтапно, **коммит за коммитом**, наблюдая пайплайн в UI после каждого push:
- 3a: `stages` + `workflow` + `prepare-version`;
- 3b: `ruff` + `pip-audit`;
- 3c: `unit-tests` с junit/coverage-артефактами (проверьте виджет тестов и % покрытия в UI);
- 3d: `build-image` (DinD) — образ с тегами `$IMAGE_TAG` и `$VERSION` появился в Deploy → Container Registry;
- 3e: `trivy-scan`;
- 3f: `deploy-staging` + `smoke-staging` — в Operate → Environments появился staging с URL; откройте `http://$STAGING_HOST:8080/docs` и создайте задачу через Swagger UI;
- 3g: `deploy-production` (manual, `allow_failure: false`) + `smoke-production`.

**Шаг 4. Красный эксперимент.** В ветке `feature/broken` сломайте тест (например, ожидайте 200 вместо 422), откройте MR. Убедитесь: MR-pipeline красный, merge заблокирован (включите «Pipelines must succeed» в Settings → Merge requests). Починьте, дождитесь зелёного, смержите.

**Шаг 5. Релиз.** После merge дождитесь blocked-пайплайна, нажмите `deploy-production`, проверьте `http://$STAGING_HOST:8000/health` — версия совпадает с `pyproject.toml`.

**Шаг 6. Rollback drill.** В новом MR временно верните `/health` → `{"status": "degraded"}` (имитация дефекта, который прошли тесты — обсудите, почему такое возможно и какой тест надо добавить). Смержите, задеплойте, дождитесь красного smoke-production, выполните **Re-deploy** предыдущего деплоя из Environments, убедитесь в восстановлении. Затем почините код нормальным MR.

**Шаг 7. Мета-тесты конвейера.** Добавьте `tests/test_ci_config.py` (код ниже) — они проверяют сам YAML и используются преподавателем для автооценки:

```python
"""Мета-тесты: конвейер обязан соответствовать политике релизов курса.
Запускаются вместе с остальными тестами (pyyaml есть в dev-зависимостях)."""
from pathlib import Path

import yaml

CI = yaml.safe_load(Path(".gitlab-ci.yml").read_text(encoding="utf-8"))
REQUIRED_STAGES = ["lint", "test", "build", "scan", "staging", "production"]


def test_stages_order():
    assert CI["stages"] == REQUIRED_STAGES


def test_workflow_dedup_present():
    assert "workflow" in CI and "rules" in CI["workflow"]


def test_unit_tests_publish_junit_always():
    job = CI["unit-tests"]
    assert job["artifacts"]["when"] == "always"
    assert "junit" in job["artifacts"]["reports"]


def test_build_pushes_only_from_main():
    rules = CI["build-image"]["rules"]
    assert any("main" in r.get("if", "") for r in rules)
    assert "--push" in " ".join(CI["build-image"]["script"])


def test_production_is_manual_and_blocking():
    job = CI["deploy-production"]
    assert job["rules"][0]["when"] == "manual"
    assert job["allow_failure"] is False
    assert job["environment"]["name"] == "production"


def test_smoke_needs_deploy_and_version():
    needs = CI["smoke-staging"]["needs"]
    assert "deploy-staging" in needs and "prepare-version" in needs


def test_deploy_jobs_use_resource_group():
    assert CI["deploy-production"]["resource_group"] == "production"
```

**Шаг 8. Отчёт `RELEASE.md`** (0,5–1 страница): схема вашего конвейера (можно mermaid), список ворот качества, кто авторизует релиз, процедура отката, скриншоты: зелёный main-pipeline, виджет тестов в MR, Environments с обоими окружениями, история отката.

### 11.2. Критерии оценивания (100 баллов)

| Критерий | Баллы |
| :--- | :--- |
| Runner'ы работают, пайплайн запускается по push, workflow без дублей | 15 |
| lint + test: отчёты junit/coverage в UI, порог покрытия в pyproject | 20 |
| build: DinD, иммутабельные теги, образ в Registry, только из main | 20 |
| staging: автодеплой + smoke с проверкой версии, Environments заполнен | 20 |
| production: manual blocking gate + smoke; **выполненный rollback drill** | 15 |
| Мета-тесты `test_ci_config.py` зелёные; RELEASE.md | 10 |

**Стретч-задачи (+бонусы):** matrix-тесты на Python 3.12/3.13 (`parallel:matrix`, +5); ночной пайплайн по расписанию с `pip-audit` (`rules: if: $CI_PIPELINE_SOURCE == "schedule"`, +5); `trivy` с `allow_failure: false` и починенными находками (+5); бейдж покрытия в README (+3); зеркало конвейера на GitHub Actions (+5).

### 11.3. Чек-лист самопроверки перед сдачей

- [ ] Push в feature-ветку с открытым MR создаёт **один** пайплайн (MR).
- [ ] MR без зелёного пайплайна не мержится.
- [ ] В Registry есть тег вида `0.5.0-xxxxxxxx`, `latest` отсутствует.
- [ ] staging обновился сам после merge; версия на `/health` совпадает.
- [ ] production ждал кнопку; после нажатия smoke зелёный.
- [ ] Откат через Re-deploy выполнен и задокументирован.
- [ ] `python scripts/ci_local.py` и `pytest` (включая мета-тесты) зелёные локально.

---

## 12. Самопроверка, глоссарий, литература

### 12.1. Контрольные вопросы (с краткими ответами для самопроверки)

1. Чем CI отличается от Continuous Delivery? — *CI: автопроверка каждого вливания; Delivery: плюс автодоведение до релиз-готовности, кнопка прода — человек.*
2. Почему Delivery, а не Deployment, в регулируемых средах? — *Нужен акт авторизации изменения и разделение обязанностей.*
3. Job vs stage vs pipeline? — *Команды → группа параллельных job → упорядоченные стадии.*
4. Где физически выполняется `script`? — *На runner'е, в контейнере (docker executor) или на хосте (shell).*
5. Artifacts vs cache? — *Результат vs ускоритель; потерю артефакта нельзя допустить, кеша — можно.*
6. Зачем `workflow:rules` с `$CI_OPEN_MERGE_REQUESTS`? — *Убрать дубли branch+MR пайплайнов.*
7. Почему DinD требует privileged и какие есть альтернативы? — *Демону нужны привилегии ядра; Kaniko (без демона), socket binding (опаснее).*
8. Почему деплоим `0.5.0-abc1234`, а не `latest`? — *Иммутабельность, трассируемость, возможность отката.*
9. Зачем smoke, если тесты уже зелёные? — *Тесты проверяют код, smoke — живой деплой: конфиг, сеть, БД, версия.*
10. Что делает `needs` и какая ловушка с dotenv? — *DAG-зависимостьостей | санитарная инспекция |
| Quality gate | формальный критерий прохода | покрытие ≥ 80% |
| Environment | именованная среда с историей деплоев | staging, production |
| Manual gate / CAB | авторизация человеком | кнопка релиза |
| resource_group | мьютекс job'ов | один деплой зараз |
| needs / DAG | явные зависимости job'ов | smoke сразу после deploy |
| Smoke-тест | минимальная проверка живого сервиса | /health + версия |
| Rollback | повторный деплой старого артефакта | Re-deploy в Environments |
| DORA | 4 метрики доставки | частота, lead time, CFR, MTTR |
| MR / PR | заявка на слияние = заявка на изменение | ревью + автопроверки |

### 12.3. Литература и документация

1. Martin Fowler — «Continuous Integration» (статья, обязательно к прочтению).
2. Jez Humble, David Farley — *Continuous Delivery* (гл. про deployment pipeline).
3. Nicole Forsgren, Jez Humble, Gene Kim — *Accelerate* (DORA-метрики).
4. GitLab Docs: CI/CD YAML syntax reference; `.gitlab-ci.yml` keyword reference; Environments & Deployments.
5. Google SRE Book — гл. «Release Engineering» (бесплатно онлайн).
6. Разбор инцидента Knight Capital (SEC Order 2013-222) и постмортем CrowdStrike (июль 2024) — как читать postmortem.

### 12.4. Мостик к лекции 6

Сегодня завод-автомат довёз партию до магазина и оставил кнопку директору. Но что, если магазин — вся страна, и отзыв партии стоит миллионы (CrowdStrike)? В лекции 6 научимся **раскатывать релиз постепенно**: blue-green (два магазина, переключаем вывеску), canary (сначала один район), feature flags (новый рецепт включаем поварам по очереди) — и подключим мониторинг, чтобы smoke-тест смотрел не только на `/health`, но и на метрики реального трафика.

> **Резюме лекции одной фразой:** Л4 дала **стандарт** (Docker), Л5 дала **дисциплину и скорость** (CI/CD): стандарт применяется автоматически при каждом изменении, релиз авторизуется человеком там, где это требует политика, а откат всегда отрепетирован и занимает минуты.