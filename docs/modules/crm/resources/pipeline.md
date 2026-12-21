---
sidebar_position: 5
title: CRM pipeline-ları
---

# CRM pipeline-ları

Lead-lərin keçdiyi iş proseslərini (pipeline) saxlayır. Hər prosesin öz [mərhələləri](./stage) var.

:::info Kontekst
Integration token · `crm_pipelines` · Partner modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Prosesin identifikatorudur. |
| `name` | string | Ad, maks. 120 simvol. Yaradılarkən məcburidir. |
| `code` | string | Unikal qısa kod, maks. 80 simvol. Yaradılarkən məcburidir. |
| `track_stage_outcomes` | boolean | Açıqdırsa, `won`/`lost` mərhələlərə keçid lead-də `won_at`, `lost_at`, `closed_at` yazır. Bağlıdırsa, bu sahələr boş qalır. |
| `auto_update_probability` | boolean | Açıqdırsa, mərhələ dəyişəndə lead-in `probability` dəyəri mərhələdən götürülür. |
| `include_in_sales_reports` | boolean | Prosesin lead-lərinin satış hesabatlarına daxil olub-olmadığını göstərir. |
| `process_type` | string | Köhnə sahə: `sales` və ya `operational`. Göndərilərsə yuxarıdakı üç bayraq uyğun doldurulur (`sales` → hamısı `true`). Yeni inteqrasiyada bayraqlardan istifadə edin. |
| `sequence` | integer | Sıralama, `0` və ya daha böyük. |
| `is_default` | boolean | Default prosesdir. Yalnız bir proses default ola bilər; yenisi seçiləndə köhnəsi avtomatik götürülür. |
| `active` | boolean | Aktiv olmayan prosesə lead keçirilə bilməz. |
| `stages_count` | integer/null | Prosesin mərhələ sayıdır. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

## Endpointlər

### Pipeline siyahısını al

**Endpoint** · `GET /api/v1/crm/pipelines`

Prosesləri səhifələnmiş siyahı kimi qaytarır (default sıralama `sequence`).

**İcazə** · `crm_pipelines.read`

Query: `q` — `name`, `code` üzrə axtarış; `sort`; `page`, `per_page`. Filtrlər: `filter[name]`, `filter[code]`, `filter[active]`, `filter[is_default]`, `filter[sequence]`.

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
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Satış",
      "code": "SALES",
      "track_stage_outcomes": true,
      "auto_update_probability": true,
      "include_in_sales_reports": true,
      "process_type": "sales",
      "sequence": 10,
      "is_default": true,
      "active": true,
      "stages_count": 5,
      "created_at": "2026-01-10T09:00:00+04:00",
      "updated_at": "2026-01-10T09:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/pipelines?page=1",
    "last": "https://erp.example.test/api/v1/crm/pipelines?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/pipelines",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### Pipeline yarat

**Endpoint** · `POST /api/v1/crm/pipelines`

Yeni proses yaradır.

**İcazə** · `crm_pipelines.create`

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
    "name": "Satış",
    "code": "SALES",
    "track_stage_outcomes": true,
    "auto_update_probability": true,
    "include_in_sales_reports": true,
    "sequence": 10,
    "is_default": true,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "İş prosesi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Satış",
    "code": "SALES",
    "track_stage_outcomes": true,
    "auto_update_probability": true,
    "include_in_sales_reports": true,
    "process_type": "sales",
    "sequence": 10,
    "is_default": true,
    "active": true,
    "stages_count": 0,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir (məs. `code` artıq var).

### Pipeline-ı oxu

**Endpoint** · `GET /api/v1/crm/pipelines/{pipeline}`

Bir prosesi qaytarır.

**İcazə** · `crm_pipelines.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "pipeline": "22222222-2222-4222-8222-222222222222"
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
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Satış",
    "code": "SALES",
    "track_stage_outcomes": true,
    "auto_update_probability": true,
    "include_in_sales_reports": true,
    "process_type": "sales",
    "sequence": 10,
    "is_default": true,
    "active": true,
    "stages_count": 5,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-01-10T09:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — proses tapılmır.

### Pipeline-ı yenilə

**Endpoint** · `PATCH|PUT /api/v1/crm/pipelines/{pipeline}`

Yalnız göndərilən sahələri yeniləyir.

**İcazə** · `crm_pipelines.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "pipeline": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "auto_update_probability": false
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "İş prosesi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Satış",
    "code": "SALES",
    "track_stage_outcomes": true,
    "auto_update_probability": false,
    "include_in_sales_reports": true,
    "process_type": "sales",
    "sequence": 10,
    "is_default": true,
    "active": true,
    "stages_count": 5,
    "created_at": "2026-01-10T09:00:00+04:00",
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — proses tapılmır; `422` — məlumat yoxlamadan keçmir.

### Pipeline-ı sil

**Endpoint** · `DELETE /api/v1/crm/pipelines/{pipeline}`

Prosesi arxivləşdirir. Lead-i olan proses silinmir.

**İcazə** · `crm_pipelines.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "pipeline": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "İş prosesi arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — proses tapılmır; `422` — prosesdə lead var (`CRM_PIPELINE_IN_USE`).
