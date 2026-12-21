---
title: Vəzifələr
---

# Vəzifələr

Əməkdaşın iş təyinatında seçilən vəzifələr siyahısı (`job_id`).

:::info Kontekst
Integration token · `jobs` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Vəzifənin identifikatorudur. |
| `name` | string | Vəzifə adı, maks. 120 simvol. Yaradılarkən və yenilənərkən məcburidir. |
| `code` | string/null | Unikal qısa kod, maks. 40 simvol. |
| `active` | boolean | Passiv vəzifə yeni təyinatlarda seçilə bilməz. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı. |
| `deleted_at` | datetime/null | Arxivləşdirilmə vaxtı. |

## Endpointlər

### Vəzifələri siyahıla

**Endpoint** · `GET /api/v1/hr/jobs`

Ada görə sıralı, səhifələnmiş siyahı qaytarır.

**İcazə** · `jobs.read`

Query: `search` (və ya `q`, `name`) — ad və kod üzrə axtarış; `active`; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "active": true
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
      "id": "55555555-5555-4555-8555-555555555555",
      "name": "Satış meneceri",
      "code": "SALES_MGR",
      "active": true,
      "created_at": "2026-07-25T10:00:00+04:00",
      "updated_at": "2026-07-25T10:00:00+04:00",
      "deleted_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/hr/jobs?page=1",
    "last": "https://erp.example.test/api/v1/hr/jobs?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/hr/jobs",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Vəzifə yarat

**Endpoint** · `POST /api/v1/hr/jobs`

Yeni vəzifə yaradır.

**İcazə** · `jobs.create`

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
    "name": "Satış meneceri",
    "code": "SALES_MGR",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Vəzifə yaradıldı.",
  "data": {
    "id": "55555555-5555-4555-8555-555555555555",
    "name": "Satış meneceri",
    "code": "SALES_MGR",
    "active": true,
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — `name` yoxdur və ya `code` təkrarlanır.

### Vəzifəni oxu

**Endpoint** · `GET /api/v1/hr/jobs/{job}`

Bir vəzifəni qaytarır.

**İcazə** · `jobs.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "job": "55555555-5555-4555-8555-555555555555"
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
    "id": "55555555-5555-4555-8555-555555555555",
    "name": "Satış meneceri",
    "code": "SALES_MGR",
    "active": true,
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — vəzifə tapılmadı.

### Vəzifəni yenilə

**Endpoint** · `PUT|PATCH /api/v1/hr/jobs/{job}`

Vəzifəni yeniləyir; `name` hər dəfə göndərilməlidir.

**İcazə** · `jobs.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "job": "55555555-5555-4555-8555-555555555555"
  },
  "query": {},
  "body": {
    "name": "Satış meneceri",
    "code": "SALES_MGR",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Vəzifə yeniləndi.",
  "data": {
    "id": "55555555-5555-4555-8555-555555555555",
    "name": "Satış meneceri",
    "code": "SALES_MGR",
    "active": true,
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — vəzifə tapılmadı; `422` — `name` yoxdur və ya `code` təkrarlanır.

### Vəzifəni arxivləşdir

**Endpoint** · `DELETE /api/v1/hr/jobs/{job}`

Vəzifəni arxivləşdirir. İş təyinatında və ya kadr sənədində istifadə olunan vəzifə arxivləşdirilə bilməz.

**İcazə** · `jobs.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "job": "55555555-5555-4555-8555-555555555555"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Vəzifə arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — vəzifə tapılmadı; `422` — vəzifə iş tarixçəsində istifadə olunur.
