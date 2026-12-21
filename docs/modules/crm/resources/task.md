---
sidebar_position: 8
title: CRM tapşırıqları
---

# CRM tapşırıqları

Lead-ə və ya birbaşa tərəf-müqabilə bağlı zəng, görüş, e-poçt və izləmə tapşırıqlarını saxlayır. Tapşırıq ya `lead_id`, ya da `partner_id` ilə bağlanmalıdır.

:::info Kontekst
Integration token · `crm_tasks` · Partner modulu aktiv olmalıdır
:::

| Status | Mənası |
| --- | --- |
| `planned` | Planlaşdırılıb (default). |
| `in_progress` | İcradadır. |
| `completed` | Tamamlanıb; `completed_at` avtomatik yazılır. |
| `cancelled` | Ləğv edilib. |

Status `status` sahəsinin yeniləməsi ilə dəyişir. Mərhələ planından yaranan məcburi tapşırıq ləğv edilə bilməz; əvvəlki tapşırıqları tamamlanmamış tapşırıq `in_progress` və ya `completed` edilə bilməz.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Tapşırığın identifikatorudur. |
| `lead_id` | UUID/null | Bağlı lead. Sonradan başqa lead-ə keçirilə bilməz. Lead verilərsə filial lead-dən götürülür. |
| `partner_id` | UUID/null | Lead olmadıqda məcburidir; aktiv tərəf-müqabil olmalıdır. Lead-li tapşırıqda lead-in tərəf-müqabili qaytarılır. |
| `branch_id` | UUID | Filial. Lead-siz tapşırıqda göndərilməsə, əsas filial götürülür. |
| `department_id` | UUID/null | Şöbə. |
| `assigned_user_id` | UUID/null | İcraçı istifadəçi. Göndərilməsə, token-in istifadəçisi yazılır; filiala aid olmalıdır. |
| `type` | string | Tip: `call`, `meeting`, `email`, `follow_up`, `other`. Yaradılarkən məcburidir. |
| `subject` | string | Mövzu, maks. 200 simvol. Yaradılarkən məcburidir. |
| `description` | string/null | Təsvir, maks. 10000 simvol. |
| `priority` | string | Prioritet: `low`, `normal`, `high`. |
| `status` | string | Status (yuxarıdakı cədvəl). |
| `scheduled_at` | datetime/null | Planlaşdırılmış vaxt. |
| `due_at` | datetime/null | Son tarix. `scheduled_at`-dan əvvəl ola bilməz. |
| `remind_at` | datetime/null | Xatırlatma vaxtı. |
| `remind_days_before` | integer/null | `0`–`365`. Verilərsə `remind_at` = `due_at` − bu qədər gün kimi hesablanır. |
| `result` | string/null | Nəticə qeydi, maks. 10000 simvol. |
| `completed_at` | datetime/null | Tamamlanma vaxtı. Yalnız oxunur. |
| `created_by` | UUID | Yaradan istifadəçi. Yalnız oxunur. |
| `version` | integer | Paralel dəyişikliyi aşkarlamaq üçündür. Yeniləmədə uyğun gəlməsə `409`. |
| `stage_id`, `template_key`, `sequence`, `required`, `prerequisite_task_ids`, `deadline_rule` | — | Tapşırıq mərhələ planından yaranıbsa doldurulur. Belə tapşırıqda bu sahələr, `due_at`, `remind_at` və `remind_days_before` dəyişdirilə bilməz. Yalnız oxunur. |
| `lead_name`, `partner_name`, `assigned_user_name`, `created_by_name`, `branch_name` | string/null | Əlaqəli qeydlərin adlarıdır. |
| `is_overdue` | boolean | Açıq tapşırığın son tarixi keçibsə `true`. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtıdır. |

Tarix-vaxt sahələri saat qurşağı olmadan göndərilərsə şirkətin saat qurşağında qəbul olunur. Tenant-da əlavə sahələr (custom fields) qurulubsa, onlar da öz adları ilə gəlir.

## Endpointlər

### Tapşırıq siyahısını al

**Endpoint** · `GET /api/v1/crm/tasks`

Tapşırıqları səhifələnmiş siyahı kimi qaytarır (default sıralama `due_at`).

**İcazə** · `crm_tasks.read`

Query: `q` — `subject`, `description` üzrə axtarış; `sort`; `page`, `per_page`. Filtrlər: `filter[lead_id]`, `filter[partner_id]`, `filter[assigned_user_id]`, `filter[branch_id]`, `filter[type]`, `filter[priority]`, `filter[status]`, `filter[subject]`, `filter[stage_id]`, `filter[template_key]`, `filter[required]`, `filter[scheduled_at]`, `filter[due_at]`, `filter[remind_at]`, `filter[created_at]`, `filter[updated_at]`. `filter[partner_id]` həm birbaşa, həm də lead vasitəsilə bağlı tapşırıqları tapır.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[lead_id]": "11111111-1111-4111-8111-111111111111",
    "filter[status]": "planned"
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
      "id": "99999999-9999-4999-8999-999999999999",
      "lead_id": "11111111-1111-4111-8111-111111111111",
      "assigned_user_id": "66666666-6666-4666-8666-666666666666",
      "created_by": "66666666-6666-4666-8666-666666666666",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "department_id": null,
      "type": "call",
      "subject": "Müştəriyə zəng",
      "description": null,
      "priority": "normal",
      "status": "planned",
      "scheduled_at": null,
      "due_at": "2026-12-22T10:00:00+04:00",
      "remind_at": "2026-12-21T10:00:00+04:00",
      "remind_days_before": 1,
      "completed_at": null,
      "result": null,
      "version": 1,
      "stage_id": null,
      "template_key": null,
      "sequence": null,
      "required": false,
      "prerequisite_task_ids": null,
      "deadline_rule": null,
      "lead_name": "Ofis mebeli təklifi",
      "partner_id": "33333333-3333-4333-8333-333333333333",
      "partner_name": "Nümunə MMC",
      "assigned_user_name": "Nümunə İstifadəçi",
      "created_by_name": "Nümunə İstifadəçi",
      "branch_name": "Mərkəz",
      "is_overdue": false,
      "created_at": "2026-12-15T12:30:00+04:00",
      "updated_at": "2026-12-15T12:30:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/crm/tasks?page=1",
    "last": "https://erp.example.test/api/v1/crm/tasks?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/crm/tasks",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "work_views_supported": true,
    "deadline_month_supported": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — query parametrləri düzgün deyil.

