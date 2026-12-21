---
sidebar_position: 4
title: Ölkələr
---

# Ölkələr

Ölkələr tərəfdaş və təşkilat məlumatlarında istifadə olunan ölkə kataloqudur.

:::info Kontekst
Integration token · `countries.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Ölkənin ID-si (məs. tərəfdaşın `country_id` sahəsi). |
| `code` | string, tələb olunur | İki böyük hərfli unikal ölkə kodu (`AZ`, `GE`). Yaradıldıqdan sonra dəyişdirilə bilməz. |
| `name` | string, tələb olunur | Ölkənin adı (maks. 255). |
| `system_key` | string/null, yalnız oxunur | Sistem ölkələrinin açarı; doluysa ölkə silinə bilməz. |

## Siyahı parametrləri

- `page`, `per_page` — səhifələmə.

## Endpointlər

### Ölkələr siyahısını al

**Endpoint** · `GET /api/v1/countries`

Ölkə kataloqunu səhifələnmiş qaytarır.

**İcazə** · `countries.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "page": 1,
    "per_page": 20
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeydlər uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "code": "GE",
      "name": "Gürcüstan",
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "system_key": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/...?page=1",
    "last": "https://erp.example.test/api/v1/...?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/...",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Ölkə yarat

**Endpoint** · `POST /api/v1/countries`

Yeni ölkə əlavə edir.

**İcazə** · `countries.create`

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
    "code": "GE",
    "name": "Gürcüstan"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "GE",
    "name": "Gürcüstan",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Ölkəni oxu

**Endpoint** · `GET /api/v1/countries/{country}`

Bir qeydi qaytarır.

**İcazə** · `countries.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "country": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "GE",
    "name": "Gürcüstan",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Ölkəni yenilə

**Endpoint** · `PATCH|PUT /api/v1/countries/{country}`

Ölkənin adını yeniləyir. `code` və `name` göndərilməlidir; `code` mövcud dəyərlə eyni olmalıdır.

**İcazə** · `countries.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "country": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "code": "GE",
    "name": "Gürcüstan"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "GE",
    "name": "Gürcüstan",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya `code` dəyişdirilib.

### Ölkəni sil

**Endpoint** · `DELETE /api/v1/countries/{country}`

Ölkəni silir. Sistem ölkəsi, təşkilatın ölkəsi və tərəfdaşlarda istifadə olunan ölkə silinmir.

**İcazə** · `countries.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "country": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `409` — sistem ölkəsi, təşkilat ölkəsi və ya tərəfdaşda istifadə olunur.
