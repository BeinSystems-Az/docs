---
sidebar_position: 3
slug: /api/sales/receipts
---

# Satış qəbzləri

:::info Kontekst
Integration token · `sale_receipts.read/create/update/delete/confirm/cancel` · oxuda `filter[branch_id]`, yazmada body `branch_id` ilə filial seçimi
:::

## Həyat dövrü

- `draft` — qaralamadır; sərbəst redaktə olunur, stoka təsir etmir.
- `posted` — satış təsdiqlənib; mal anbardan çıxır və müştərinin borcu yaranır.
- `cancelled` — satış ləğv edilib; təsiri geri alınır.

`posted` və `cancelled` qəbzi yenidən `draft`-a qaytarmaq olar. Təsdiq qaydası (workflow approval) qurulubsa, təsdiq və silmə sorğusu `202` qaytarır və sənəd təsdiq gözləyir.

Qəbzi satış sifarişindən yaratmaq üçün `origin_type: "sale_order"` və `origin_id` göndərin; bu halda `stock_id` və `items` sifarişdən götürülə bilər.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qəbzin identifikatorudur. |
| `name` | string | Qəbz nömrəsi; göndərilməsə avtomatik verilir. |
| `customer_id` | UUID | Müştəri (partner). Yaradanda məcburidir. |
| `customer_name` | string/null | Response-da müştərinin adıdır. |
| `stock_id` | UUID | Çıxış anbarı. Mənbəsiz yaradanda məcburidir. |
| `stock_name` | string/null | Response-da anbarın adıdır. |
| `branch_id` | UUID/null | Filial. |
| `branch_name` | string/null | Response-da filialın adıdır. |
| `project_id` | UUID/null | Layihə. |
| `currency_id` | UUID/null | Valyuta; göndərilməsə müştəriyə görə təyin olunur. |
| `currency_code` | string/null | Response-da valyuta kodudur. |
| `trade_type` | enum/null | İxrac satışı üçün `export`. |
| `owner_id` | UUID/null | Cavabdeh əməkdaşın (Employee) ID-si. |
| `owner_name` | string/null | Response-da cavabdeh əməkdaşın adıdır. |
| `department_id` | UUID/null | Şöbə. |
| `user_id` | UUID | Sənədi yaradan istifadəçi; avtomatik təyin olunur. |
| `origin_type` | enum/null | Mənbə: `sale_order` və ya `purchase_receipt`. |
| `origin_id` | UUID/null | Mənbə sənədin ID-si. |
| `source_document` | string/null | Response-da mənbə sənədin nömrəsi. |
| `date` | datetime | Satış tarixi. |
| `due_date` | date/null | Ödəniş son tarixi. |
| `note` | string/null | Qeyd, maksimum 1000 simvol. |
| `price_tax_mode` | enum/null | `excluded` və ya `included`. |
| `global_discount_type` | enum/null | `percent` və ya `fixed`. |
| `global_discount_value` | decimal/null | Sənəd endiriminin faizi və ya məbləği. |
| `items` | array | Qəbz sətirləri. Mənbəsiz yaradanda məcburidir (ən azı 1). |
| `items[].id` | UUID/null | Mövcud sətrin ID-si (yeniləmədə). |
| `items[].product_id` | UUID | Məhsul. Məcburidir. |
| `items[].name` | string/null | Sətir adı. |
| `items[].price_type_id` | UUID/null | Qiymət tipi. |
| `items[].origin_type` / `origin_id` | string/UUID/null | Mənbə sətrə bağlantı. |
| `items[].unit_id` | UUID/null | Ölçü vahidi. |
| `items[].packaging_id` | UUID/null | Qablaşdırma; seçilibsə `quantity` qablaşdırma sayıdır. |
| `items[].packaging_quantity` | decimal/null | Qablaşdırma sayı. |
| `items[].quantity` | decimal | Miqdar (> 0). Məcburidir. |
| `items[].price` | decimal | Vahid satış qiyməti (≥ 0). Məcburidir. |
| `items[].base_price` | decimal/null | Endirimdən əvvəlki qiymət. |
| `items[].discount` | decimal/null | Sətir endirimi. |
| `items[].taxes` | array/null | Vergilər: `[{ "id": "<tax-id>", "reason_code": null }]`. |
| `items[].lot_id` | UUID/null | Satılan partiya (lot). |
| `items[].net_amount` / `tax_amount` / `gross_amount` | decimal | Response-da sətir məbləğləri. |
| `total_quantity` | decimal | Response-da ümumi miqdar. |
| `amount_untaxed` | decimal | Response-da vergisiz cəm. |
| `amount_tax` | decimal | Response-da vergi cəmi. |
| `amount_total` | decimal | Response-da yekun məbləğ. |
| `state` | enum | `draft`, `posted`, `cancelled`. |
| `is_installment` | boolean | Response-da qəbzin kreditlə (hissə-hissə) satış olub-olmaması. |
| `payment_status` | string | Response-da ödəniş vəziyyəti (`unpaid`, `partial`, `paid` və s.). |
| `paid_amount` / `remaining_amount` | decimal/null | Response-da ödənilmiş və qalıq məbləğ. |
| `tax_totals` | array | Response-da vergi xülasəsi. |
| `action_availability` | object | Response-da növbəti addımların mümkünlüyü (`create_payment`, `create_sale_return`). |
| `workflow_approval` | object/null | Təsdiq axınının vəziyyəti. |
| `customFields` | object | Şirkətə məxsus əlavə sahələr; response-da açarları kök səviyyədə qaytarılır. |
| `created_at` / `updated_at` | datetime | Yaradılma və son dəyişiklik vaxtı. |

