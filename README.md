# API для Yatube

REST API социальной сети Yatube: публикации, комментарии, сообщества
и подписки на авторов. Позволяет использовать данные Yatube в клиентских
приложениях без привязки к веб-интерфейсу.

Стек: Python 3.10+, Django 5.1, Django REST Framework 3.15,
Djoser, Simple JWT, SQLite.

## Установка

```bash
git clone https://github.com/dydyvany11-max/api-final-yatube.git
cd api-final-yatube
python -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Адрес сервера: http://127.0.0.1:8000/.
Документация с полным описанием запросов и ответов: `/redoc/`.
Админка: `/admin/`. Создайте в ней пользователей и сообщества.
Регистрация пользователей через API не предусмотрена.

## Аутентификация и права

Публикации, комментарии и сообщества доступны гостям для чтения.
Создавать публикации и комментарии могут авторизованные пользователи.
Редактировать и удалять контент может только его автор.
Подписки доступны только авторизованным пользователям; каждый видит
собственные подписки. Повторная подписка и подписка на себя запрещены.
Сообщества создаются и редактируются в админке.

Для записи и доступа к подпискам передавайте заголовок
`Authorization: Bearer <access-токен>`. Автор контента и владелец
подписки определяются по токену, передать их от чужого имени нельзя.

## Примеры запросов

Получение пары JWT-токенов:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{"username": "alice", "password": "your-password"}
```

Ответ содержит `access` и `refresh`. Обновить access-токен:

```http
POST /api/v1/jwt/refresh/
Content-Type: application/json

{"refresh": "<refresh-токен>"}
```

Проверка токена: `POST /api/v1/jwt/verify/` с полем `token`.

Создание публикации (group и image необязательны):

```http
POST /api/v1/posts/
Authorization: Bearer <access-токен>
Content-Type: application/json

{"text": "Мой первый пост", "group": 1}
```

Список постов: `GET /api/v1/posts/`.
Пагинация: `GET /api/v1/posts/?limit=10&offset=10` возвращает
`count`, `next`, `previous`, `results`. Без limit возвращается список.
Посты отсортированы от новых к старым по дате публикации.

Создание комментария:

```http
POST /api/v1/posts/1/comments/
Authorization: Bearer <access-токен>
Content-Type: application/json

{"text": "Спасибо за публикацию!"}
```

Подписка на автора:

```http
POST /api/v1/follow/
Authorization: Bearer <access-токен>
Content-Type: application/json

{"following": "bob"}
```

Ответ: `{"user": "alice", "following": "bob"}`.
Поиск среди собственных подписок: `GET /api/v1/follow/?search=bob`.

## Эндпоинты

| Адрес | Методы |
| --- | --- |
| `/api/v1/posts/` | GET, POST |
| `/api/v1/posts/{id}/` | GET, PUT, PATCH, DELETE |
| `/api/v1/posts/{post_id}/comments/` | GET, POST |
| `/api/v1/posts/{post_id}/comments/{id}/` | GET, PUT, PATCH, DELETE |
| `/api/v1/groups/` | GET |
| `/api/v1/groups/{id}/` | GET |
| `/api/v1/follow/` | GET, POST |
| `/api/v1/jwt/create/` | POST |
| `/api/v1/jwt/refresh/` | POST |
| `/api/v1/jwt/verify/` | POST |

Успешное создание возвращает 201, чтение и изменение — 200, удаление — 204.
Некорректные данные возвращают 400, отсутствие аутентификации при записи —
401, изменение чужого контента — 403, отсутствующий объект — 404.

## Проверка

Из корня репозитория с активированным окружением:

```bash
pytest
flake8
python yatube_api/manage.py check
python yatube_api/manage.py makemigrations --check --dry-run
```

В `postman_collection/` находится дополнительная коллекция запросов.
