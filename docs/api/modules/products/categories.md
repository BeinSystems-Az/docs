---
sidebar_position: 3
slug: /api/catalog/categories
---

# Kateqoriyalar

:::info Kontekst
Integration token · `categories.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kateqoriyanın identifikatorudur; məhsulda `category_id` kimi istifadə olunur. |
| `name` | string | Kateqoriya adıdır. **Request-də məcburidir**, maksimum 100 simvol, unikaldır. |
| `parent_id` | UUID/null | Üst kateqoriyadır; kateqoriya özünə üst ola bilməz. |
| `parent_name` | string/null | Response-da üst kateqoriyanın adıdır (`parent` da eyni adı qaytarır). |
| `active` | boolean | Kateqoriyanın yeni məhsullarda seçilə bilməsini idarə edir. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/categories`

Kateqoriyaları səhifə-səhifə qaytarır. Siyahı sətrində yalnız qeydin öz sahələri və əlaqələrin `*_name` adları gəlir; tam görünüş üçün detail endpoint-indən istifadə edin.

**İcazə** · `categories.read`

Query: `query` — ad üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `filter[<field>]` — `id`, `name`, `parent_id`, `active`, `created_at`; `sort` — eyni field-lər, azalan sıra üçün `-` prefiksi (məs. `sort=-created_at`); `archive_view` — `current` (default), `archived`, `all`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "içki",
    "page": 1,
    "per_page": 15,
    "filter[parent_id]": "33333333-3333-4333-8333-333333333333"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Kateqoriyalar yükləndi.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "İçkilər",
      "parent_id": "33333333-3333-4333-8333-333333333333",
      "active": true,
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00",
      "parent_name": "Qida"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/categories?page=1",
    "last": "https://<api-host>/api/v1/categories?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/categories",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/categories`

Yeni kateqoriya yaradır.

**İcazə** · `categories.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {},
  "query": {},
  "body": {
    "name": "İçkilər",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Kateqoriya yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "İçkilər",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": "Qida",
    "parent_name": "Qida",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Oxu

**Endpoint** · `GET /api/v1/categories/{category}`

Bir kateqoriyanın məlumatını qaytarır.

**İcazə** · `categories.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "category": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Kateqoriya yükləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "İçkilər",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": "Qida",
    "parent_name": "Qida",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/categories/{category}`

Kateqoriyanı yeniləyir. `PATCH` da eyni qaydada işləyir; hər iki halda `name` məcburidir.

**İcazə** · `categories.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "category": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Soyuq içkilər",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Kateqoriya yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Soyuq içkilər",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": "Qida",
    "parent_name": "Qida",
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Sil

**Endpoint** · `DELETE /api/v1/categories/{category}`

Kateqoriyanı silir.

**İcazə** · `categories.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "category": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Kateqoriya arxivləndi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Arxivlə / arxivdən çıxar

**Endpoint** · `PATCH /api/v1/categories/{record}/archive`

Kateqoriya qeydini arxivə köçürür (`archived: true`) və ya arxivdən qaytarır (`archived: false`). Arxivlənmiş qeydlər siyahıda default görünmür; onları `archive_view=archived` və ya `archive_view=all` ilə oxuyun.

**İcazə** · `categories.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "archived": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `archived` göndərilməyib.
