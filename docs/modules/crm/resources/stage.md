---
sidebar_position: 7
title: CRM mərhələləri
---

# CRM mərhələləri

[Pipeline](./pipeline) daxilindəki mərhələləri, onların sırasını və mərhələdən keçid qaydalarını saxlayır. Lead-in mərhələsi lead-in `stage_id` sahəsi ilə dəyişir.

:::info Kontekst
Integration token · `crm_stages` · Partner modulu aktiv olmalıdır
:::

| Kateqoriya | Mənası |
| --- | --- |
| `open` | Açıq (işdə olan) mərhələ. |
| `won` | Uğurla bağlanıb. |
| `lost` | İtirilib. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Mərhələnin identifikatorudur. |
| `pipeline_id` | UUID | Aid olduğu proses. Yaradılarkən məcburidir. Lead-i olan mərhələnin prosesi dəyişdirilə bilməz. |
| `name` | string | Ad, maks. 120 simvol. Yaradılarkən məcburidir. |
| `code` | string | Kod, maks. 80 simvol; proses daxilində unikaldır. Yaradılarkən məcburidir. |
| `category` | string | `open`, `won`, `lost`. Yaradılarkən məcburidir. Lead-i olan mərhələnin kateqoriyası dəyişdirilə bilməz. |
| `default_probability` | integer | `0`–`100`. Prosesdə `auto_update_probability` açıqdırsa lead-ə yazılır. |
| `color` | string/null | Rəng adı (`dark`, `gray`, `red`, `pink`, `grape`, `violet`, `indigo`, `blue`, `cyan`, `teal`, `green`, `lime`, `yellow`, `orange`) və ya `#RRGGBB`. |
| `sequence` | integer | Sıra, `0` və ya daha böyük. |
| `is_default` | boolean | Prosesin default mərhələsidir; yeni lead mərhələsiz yaradılanda bura düşür. Prosesdə yalnız biri default olur. |
| `active` | boolean | Aktiv olmayan mərhələyə lead keçirilə bilməz. |
| `transition_mode` | string | `any` (default) — istənilən mərhələyə keçid; `next` — yalnız növbəti mərhələyə. |
| `allowed_next_stage_ids` | UUID[]/null | Boş deyilsə, lead bu mərhələdən yalnız siyahıdakı mərhələlərə keçə bilər. Eyni prosesdən olmalıdır. |
| `required_fields` | string[]/null | Mərhələdən çıxmaq üçün lead-də doldurulmalı sahələr. |
| `conditions` | object/null | Mərhələdən çıxmaq üçün lead sahələri üzrə şərt ağacı (aşağıda). |
| `task_templates` | object[]/null | Lead mərhələyə girəndə avtomatik yaradılan tapşırıqlar (aşağıda). Məcburi olanlar tamamlanmadan lead mərhələdən çıxa bilməz. |
| `required_documents` | object[]/null | Mərhələdən çıxmaq üçün bağlanmalı və yoxlanmalı sənədlər: `key` (`^[a-z][a-z0-9_-]{0,79}$`), `name`, `required` (default `true`). Bax: [Lead-lər](./lead) səhifəsində tələblər endpoint-ləri. |
| `pipeline_name` | string/null | Prosesin adıdır. |
| `track_stage_outcomes` | boolean | Prosesin eyni adlı parametri. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

`task_templates` elementləri: `key` (məcburi, `required_documents.key` ilə eyni format), `subject` (məcburi), `type` (məcburi: `call`, `meeting`, `email`, `follow_up`, `other`), `priority` (`low`, `normal`, `high`), `sequence` (`0`–`10000`), `required` (default `true`), `prerequisite_keys` (eyni plandakı tapşırıq açarları; dövr yaratmamalıdır), `assigned_user_id`, `remind_days_before` (`0`–`365`), `deadline` — `mode`: `absolute` (`at` saat qurşağı ilə ISO tarix-vaxt), `stage_entry` (mərhələyə giriş + `offset_days`) və ya `record_deadline` (lead-in tarix sahəsi `field`, default `expected_close_date` + `offset_days`).

