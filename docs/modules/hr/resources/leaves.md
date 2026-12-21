---
title: Məzuniyyət sənədləri
---

# Məzuniyyət sənədləri

Məzuniyyət, ödənişsiz icazə və xəstəlik vərəqəsi kadr sənədi kimi yazılır. Sənəd qaralama (`draft`) kimi yaradılır, `post` ilə təsdiqlənir (`posted`). Təsdiqdən sonra əməkdaşın həmin günləri tabeldə və maaşda məzuniyyət kimi nəzərə alınır. Ayrıca məzuniyyət qalığı endpoint-ləri də bu səhifədədir.

:::info Kontekst
Integration token · filial konteksti · `hr_leave_documents`, `hr_payroll_runs.read` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sənədin identifikatorudur. |
| `kind` | string | Həmişə `leave`. |
| `name` | string/null | Sənəd nömrəsi. |
| `state` | string | `draft` və ya `posted`. |
| `branch_id` | UUID | Sənədin filialı. Yazmada body-də göndərilir; göndərilməsə əsas filial götürülür. |
| `employee_id` | UUID | Əməkdaş. Məcburidir. Cavabda `employee: {id, name}` və `employee_name` də qayıdır. |
| `contract_id` | UUID | Əməkdaşın əmək müqaviləsi sənədi. Məcburidir. Cavabda `contract: {id, name}`. |
| `date` | date | Sənəd tarixi (`Y-m-d`). Məcburidir. |
| `effective_from` | date | Məzuniyyətin ilk günü. Məcburidir. |
| `ends_on` | date | Məzuniyyətin son günü; `effective_from`-dan əvvəl ola bilməz. Məcburidir. |
| `leave_type` | string | `leave` (məzuniyyət), `personal` (ödənişsiz icazə), `sick` (xəstəlik). Məcburidir. |
| `reason` | string/null | Səbəb, maks. 5000 simvol. |
| `terms` | string/null | Əlavə mətn, maks. 20000 simvol. |
| `average_monthly_earnings` | decimal/null | Məzuniyyət haqqı üçün orta aylıq qazanc (əl ilə verilərsə), `0`-dan böyük. |
| `owner_id` | UUID/null | Cavabdeh aktiv əməkdaş. Göndərilməsə, sənədi yaradan istifadəçinin əməkdaşı olur. |
| `posted_at` | datetime/null | Təsdiq vaxtı. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı. |

## Endpointlər

### Məzuniyyət sənədlərini siyahıla

**Endpoint** · `GET /api/v1/hr/leave-documents`

Tarixə görə yenidən köhnəyə sıralı, səhifələnmiş siyahı qaytarır.

**İcazə** · `hr_leave_documents.read` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

Query: `employee_id`; `state` (`draft`/`posted`); `q` (və ya `search`) — sənəd nömrəsi, əməkdaşın adı/soyadı üzrə axtarış; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "state": "posted"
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
      "id": "88888888-8888-4888-8888-888888888888",
      "kind": "leave",
      "name": "MZ-0001",
      "date": "2026-07-28",
      "effective_from": "2026-08-04",
      "ends_on": "2026-08-24",
      "state": "posted",
      "employee_id": "22222222-2222-4222-8222-222222222222",
      "employee_name": "Aysel Əliyeva",
      "employee": {
        "id": "22222222-2222-4222-8222-222222222222",
        "name": "Aysel Əliyeva"
      },
      "branch_id": "66666666-6666-4666-8666-666666666666",
      "contract_id": "99999999-9999-4999-8999-999999999999",
      "contract": {
        "id": "99999999-9999-4999-8999-999999999999",
        "name": "ƏM-0001"
      },
      "leave_type": "leave",
      "reason": null,
      "average_monthly_earnings": null,
      "posted_at": "2026-08-01T10:00:00+04:00",
      "created_at": "2026-07-28T10:00:00+04:00",
      "updated_at": "2026-07-28T10:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/hr/leave-documents?page=1",
    "last": "https://erp.example.test/api/v1/hr/leave-documents?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/hr/leave-documents",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə və ya filial icazəsi yoxdur; `422` — filtr dəyəri səhvdir.

### Məzuniyyət sənədi yarat

**Endpoint** · `POST /api/v1/hr/leave-documents`

