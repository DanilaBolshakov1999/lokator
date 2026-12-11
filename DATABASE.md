# Схема базы данных (ER-диаграмма)

Документация описывает структуру базы данных PostgreSQL + PostGIS для проекта **Lokator**.

## Визуальная диаграмма связей

```mermaid
erDiagram
    COUNTRIES ||--o{ REGIONS : contains
    COUNTRIES ||--o{ CITIES : contains
    REGIONS ||--o{ CITIES : contains

    CITIES ||--o{ PLACES : contains
    CITIES ||--o{ ROUTES : contains
    CITIES ||--o{ CITY_PHOTOS : has
    CITIES ||--o{ CITY_TAGS : has

    CATEGORIES ||--o{ PLACES : classifies

    PLACES ||--o{ PLACE_PHOTOS : has
    PLACES ||--o{ REVIEWS : receives
    PLACES ||--o{ PLACE_TAGS : has

    TAGS ||--o{ PLACE_TAGS : assigned
    TAGS ||--o{ CITY_TAGS : assigned

    ROUTES ||--o{ ROUTE_PLACES : contains
    PLACES ||--o{ ROUTE_PLACES : included

    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ FAVORITES : saves
    USERS ||--o{ COLLECTIONS : creates

    COLLECTIONS ||--o{ COLLECTION_ITEMS : contains

    MEDIA ||--o{ PLACE_PHOTOS : supplies
    MEDIA ||--o{ CITY_PHOTOS : supplies

    COUNTRIES {
        bigint id PK
        varchar name
        varchar slug
        char iso_code
    }

    REGIONS {
        bigint id PK
        bigint country_id FK
        varchar name
        varchar slug
    }

    CITIES {
        bigint id PK
        bigint country_id FK
        bigint region_id FK
        varchar name
        varchar slug
        geography coordinates
    }

    CATEGORIES {
        bigint id PK
        bigint parent_id FK
        varchar name
        varchar slug
    }

    PLACES {
        bigint id PK
        bigint city_id FK
        bigint category_id FK
        varchar name
        varchar slug
        geography coordinates
    }

    MEDIA {
        bigint id PK
        varchar disk
        varchar path
        varchar mime_type
        bigint size
    }

    PLACE_PHOTOS {
        bigint id PK
        bigint place_id FK
        bigint media_id FK
        boolean is_cover
        int sort_order
    }

    CITY_PHOTOS {
        bigint id PK
        bigint city_id FK
        bigint media_id FK
        boolean is_cover
        int sort_order
    }

    ROUTES {
        bigint id PK
        bigint city_id FK
        varchar name
        geography route_geometry
    }

    ROUTE_PLACES {
        bigint id PK
        bigint route_id FK
        bigint place_id FK
        int position
    }

    USERS {
        bigint id PK
        varchar name
        varchar email
    }

    FAVORITES {
        bigint id PK
        bigint user_id FK
        bigint place_id FK
        bigint route_id FK
    }

    COLLECTIONS {
        bigint id PK
        bigint user_id FK
        varchar name
    }

    COLLECTION_ITEMS {
        bigint id PK
        bigint collection_id FK
        bigint place_id FK
        bigint route_id FK
    }

    REVIEWS {
        bigint id PK
        bigint user_id FK
        bigint place_id FK
        int rating
        text content
    }

    TAGS {
        bigint id PK
        varchar name
        varchar slug
    }

    PLACE_TAGS {
        bigint place_id FK
        bigint tag_id FK
    }

    CITY_TAGS {
        bigint city_id FK
        bigint tag_id FK
    }
```

## Ключевые архитектурные правила, индексы и ограничения

* **География и PostGIS:**
  * Координаты городов (`cities.coordinates`) и мест (`places.coordinates`) хранятся в типе `geography(Point, 4326)` с пространственным индексом `GIST` для быстрого поиска по радиусу.
  * Линии маршрутов (`routes.route_geometry`) хранятся в типе `geography(LineString, 4326)` с индексом `GIST`.
  * Поле `cities.region_id` является `nullable` для стран без регионального деления.
* **Медиафайлы (MinIO / S3):**
  * Таблица `media` хранит метаданные исходного файла и относительный путь (`path`) в бакете.
  * Таблицы `place_photos` и `city_photos` связывают медиафайлы с сущностями и управляют порядком вывода (`sort_order`) и обложкой (`is_cover`).
* **Уникальные индексы и целостность данных:**
  * Уникальные индексы: `countries.slug`, `countries.iso_code`, `tags.slug`, `users.email`.
  * Составные уникальные индексы: `cities(country_id, slug)`, `places(city_id, slug)`, `reviews(user_id, place_id)`.
  * Проверочные ограничения: `reviews.rating` (`1..5`), а также проверка в `favorites` и `collection_items`, что заполнено ровно одно из двух полей (`place_id` или `route_id`).
