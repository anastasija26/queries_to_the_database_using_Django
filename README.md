# Employees and Workplaces (Django)

Django-проект для управления сотрудниками и их рабочими местами с галереей изображений.

## Описание проекта

Проект реализует систему учёта сотрудников компании с расширенным профилем, включая:
- Навыки с уровнем владения (от 1 до 10)
- Галерея изображений для каждого сотрудника
- Рабочие места с автоматическим подсчётом стажа
- WYSIWYG-редактор CKEditor для описания
- Публичные страницы с карточками сотрудников
- Подробная карточка сотрудника (доступна только авторизованным пользователям)
- **Валидатор**: разработчики и тестировщики не могут сидеть за соседними столами

## Основные возможности

| Возможность | Описание |
|------------|----------|
| Профили сотрудников | Имя, фамилия, отчество, пол, описание, дата приёма |
| Навыки | Множественная связь с уровнем владения 1–10 |
| Галерея изображений | Несколько фото на сотрудника с порядковым номером |
| Рабочие места | Учёт столов и автоматический подсчёт стажа в днях |
| CKEditor | Rich-text редактор для поля «Описание» |
| Публичные страницы | Главная (4 последних), список (пагинация 10), детальная |
| Авторизация | Подробная карточка доступна только авторизованным |
| Валидация | Разработчики и тестировщики не могут сидеть рядом |
| Оптимизация | `select_related()` + `prefetch_related()` |

## Структура проекта

```text
myproject/
├── manage.py
├── README.md
├── requirements.txt
├── .gitignore
├── myproject/              # Настройки Django
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── employees/              # Приложение «Сотрудники»
│   ├── __init__.py
│   ├── models.py           # Skill, EmployeeProfile, EmployeeSkill, EmployeeImage
│   ├── views.py            # index, employee_list, EmployeeDetailView
│   ├── urls.py
│   ├── admin.py
│   ├── apps.py
│   └── migrations/
├── workplaces/             # Приложение «Рабочие места»
│   ├── __init__.py
│   ├── models.py           # Workplace
│   ├── admin.py
│   ├── apps.py
│   └── migrations/
├── templates/              # Шаблоны на уровне проекта
│   ├── base.html
│   ├── employees/
│   │   ├── index.html
│   │   ├── employee_list.html
│   │   ├── employee_detail.html
│   │   └── _employee_card.html
│   └── registration/
│       └── login.html
├── static/                 # Статические файлы
│   └── css/
│       └── style.css
└── media/                  # Медиафайлы (изображения)
    └── employee_images/
```

## Требования

- Python 3.12+
- Django 4.2+
- django-ckeditor
- Pillow
- django-cleanup

## requirements.txt

```text
Django>=4.2,<5.0
django-ckeditor
Pillow
django-cleanup
```

## Установка

### 1. Клонируйте репозиторий

```bash
git clone <URL-репозитория>
cd myproject
```

### 2. Создайте и активируйте виртуальное окружение

```bash
python -m venv venv

# Windows
venv\Scripts\activate
```

### 3. Установите зависимости

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Примените миграции

```bash
python manage.py makemigrations employees
python manage.py makemigrations workplaces
python manage.py migrate
```

### 5. Создайте суперпользователя

```bash
python manage.py createsuperuser
```

### 6. Запустите сервер

```bash
python manage.py runserver
```

## URLs

| Страница | URL | Описание |
|----------|-----|----------|
| Главная | `/` | 4 последних нанятых + общее количество |
| Список сотрудников | `/employees/` | Все сотрудники, пагинация по 10 |
| Детальная карточка | `/employees/<pk>/` | Только для авторизованных |
| Админка | `/admin/` | Управление моделями |
| Вход | `/login/` | Авторизация |
| Выход | `/logout/` | Выход |

## Оптимизация запросов

- `select_related("user")` — для OneToOne (user, workplace)
- `prefetch_related("employee_skills", "employee_skills__skill", "images")` — для ManyToMany

## Валидация

Валидатор `validate_no_adjacent_dev_tester` запрещает разработчикам (бэкенд/фронтенд/fullstack) и тестировщикам сидеть за соседними столами.

## Код-стайл

Код соответствует:
- PEP8 (Python Enhancement Proposal 8)
- Django coding style

### Форматирование (black/isort)

```bash
pip install black isort
black .
isort .
```

## Тестирование

```bash
python manage.py test
```