## Endpointlər

### Qəbzləri siyahıla

**Endpoint** · `GET /api/v1/sale-receipts`

Qəbzləri səhifələrlə qaytarır. Filterlər: `state`, `customer_id`, `stock_id`, `origin_id`, `currency_id`, `date_from`, `date_to` (`YYYY-MM-DD`), `filter[payment_status]`, `archive_view` (`current`, `archived`, `all`), `sort`. Siyahı sətirləri qısa formadadır; `meta.totals` cəmi verir.

**İcazə** · `sale_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "posted",
    "date_from": "2026-12-01",
    "date_to": "2026-12-31",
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
  "message": "Satış sənədləri uğurla siyahılandı.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "SR-2026-0001",
      "customer_id": "33333333-3333-4333-8333-333333333333",
      "customer_name": "Demo müştəri",
      "stock_id": "44444444-4444-4444-8444-444444444444",
      "stock_name": "Əsas anbar",
      "state": "posted",
      "date": "2026-12-16T00:00:00+04:00",
      "amount_total": "118.0000",
      "payment_status": "unpaid",
      "paid_amount": "0.0000",
      "remaining_amount": "118.0000"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/sale-receipts?page=1",
    "last": "https://<api-host>/api/v1/sale-receipts?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 25,
    "total": 1,
    "totals": {
      "amount_total": "118.0000"
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — filter dəyəri yanlışdır.

### Qəbz yarat

**Endpoint** · `POST /api/v1/sale-receipts`

Yeni qəbz `draft` vəziyyətində yaradılır. `X-Document-Action: post` header-i ilə yaradılıb dərhal təsdiqlənir (`sale_receipts.confirm` icazəsi də lazımdır).

**İcazə** · `sale_receipts.create`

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
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "branch_id": "55555555-5555-4555-8555-555555555555",
    "date": "2026-12-16",
    "due_date": "2027-01-15",
    "items": [
      {
        "product_id": "88888888-8888-4888-8888-888888888888",
        "quantity": 2,
        "price": 50,
        "taxes": [
          { "id": "99999999-9999-4999-8999-999999999999" }
        ]
      }
    ]
  }
}
```

Satış sifarişindən yaratmaq üçün body:

```json
{
  "customer_id": "33333333-3333-4333-8333-333333333333",
  "origin_type": "sale_order",
  "origin_id": "66666666-6666-4666-8666-666666666666",
  "date": "2026-12-16"
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Satış sənədi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "SR-2026-0001",
    "state": "draft",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "customer_name": "Demo müştəri",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "stock_name": "Əsas anbar",
    "is_installment": false,
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "product_name": "Arabica qəhvə",
        "unit_name": "ədəd",
        "quantity": "2.0000",
        "price": "50.0000",
        "net_amount": "100.0000",
        "tax_amount": "18.0000",
        "gross_amount": "118.0000"
      }
    ],
    "amount_untaxed": "100.0000",
    "amount_tax": "18.0000",
    "amount_total": "118.0000",
    "workflow_approval": null
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — validation keçmir.

### Qəbzi oxu

**Endpoint** · `GET /api/v1/sale-receipts/{sale_receipt}`

Qəbzi sətirləri, ödəniş vəziyyəti və təsdiq axını ilə qaytarır.

**İcazə** · `sale_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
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
    "name": "SR-2026-0001",
    "state": "posted",
    "customer_name": "Demo müştəri",
    "stock_name": "Əsas anbar",
    "source_document": "SO-2026-0001",
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_name": "Arabica qəhvə",
        "quantity": "2.0000",
        "price": "50.0000"
      }
    ],
    "amount_total": "118.0000",
    "payment_status": "unpaid",
    "remaining_amount": "118.0000",
    "workflow_approval": null
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — qəbz tapılmır.

