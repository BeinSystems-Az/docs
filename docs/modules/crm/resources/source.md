---
sidebar_position: 6
title: CRM mənbələri
---

# CRM mənbələri

Lead-lərin haradan gəldiyini göstərən mənbə siyahısıdır (vebsayt, zəng, sərgi və s.). Lead-də `source_id` ilə seçilir.

:::info Kontekst
Integration token · `crm_sources` · Partner modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Mənbənin identifikatorudur. |
| `name` | string | Ad, maks. 120 simvol. Yaradılarkən məcburidir. |
| `code` | string | Unikal qısa kod, maks. 80 simvol. Yaradılarkən məcburidir. |
| `description` | string/null | Təsvir, maks. 2000 simvol. |
| `sequence` | integer | Sıralama, `0` və ya daha böyük. |
| `active` | boolean | Aktiv olmayan mənbə yeni seçimlərdə istifadə olunmamalıdır. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

## Endpointlər

### Mənbə siyahısını al

**Endpoint** · `GET /api/v1/crm/sources`

Səhifələnmiş siyahı qaytarır (default sıralama `sequence`).

**İcazə** · `crm_sources.read`

Query: `q` — `name`, `code` üzrə axtarış; `sort`; `page`, `per_page`. Filtrlər: `filter[name]`, `filter[code]`, `filter[active]`, `filter[sequence]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[active]": true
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
      "id": "77777777-7777-4777-8777-777777777777",
      "name": "Vebsayt",
      "code": "WEBSITE",
      "description": "Saytdakı əlaqə forması",
      "sequence": 10,
      "active": true,
      "created_at": "2026-01-10T09:00:00+04:00",
      "updated_at": "2026-01-10T09:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/sources?page=1",
    "last": "https://erp.example.test/api/v1/crm/sources?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/sources",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### Mənbə yarat

**Endpoint** · `POST /api/v1/crm/sources`

Yeni qeyd yaradır.

**İcazə** · `crm_sources.create`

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
    "name": "Vebsayt",
    "code": "WEBSITE",
    "description": "Saytdakı əlaqə forması",
    "sequence": 10,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Mənbə yaradıldı.",
  "data": {
    "id": "77777777-7777-4777-8777-777777777777",
    "name": "Vebsayt",
    "code": "WEBSITE",
    "description": "Saytdakı əlaqə forması",
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir (məs. `code` artıq var).

### Mənbəni oxu

**Endpoint** · `GET /api/v1/crm/sources/{source}`

Bir qeydi qaytarır.

**İcazə** · `crm_sources.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "source": "77777777-7777-4777-8777-777777777777"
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
    "id": "77777777-7777-4777-8777-777777777777",
    "name": "Vebsayt",
    "code": "WEBSITE",
    "description": "Saytdakı əlaqə forması",
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Mənbəni yenilə

**Endpoint** · `PATCH|PUT /api/v1/crm/sources/{source}`

Yalnız göndərilən sahələri yeniləyir.

**İcazə** · `crm_sources.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "source": "77777777-7777-4777-8777-777777777777"
  },
  "query": {},
  "body": {
    "active": false
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mənbə yeniləndi.",
  "data": {
    "id": "77777777-7777-4777-8777-777777777777",
    "name": "Vebsayt",
    "code": "WEBSITE",
    "description": "Saytdakı əlaqə forması",
    "sequence": 10,
    "active": false,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir.

### Mənbəni sil

**Endpoint** · `DELETE /api/v1/crm/sources/{source}`

Mənbəni arxivləşdirir.

**İcazə** · `crm_sources.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "source": "77777777-7777-4777-8777-777777777777"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mənbə arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.