Qaralama sənəd yaradır. Qaralama günləri hələ tabelə təsir etmir.

**İcazə** · `hr_leave_documents.create` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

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
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "leave_type": "leave"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Sənəd yaradıldı.",
  "data": {
    "id": "88888888-8888-4888-8888-888888888888",
    "kind": "leave",
    "name": "MZ-0001",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "employee": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Aysel Əliyeva"
    },
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "contract": {
      "id": "99999999-9999-4999-8999-999999999999",
      "name": "ƏM-0001"
    },
    "leave_type": "leave",
    "reason": null,
    "average_monthly_earnings": null,
    "posted_at": null,
    "created_at": "2026-07-28T10:00:00+04:00",
    "updated_at": "2026-07-28T10:00:00+04:00"
  }
}
```

**Xətalar** · `403` — icazə və ya filial icazəsi yoxdur; `422` — məcburi sahə yoxdur, tarixlər səhvdir, `contract_id` əmək müqaviləsi deyil.

### Məzuniyyət sənədini oxu

**Endpoint** · `GET /api/v1/hr/leave-documents/{personnelDocument}`

Bir sənədi qaytarır.

**İcazə** · `hr_leave_documents.read` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "personnelDocument": "88888888-8888-4888-8888-888888888888"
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
    "id": "88888888-8888-4888-8888-888888888888",
    "kind": "leave",
    "name": "MZ-0001",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "employee": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Aysel Əliyeva"
    },
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "contract": {
      "id": "99999999-9999-4999-8999-999999999999",
      "name": "ƏM-0001"
    },
    "leave_type": "leave",
    "reason": null,
    "average_monthly_earnings": null,
    "posted_at": null,
    "created_at": "2026-07-28T10:00:00+04:00",
    "updated_at": "2026-07-28T10:00:00+04:00"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — sənəd tapılmadı.

### Məzuniyyət sənədini yenilə

**Endpoint** · `PUT /api/v1/hr/leave-documents/{personnelDocument}`

Yalnız qaralama sənədi dəyişir. Bütün məcburi sahələr yenidən göndərilir.

**İcazə** · `hr_leave_documents.update` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "personnelDocument": "88888888-8888-4888-8888-888888888888"
  },
  "query": {},
  "body": {
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "leave_type": "leave"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "88888888-8888-4888-8888-888888888888",
    "kind": "leave",
    "name": "MZ-0001",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "employee": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Aysel Əliyeva"
    },
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "contract": {
      "id": "99999999-9999-4999-8999-999999999999",
      "name": "ƏM-0001"
    },
    "leave_type": "leave",
    "reason": null,
    "average_monthly_earnings": null,
    "posted_at": null,
    "created_at": "2026-07-28T10:00:00+04:00",
    "updated_at": "2026-07-28T10:00:00+04:00"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — sənəd tapılmadı; `422` — sənəd qaralama deyil və ya məlumat yoxlamadan keçmir.

### Məzuniyyət sənədini sil

**Endpoint** · `DELETE /api/v1/hr/leave-documents/{personnelDocument}`

Yalnız qaralama sənədi silir.

**İcazə** · `hr_leave_documents.delete` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "personnelDocument": "88888888-8888-4888-8888-888888888888"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qaralama sənəd silindi.",
  "data": null
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — sənəd tapılmadı; `422` — sənəd qaralama deyil.

### Məzuniyyət sənədini təsdiqlə

**Endpoint** · `POST /api/v1/hr/leave-documents/{personnelDocument}/post`

Sənədi `posted` edir: əməkdaş üçün təsdiqlənmiş məzuniyyət yaranır və əməkdaş bundan sonra kadr sənədləri ilə idarə olunur.

**İcazə** · `hr_leave_documents.confirm` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "personnelDocument": "88888888-8888-4888-8888-888888888888"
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
    "id": "88888888-8888-4888-8888-888888888888",
    "kind": "leave",
    "name": "MZ-0001",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "state": "posted",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "employee": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Aysel Əliyeva"
    },
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "contract": {
      "id": "99999999-9999-4999-8999-999999999999",
      "name": "ƏM-0001"
    },
    "leave_type": "leave",
    "reason": null,
    "average_monthly_earnings": null,
    "posted_at": "2026-08-01T10:00:00+04:00",
    "created_at": "2026-07-28T10:00:00+04:00",
    "updated_at": "2026-07-28T10:00:00+04:00"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — sənəd tapılmadı; `422` — məzuniyyət iş dövrünün sonunu keçir, həmin tarixlərdə başqa məzuniyyət/icazə var, interval 366 gündən uzundur, ay üçün maaş təsdiqlənib.

### Məzuniyyət sənədini qaralamaya qaytar

**Endpoint** · `POST /api/v1/hr/leave-documents/{personnelDocument}/reopen`

Təsdiqlənmiş sənədi `draft` vəziyyətinə qaytarır və yaratdığı məzuniyyəti ləğv edir.

**İcazə** · `hr_leave_documents.cancel` və `hr_payroll_runs.read` (hər ikisi tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "personnelDocument": "88888888-8888-4888-8888-888888888888"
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
    "id": "88888888-8888-4888-8888-888888888888",
    "kind": "leave",
    "name": "MZ-0001",
    "date": "2026-07-28",
    "effective_from": "2026-08-04",
    "ends_on": "2026-08-24",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "employee": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Aysel Əliyeva"
    },
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "contract_id": "99999999-9999-4999-8999-999999999999",
    "contract": {
      "id": "99999999-9999-4999-8999-999999999999",
      "name": "ƏM-0001"
    },
    "leave_type": "leave",
    "reason": null,
    "average_monthly_earnings": null,
    "posted_at": null,
    "created_at": "2026-07-28T10:00:00+04:00",
    "updated_at": "2026-07-28T10:00:00+04:00"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — sənəd tapılmadı; `422` — sonrakı sənədlər və ya təsdiqlənmiş maaş geri qaytarmanı bloklayır.

### Məzuniyyət qalıqlarını al

**Endpoint** · `GET /api/v1/hr/leave-balances`

Əməkdaşlar üzrə illik məzuniyyət hüququ, hesablanmış, istifadə olunmuş və qalan günləri qaytarır. Səhifələnmə yoxdur.

**İcazə** · `employees.read`

Query: `as_of` (`Y-m-d`, default bu gün); `branch_id`; `department_id`; `active` (default `true`).

`entitlement_status: unknown` olduqda illik hüquq məlum deyil; bu halda `accrued_days` və `remaining_days` `null` qayıdır, səbəb `message`-dədir.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "as_of": "2026-12-31",
    "department_id": "44444444-4444-4444-8444-444444444444"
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
      "employee_id": "22222222-2222-4222-8222-222222222222",
      "employee_name": "Aysel Əliyeva",
      "as_of": "2026-12-31",
      "entitlement_status": "known",
      "message": null,
      "annual_leave_days": 21,
      "opening_balance": 0,
      "accrued_days": 8.75,
      "used_days": 5,
      "remaining_days": 3.75,
      "work_years": [
        {
          "work_year_from": "2026-08-01",
          "work_year_to": "2027-07-31",
          "entitlement_days": 21,
          "accrued_days": 8.75,
          "used_days": 5,
          "remaining_days": 3.75
        }
      ]
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə və ya filial icazəsi yoxdur; `422` — parametr formatı səhvdir.

### Əməkdaşın məzuniyyət qalığı

**Endpoint** · `GET /api/v1/hr/employees/{employee}/leave-balance`

Bir əməkdaşın məzuniyyət qalığını iş illəri üzrə qaytarır.

**İcazə** · `employees.read`

Query: `as_of` (`Y-m-d`, opsional).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "employee": "22222222-2222-4222-8222-222222222222"
  },
  "query": {
    "as_of": "2026-12-31"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "as_of": "2026-12-31",
    "entitlement_status": "known",
    "message": null,
    "annual_leave_days": 21,
    "opening_balance": 0,
    "accrued_days": 8.75,
    "used_days": 5,
    "remaining_days": 3.75,
    "work_years": [
      {
        "work_year_from": "2026-08-01",
        "work_year_to": "2027-07-31",
        "entitlement_days": 21,
        "accrued_days": 8.75,
        "used_days": 5,
        "remaining_days": 3.75
      }
    ]
  }
}
```

**Xətalar** · `403` — icazə yoxdur və ya əməkdaş görünmür; `404` — əməkdaş tapılmadı; `422` — `as_of` formatı səhvdir.
