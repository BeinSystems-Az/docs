---
title: İş vaxtı qeydləri
---

# İş vaxtı qeydləri

Əməkdaşın giriş–çıxış saatları, qayıbları və aylıq tabel xülasəsi. Bu qeydlər maaş hesablamasında işlənmiş vaxt kimi istifadə olunur.

:::info Kontekst
Integration token · `hr_time_entries` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qeydin identifikatorudur. |
| `employee_id` | UUID | Əməkdaş. Məcburidir. |
| `clock_in_at` | datetime | Giriş vaxtı. Məcburidir. |
| `clock_out_at` | datetime/null | Çıxış vaxtı; girişdən sonra və 24 saat içində olmalıdır. |
| `source` | string | `manual` və ya `device`. API ilə yazılan qeyd `manual` olur. |
| `replaces_id` | UUID/null | Düzəldilən əvvəlki aktiv qeyd. Göndərilərsə `reason` məcburidir. |
| `reason` | string/null | Düzəliş səbəbi, maks. 2000 simvol. |
| `clock_in_local`, `clock_out_local` | string | Siyahıda: şirkət saat qurşağında `Y-m-dTH:i` formatı. |
| `timezone` | string | Siyahıda: şirkətin saat qurşağı. |

## Endpointlər

### Ayın vaxt qeydlərini al

**Endpoint** · `GET /api/v1/hr/time-entries`

Seçilmiş ayın aktiv (silinməmiş) giriş–çıxış qeydlərini giriş vaxtına görə sıralı qaytarır. Səhifələnmə yoxdur.

**İcazə** · `hr_time_entries.read`

Query: `month` (`Y-m`, məcburi), `employee_id`, `branch_id`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "month": "2026-08",
    "employee_id": "33333333-3333-4333-8333-333333333333"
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
      "employee_id": "33333333-3333-4333-8333-333333333333",
      "clock_in_at": "2026-08-12 05:00:00+00",
      "clock_out_at": "2026-08-12 14:00:00+00",
      "source": "manual",
      "replaces_id": null,
      "reason": null,
      "clock_in_local": "2026-08-12T09:00",
      "clock_out_local": "2026-08-12T18:00",
      "timezone": "Asia/Baku"
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur və ya əməkdaş/filial görünmür; `422` — `month` düzgün deyil.

### Vaxt qeydi yaz

**Endpoint** · `POST /api/v1/hr/time-entries`

Yeni giriş–çıxış qeydi yaradır və ya `replaces_id` ilə mövcud qeydi düzəldir (köhnə qeyd əvəzlənir).

**İcazə** · `hr_time_entries.create`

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
    "employee_id": "33333333-3333-4333-8333-333333333333",
    "clock_in_at": "2026-08-12T09:00:00+04:00",
    "clock_out_at": "2026-08-12T18:00:00+04:00",
    "reason": null,
    "replaces_id": null
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "employee_id": "33333333-3333-4333-8333-333333333333",
    "clock_in_at": "2026-08-12T09:00:00+04:00",
    "clock_out_at": "2026-08-12T18:00:00+04:00",
    "source": "manual",
    "replaces_id": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — həmin tarixdə aktiv iş təyinatı yoxdur, vaxtlar başqa qeydlə üst-üstə düşür, çıxış girişdən əvvəldir və ya 24 saatdan uzundur, düzəliş səbəbi yoxdur, ya da həmin ay üçün maaş artıq təsdiqlənib.

### Vaxt qeydini sil

**Endpoint** · `DELETE /api/v1/hr/time-entries/{entry}`

Aktiv qeydi ləğv edir. Əvəzlənmiş qeyd silinə bilməz.

**İcazə** · `hr_time_entries.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "entry": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "reason": "Səhv qeyd"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Giriş–çıxış qeydi silindi.",
  "data": null
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — aktiv qeyd tapılmadı; `422` — qeyd əvəzlənib və ya ay üçün maaş təsdiqlənib.

### Qayıb yaz

**Endpoint** · `POST /api/v1/hr/absences`

Əməkdaşın iş gününə qayıb yazır. `minutes` göndərilməsə, qrafikdəki bütün gün qayıb sayılır.

**İcazə** · `hr_time_entries.create`

Body: `employee_id` (UUID, məcburi), `work_date` (`Y-m-d`, məcburi), `minutes` (1–1440, opsional), `reason` (məcburi, maks. 2000).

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
    "employee_id": "33333333-3333-4333-8333-333333333333",
    "work_date": "2026-08-13",
    "minutes": 120,
    "reason": "Gecikmə"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qayıb yazıldı.",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — aktiv iş təyinatı yoxdur, qeyri-iş günüdür, həmin gün təsdiqlənmiş məzuniyyət, aktiv giriş–çıxış qeydi və ya qayıb artıq var, ya da ay üçün maaş təsdiqlənib.

### Qayıbı sil

**Endpoint** · `DELETE /api/v1/hr/absences/{absence}`

Qayıb qeydini silir.

**İcazə** · `hr_time_entries.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "absence": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qayıb silindi.",
  "data": null
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — qayıb tapılmadı; `422` — ay üçün maaş təsdiqlənib.

### Aylıq tabel

**Endpoint** · `GET /api/v1/hr/timesheet/{month}`

Ay ərzində işləyən hər əməkdaş üçün plan, məzuniyyət, qayıb, işlənmiş və əlavə dəqiqələri, həmçinin ayın qayıb qeydlərini qaytarır.

**İcazə** · `hr_time_entries.read`

Path: `month` (`Y-m`). Query: `branch_id` (opsional).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "month": "2026-08"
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
    "month": "2026-08",
    "timezone": "Asia/Baku",
    "employees": [
      {
        "employee_id": "33333333-3333-4333-8333-333333333333",
        "employee_name": "Aysel Məmmədova",
        "planned_minutes": 10080,
        "leave_minutes": 0,
        "absent_minutes": 120,
        "clocked_minutes": 9960,
        "extra_minutes": 0,
        "missing_schedule": false,
        "incomplete": false
      }
    ],
    "absences": [
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "employee_id": "33333333-3333-4333-8333-333333333333",
        "work_date": "2026-08-13",
        "minutes": 120,
        "reason": "Gecikmə"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur və ya filial icazəsi yoxdur; `422` — `month` düzgün deyil.
