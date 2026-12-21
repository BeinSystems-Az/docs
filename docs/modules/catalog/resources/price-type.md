---
sidebar_position: 2
title: Qiymət tipləri
---

# Qiymət tipləri

Məhsula əsas satış qiymətindən əlavə qiymətlər (topdan, diler və s.) vermək üçün istifadə olunan qiymət tipləri.

:::info Kontekst
Integration token · `price_types.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qiymət tipinin identifikatorudur; məhsulun `prices[].price_type_id` sahəsində istifadə olunur. |
| `name` | string | Qiymət tipinin adıdır (məs. “Topdan”, “Pərakəndə”). **Request-də məcburidir**, maksimum 100 simvol. |
| `is_system` | boolean | Sistem qiymət tipidir; belə tip dəyişdirilə və silinə bilməz. |
| `system_key` | string/null | Sistem qiymət tipinin sabit açarıdır; istifadəçi tipləri üçün `null`. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |
| `deleted_at` | datetime/null | Detail response-da silinmə vaxtıdır; aktiv tip üçün `null`. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/price-types`

Qiymət tiplərini səhifə-səhifə qaytarır.

**İcazə** · `price_types.read`

Query: `query` — ad üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `filter[<field>]` — `name`, `is_system`, `created_at`; `sort` — eyni field-lər, azalan sıra üçün `-` prefiksi (məs. `sort=-created_at`); `archive_view` — `current` (default), `archived`, `all`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "topdan",
    "page": 1,
    "per_page": 15
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "inventory::messages.price_types_listed",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Topdan",
      "system_key": null,
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/price-types?page=1",
    "last": "https://<api-host>/api/v1/price-types?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/price-types",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/price-types`

Yeni qiymət tipi yaradır.

**İcazə** · `price_types.create`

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
    "name": "Topdan"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "inventory::messages.price_type_created",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Topdan",
    "is_system": false,
    "system_key": null,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Oxu

**Endpoint** · `GET /api/v1/price-types/{price_type}`

Bir qiymət tipinin məlumatını qaytarır.

**İcazə** · `price_types.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "price_type": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "inventory::messages.price_type_shown",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Topdan",
    "is_system": false,
    "system_key": null,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/price-types/{price_type}`

Qiymət tipinin adını dəyişir. `PATCH` da eyni qaydada işləyir. Sistem tipləri dəyişdirilmir.

**İcazə** · `price_types.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "price_type": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Topdan satış"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "inventory::messages.price_type_updated",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Topdan satış",
    "is_system": false,
    "system_key": null,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya sistem qiymət tipidir (`SYSTEM_PRICE_TYPE_IMMUTABLE`).

### Sil

**Endpoint** · `DELETE /api/v1/price-types/{price_type}`

Qiymət tipini silir. Sistem tipləri silinmir.

**İcazə** · `price_types.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "price_type": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "inventory::messages.price_type_archived",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya sistem qiymət tipidir (`SYSTEM_PRICE_TYPE_IMMUTABLE`).

### Arxivlə / arxivdən çıxar

**Endpoint** · `PATCH /api/v1/price-types/{record}/archive`

Qiymət tipi qeydini arxivə köçürür (`archived: true`) və ya arxivdən qaytarır (`archived: false`). Arxivlənmiş qeydlər siyahıda default görünmür; onları `archive_view=archived` və ya `archive_view=all` ilə oxuyun.

**İcazə** · `price_types.update`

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
