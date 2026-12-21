---
sidebar_position: 3
slug: /api/purchasing/receipts
---

# Alış qəbzləri

:::info Kontekst
Integration token · `purchase_receipts.read/create/update/delete/confirm/cancel` · oxuda `filter[branch_id]`, yazmada body `branch_id` ilə filial seçimi
:::

## Həyat dövrü

- `draft` — qaralamadır; sərbəst redaktə olunur, stoka təsir etmir.
- `posted` — alış təsdiqlənib; mal anbara mədaxil olunur və təchizatçıya borc yaranır.
- `cancelled` — alış ləğv edilib; təsiri geri alınır.

`posted` və `cancelled` qəbzi yenidən `draft`-a qaytarmaq olar. Təsdiq qaydası (workflow approval) qurulubsa, təsdiq və silmə sorğusu `202` qaytarır və sənəd təsdiq gözləyir.

Qəbzi təsdiqlənmiş alış sifarişindən yaratmaq üçün `origin_type: "purchase_order"` və `origin_id` göndərin. Bu halda `supplier_id`, `stock_id` və `items` sifarişdən götürülür; göndərilərsə, sifarişlə üst-üstə düşməlidir.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qəbzin identifikatorudur. |
| `name` | string | Qəbz nömrəsi; avtomatik verilir. |
| `supplier_id` | UUID | Təchizatçı. Sifarişsiz yaradanda məcburidir. |
| `supplier_name` | string/null | Response-da təchizatçının adıdır. |
| `stock_id` | UUID/null | Mədaxil anbarı. |
| `stock_name` | string/null | Response-da anbarın adıdır. |
| `branch_id` | UUID/null | Filial. |
| `project_id` | UUID/null | Layihə. |
| `currency_id` | UUID/null | Valyuta. |
| `currency_code` | string/null | Response-da valyuta kodudur. |
| `trade_type` | enum/null | İdxal alışı üçün `import`. |
| `owner_id` | UUID/null | Cavabdeh əməkdaşın (Employee) ID-si. |
| `owner_name` | string/null | Response-da cavabdeh əməkdaşın adıdır. |
| `department_id` | UUID/null | Şöbə. |
| `user_id` | UUID | Sənədi yaradan istifadəçi; avtomatik təyin olunur. |
| `origin_type` | enum/null | Mənbə: `purchase_order`. Yalnız yaradanda göndərilir. |
| `origin_id` | UUID/null | Mənbə sifarişin ID-si. Yalnız yaradanda göndərilir. |
| `source_document` | string/null | Response-da mənbə sənədin nömrəsi. |
| `date` | datetime/null | Alış tarixi. |
| `due_date` | date/null | Ödəniş son tarixi. |
| `note` | string/null | Qeyd. |
| `price_tax_mode` | enum/null | `excluded` və ya `included`. |
| `global_discount_type` | enum/null | `percent` və ya `fixed`. |
| `global_discount_value` | decimal/null | Sənəd endiriminin faizi və ya məbləği. |
| `items` | array | Qəbz sətirləri. Sifarişsiz yaradanda məcburidir (ən azı 1). |
| `items[].product_id` | UUID/null | Məhsul. |
| `items[].purpose` | enum | Sətrin məqsədi: `inventory` (standart), `expense`, `fixed_asset`. |
| `items[].description` | string/null | Sətir təsviri (xərc sətri üçün). |
| `items[].expense_category_id` | UUID/null | Xərc kateqoriyası. |
| `items[].origin_type` | enum/null | Sifariş sətrinə bağlamaq üçün `purchase_order_item`. |
| `items[].origin_id` | UUID/null | Sifariş sətrinin ID-si. |
| `items[].unit_id` | UUID/null | Ölçü vahidi. |
| `items[].packaging_id` | UUID/null | Qablaşdırma; seçilibsə `quantity` qablaşdırma sayıdır. |
| `items[].packaging_quantity` | decimal/null | Qablaşdırma sayı. |
| `items[].quantity` | decimal | Miqdar (> 0). Məcburidir. |
| `items[].unit_cost` | decimal/null | Vahid alış qiyməti. |
| `items[].base_price` | decimal/null | Endirimdən əvvəlki qiymət. |
| `items[].discount` | decimal/null | Sətir endirimi. |
| `items[].taxes` | array/null | Vergilər: `[{ "id": "<tax-id>", "reason_code": null }]`. |
| `items[].lot_id` | UUID/null | Mövcud partiya (lot). |
| `items[].serial_numbers` | array | Seriya nömrələri (seriya ilə izlənən məhsul üçün, maks. 500). |
| `items[].expiration_date` | date/null | Son istifadə tarixi (`YYYY-MM-DD`); `manufactured_date`, `best_before_date`, `removal_date`, `alert_date` da qəbul olunur. |
| `items[].net_amount` / `tax_amount` / `gross_amount` | decimal | Response-da sətir məbləğləri. |
| `total_quantity` | decimal | Response-da ümumi miqdar. |
| `total_net` | decimal | Response-da vergisiz cəm. |
| `total_tax` | decimal | Response-da vergi cəmi. |
| `total_gross` | decimal | Response-da yekun məbləğ. |
| `state` | enum | `draft`, `posted`, `cancelled`. |
| `payment_status` | string | Response-da ödəniş vəziyyəti (`unpaid`, `partial`, `paid` və s.). |
| `paid_amount` | decimal/null | Response-da ödənilmiş məbləğ. |
| `remaining_amount` | decimal/null | Response-da qalıq borc. |
| `tax_totals` | array | Response-da vergi xülasəsi. |
| `action_availability` | object | Detail response-da növbəti addımların mümkünlüyü (`create_payment`, `create_purchase_return`, `create_sale_receipt`). |
| `workflow_approval` | object/null | `GET` detail-də təsdiq axınının vəziyyəti. |
| `customFields` | object | Şirkətə məxsus əlavə sahələr; response-da açarları kök səviyyədə qaytarılır. |
| `created_at` / `updated_at` | datetime | Yaradılma və son dəyişiklik vaxtı. |

