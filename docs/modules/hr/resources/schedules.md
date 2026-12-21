---
title: İş qrafikləri
---

# İş qrafikləri

Əməkdaşın müəyyən tarixdən qüvvəyə minən həftəlik iş saatları. Tabel və maaş hesablamasında plan vaxtı buradan götürülür. Hər yeni qrafik yeni versiya kimi əlavə olunur.

:::info Kontekst
Integration token · `hr_schedules` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qrafik versiyasının identifikatorudur. |
| `employee_id` | UUID | Əməkdaş. Məcburidir. |
| `effective_from` | date | Qüvvəyə minmə tarixi (`Y-m-d`). Məcburidir; eyni tarixdən ikinci qrafik olmaz. |
| `days` | object | Açar həftə günüdür (`1` bazar ertəsi … `7` bazar). Ən azı bir gün məcburidir. |
| `days.*.start`, `days.*.end` | string | İşin başlama və bitmə saatı, `HH:mm`. Bitmə başlamadan kiçikdirsə, növbə gecəyə keçir. |
| `days.*.break_start`, `days.*.break_end` | string/null | Fasilə; ikisi birlikdə göndərilir və iş saatlarının içində olmalıdır. |
| `days.*.reduced_norm` | boolean | Opsional; günün qısaldılmış norma ilə işləndiyini bildirir. |

## Endpointlər

### Qrafikləri siyahıla

**Endpoint** · `GET /api/v1/hr/schedules`

Əməkdaşın bütün qrafik versiyalarını yenidən köhnəyə sıralı qaytarır.

**İcazə** · `hr_schedules.read`

Query: `employee_id` (UUID, məcburi).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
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
      "effective_from": "2026-08-01",
      "days": {
        "1": {
          "start": "09:00",
          "end": "18:00",
          "break_start": "13:00",
          "break_end": "14:00"
        }
      }
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur və ya əməkdaş görünmür; `422` — `employee_id` yoxdur.

### Qrafik əlavə et

**Endpoint** · `POST /api/v1/hr/schedules`

Yeni qrafik versiyası yaradır.

**İcazə** · `hr_schedules.create`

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
    "effective_from": "2026-08-01",
    "days": {
      "1": {
        "start": "09:00",
        "end": "18:00",
        "break_start": "13:00",
        "break_end": "14:00"
      }
    }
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
    "effective_from": "2026-08-01",
    "days": {
      "1": {
        "start": "09:00",
        "end": "18:00",
        "break_start": "13:00",
        "break_end": "14:00"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — saat formatı səhvdir, fasilə iş saatlarından kənardır, bu tarixdən qrafik artıq var, ay üçün maaş təsdiqlənib, ya da əməkdaş kadr sənədləri ilə idarə olunur (qrafik kadr sənədi ilə dəyişdirilməlidir).
