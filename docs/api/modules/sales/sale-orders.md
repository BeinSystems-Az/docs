---
sidebar_position: 2
slug: /api/sales/orders
---

# Satış sifarişləri

:::info Kontekst
Integration token · `sale_orders.read/create/update/delete/confirm/cancel` · oxuda `filter[branch_id]`, yazmada body `branch_id` ilə filial seçimi
:::

## Həyat dövrü

- `draft` — qaralamadır; sərbəst redaktə olunur.
- `sale_order` — sifariş təsdiqlənib; ona əsasən satış qəbzi yaradıla bilər. Avtomatik rezerv aktivdirsə, mal rezerv olunur.
- `cancelled` — sifariş ləğv edilib; rezerv buraxılır.

Köhnə `sent` dəyəri qəbul olunur və `draft` kimi işlənir. Aktiv satış qəbzi olan sifariş ləğv edilə və qaralamaya qaytarıla bilməz. Təsdiq qaydası (workflow approval) qurulubsa, təsdiq və silmə sorğusu `202` qaytarır və sənəd təsdiq gözləyir.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sifarişin identifikatorudur. |
| `name` | string | Sifariş nömrəsi; göndərilməsə avtomatik verilir. |
| `customer_id` | UUID | Müştəri (partner). Məcburidir. |
| `customer_name` | string/null | Response-da müştərinin adıdır. |
| `stock_id` | UUID | Malın çıxacağı anbar. Məcburidir. |
| `stock_name` | string/null | Response-da anbarın adıdır. |
| `branch_id` | UUID/null | Filial. |
| `branch_name` | string/null | Response-da filialın adıdır. |
| `project_id` | UUID/null | Layihə. |
| `crm_lead_id` | UUID/null | Bağlı CRM müraciəti. |
| `currency_id` | UUID/null | Valyuta. |
| `currency_code` | string/null | Response-da valyuta kodudur. |
| `owner_id` | UUID/null | Cavabdeh əməkdaşın (Employee) ID-si. |
| `owner_name` | string/null | Response-da cavabdeh əməkdaşın adıdır. |
| `department_id` | UUID/null | Şöbə. |
| `user_id` | UUID | Sənədi yaradan istifadəçi; avtomatik təyin olunur. |
| `date` | datetime/null | Sifariş tarixi. |
| `expiration_date` | date/null | Təklifin/sifarişin etibarlılıq tarixi. |
| `description` | string/null | Qeyd, maksimum 500 simvol. |
| `price_tax_mode` | enum/null | `excluded` və ya `included`. |
| `global_discount_type` | enum/null | `percent` və ya `fixed`. |
| `global_discount_value` | decimal/null | Sənəd endiriminin faizi və ya məbləği. |
| `state` | enum | `draft`, `sale_order`, `cancelled`. Yaradanda `sale_order` göndərilsə, sifariş dərhal təsdiqlənir. |
| `items` | array | Sifariş sətirləri. Məcburidir (ən azı 1). |
| `items[].id` | UUID/null | Mövcud sətrin ID-si (yeniləmədə). |
| `items[].product_id` | UUID | Məhsul. Məcburidir. |
| `items[].name` | string/null | Sətir adı. |
| `items[].price_type_id` | UUID/null | Qiymət tipi. |
| `items[].unit_id` | UUID/null | Ölçü vahidi. |
| `items[].packaging_id` | UUID/null | Qablaşdırma; seçilibsə `quantity` qablaşdırma sayıdır. |
| `items[].packaging_quantity` | decimal/null | Qablaşdırma sayı. |
| `items[].quantity` | decimal | Miqdar (> 0). Məcburidir. |
| `items[].price` | decimal | Vahid satış qiyməti (≥ 0). Məcburidir. |
| `items[].base_price` | decimal/null | Endirimdən əvvəlki qiymət. |
| `items[].discount` | decimal/null | Sətir endirimi. |
| `items[].taxes` | array/null | Vergilər: `[{ "id": "<tax-id>", "reason_code": null }]`. |
| `items[].net_amount` / `tax_amount` / `gross_amount` | decimal | Response-da sətir məbləğləri. |
| `total_quantity` | decimal/null | Response-da ümumi miqdar. |
| `total_net` | decimal/null | Response-da vergisiz cəm. |
| `total_tax` | decimal/null | Response-da vergi cəmi. |
| `total_gross` | decimal/null | Response-da yekun məbləğ. |
| `source_channel` | string/null | Response-da sifarişin mənbə kanalı (məs. onlayn mağaza). |
| `source_reference` | string/null | Response-da mənbə kanaldakı istinad. |
| `customer_name_snapshot` / `customer_phone_snapshot` / `customer_email_snapshot` | string/null | Response-da onlayn sifarişdə göndərilmiş müştəri məlumatı. |
| `delivery_address_snapshot` | string/null | Response-da çatdırılma ünvanı. |
| `customer_note` | string/null | Response-da müştərinin qeydi. |
| `version` | integer | Sənədin versiyası. |
| `payment_status` | string | Response-da ödəniş vəziyyəti. |
| `paid_amount` / `remaining_amount` | decimal/null | Response-da ödənilmiş və qalıq məbləğ. |
| `tax_totals` | array | Response-da vergi xülasəsi. |
| `action_availability` | object | Response-da növbəti addımların mümkünlüyü (`create_payment`, `create_sale_receipt`). |
| `workflow_approval` | object/null | `GET` detail-də təsdiq axınının vəziyyəti. |
| `customFields` | object | Şirkətə məxsus əlavə sahələr; response-da açarları kök səviyyədə qaytarılır. |
| `created_at` / `updated_at` | datetime | Yaradılma və son dəyişiklik vaxtı. |