`conditions` ağacı: qrup `{"type": "group", "operator": "and|or", "children": [...]}`, şərt `{"type": "condition", "field": "<lead sahəsi>", "operator": "...", "value": ...}`. Operatorlar: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`, `contains`, `is_empty`, `not_empty`. Maksimum 5 səviyyə və 50 element.

## Endpointlər

### Mərhələ siyahısını al

**Endpoint** · `GET /api/v1/crm/stages`

Mərhələləri səhifələnmiş siyahı kimi qaytarır (default sıralama `sequence`).

**İcazə** · `crm_stages.read`

Query: `q` — `name`, `code` üzrə axtarış; `sort`; `page`, `per_page`. Filtrlər: `filter[pipeline_id]`, `filter[name]`, `filter[code]`, `filter[category]`, `filter[active]`, `filter[is_default]`, `filter[sequence]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[pipeline_id]": "22222222-2222-4222-8222-222222222222"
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
      "pipeline_id": "22222222-2222-4222-8222-222222222222",
      "name": "Təklif göndərildi",
      "code": "OFFER_SENT",
      "category": "open",
      "default_probability": 40,
      "color": "blue",
      "sequence": 20,
      "is_default": false,
      "active": true,
      "transition_mode": "any",
      "allowed_next_stage_ids": null,
      "required_fields": ["expected_close_date"],
      "conditions": null,
      "task_templates": [
        {
          "key": "follow_up_call",
          "subject": "Təklif üzrə zəng",
          "type": "call",
          "priority": "normal",
          "sequence": 10,
          "required": true,
          "deadline": {
            "mode": "stage_entry",
            "offset_days": 2
          }
        }
      ],
      "required_documents": [
        {
          "key": "signed_offer",
          "name": "İmzalanmış təklif",
          "required": true
        }
      ],
      "pipeline_name": "Satış",
      "track_stage_outcomes": true,
      "created_at": "2026-01-10T09:00:00+04:00",
      "updated_at": "2026-01-10T09:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/stages?page=1",
    "last": "https://erp.example.test/api/v1/crm/stages?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/stages",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### Mərhələ yarat

**Endpoint** · `POST /api/v1/crm/stages`

Prosesdə yeni mərhələ yaradır.

**İcazə** · `crm_stages.create`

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
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "name": "Təklif göndərildi",
    "code": "OFFER_SENT",
    "category": "open",
    "default_probability": 40,
    "color": "blue",
    "sequence": 20,
    "transition_mode": "any",
    "required_fields": ["expected_close_date"]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Mərhələ yaradıldı.",
  "data": {
    "id": "55555555-5555-4555-8555-555555555555",
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "name": "Təklif göndərildi",
    "code": "OFFER_SENT",
    "category": "open",
    "default_probability": 40,
    "color": "blue",
    "sequence": 20,
    "is_default": false,
    "active": true,
    "transition_mode": "any",
    "allowed_next_stage_ids": null,
    "required_fields": ["expected_close_date"],
    "conditions": null,
    "task_templates": null,
    "required_documents": null,
    "pipeline_name": "Satış",
    "track_stage_outcomes": true,
    "created_at": "2026-12-21T11:00:00+04:00",
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat və ya keçid qaydaları yoxlamadan keçmir.

### Mərhələni oxu

**Endpoint** · `GET /api/v1/crm/stages/{stage}`

Bir mərhələni qaytarır.

**İcazə** · `crm_stages.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "stage": "55555555-5555-4555-8555-555555555555"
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
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "name": "Təklif göndərildi",
    "code": "OFFER_SENT",
    "category": "open",
    "default_probability": 40,
    "sequence": 20,
    "is_default": false,
    "active": true,
    "transition_mode": "any",
    "pipeline_name": "Satış",
    "track_stage_outcomes": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — mərhələ tapılmır.

### Mərhələni yenilə

**Endpoint** · `PATCH|PUT /api/v1/crm/stages/{stage}`

Yalnız göndərilən sahələri yeniləyir.

**İcazə** · `crm_stages.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stage": "55555555-5555-4555-8555-555555555555"
  },
  "query": {},
  "body": {
    "default_probability": 50,
    "allowed_next_stage_ids": ["aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mərhələ yeniləndi.",
  "data": {
    "id": "55555555-5555-4555-8555-555555555555",
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "name": "Təklif göndərildi",
    "code": "OFFER_SENT",
    "category": "open",
    "default_probability": 50,
    "allowed_next_stage_ids": ["aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"],
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — mərhələ tapılmır; `422` — məlumat yoxlamadan keçmir və ya lead-i olan mərhələnin prosesi/kateqoriyası dəyişdirilir (`CRM_STAGE_IN_USE`).

### Mərhələlərin sırasını dəyiş

**Endpoint** · `PUT /api/v1/crm/stages/order`

Prosesin bütün aktiv mərhələlərini verilən sıraya düzür (`sequence` 10, 20, 30… yazılır). Siyahıda prosesin bütün aktiv mərhələləri olmalıdır.

**İcazə** · `crm_stages.update` (bütün qeydlərə və `sequence` sahəsinə icazə ilə)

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
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "stage_ids": [
      "55555555-5555-4555-8555-555555555555",
      "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mərhələlərin sırası saxlanıldı.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — proses tapılmır; `422` — siyahı prosesin aktiv mərhələləri ilə uyğun gəlmir.

### Mərhələni sil

**Endpoint** · `DELETE /api/v1/crm/stages/{stage}`

Mərhələni arxivləşdirir. Lead-i olan mərhələ silinmir.

**İcazə** · `crm_stages.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stage": "55555555-5555-4555-8555-555555555555"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mərhələ arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — mərhələ tapılmır; `422` — mərhələdə lead var (`CRM_STAGE_IN_USE`).
