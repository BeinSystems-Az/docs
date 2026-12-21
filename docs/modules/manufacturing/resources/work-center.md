---
sidebar_position: 6
title: İş mərkəzləri
---

# İş mərkəzləri

İş mərkəzi istehsal mərhələlərinin icra olunduğu sex, xətt və ya avadanlıq qrupudur. Marşrut mərhələləri `work_center_id` ilə iş mərkəzinə bağlanır.

:::info Kontekst
Integration token · `manufacturing_work_centers.read/create/update/delete`
:::

`/manufacturing/work-centers` endpoint-ləri üçün Ayarlar → İstehsalat bölməsində mərhələlər (`stages`) imkanı aktiv olmalıdır, əks halda `422` qaytarılır.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | İş mərkəzinin identifikatorudur. |
| `branch_id` | UUID | İş mərkəzinin aid olduğu filialdır. Yazmada göndərilməsə istifadəçinin əsas filialı götürülür. |
| `code` | string | İş mərkəzinin kodudur (maks. 64). Yaradarkən məcburidir. |
| `name` | string | İş mərkəzinin adıdır (maks. 255). Yaradarkən məcburidir. |
| `capacity_per_hour` | decimal string | Saatlıq istehsal gücüdür (≥ 0). Default `0`. |
| `efficiency_percent` | integer | Səmərəlilik faizidir (≥ 1). Default `100`. |
| `active` | boolean | İş mərkəzinin istifadədə olub-olmadığını göstərir. Default `true`. |
| `archived_at` | datetime/null | Arxivlənmə vaxtıdır; arxivdə deyilsə `null`. |

## Endpointlər

### İş mərkəzlərinin siyahısını al

**Endpoint** · `GET /api/v1/manufacturing/work-centers`

İş mərkəzlərini `code` üzrə səhifələnmiş qaytarır. Siyahı sətirlərinə `branch_name` əlavə olunur.

**İcazə** · `manufacturing_work_centers.read`

Filtrlər: `archive_view` — `current` (default, arxivdə olmayanlar), `archived`, `all`; `per_page` (1–100, default 25), `page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "archive_view": "current",
    "page": 1,
    "per_page": 25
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
      "id": "22222222-2222-4222-8222-222222222222",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəzi filial",
      "code": "WC-MIX",
      "name": "Qarışdırma sexi",
      "capacity_per_hour": "120.00000000",
      "efficiency_percent": 95,
      "active": true,
      "archived_at": null,
      "created_at": "2026-09-22T08:00:00.000000Z",
      "updated_at": "2026-09-22T08:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/work-centers?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/work-centers?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 25,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — `archive_view` yanlışdır və ya `stages` imkanı aktiv deyil.

### İş mərkəzi yarat

**Endpoint** · `POST /api/v1/manufacturing/work-centers`

Yeni iş mərkəzi yaradır.

**İcazə** · `manufacturing_work_centers.create`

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
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "WC-MIX",
    "name": "Qarışdırma sexi",
    "capacity_per_hour": 120,
    "efficiency_percent": 95,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "WC-MIX",
    "name": "Qarışdırma sexi",
    "capacity_per_hour": "120.00000000",
    "efficiency_percent": 95,
    "active": true,
    "archived_at": null,
    "created_at": "2026-09-22T08:00:00.000000Z",
    "updated_at": "2026-09-22T08:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — yoxlama xətası və ya `stages` imkanı aktiv deyil.

### İş mərkəzini oxu

**Endpoint** · `GET /api/v1/manufacturing/work-centers/{workCenter}`

Bir iş mərkəzini qaytarır.

**İcazə** · `manufacturing_work_centers.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "workCenter": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — iş mərkəzi tapılmır.

### İş mərkəzini yenilə

**Endpoint** · `PATCH|PUT /api/v1/manufacturing/work-centers/{workCenter}`

Yalnız göndərilən sahələri yeniləyir.

**İcazə** · `manufacturing_work_centers.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "workCenter": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "capacity_per_hour": 150,
    "active": false
  }
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — iş mərkəzi tapılmır; `422` — yoxlama xətası.

### İş mərkəzini sil

**Endpoint** · `DELETE /api/v1/manufacturing/work-centers/{workCenter}`

İş mərkəzini silir; o, siyahıda daha görünmür.

**İcazə** · `manufacturing_work_centers.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "workCenter": "22222222-2222-4222-8222-222222222222"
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
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — iş mərkəzi tapılmır.

### İş mərkəzini arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/manufacturing-work-centers/{record}/archive`

`archived: true` iş mərkəzini arxivə göndərir, `archived: false` arxivdən qaytarır. Arxivdəki iş mərkəzi standart siyahıda görünmür.

**İcazə** · `manufacturing_work_centers.update`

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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — iş mərkəzi tapılmır; `422` — `archived` göndərilməyib.