### Qəbzi yenilə

**Endpoint** · `PUT|PATCH /api/v1/sale-receipts/{sale_receipt}`

Qəbzi yeniləyir; göndərilməyən sahələr dəyişmir, `items` göndərilərsə sətirlər tam əvəz olunur. `X-Document-Action: post` ilə yeniləyib təsdiqləmək olar.

**İcazə** · `sale_receipts.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "note": "Çatdırılma 18.12",
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "quantity": 3,
        "price": 50
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sənədi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "draft",
    "note": "Çatdırılma 18.12",
    "total_quantity": "3.0000",
    "amount_total": "177.0000"
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — validation keçmir və ya vəziyyət dəyişikliyə icazə vermir.

### Qəbzi sil

**Endpoint** · `DELETE /api/v1/sale-receipts/{sale_receipt}`

Qəbzi silir. Silmə üçün təsdiq qaydası varsa, cavab `202` olur.

**İcazə** · `sale_receipts.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sənədi silindi.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — vəziyyət və ya bağlı sənəd silməyə icazə vermir.

### Qəbzin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/sale-receipts/{sale_receipt}/state`

Qəbzi təsdiqləyir (`posted`), ləğv edir (`cancelled`) və ya qaralamaya qaytarır (`draft`). Qəbz artıq həmin vəziyyətdədirsə, dəyişiklik olmadan qaytarılır.

**İcazə** · `posted` üçün `sale_receipts.confirm`; `cancelled` və `draft` üçün `sale_receipts.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "state": "posted"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sənədi təsdiqləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "posted",
    "amount_total": "118.0000",
    "payment_status": "unpaid",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_sale_return": { "enabled": true, "reason": null }
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — keçid mümkün deyil.

### Avans seçimlərini al

**Endpoint** · `GET /api/v1/sale-receipts/{sale_receipt}/advance-options`

Müştəridən əvvəlcədən alınmış və bu qəbzə tətbiq oluna bilən ödənişləri (eyni filial və valyuta) və artıq tətbiq olunmuş avansları qaytarır.

**İcazə** · `sale_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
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
    "excluded_count": 0,
    "date": "2026-12-21",
    "remaining_amount": "118.0000",
    "items": [
      {
        "payment_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "document": "PAY-2026-0020",
        "date": "2026-12-10",
        "available_amount": "50.0000"
      }
    ],
    "applications": []
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — qəbz avans tətbiqinə uyğun deyil.

### Avansı tətbiq et

**Endpoint** · `POST /api/v1/sale-receipts/{sale_receipt}/apply-advance`

Seçilmiş avans ödənişlərini qəbzin borcuna tətbiq edir. Hər sorğuda ən çox 100 ödəniş.

**İcazə** · `sale_receipts.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-12-21",
    "applications": [
      {
        "payment_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "amount": "50.00"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Avans tətbiq edildi.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — məbləğ mövcud avansdan və ya qalıq borcdan çoxdur, ya da validation keçmir.

### Avans tətbiqini geri al

**Endpoint** · `POST /api/v1/sale-receipts/{sale_receipt}/release-advance`

Əvvəl tətbiq olunmuş avansı qəbzdən ayırır. `application_id` avans seçimləri cavabındakı `applications[].id`-dir.

**İcazə** · `sale_receipts.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "application_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "date": "2026-12-22"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Avans tətbiqi geri alındı.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — qəbz və ya tətbiq tapılmır; `422` — validation keçmir.

### Arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/sale-receipts/{record}/archive`

Qəbzi siyahıdan gizlədir (`archived: true`) və ya geri qaytarır (`archived: false`).

**İcazə** · `sale_receipts.update`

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

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — `archived` göndərilməyib.
