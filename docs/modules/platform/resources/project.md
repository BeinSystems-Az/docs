---
sidebar_position: 15
title: Layihələr
---

# Layihələr

Xərc və gəlirləri bölmək üçün istifadə olunan layihələri idarə edir. Layihə ID-si (`project_id`) sənədlərdə layihəni seçmək üçün göndərilir.

:::info Kontekst
Integration token · `projects`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Layihənin identifikatorudur. |
| `name` | string | Layihənin adıdır. Yaradarkən məcburidir, maks. 255 simvol. |
| `code` | string | Unikal kod. Yaradarkən məcburidir, maks. 100 simvol. |
| `description` | string/null | Təsvir, maks. 1000 simvol. |
| `active` | boolean | Layihənin aktiv olub-olmadığı. |
| `archived_at` | datetime/null | Arxivə çıxarılma vaxtı; arxivdə deyilsə `null` (yalnız response). |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı (yalnız response). |

Tenantda əlavə sahələr (custom fields) qurulubsa, onlar da eyni səviyyədə göndərilir və qaytarılır.

## Endpointlər

### Layihələrin siyahısı

**Endpoint** · `GET /api/v1/projects`

Layihələri ada görə səhifələnmiş qaytarır. `q` — kod, ad və təsvirdə axtarış; `filter[code]`, `filter[name]`, `filter[active]`, `filter[created_at]`; `archive_view` — `current` (standart), `archived`, `all`; `per_page`, `page`.

**İcazə** · `projects.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "anbar",
    "filter[active]": "true",
    "archive_view": "current",
    "per_page": 20,
    "page": 1
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": [
    {
      "id": "44444444-4444-4444-8444-444444444444",
      "name": "Yeni anbar tikintisi",
      "code": "PRJ-001",
      "description": "Sintetik nümunə layihə",
      "active": true,
      "archived_at": null,
      "created_at": "2026-01-15T09:00:00.000000Z",
      "updated_at": "2026-01-15T09:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/projects?page=1",
    "last": "https://erp.example.test/api/v1/projects?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr düzgün deyil.

### Layihə yarat

**Endpoint** · `POST /api/v1/projects`

Yeni layihə yaradır.

**İcazə** · `projects.create`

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
    "name": "Yeni anbar tikintisi",
    "code": "PRJ-001",
    "description": "Sintetik nümunə layihə",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Layihə yaradıldı.",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Yeni anbar tikintisi",
    "code": "PRJ-001",
    "description": "Sintetik nümunə layihə",
    "active": true,
    "archived_at": null,
    "created_at": "2026-01-15T09:00:00.000000Z",
    "updated_at": "2026-01-15T09:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir (məs. `code` artıq istifadə olunur).

### Layihəni oxu

**Endpoint** · `GET /api/v1/projects/{project}`

Bir layihəni qaytarır.

**İcazə** · `projects.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "project": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Yeni anbar tikintisi",
    "code": "PRJ-001",
    "description": "Sintetik nümunə layihə",
    "active": true,
    "archived_at": null,
    "created_at": "2026-01-15T09:00:00.000000Z",
    "updated_at": "2026-01-15T09:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Layihəni yenilə

**Endpoint** · `PATCH|PUT /api/v1/projects/{project}`

Yalnız göndərilən sahələri yeniləyir; bütün sahələr opsionaldır.

**İcazə** · `projects.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "project": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {
    "description": "Yenilənmiş təsvir"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Layihə yeniləndi.",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Yeni anbar tikintisi",
    "code": "PRJ-001",
    "description": "Yenilənmiş təsvir",
    "active": true,
    "archived_at": null,
    "created_at": "2026-01-15T09:00:00.000000Z",
    "updated_at": "2026-01-15T09:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Layihəni arxivə çıxar və ya qaytar

**Endpoint** · `PATCH /api/v1/projects/{record}/archive`

`archived: true` layihəni arxivə çıxarır, `false` arxivdən qaytarır. Arxivdəki layihə siyahıda standart olaraq görünmür.

**İcazə** · `projects.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "44444444-4444-4444-8444-444444444444"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Layihəni sil

**Endpoint** · `DELETE /api/v1/projects/{project}`

Layihəni silir; sonra o, siyahıda və oxumada tapılmır.

**İcazə** · `projects.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "project": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Layihə arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.
