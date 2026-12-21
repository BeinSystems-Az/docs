---
sidebar_position: 8
title: Birbaşa xərclər
---

# Birbaşa xərclər

Fakturasız xərcləri (icarə, kommunal və s.) xərc kateqoriyası, pul hesabı və məbləğ sətirləri ilə uçota alır.

:::info Kontekst
Integration token · `direct_expenses`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Xərc sənədinin ID-si. |
| `funding_source` | `wallet` \| `accountable` | Xərcin mənbəyi: pul hesabı və ya hesabatlı şəxs. Default `wallet`. |
| `wallet_id` | UUID | `funding_source=wallet` olanda tələb olunur. |
| `accountable_partner_id` | UUID | `funding_source=accountable` olanda tələb olunur — xərci çəkən hesabatlı şəxs. |
| `items[]` | array | Xərc sətirləri (min. 1): `expense_category_id` (UUID, tələb olunur), `amount` (> 0, tələb olunur), `description` (maks. 1000), yeniləmədə mövcud sətir üçün `id`. |
| `expense_category_id`, `amount` | UUID, decimal | Tək sətirli xərc üçün `items` əvəzinə qısa forma; ikisi birlikdə göndərilir. Tək sətirli sənədin cavabında `expense_category_id` `{value, label}` obyekti kimi qaytarılır. |
| `date` | date/null | Xərc tarixi. |
| `currency_id` | UUID/null | Valyuta. |
| `description` | string/null | Açıqlama (maks. 1000). |
| `branch_id`, `project_id` | UUID/null | Filial və layihə. |
| `landed_cost_allocation_id` | UUID/null | Xərc maya dəyərinə bölüşdürüləcəksə həmin bölgü sənədi. |
| `amount_total` | decimal string, yalnız oxunur | Sətirlərin cəmi. |
| `state` | `draft` \| `posted` \| `cancelled`, yalnız oxunur | Vəziyyət; state endpoint-i ilə dəyişir. |
| `payment_status`, `paid_amount`, `remaining_amount` | yalnız oxunur | Ödəniş vəziyyəti (`draft`, `unpaid`, `partial`, `paid`, …) və qalan məbləğ. |
| `*_name` | string, yalnız oxunur | Bağlı qeydlərin adları: `wallet_name`, `currency_name`, `project_name`, `accountable_partner_name`, `branch_name`. |
| `ledger_items` | array, yalnız oxunur | Detal cavabında xərcin uçot sətirləri. |

## Vəziyyətlər

| State | Məna | Davranış |
| --- | --- | --- |
| `draft` | Qaralama | Redaktə və silmə mümkündür; uçot nəticəsi yoxdur. |
| `posted` | Təsdiqlənib | Sənəd yekunlaşıb və uçot nəticəsi yaranıb. |
| `cancelled` | Ləğv edilib | Təsdiqlənmiş sənədin nəticəsi əks yazılışla geri qaytarılıb. |

`posted` olanda xərc uçota düşür. Təsdiqlənmiş xərc redaktə edilə bilər; nəticəsi yenidən hesablanır.

## Siyahı parametrləri

- `date_from`, `date_to` (`Y-m-d`), `state`, `branch_id`, `currency_id`, `wallet_id`, `accountable_partner_id` — birbaşa query parametrləri.
- `filter[date]`, `filter[state]`, `filter[owner_id]`, `filter[payment_status]` — filtr.
- `sort` — `payment_status`, `paid_amount`, `remaining_amount` üzrə də sıralamaq olar (məs. `sort=-remaining_amount`).
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə. `meta.totals` `amount_total` cəmini verir.

## Endpointlər

### Xərcləri siyahıla

**Endpoint** · `GET /api/v1/direct-expenses`

Birbaşa xərc sənədlərini qaytarır.