## Endpointlər

### Qəbzləri siyahıla

**Endpoint** · `GET /api/v1/purchase-receipts`

Qəbzləri səhifələrlə qaytarır. Filterlər: `name`, `state`, `supplier_id`, `stock_id`, `origin_id`, `currency_id`, `date_from`, `date_to` (`YYYY-MM-DD`), `filter[payment_status]`, `archive_view` (`current`, `archived`, `all`), `sort`. Siyahı sətirləri qısa formadadır; `meta.totals` cəmi verir.

**İcazə** · `purchase_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "posted",
    "supplier_id": "33333333-3333-4333-8333-333333333333",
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
  "message": null,
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "PR-2026-0001",
      "supplier_id": "33333333-3333-4333-8333-333333333333",
      "supplier_name": "Demo təchizatçı",
      "stock_id": "44444444-4444-4444-8444-444444444444",
      "stock_name": "Əsas anbar",
      "state": "posted",
      "date": "2026-12-16T00:00:00+04:00",
      "total_gross": "212.4000",
      "payment_status": "unpaid",
      "paid_amount": "0.0000",
      "remaining_amount": "212.4000"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/purchase-receipts?page=1",
    "last": "https://<api-host>/api/v1/purchase-receipts?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 25,
    "total": 1,
    "totals": {
      "total_gross": "212.4000"
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — filter dəyəri yanlışdır.

### Qəbz yarat

**Endpoint** · `POST /api/v1/purchase-receipts`

Yeni qəbz `draft` vəziyyətində yaradılır. `X-Document-Action: post` header-i ilə yaradılıb dərhal təsdiqlənir (`purchase_receipts.confirm` icazəsi də lazımdır).

**İcazə** · `purchase_receipts.create`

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
    "supplier_id": "33333333-3333-4333-8333-333333333333",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "branch_id": "55555555-5555-4555-8555-555555555555",
    "date": "2026-12-16",
    "due_date": "2027-01-15",
    "items": [
      {
        "product_id": "88888888-8888-4888-8888-888888888888",
        "quantity": 10,
        "unit_cost": 18,
        "taxes": [
          { "id": "99999999-9999-4999-8999-999999999999" }
        ]
      }
    ]
  }
}
```

Alış sifarişindən yaratmaq üçün body:

```json
{
  "origin_type": "purchase_order",
  "origin_id": "66666666-6666-4666-8666-666666666666",
  "date": "2026-12-16"
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Alış sənədi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "PR-2026-0001",
    "state": "draft",
    "supplier_id": "33333333-3333-4333-8333-333333333333",
    "supplier_name": "Demo təchizatçı",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "stock_name": "Əsas anbar",
    "origin_type": null,
    "origin_id": null,
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "product_name": "Arabica qəhvə",
        "purpose": "inventory",
        "quantity": "10.0000",
        "unit_cost": "18.0000",
        "net_amount": "180.0000",
        "tax_amount": "32.4000",
        "gross_amount": "212.4000"
      }
    ],
    "total_net": "180.0000",
    "total_tax": "32.4000",
    "total_gross": "212.4000"
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — mənbə sifariş tapılmır; `409` — mənbə sifarişin təchizatçı, anbar və ya valyutası göndəriləndən fərqlidir; `422` — validation keçmir.

### Qəbzi oxu

**Endpoint** · `GET /api/v1/purchase-receipts/{purchase_receipt}`

Qəbzi sətirləri, ödəniş vəziyyəti və təsdiq axını ilə qaytarır.

**İcazə** · `purchase_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "purchase_receipt": "22222222-2222-4222-8222-222222222222"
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
    "name": "PR-2026-0001",
    "state": "posted",
    "supplier_name": "Demo təchizatçı",
    "stock_name": "Əsas anbar",
    "source_document": "PO-2026-0001",
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_name": "Arabica qəhvə",
        "quantity": "10.0000",
        "unit_cost": "18.0000"
      }
    ],
    "total_gross": "212.4000",
    "payment_status": "unpaid",
    "remaining_amount": "212.4000",
    "workflow_approval": null
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — qəbz tapılmır.

