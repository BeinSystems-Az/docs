---
sidebar_position: 4
title: İtirmə səbəbləri
---

# İtirmə səbəbləri

Lead-in niyə itirildiyini göstərən səbəblər siyahısıdır. Lead `lost` kateqoriyalı mərhələyə keçəndə `lost_reason_id` ilə seçilir.

:::info Kontekst
Integration token · `crm_lost_reasons` · Partner modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Səbəbin identifikatorudur. |
| `name` | string | Ad, maks. 120 simvol. Yaradılarkən məcburidir. |
| `code` | string | Unikal qısa kod, maks. 80 simvol. Yaradılarkən məcburidir. |
| `description` | string/null | Təsvir, maks. 2000 simvol. |
| `requires_note` | boolean | Açıqdırsa, bu səbəb seçilən lead-də `lost_note` məcburidir. |
| `sequence` | integer | Sıralama, `0` və ya daha böyük. |
| `active` | boolean | Lead-də yalnız aktiv səbəb seçilə bilər. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

## Endpointlər

### İtirmə səbəbi siyahısını al

**Endpoint** · `GET /api/v1/crm/lost-reasons`

Səhifələnmiş siyahı qaytarır (default sıralama `sequence`).

**İcazə** · `crm_lost_reasons.read`

Query: `q` — `name`, `code` üzrə axtarış; `sort`; `page`, `per_page`. Filtrlər: `filter[name]`, `filter[code]`, `filter[active]`, `filter[requires_note]`, `filter[sequence]`.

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
      "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "name": "Qiymət",
      "code": "PRICE",
      "description": "Müştəri qiyməti yüksək hesab etdi",
      "requires_note": true,
      "sequence": 10,
      "active": true,
      "created_at": "2026-01-10T09:00:00+04:00",
      "updated_at": "2026-01-10T09:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/lost-reasons?page=1",
    "last": "https://erp.example.test/api/v1/crm/lost-reasons?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/lost-reasons",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### İtirmə səbəbi yarat

**Endpoint** · `POST /api/v1/crm/lost-reasons`

Yeni qeyd yaradır.

**İcazə** · `crm_lost_reasons.create`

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
    "name": "Qiymət",
    "code": "PRICE",
    "description": "Müştəri qiyməti yüksək hesab etdi",
    "requires_note": true,
    "sequence": 10,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "İtirmə səbəbi yaradıldı.",
  "data": {
    "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "name": "Qiymət",
    "code": "PRICE",
    "description": "Müştəri qiyməti yüksək hesab etdi",
    "requires_note": true,
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir (məs. `code` artıq var).

### İtirmə səbəbini oxu

**Endpoint** · `GET /api/v1/crm/lost-reasons/{lostReason}`

Bir qeydi qaytarır.

**İcazə** · `crm_lost_reasons.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "lostReason": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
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
    "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "name": "Qiymət",
    "code": "PRICE",
    "description": "Müştəri qiyməti yüksək hesab etdi",
    "requires_note": true,
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### İtirmə səbəbini yenilə

**Endpoint** · `PATCH|PUT /api/v1/crm/lost-reasons/{lostReason}`

Yalnız göndərilən sahələri yeniləyir.

**İcazə** · `crm_lost_reasons.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "lostReason": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
  },
  "query": {},
  "body": {
    "requires_note": false
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "İtirmə səbəbi yeniləndi.",
  "data": {
    "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "name": "Qiymət",
    "code": "PRICE",
    "description": "Müştəri qiyməti yüksək hesab etdi",
    "requires_note": false,
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir.

### İtirmə səbəbini sil

**Endpoint** · `DELETE /api/v1/crm/lost-reasons/{lostReason}`

Səbəbi arxivləşdirir.

**İcazə** · `crm_lost_reasons.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "lostReason": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "İtirmə səbəbi arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.
