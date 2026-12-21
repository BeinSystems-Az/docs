---
sidebar_position: 3
title: Lead-lər
---

# Lead-lər

Potensial satış imkanını saxlayır: əlaqə məlumatı, gözlənən gəlir, ehtimal, məsul istifadəçi və iş prosesində (pipeline) cari mərhələ. Mərhələ dəyişikliyi `stage_id` yeniləməsi ilə edilir.

:::info Kontekst
Integration token · `crm_leads` · Partner modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Lead-in identifikatorudur. |
| `name` | string | Lead-in adıdır. Yaradılarkən məcburidir, maks. 200 simvol. |
| `pipeline_id` | UUID/null | İş prosesidir. Göndərilməsə, `stage_id`-nin prosesi və ya default proses götürülür. |
| `stage_id` | UUID/null | Cari mərhələdir. Göndərilməsə, prosesin default mərhələsi seçilir. Mərhələ aktiv olmalı və seçilmiş prosesə aid olmalıdır. |
| `partner_id` | UUID/null | Bağlı tərəf-müqabildir. Aktiv olmalı və lead-in filialında görünməlidir. |
| `contact_name` | string/null | Əlaqə şəxsinin adıdır, maks. 200 simvol. |
| `company_name` | string/null | Şirkət adıdır, maks. 200 simvol. |
| `phone` | string/null | Telefon, maks. 50 simvol. |
| `email` | string/null | E-poçt ünvanı, maks. 150 simvol. |
| `owner_user_id` | UUID/null | Məsul istifadəçidir. Göndərilməsə, token-in istifadəçisi yazılır. İstifadəçi lead-in filialına aid olmalıdır. |
| `branch_id` | UUID | Filialdır. Yaradılarkən göndərilməsə, əsas filial götürülür. Tapşırığı və ya satış sifarişi olan lead-in filialı dəyişdirilə bilməz. |
| `department_id` | UUID/null | Şöbədir. |
| `source_id` | UUID/null | Lead mənbəyidir ([CRM mənbələri](./source)). |
| `currency_id` | UUID/null | Gözlənən gəlirin valyutasıdır. |
| `expected_revenue` | number | Gözlənən gəlir, `0` və ya daha böyük. |
| `probability` | integer | Uğur ehtimalı, `0`–`100`. Prosesdə `auto_update_probability` açıqdırsa və göndərilməyibsə, mərhələ dəyişəndə mərhələnin `default_probability` dəyəri yazılır; `won` mərhələdə `100`, `lost` mərhələdə `0` olur. |
| `expected_close_date` | date/null | Planlaşdırılan bağlanma tarixidir. |
| `description` | string/null | Əlavə izah, maks. 10000 simvol. |
| `lost_reason_id` | UUID/null | İtirmə səbəbidir ([İtirmə səbəbləri](./lost-reason)). Yalnız `lost` kateqoriyalı mərhələdə saxlanılır. |
| `lost_note` | string/null | İtirmə qeydi, maks. 4000 simvol. Səbəbdə `requires_note` açıqdırsa məcburidir. |
| `won_at` | datetime/null | `won` mərhələyə keçid vaxtıdır. Yalnız oxunur. |
| `lost_at` | datetime/null | `lost` mərhələyə keçid vaxtıdır. Yalnız oxunur. |
| `closed_at` | datetime/null | Lead-in bağlandığı vaxtdır. Yalnız oxunur. |
| `version` | integer | Paralel dəyişikliyi aşkarlamaq üçündür. Yeniləmədə göndərilsə və cari dəyərlə uyğun gəlməsə `409` qaytarılır. |
| `pipeline_name`, `stage_name` | string/null | Proses və mərhələnin adıdır. |
| `stage_category` | string/null | Mərhələnin kateqoriyası: `open`, `won`, `lost`. |
| `stage_color` | string/null | Mərhələnin rəngidir. |
| `partner_name` | string/null | Tərəf-müqabilin adıdır. |
| `commercial_partner_id`, `commercial_partner_name` | UUID/null, string/null | Tərəf-müqabilin baş (kommersiya) partnyorudur. |
| `owner_user_name`, `branch_name`, `source_name`, `currency_name`, `lost_reason_name` | string/null | Əlaqəli qeydlərin adlarıdır. |
| `currency_code` | string/null | Valyuta kodudur. |
| `tasks_count` | integer/null | Lead-ə bağlı tapşırıqların sayıdır. |
| `sale_orders_count` | integer/null | Lead-dən yaradılmış satış sifarişlərinin sayıdır. |
| `next_task` | object/null | Yalnız siyahıda: növbəti açıq tapşırığın qısa məlumatı (`id`, `subject`, `type`, `status`, `scheduled_at`, `due_at`, `assigned_user_id`, `assigned_user_name`, `is_overdue`, `version`). |
| `task_insights_visible` | boolean | `next_task` məlumatının bu token üçün görünən olub-olmadığını göstərir. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

