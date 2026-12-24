# DevOps

Курс для **9.23.1 и 9.23.2**. **28 академических часов · 4 КТ · 100 баллов**.

Мы работаем с готовым сервисом «Мастерская»: страница отправляет заявку через `web`, компонент `api` сохраняет её. Ваша задача — обеспечить запуск, автоматические проверки, наблюдение за состоянием и восстановление после сбоя. Писать приложение с нуля не нужно.

## Мой результат

КТ 4 · Мониторинг, IaC и восстановление · код студента `03052008`

[Логи](evidence/K4-01.md) · [Мониторинг](evidence/K4-02.md) · [Ansible](evidence/K4-03.md) · [Инцидент](evidence/K4-04.md) · [Защита](evidence/K4-05.md)

### 1. Запуск из корня ветки kt4

Нужны Docker с Linux-контейнерами и Compose. Для первой сборки нужен доступ к реестру и PyPI. На подготовленном стенде с готовым `devops-course-ansible:base` его сборку можно пропустить. Все команды ниже выполняются в одном терминале.

В этой копии на Mac уже был запущен проект КТ 2 с именем `devops-course-main`. Чтобы из другой папки подключиться к нему и его заявкам, сначала выполните `export COMPOSE_PROJECT_NAME=devops-course-main`. На чистом стенде оставьте стандартное имя проекта. Порты 8080, 9090 и 3000 должны быть свободны для этого проекта.

```sh
docker build -f lab/Dockerfile -t devops-student:v1 lab
docker build -f docker/ansible.Dockerfile -t devops-course-ansible:base docker
docker compose -f compose.student.yaml up -d --wait
docker compose -f compose.student.yaml ps
curl -i http://localhost:8080/health
curl -i http://localhost:8080/api/requests
```

