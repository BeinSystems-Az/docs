---
title: Əməkhaqqı tarifləri
---

# Əməkhaqqı tarifləri

Əməkdaşın ayın ilk günündən qüvvəyə minən aylıq və ya saatlıq tarifi. Hər dəyişiklik yeni versiya kimi əlavə olunur.

:::info Kontekst
Integration token · `hr_pay_rates` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Tarifin identifikatorudur. |
| `employee_id` | UUID | Əməkdaş. Məcburidir. |
| `effective_from` | date | Qüvvəyə minmə tarixi; ayın `01` günü olmalıdır. Məcburidir. |
| `basis` | string | `monthly` (aylıq gross), `net` (aylıq net) və ya `hourly` (saatlıq). Məcburidir. |
| `amount` | decimal | Tarif məbləği, `0`-dan böyük, 2 onluq. Məcburidir. |
| `official_amount` | decimal/null | Ümumi maaşın rəsmi hissəsi; `amount`-dan çox ola bilməz, saatlıq tarifdə göndərilmir. |
| `personnel_document_id` | UUID/null | Siyahıda: tarifi yaradan kadr sənədi (varsa). |
| `created_at`, `updated_at` | datetime | Siyahıda: yaradılma və son dəyişmə vaxtı. |

## Endpointlər

### Tarifləri siyahıla

**Endpoint** · `GET /api/v1/hr/pay-rates`

Əməkdaşın bütün tariflərini yenidən köhnəyə sıralı qaytarır.

**İcazə** · `hr_pay_rates.read`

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
      "basis": "monthly",
      "amount": "1500.00",
      "official_amount": "1000.00",
      "personnel_document_id": null,
      "created_at": "2026-07-25 10:00:00+00",
      "updated_at": "2026-07-25 10:00:00+00"
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur və ya əməkdaş görünmür; `422` — `employee_id` yoxdur.

### Tarif əlavə et

**Endpoint** · `POST /api/v1/hr/pay-rates`

Yeni tarif versiyası yaradır.

**İcazə** · `hr_pay_rates.create`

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
    "basis": "monthly",
    "amount": 1500,
    "official_amount": 1000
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
    "basis": "monthly",
    "amount": "1500",
    "official_amount": "1000.00"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — tarix ayın ilk günü deyil, bu tarixdən tarif artıq var, rəsmi hissə ümumi məbləğdən çoxdur, ay üçün maaş təsdiqlənib, ya da əməkdaş kadr sənədləri ilə idarə olunur (tarif kadr sənədi ilə dəyişdirilməlidir).