## Endpointlər

### Sifarişləri siyahıla

**Endpoint** · `GET /api/v1/sale-orders`

Sifarişləri səhifələrlə qaytarır. Filterlər: `q` (axtarış), `state`, `customer_id`, `stock_id`, `currency_id`, `date_from`, `date_to` (`YYYY-MM-DD`), `filter[source_channel]`, `filter[payment_status]`, `archive_view` (`current`, `archived`, `all`), `sort`. Siyahı sətirləri qısa formadadır; `meta.totals` cəmi verir.

**İcazə** · `sale_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "sale_order",
    "customer_id": "33333333-3333-4333-8333-333333333333",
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
  "message": "Sale orders listed successfully.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "SO-2026-0001",
      "customer_id": "33333333-3333-4333-8333-333333333333",
      "customer_name": "Demo müştəri",
      "stock_id": "44444444-4444-4444-8444-444444444444",
      "stock_name": "Əsas anbar",
      "state": "sale_order",
      "date": "2026-12-15T00:00:00+04:00",
      "total_gross": "118.0000",
      "payment_status": "unpaid",
      "paid_amount": "0.0000",
      "remaining_amount": "118.0000"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/sale-orders?page=1",
    "last": "https://<api-host>/api/v1/sale-orders?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 25,
    "total": 1,
    "totals": {
      "total_gross": "118.0000"
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — filter dəyəri yanlışdır.

### Sifariş yarat

**Endpoint** · `POST /api/v1/sale-orders`

Yeni sifariş yaradır. `state: "sale_order"` və ya `X-Document-Action: post` header-i ilə sifariş yaradılıb dərhal təsdiqlənir; təsdiq qaydası varsa cavab `202` olur.

**İcazə** · `sale_orders.create`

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
    "date": "2026-12-15",
    "expiration_date": "2026-12-31",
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

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Satış sifarişi yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "SO-2026-0001",
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "customer_name": "Demo müştəri",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "stock_name": "Əsas anbar",
    "state": "draft",
    "version": 1,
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
    "total_net": "100.0000",
    "total_tax": "18.0000",
    "total_gross": "118.0000",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_sale_receipt": { "enabled": false, "reason": "Mənbə sənəd təsdiqlənməyib." }
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — validation keçmir.

### Sifarişi oxu

**Endpoint** · `GET /api/v1/sale-orders/{sale_order}`

Sifarişi sətirləri, ödəniş vəziyyəti və təsdiq axını ilə qaytarır.

**İcazə** · `sale_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "sale_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sifarişi uğurla gətirildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "SO-2026-0001",
    "customer_name": "Demo müştəri",
    "stock_name": "Əsas anbar",
    "state": "sale_order",
    "source_channel": null,
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_name": "Arabica qəhvə",
        "quantity": "2.0000",
        "price": "50.0000"
      }
    ],
    "total_gross": "118.0000",
    "payment_status": "unpaid",
    "workflow_approval": null
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — sifariş tapılmır.

### Sifarişi yenilə

**Endpoint** · `PUT|PATCH /api/v1/sale-orders/{sale_order}`

Sifarişi yeniləyir. `customer_id`, `stock_id` və `items` hər sorğuda göndərilməlidir; sətirlər tam əvəz olunur (saxlanacaq sətirlər `id` ilə göndərilir). `X-Document-Action: post` ilə yeniləyib təsdiqləmək olar.

**İcazə** · `sale_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "customer_id": "33333333-3333-4333-8333-333333333333",
    "stock_id": "44444444-4444-4444-8444-444444444444",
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
  "message": "Satış sifarişi yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "draft",
    "total_quantity": "3.0000",
    "total_gross": "177.0000",
    "version": 2
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — validation keçmir və ya vəziyyət dəyişikliyə icazə vermir.

### Sifarişi sil

**Endpoint** · `DELETE /api/v1/sale-orders/{sale_order}`

Sifarişi silir. Silmə üçün təsdiq qaydası varsa, cavab `202` olur.

**İcazə** · `sale_orders.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sifarişi silindi.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — vəziyyət və ya bağlı sənəd silməyə icazə vermir.

### Sifarişin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/sale-orders/{sale_order}/state`

Sifarişi təsdiqləyir (`sale_order`), ləğv edir (`cancelled`) və ya qaralamaya qaytarır (`draft`). Təsdiq qaydası varsa, `sale_order` sorğusu `202` qaytarır.

**İcazə** · `sale_order` üçün `sale_orders.confirm`; `cancelled` və `draft` üçün `sale_orders.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "sale_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "state": "sale_order"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Satış sifarişinin vəziyyəti yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "sale_order",
    "total_gross": "118.0000",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_sale_receipt": { "enabled": true, "reason": null }
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — yanlış vəziyyət və ya keçid mümkün deyil (məs. aktiv qəbz var).

### Arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/sale-orders/{record}/archive`

Sifarişi siyahıdan gizlədir (`archived: true`) və ya geri qaytarır (`archived: false`).

**İcazə** · `sale_orders.update`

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