### Qəbzi yenilə

**Endpoint** · `PUT|PATCH /api/v1/purchase-receipts/{purchase_receipt}`

Qəbzi yeniləyir; göndərilməyən sahələr dəyişmir, `items` göndərilərsə sətirlər tam əvəz olunur. `origin_type` və `origin_id` yeniləmədə qəbul olunmur. `X-Document-Action: post` ilə yeniləyib təsdiqləmək olar.

**İcazə** · `purchase_receipts.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchase_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "note": "Faktura 2026/154",
    "items": [
      {
        "product_id": "88888888-8888-4888-8888-888888888888",
        "quantity": 12,
        "unit_cost": 18
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış sənədi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "draft",
    "note": "Faktura 2026/154",
    "total_quantity": "12.0000",
    "total_gross": "254.8800"
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — validation keçmir və ya vəziyyət dəyişikliyə icazə vermir.

### Qəbzi sil

**Endpoint** · `DELETE /api/v1/purchase-receipts/{purchase_receipt}`

Qəbzi silir. Silmə üçün təsdiq qaydası varsa, cavab `202` olur.

**İcazə** · `purchase_receipts.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchase_receipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış sənədi silindi.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — vəziyyət və ya bağlı sənəd silməyə icazə vermir.

### Qəbzin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/purchase-receipts/{purchaseReceipt}/state`

Qəbzi təsdiqləyir (`posted`), ləğv edir (`cancelled`) və ya qaralamaya qaytarır (`draft`). Qəbz artıq həmin vəziyyətdədirsə, dəyişiklik olmadan qaytarılır.

**İcazə** · `posted` üçün `purchase_receipts.confirm`; `cancelled` və `draft` üçün `purchase_receipts.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchaseReceipt": "22222222-2222-4222-8222-222222222222"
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
  "message": "Alış sənədi təsdiqləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "posted",
    "total_gross": "212.4000",
    "payment_status": "unpaid",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_purchase_return": { "enabled": true, "reason": null },
      "create_sale_receipt": { "enabled": true, "reason": null }
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — keçid mümkün deyil.

### Avans seçimlərini al

**Endpoint** · `GET /api/v1/purchase-receipts/{purchaseReceipt}/advance-options`

Təchizatçıya əvvəlcədən edilmiş və bu qəbzə tətbiq oluna bilən ödənişləri (eyni filial və valyuta) və artıq tətbiq olunmuş avansları qaytarır.

**İcazə** · `purchase_receipts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "purchaseReceipt": "22222222-2222-4222-8222-222222222222"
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
    "remaining_amount": "212.4000",
    "items": [
      {
        "payment_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "document": "PAY-2026-0010",
        "date": "2026-12-10",
        "available_amount": "100.0000"
      }
    ],
    "applications": []
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — qəbz avans tətbiqinə uyğun deyil.

### Avansı tətbiq et

**Endpoint** · `POST /api/v1/purchase-receipts/{purchaseReceipt}/apply-advance`

Seçilmiş avans ödənişlərini qəbzin borcuna tətbiq edir. Hər sorğuda ən çox 100 ödəniş.

**İcazə** · `purchase_receipts.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchaseReceipt": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-12-21",
    "applications": [
      {
        "payment_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "amount": "100.00"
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

**Endpoint** · `POST /api/v1/purchase-receipts/{purchaseReceipt}/release-advance`

Əvvəl tətbiq olunmuş avansı qəbzdən ayırır. `application_id` avans seçimləri cavabındakı `applications[].id`-dir.

**İcazə** · `purchase_receipts.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchaseReceipt": "22222222-2222-4222-8222-222222222222"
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

**Endpoint** · `PATCH /api/v1/purchase-receipts/{record}/archive`

Qəbzi siyahıdan gizlədir (`archived: true`) və ya geri qaytarır (`archived: false`).

**İcazə** · `purchase_receipts.update`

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