В [мастерской](http://localhost:8080/) отправьте заявку и запомните её номер. В [студенческом Compose](compose.student.yaml) один образ запускается в ролях web и api. Порт 8080 ведёт на порт 8000 web. Внутри сети web обращается к `http://api:8000` по имени сервиса. Только api работает с базой `/data/requests.sqlite` в томе `requests`. Проверка web через `/health` не обращается к базе.

### 2. Мониторинг

```sh
docker compose -f compose.student.yaml --profile monitoring up -d
docker compose -f compose.student.yaml --profile monitoring ps
```

1. Через несколько циклов сбора откройте [Prometheus Targets](http://localhost:9090/targets). Для `workshop` ожидаются две цели UP. В [Prometheus](http://localhost:9090/query) выполните `up{job="workshop"}`.
2. В [Grafana](http://localhost:3000/) откройте **Dashboards → New → Import** и загрузите [K4-02-dashboard.json](evidence/K4-02-dashboard.json). Источник Workshop Prometheus уже задаётся в [конфигурации](monitoring/grafana/datasource.yml). Если [дашборд «Мастерская»](http://localhost:3000/d/kt4-workshop-03052008/masterskaja-c2b7-prijom-zajavok) уже есть, откройте его.
3. Несколько раз обновите список заявок и подождите 30–60 секунд. Верхние графики показывают скорость и число ответов 200. Нижние помогают сопоставить доступность API и ошибки 503. [Снимок реального прогона](evidence/K4-02-grafana.png) остаётся доступен и без запущенного стенда.

### 3. Изменение баннера через Ansible

```sh
docker compose run --rm ansible demo.yml
docker compose run --rm ansible demo.yml
docker compose run --rm ansible banner.yml
docker compose run --rm ansible banner.yml
curl -sS http://localhost:8080/api/banner
```

Измените `workshop_message` в [ansible/banner.yml](ansible/banner.yml) и повторите последние три команды. Первое применение нового текста даёт `changed=1`, повторное — `changed=0`. Ansible и API видят один и тот же файл `/data/banner.txt`. На существующем томе с нужным текстом уже первый запуск может показать ноль изменений.

### 4. От сбоя до проверки данных

Только на учебном стенде запомните номер заявки, остановите API и проверьте список. Пока API остановлен, через 10–15 секунд сравните в Prometheus `up{job="workshop"}` и `devops_http_requests_total{role="web",status="503"}`.

```sh
docker compose -f compose.student.yaml stop api
curl -i http://localhost:8080/api/requests
docker compose -f compose.student.yaml logs --tail=30 web
```

Сразу после измерения запустите API. Дождитесь UP на странице целей.

```sh
docker compose -f compose.student.yaml start api
docker compose -f compose.student.yaml ps
curl -i http://localhost:8080/api/requests
```

Проверьте старую заявку и отправьте новую через форму. При проверке web вернул 503, значение `up` API упало до 0. После запуска сохранилась заявка №5 и появилась №6. Не удаляйте том с данными. Для обычной остановки выполните `docker compose -f compose.student.yaml --profile monitoring stop`.

### 5. От версии к работающему сервису

[Исходники](lab/app.py) → [семь тестов](tests/test_app.py) → [Dockerfile](lab/Dockerfile) → web и api → [метрики](monitoring/prometheus.yml) → [восстановление](evidence/K4-04.md).

[Student CI](.github/workflows/student-ci.yml) выполняет `python -m unittest discover -s tests -p test_app.py -v`. Задание сборки зависит от тестов через `needs: test`. При push тег `devops-student:${{ github.sha }}` указывает на проверенный коммит. Например, [успешный запуск КТ 3](https://github.com/denisivanov-dot/DevOps-course/actions/runs/51376323788) проверял [54bbe3f](https://github.com/denisivanov-dot/DevOps-course/commit/54bbe3f1564b0aa8097d83d12cfdcb5d99b581d5). Образ из CI не публикуется. Поэтому локальный Compose использует собранный здесь тег `v1`.

[Прогоны ветки kt4](https://github.com/denisivanov-dot/DevOps-course/actions?query=branch%3Akt4) · [КТ 2](https://github.com/denisivanov-dot/DevOps-course/pull/1) · [КТ 3](https://github.com/denisivanov-dot/DevOps-course/pull/2)

## С чего начать

1. Прочитайте [подготовку и первый запуск](docs/START.md). Docker должен быть установлен и подготовлен преподавателем; права администратора не нужны.
2. Создайте свою копию репозитория по [инструкции сдачи](docs/SUBMISSION.md).
3. Откройте теорию нужной КТ, затем её задания. В каждой работе указаны шаги, подтверждения и баллы.
4. Сохраните результат в своей копии и отправьте преподавателю ссылку на pull request.

| КТ | Минимальная теория | Практические | Максимум |
|---|---|---|---:|
| 1. Основы DevOps и Linux | [Прочитать](theory/KT1.md) | [4 работы](practicals/KT1.md) | **15** |
| 2. Docker | [Прочитать](theory/KT2.md) | [5 работ](practicals/KT2.md) | **25** |
| 3. CI/CD | [Прочитать](theory/KT3.md) | [5 работ](practicals/KT3.md) | **25** |
| 4. Мониторинг, IaC, итог | [Прочитать](theory/KT4.md) | [5 работ](practicals/KT4.md) | **35** |
| | | Всего | **100** |

19 элементов — это этапы практик и короткие проверки понимания, а не 19 больших домашних работ. Несколько элементов одной КТ можно включить в один PR, сохраняя отдельные отчёты по ID.

## Требования к работам и оцениванию

- **Каждая работа оценивается внутри своей КТ.** Выполненные критерии дают частичный балл; полного балла только за статус «сдано» нет.
- До выполнения вы видите максимум, критерии и ожидаемый результат. Общие правила — в [оценивании](docs/GRADING.md).
- Сдаётся работающая конфигурация/код и краткое подтверждение в `evidence/`. Один скриншот без файлов и объяснения недостаточен.
- Нужно уметь объяснить свою работу и выполнить небольшое изменение. Готовый шаблон и помощь разрешены с указанием источника; они не заменяют проверку понимания.
- Работу можно доработать по замечаниям. Повторная попытка повышает балл той же работы, а не добавляет вторую сумму.
- Присутствие, количество разговоров и число коммитов баллов не дают. Содержательные активности уже включены в критерии работ.
- Баллы выставляет преподаватель в отдельном Google-журнале. Ссылка будет предоставлена преподавателем; журнал с персональными результатами в этот репозиторий не входит.
- Сроки по группам и перевод баллов в отметку объявляет преподаватель по расписанию и правилам колледжа. Здесь нет выдуманных дат и проходных порогов.

## Как устроен репозиторий

| Каталог | Для чего |
|---|---|
| `theory/` | Объяснения и вопросы самопроверки для каждой КТ |
| `practicals/` | Пошаговые задания и рубрики |
| `lab/` | Готовое приложение, которое будете запускать |
| `docker/`, `compose.yaml` | Подготовленный учебный стенд |
| `monitoring/`, `ansible/` | Заготовки итоговых работ |
| `templates/`, `evidence/` | Шаблоны и место ваших подтверждений |
| `tests/` | Проверки приложения для CI |
| `docs/` | Запуск, сдача, оценивание, ошибки, источники |
| `teacher/` | Подготовка кабинета, план на 28 часов, границы проверки |

**Обычные команды выполняются из корня вашей копии репозитория.** Команды внутри Linux-контейнера явно отмечены. Не устанавливайте ПО на компьютеры кабинета самостоятельно. Если Docker недоступен, сообщите преподавателю.

Преподавателю: [подготовка кабинета](teacher/PREFLIGHT.md), [план курса](teacher/PROGRAM_MAP.md), [отчёт о проверке](teacher/VALIDATION.md).