### Tapşırıq yarat

**Endpoint** · `POST /api/v1/crm/tasks`

Yeni tapşırıq yaradır.

**İcazə** · `crm_tasks.create`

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
    "lead_id": "11111111-1111-4111-8111-111111111111",
    "assigned_user_id": "66666666-6666-4666-8666-666666666666",
    "type": "call",
    "subject": "Müştəriyə zəng",
    "priority": "normal",
    "due_at": "2026-12-22T10:00:00+04:00",
    "remind_days_before": 1
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Tapşırıq yaradıldı.",
  "data": {
    "id": "99999999-9999-4999-8999-999999999999",
    "lead_id": "11111111-1111-4111-8111-111111111111",
    "assigned_user_id": "66666666-6666-4666-8666-666666666666",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "type": "call",
    "subject": "Müştəriyə zəng",
    "priority": "normal",
    "status": "planned",
    "due_at": "2026-12-22T10:00:00+04:00",
    "remind_at": "2026-12-21T10:00:00+04:00",
    "remind_days_before": 1,
    "completed_at": null,
    "version": 1,
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "is_overdue": false,
    "created_at": "2026-12-15T12:30:00+04:00",
    "updated_at": "2026-12-15T12:30:00+04:00"
  }
}
```

Response tam tapşırıq obyektidir (siyahıdakı sahələr). Qısalıq üçün bəzi sahələr göstərilməyib.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir, lead/tərəf-müqabil seçilməyib (`CRM_TASK_TARGET_REQUIRED`), tərəf-müqabil lead-ə uyğun deyil (`CRM_TASK_PARTNER_MISMATCH`) və ya son tarix planlaşdırılmış vaxtdan əvvəldir (`CRM_TASK_DATES_INVALID`).

### Tapşırığı oxu

**Endpoint** · `GET /api/v1/crm/tasks/{task}`

Bir tapşırığı qaytarır.

**İcazə** · `crm_tasks.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "task": "99999999-9999-4999-8999-999999999999"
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
    "id": "99999999-9999-4999-8999-999999999999",
    "lead_id": "11111111-1111-4111-8111-111111111111",
    "type": "call",
    "subject": "Müştəriyə zəng",
    "priority": "normal",
    "status": "planned",
    "due_at": "2026-12-22T10:00:00+04:00",
    "version": 1,
    "is_overdue": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — tapşırıq tapılmır.

### Tapşırığı yenilə və statusunu dəyiş

**Endpoint** · `PATCH|PUT /api/v1/crm/tasks/{task}`

Yalnız göndərilən sahələri yeniləyir. Tapşırığı bağlamaq üçün `status: "completed"` göndərin.

**İcazə** · `crm_tasks.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "task": "99999999-9999-4999-8999-999999999999"
  },
  "query": {},
  "body": {
    "status": "completed",
    "result": "Müştəri təklifi qəbul etdi",
    "version": 1
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tapşırıq yeniləndi.",
  "data": {
    "id": "99999999-9999-4999-8999-999999999999",
    "status": "completed",
    "result": "Müştəri təklifi qəbul etdi",
    "completed_at": "2026-12-21T11:00:00+04:00",
    "version": 2,
    "is_overdue": false,
    "updated_at": "2026-12-21T11:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — tapşırıq tapılmır; `409` — `version` köhnədir (`OPTIMISTIC_LOCK_FAILED`); `422` — məlumat yoxlamadan keçmir, lead dəyişdirilmək istənir (`CRM_TASK_LEAD_IMMUTABLE`), plan sahəsi dəyişdirilir (`CRM_TASK_PLAN_FIELD_IMMUTABLE`), məcburi tapşırıq ləğv edilir (`CRM_REQUIRED_TASK`), əvvəlki tapşırıqlar tamamlanmayıb (`CRM_TASK_PREREQUISITES`) və ya asılı tapşırıq icradadır (`CRM_TASK_DEPENDENT_ACTIVE`).

### Tapşırığı sil

**Endpoint** · `DELETE /api/v1/crm/tasks/{task}`

Tapşırığı arxivləşdirir. Mərhələ planından yaranan tapşırıq silinmir.

**İcazə** · `crm_tasks.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "task": "99999999-9999-4999-8999-999999999999"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Tapşırıq arxivləşdirildi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — tapşırıq tapılmır; `422` — mərhələ planının tapşırığıdır (`CRM_REQUIRED_TASK`).