**İcazə** · `direct_expenses.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-12-01",
    "date_to": "2026-12-31",
    "state": "posted"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Xərclər uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "EXP-0001",
      "branch_id": "88888888-8888-4888-8888-888888888888",
      "project_id": null,
      "wallet_id": "33333333-3333-4333-8333-333333333333",
      "currency_id": "44444444-4444-4444-8444-444444444444",
      "date": "2026-12-21T00:00:00+04:00",
      "description": "Ofis icarəsi",
      "state": "draft",
      "amount_total": "800.0000",
      "funding_source": "wallet",
      "accountable_partner_id": null,
      "accountable_account_id": null,
      "landed_cost_allocation_id": null,
      "archived_at": null,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "wallet_name": "Əsas kassa",
      "currency_name": "Azərbaycan manatı",
      "branch_name": "Mərkəz",
      "payment_status": "draft",
      "paid_amount": "0.0000",
      "remaining_amount": "800.0000"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/...?page=1",
    "last": "https://erp.example.test/api/v1/...?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/...",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "values": {
        "amount_total": "800.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərc yarat

**Endpoint** · `POST /api/v1/direct-expenses`

Qaralama vəziyyətində xərc sənədi yaradır.

**İcazə** · `direct_expenses.create`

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
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21",
    "description": "Ofis icarəsi",
    "items": [
      {
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.00",
        "description": "Dekabr icarəsi"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Xərc yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "EXP-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "description": "Ofis icarəsi",
    "state": "draft",
    "amount_total": "800.0000",
    "funding_source": "wallet",
    "accountable_partner_id": null,
    "accountable_account_id": null,
    "landed_cost_allocation_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "wallet_name": "Əsas kassa",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "800.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "direct_expense_id": "11111111-1111-4111-8111-111111111111",
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.0000",
        "description": "Dekabr icarəsi"
      }
    ],
    "expense_category_id": {
      "value": "55555555-5555-4555-8555-555555555555",
      "label": "İcarə xərcləri"
    },
    "amount": "800.0000",
    "ledger_items": [],
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərci oxu

**Endpoint** · `GET /api/v1/direct-expenses/{direct_expense}`

Bir xərc sənədini sətirləri ilə qaytarır.

**İcazə** · `direct_expenses.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "direct_expense": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Xərc uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "EXP-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "description": "Ofis icarəsi",
    "state": "draft",
    "amount_total": "800.0000",
    "funding_source": "wallet",
    "accountable_partner_id": null,
    "accountable_account_id": null,
    "landed_cost_allocation_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "wallet_name": "Əsas kassa",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "800.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "direct_expense_id": "11111111-1111-4111-8111-111111111111",
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.0000",
        "description": "Dekabr icarəsi"
      }
    ],
    "expense_category_id": {
      "value": "55555555-5555-4555-8555-555555555555",
      "label": "İcarə xərcləri"
    },
    "amount": "800.0000",
    "ledger_items": [],
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Xərci yenilə

**Endpoint** · `PATCH|PUT /api/v1/direct-expenses/{direct_expense}`

Xərc sənədini yeniləyir; göndərilən `items` sətirləri əvəz edir.

**İcazə** · `direct_expenses.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "direct_expense": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-21",
    "description": "Ofis icarəsi",
    "items": [
      {
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.00",
        "description": "Dekabr icarəsi"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Xərc yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "EXP-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "description": "Ofis icarəsi",
    "state": "draft",
    "amount_total": "800.0000",
    "funding_source": "wallet",
    "accountable_partner_id": null,
    "accountable_account_id": null,
    "landed_cost_allocation_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "wallet_name": "Əsas kassa",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "800.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "direct_expense_id": "11111111-1111-4111-8111-111111111111",
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.0000",
        "description": "Dekabr icarəsi"
      }
    ],
    "expense_category_id": {
      "value": "55555555-5555-4555-8555-555555555555",
      "label": "İcarə xərcləri"
    },
    "amount": "800.0000",
    "ledger_items": [],
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərcin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/direct-expenses/{expense}/state`

`draft` → `posted` təsdiqləyir; `posted` → `cancelled` (və ya `reversed`) ləğv edir, `date` göndərilsə əks yazılış həmin tarixlə olur; `draft` qaralamaya qaytarır.

**İcazə** · `posted` üçün `direct_expenses.confirm`; `cancelled` / `reversed` / `draft` üçün `direct_expenses.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "expense": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "state": "posted",
    "date": null
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Xərcin vəziyyəti yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "EXP-0001",
    "branch_id": "88888888-8888-4888-8888-888888888888",
    "project_id": null,
    "wallet_id": "33333333-3333-4333-8333-333333333333",
    "currency_id": "44444444-4444-4444-8444-444444444444",
    "date": "2026-12-21T00:00:00+04:00",
    "description": "Ofis icarəsi",
    "state": "posted",
    "amount_total": "800.0000",
    "funding_source": "wallet",
    "accountable_partner_id": null,
    "accountable_account_id": null,
    "landed_cost_allocation_id": null,
    "archived_at": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "wallet_name": "Əsas kassa",
    "currency_name": "Azərbaycan manatı",
    "branch_name": "Mərkəz",
    "payment_status": "draft",
    "paid_amount": "0.0000",
    "remaining_amount": "800.0000",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "currency_decimal_places": 2,
    "items": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "direct_expense_id": "11111111-1111-4111-8111-111111111111",
        "expense_category_id": "55555555-5555-4555-8555-555555555555",
        "amount": "800.0000",
        "description": "Dekabr icarəsi"
      }
    ],
    "expense_category_id": {
      "value": "55555555-5555-4555-8555-555555555555",
      "label": "İcarə xərcləri"
    },
    "amount": "800.0000",
    "ledger_items": [],
    "is_archived": false,
    "user_id": "77777777-7777-4777-8777-777777777777",
    "owner_id": null,
    "department_id": null,
    "department_name": null,
    "created_by_name": "integration",
    "owner_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — keçid bu vəziyyətdən mümkün deyil.

### Xərci sil

**Endpoint** · `DELETE /api/v1/direct-expenses/{direct_expense}`

Xərc sənədini və onun uçot nəticəsini silir.

**İcazə** · `direct_expenses.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "direct_expense": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Xərc silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərci arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/direct-expenses/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `direct_expenses.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "11111111-1111-4111-8111-111111111111"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

