# API для Yatube

## Описание

Yatube — социальная сеть для публикации личных дневников. Этот проект предоставляет **API** для платформы Yatube: возможность публиковать посты, комментировать записи других авторов, объединять посты в тематические группы и подписываться на других авторов.

API реализовано на **Django REST Framework**, аутентификация — по **JWT-токенам** (через Djoser). Документация в формате **Redoc** доступна по адресу `/redoc/` после запуска проекта.

Возможности API:
- получение, создание, редактирование и удаление постов;
- получение и создание комментариев к постам;
- получение списка сообществ (групп);
- подписка на других пользователей и просмотр списка своих подписок;
- доступ на чтение открыт всем, изменение и удаление контента — только автору;
- регистрация новых пользователей через API не предусмотрена.

## Технологии

- Python 3.9
- Django 3.2
- Django REST Framework
- Simple JWT / Djoser

## Установка

Клонируйте репозиторий и перейдите в него в командной строке:

```bash
git clone https://github.com/<ваш_логин>/api_final_yatube.git
cd api_final_yatube
```

Создайте и активируйте виртуальное окружение:

```bash
python3 -m venv venv
source venv/bin/activate      # для Linux/MacOS
venv\Scripts\activate         # для Windows
```

Установите зависимости из файла requirements.txt:

```bash
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

Перейдите в директорию с файлом manage.py и выполните миграции:

```bash
cd yatube_api
python3 manage.py migrate
```

Запустите проект:

```bash
python3 manage.py runserver
```

После запуска документация будет доступна по адресу:
`http://127.0.0.1:8000/redoc/`

## Примеры запросов

### Получение списка постов

```
GET /api/v1/posts/
```

Ответ:

```json
{
  "count": 123,
  "next": "http://api.example.org/posts/?offset=400&limit=100",
  "previous": "http://api.example.org/posts/?offset=200&limit=100",
  "results": [
    {
      "id": 0,
      "author": "string",
      "text": "string",
      "pub_date": "2021-10-14T20:41:29.648Z",
      "image": "string",
      "group": 0
    }
  ]
}
```

### Создание поста (требуется аутентификация)

```
POST /api/v1/posts/
```

Тело запроса:

```json
{
  "text": "string",
  "group": 0
}
```

### Получение JWT-токена

```
POST /api/v1/jwt/create/
```

Тело запроса:

```json
{
  "username": "string",
  "password": "string"
}
```

Ответ:

```json
{
  "refresh": "string",
  "access": "string"
}
```

Далее токен передаётся в заголовке каждого запроса:

```
Authorization: Bearer <ваш_access_token>
```

### Подписка на пользователя (требуется аутентификация)

```
POST /api/v1/follow/
```

Тело запроса:

```json
{
  "following": "string"
}
```

## Автор

Проект выполнен в рамках учебного курса Яндекс.Практикум.