Tenant-da əlavə sahələr (custom fields) qurulubsa, onlar da response-da və request body-də öz adları ilə gəlir.

## Endpointlər

### Lead siyahısını al

**Endpoint** · `GET /api/v1/crm/leads`

Lead-ləri səhifələnmiş siyahı kimi qaytarır. `meta.totals.expected_revenue` filtrə uyğun bütün lead-lərin gözlənən gəlir cəmidir.

**İcazə** · `crm_leads.read`

Query: `q` — `name`, `contact_name`, `company_name`, `phone`, `email` üzrə axtarış; `sort` — sahə adı, azalan üçün `-` (məs. `-created_at`); `page`, `per_page`. Filtrlər: `filter[name]`, `filter[pipeline_id]`, `filter[stage_id]`, `filter[partner_id]`, `filter[owner_user_id]`, `filter[branch_id]`, `filter[source_id]`, `filter[currency_id]`, `filter[probability]`, `filter[expected_close_date]`, `filter[created_at]`, `filter[updated_at]`. Tarix sahələrində `filter[x][from]` / `filter[x][to]`, digərlərində `filter[x][operator]` (`eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `like`) istifadə oluna bilər.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[stage_id]": "55555555-5555-4555-8555-555555555555",
    "sort": "-created_at",
    "per_page": 20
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
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "Ofis mebeli təklifi",
      "pipeline_id": "22222222-2222-4222-8222-222222222222",
      "stage_id": "55555555-5555-4555-8555-555555555555",
      "partner_id": "33333333-3333-4333-8333-333333333333",
      "owner_user_id": "66666666-6666-4666-8666-666666666666",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "department_id": null,
      "source_id": "77777777-7777-4777-8777-777777777777",
      "currency_id": "88888888-8888-4888-8888-888888888888",
      "expected_revenue": 12500,
      "probability": 40,
      "description": null,
      "lost_reason_id": null,
      "lost_note": null,
      "version": 3,
      "contact_name": "Nümunə Şəxs",
      "company_name": "Nümunə MMC",
      "phone": "+994500000000",
      "email": "contact@example.test",
      "pipeline_name": "Satış",
      "stage_name": "Təklif göndərildi",
      "stage_category": "open",
      "stage_color": "blue",
      "partner_name": "Nümunə MMC",
      "commercial_partner_id": null,
      "commercial_partner_name": null,
      "owner_user_name": "Nümunə İstifadəçi",
      "branch_name": "Mərkəz",
      "source_name": "Vebsayt",
      "currency_name": "Azərbaycan manatı",
      "currency_code": "AZN",
      "lost_reason_name": null,
      "expected_close_date": "2026-12-30",
      "won_at": null,
      "lost_at": null,
      "closed_at": null,
      "tasks_count": 2,
      "task_insights_visible": true,
      "next_task": {
        "id": "99999999-9999-4999-8999-999999999999",
        "subject": "Müştəriyə zəng",
        "type": "call",
        "status": "planned",
        "scheduled_at": null,
        "due_at": "2026-12-22T10:00:00+04:00",
        "assigned_user_id": "66666666-6666-4666-8666-666666666666",
        "assigned_user_name": "Nümunə İstifadəçi",
        "is_overdue": false,
        "version": 1
      },
      "sale_orders_count": 0,
      "created_at": "2026-12-01T09:00:00+04:00",
      "updated_at": "2026-12-15T12:30:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/leads?page=1",
    "last": "https://erp.example.test/api/v1/crm/leads?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/leads",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "expected_revenue": 12500
    },
    "work_views_supported": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — query parametrləri düzgün deyil.

### Lead yarat

**Endpoint** · `POST /api/v1/crm/leads`

Yeni lead yaradır. Mərhələ göstərilməsə, default prosesin default mərhələsinə düşür.

**İcazə** · `crm_leads.create`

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
    "name": "Ofis mebeli təklifi",
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "stage_id": "55555555-5555-4555-8555-555555555555",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "contact_name": "Nümunə Şəxs",
    "company_name": "Nümunə MMC",
    "phone": "+994500000000",
    "email": "contact@example.test",
    "owner_user_id": "66666666-6666-4666-8666-666666666666",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "source_id": "77777777-7777-4777-8777-777777777777",
    "currency_id": "88888888-8888-4888-8888-888888888888",
    "expected_revenue": 12500,
    "probability": 40,
    "expected_close_date": "2026-12-30",
    "description": "Vebsayt formasından gələn sorğu"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Lid yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Ofis mebeli təklifi",
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "stage_id": "55555555-5555-4555-8555-555555555555",
    "stage_category": "open",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "owner_user_id": "66666666-6666-4666-8666-666666666666",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "expected_revenue": 12500,
    "probability": 40,
    "expected_close_date": "2026-12-30",
    "won_at": null,
    "lost_at": null,
    "closed_at": null,
    "version": 1,
    "tasks_count": 0,
    "sale_orders_count": 0,
    "created_at": "2026-12-01T09:00:00+04:00",
    "updated_at": "2026-12-01T09:00:00+04:00"
  }
}
```

Response tam lead obyektidir (siyahıdakı sahələr; `next_task` `null`). Qısalıq üçün bəzi sahələr göstərilməyib.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir və ya aktiv mərhələ tapılmır (`CRM_STAGE_INVALID`, `CRM_STAGE_PIPELINE_MISMATCH`).

### Lead-i oxu

**Endpoint** · `GET /api/v1/crm/leads/{lead}`

Bir lead-i qaytarır.

**İcazə** · `crm_leads.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111"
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
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Ofis mebeli təklifi",
    "pipeline_id": "22222222-2222-4222-8222-222222222222",
    "stage_id": "55555555-5555-4555-8555-555555555555",
    "stage_name": "Təklif göndərildi",
    "stage_category": "open",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "expected_revenue": 12500,
    "probability": 40,
    "version": 3,
    "tasks_count": 2,
    "sale_orders_count": 0,
    "task_insights_visible": false,
    "next_task": null,
    "created_at": "2026-12-01T09:00:00+04:00",
    "updated_at": "2026-12-15T12:30:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — lead tapılmır.

### Lead-i yenilə və mərhələni dəyiş

**Endpoint** · `PATCH|PUT /api/v1/crm/leads/{lead}`

Yalnız göndərilən sahələri yeniləyir. Mərhələni dəyişmək üçün `stage_id` göndərin; mərhələ qaydaları (icazəli növbəti mərhələlər, məcburi sahələr, şərtlər, məcburi tapşırıq və sənədlər) ödənməlidir. `won` mərhələyə keçid `won_at`/`closed_at`, `lost` mərhələyə keçid `lost_at`/`closed_at` yazır; `open` mərhələyə qayıdış bunları və itirmə səbəbini təmizləyir.

**İcazə** · `crm_leads.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "stage_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "lost_reason_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "lost_note": "Qiymət yüksək oldu",
    "version": 3
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Lid yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "Ofis mebeli təklifi",
    "stage_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "stage_name": "İtirildi",
    "stage_category": "lost",
    "probability": 0,
    "lost_reason_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "lost_reason_name": "Qiymət",
    "lost_note": "Qiymət yüksək oldu",
    "won_at": null,
    "lost_at": "2026-12-21T11:00:00+04:00",
    "closed_at": "2026-12-21T11:00:00+04:00",
    "version": 4,
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — lead tapılmır; `409` — `version` köhnədir (`OPTIMISTIC_LOCK_FAILED`); `422` — məlumat yoxlamadan keçmir, keçid icazəli deyil (`CRM_TRANSITION_NOT_ALLOWED`), mərhələ qaydaları ödənmir (`stage_id` xətası) və ya itirmə qeydi tələb olunur (`CRM_LOST_NOTE_REQUIRED`).

### Lead-i sil

**Endpoint** · `DELETE /api/v1/crm/leads/{lead}`

Lead-i arxivləşdirir. Aktiv (ləğv edilməmiş) satış sifarişi olan lead silinmir.

**İcazə** · `crm_leads.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Lid arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — lead tapılmır; `422` — aktiv satış sifarişi var (`CRM_LEAD_IN_USE`).

### Mərhələ tarixçəsini al

**Endpoint** · `GET /api/v1/crm/leads/{lead}/history`

Lead-in mərhələ və proses dəyişikliklərini səhifələnmiş siyahı kimi qaytarır.

**İcazə** · `crm_leads.read`

Query: `q` — `stage_name` üzrə axtarış; `sort` (default `occurred_at`); filtrlər: `filter[stage_id]`, `filter[pipeline_id]`, `filter[occurred_at]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111"
  },
  "query": {
    "sort": "-occurred_at"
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
      "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "lead_id": "11111111-1111-4111-8111-111111111111",
      "from_pipeline_id": "22222222-2222-4222-8222-222222222222",
      "from_stage_id": "55555555-5555-4555-8555-555555555555",
      "pipeline_id": "22222222-2222-4222-8222-222222222222",
      "stage_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
      "stage_name": "İtirildi",
      "category": "lost",
      "actor_id": "66666666-6666-4666-8666-666666666666",
      "occurred_at": "2026-12-21T07:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/leads/11111111-1111-4111-8111-111111111111/history?page=1",
    "last": "https://erp.example.test/api/v1/crm/leads/11111111-1111-4111-8111-111111111111/history?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/leads/11111111-1111-4111-8111-111111111111/history",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur və ya mərhələ sahələri token üçün gizlidir; `404` — lead tapılmır.

### Cari mərhələnin tələblərini al

**Endpoint** · `GET /api/v1/crm/leads/{lead}/requirements`

Lead-in cari mərhələsində tələb olunan sənədləri və mərhələdən çıxmağa mane olan səbəbləri qaytarır. Heç nəyi dəyişmir.

**İcazə** · `crm_leads.read` (mərhələ tələbləri sahəsinə oxu icazəsi ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111"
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
    "version": 3,
    "stage_id": "55555555-5555-4555-8555-555555555555",
    "entered_at": "2026-12-15T12:30:00+04:00",
    "requirements": [
      {
        "key": "signed_offer",
        "name": "İmzalanmış təklif",
        "required": true,
        "document_id": null,
        "version_id": null,
        "reviewed": false,
        "is_current_version": false,
        "reviewed_at": null,
        "accessible": null
      }
    ],
    "can_leave": false,
    "blockers": [
      "Məcburi sahələr doldurulmalı və əlçatan olmalıdır."
    ]
  }
}
```

`can_leave` `true` olduqda lead növbəti mərhələyə keçirilə bilər; əks halda `blockers` səbəbləri sadalayır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — lead tapılmır.

### Mərhələ sənədini bağla və yoxla

**Endpoint** · `PUT /api/v1/crm/leads/{lead}/stages/{stage}/requirements/{key}`

Cari mərhələnin tələb olunan sənədinə (`key`) sənəd versiyasını bağlayır və yoxlanılıb/yoxlanılmayıb kimi işarələyir. `{stage}` lead-in cari mərhələsi olmalıdır. Uğurlu cavab yenilənmiş tələblər vəziyyətidir və lead-in `version` dəyəri bir artır.

**İcazə** · `crm_leads.update` (mərhələ tələbləri sahəsinə yazı icazəsi ilə)

| Body field | Tip | Məcburi | Məna |
| --- | --- | --- | --- |
| `document_id` | UUID | bəli | Sənədlər modulundakı sənəd. |
| `version_id` | UUID | bəli | Həmin sənədin versiyası. |
| `reviewed` | boolean | bəli | `true` — yoxlanıldı, `false` — yoxlama götürülür. |
| `version` | integer | xeyr | Lead-in gözlənilən `version` dəyəri. |

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "lead": "11111111-1111-4111-8111-111111111111",
    "stage": "55555555-5555-4555-8555-555555555555",
    "key": "signed_offer"
  },
  "query": {},
  "body": {
    "document_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "version_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "reviewed": true,
    "version": 3
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "version": 4,
    "stage_id": "55555555-5555-4555-8555-555555555555",
    "entered_at": "2026-12-15T12:30:00+04:00",
    "requirements": [
      {
        "key": "signed_offer",
        "name": "İmzalanmış təklif",
        "required": true,
        "document_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
        "version_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
        "reviewed": true,
        "is_current_version": true,
        "reviewed_at": "2026-12-21T11:00:00+04:00",
        "accessible": true
      }
    ],
    "can_leave": true,
    "blockers": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — lead, sənəd, versiya və ya mərhələdə belə `key` tapılmır; `409` — lead və ya mərhələ dəyişib (`OPTIMISTIC_LOCK_FAILED`) və ya sənəd səbətdədir; `422` — məlumat yoxlamadan keçmir.
