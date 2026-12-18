# Блогикум

Django-приложение для публикации записей и комментариев. Проект выполнен на Python 3.12 и Django 5.1.1.

## Запуск

В корневой директории проекта создайте виртуальное окружение и активируйте его.

Windows (Git Bash):

```bash
py -3.12 -m venv venv
source venv/Scripts/activate
```

Linux / macOS:

```bash
python3.12 -m venv venv
source venv/bin/activate
```

Установите зависимости, примените миграции и запустите сервер:

```bash
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Сайт доступен по адресу http://127.0.0.1:8000/.

Для загрузки примеров публикаций из фикстур и создания администратора (по необходимости):

```bash
python blogicum/manage.py loaddata db.json
python blogicum/manage.py createsuperuser
```

Панель администратора: http://127.0.0.1:8000/admin/. Категории и местоположения создаются через неё.

Письма сохраняются в `blogicum/sent_emails/`, загруженные изображения — в `blogicum/media/`.

## Проверка

```bash
python -m pytest
python -m flake8 blogicum
```
