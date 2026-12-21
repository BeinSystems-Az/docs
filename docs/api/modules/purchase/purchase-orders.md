---
sidebar_position: 2
slug: /api/purchasing/orders
---

# Alış sifarişləri

:::info Kontekst
Integration token · `purchase_orders.read/create/update/delete/confirm/cancel` · oxuda `filter[branch_id]`, yazmada body `branch_id` ilə filial seçimi
:::

## Həyat dövrü

- `draft` — qaralamadır; sərbəst redaktə olunur.
- `confirmed` — sifariş təsdiqlənib; bundan sonra ona əsasən alış qəbzi yaradıla bilər. Stok hərəkəti yaratmır.
- `cancelled` — sifariş ləğv edilib.

`confirmed` və `cancelled` sifarişi yenidən `draft`-a qaytarmaq olar. Aktiv alış qəbzi olan sifariş dəyişdirilə, ləğv edilə və silinə bilməz.

Təsdiq qaydası (workflow approval) qurulubsa, təsdiq və silmə sorğusu dərhal icra olunmur: cavab `202` olur və sənəd təsdiq gözləyir.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sifarişin identifikatorudur. |
| `name` | string | Sifariş nömrəsidir; göndərilməsə avtomatik verilir. |
| `supplier_id` | UUID | Təchizatçı (partner). Yaradanda və yeniləyəndə məcburidir. |
| `supplier_name` | string/null | Response-da təchizatçının adıdır. |
| `stock_id` | UUID | Malın qəbul ediləcəyi anbar. Məcburidir. |
| `stock_name` | string/null | Response-da anbarın adıdır. |
| `branch_id` | UUID/null | Filial. |
| `branch_name` | string/null | Response-da filialın adıdır. |
| `project_id` | UUID/null | Layihə. |
| `project_name` | string/null | Response-da layihənin adıdır. |
| `currency_id` | UUID/null | Valyuta; göndərilməsə standart valyuta götürülür. |
| `currency_code` | string/null | Response-da valyuta kodudur. |
| `owner_id` | UUID/null | Cavabdeh əməkdaşın (Employee) ID-si. |
| `owner_name` | string/null | Response-da cavabdeh əməkdaşın adıdır. |
| `department_id` | UUID/null | Şöbə; göndərilməsə cavabdeh əməkdaşın şöbəsi götürülür. |
| `user_id` | UUID | Sənədi yaradan istifadəçi; avtomatik təyin olunur. |
| `date` | datetime/null | Sifariş tarixi. |
| `description` | string/null | Qeyd, maksimum 300 simvol. |
| `price_tax_mode` | enum/null | `excluded` — qiymətə vergi daxil deyil, `included` — daxildir. |
| `global_discount_type` | enum/null | Sənəd endirimi növü: `percent` və ya `fixed`. |
| `global_discount_value` | decimal/null | Sənəd endiriminin faizi və ya məbləği. |
| `global_discount_amount` | decimal | Response-da hesablanmış sənəd endirimi. |
| `items` | array | Sifariş sətirləri. |
| `items[].id` | UUID | Mövcud sətrin ID-si; yeniləmədə sətri saxlamaq üçün göndərilir. |
| `items[].product_id` | UUID | Məhsul. Yeni sətirdə məcburidir. |
| `items[].expense_category_id` | UUID/null | Xərc kateqoriyası (məhsulsuz xərc sətri üçün). |
| `items[].unit_id` | UUID/null | Ölçü vahidi; göndərilməsə məhsulun vahidi götürülür. |
| `items[].packaging_id` | UUID/null | Qablaşdırma; seçilibsə `quantity` qablaşdırma sayı kimi oxunur. |
| `items[].packaging_quantity` | decimal/null | Qablaşdırma sayı. |
| `items[].quantity` | decimal | Miqdar. Məcburidir. |
| `items[].price` | decimal | Vahid qiyməti (≥ 0). Məcburidir. |
| `items[].base_price` | decimal/null | Endirimdən əvvəlki qiymət. |
| `items[].discount` | decimal/null | Sətir endirimi. |
| `items[].taxes` | array/null | Vergilər: `[{ "id": "<tax-id>", "reason_code": null }]`. |
| `items[].net_amount` / `tax_amount` / `gross_amount` | decimal | Response-da sətir məbləğləri. |
| `total_quantity` | decimal/null | Response-da ümumi miqdar. |
| `total_net` | decimal/null | Response-da vergisiz cəm. |
| `total_tax` | decimal/null | Response-da vergi cəmi. |
| `total_gross` | decimal/null | Response-da yekun məbləğ. |
| `state` | enum | `draft`, `confirmed`, `cancelled`. |
| `version` | integer | Sənədin versiyası; hər dəyişiklikdə artır. |
| `payment_status` | string | Response-da ödəniş vəziyyəti (`unpaid`, `partial`, `paid` və s.). |
| `paid_amount` | decimal/null | Response-da ödənilmiş məbləğ. |
| `remaining_amount` | decimal/null | Response-da qalıq məbləğ. |
| `quantity_received_posted` | decimal | Detail response-da təsdiqlənmiş qəbzlərlə alınmış miqdar. |
| `quantity_available_to_receive` | decimal | Detail response-da hələ qəbul edilə bilən miqdar. |
| `receipt_posting_status` | enum | Detail response-da qəbul vəziyyəti: `none`, `partial`, `full`. |
| `tax_totals` | array | Detail response-da vergi xülasəsi. |
| `action_availability` | object | Detail response-da növbəti addımların mümkünlüyü (`create_payment`, `create_purchase_receipt`). |
| `workflow_approval` | object/null | `GET` detail-də təsdiq axınının vəziyyəti. |
| `is_archived` | boolean | Sənədin arxivdə olub-olmaması. |
| `customFields` | object | Şirkətə məxsus əlavə sahələr; response-da açarları kök səviyyədə qaytarılır. |
| `created_at` / `updated_at` | datetime | Yaradılma və son dəyişiklik vaxtı. |

## Endpointlər

### Sifarişləri siyahıla

**Endpoint** · `GET /api/v1/purchase-orders`

Sifarişləri səhifələrlə qaytarır. Filterlər: `q` (axtarış), `state`, `supplier_id`, `stock_id`, `currency_id`, `date_from`, `date_to` (`YYYY-MM-DD`), `filter[payment_status]`, `archive_view` (`current` — standart, `archived`, `all`), `sort` (məs. `-date`). Siyahı sətirləri qısa formadadır (sətirlərsiz); `meta.totals` filterə düşən bütün sənədlərin cəmini verir.

**İcazə** · `purchase_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "confirmed",
    "supplier_id": "33333333-3333-4333-8333-333333333333",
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
  "message": "Alışlar yükləndi.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "PO-2026-0001",
      "supplier_id": "33333333-3333-4333-8333-333333333333",
      "supplier_name": "Demo təchizatçı",
      "stock_id": "44444444-4444-4444-8444-444444444444",
      "stock_name": "Əsas anbar",
      "state": "confirmed",
      "date": "2026-12-15T00:00:00+04:00",
      "total_gross": "180.0000",
      "payment_status": "unpaid",
      "paid_amount": "0.0000",
      "remaining_amount": "180.0000"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/purchase-orders?page=1",
    "last": "https://<api-host>/api/v1/purchase-orders?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 25,
    "total": 1,
    "totals": {
      "total_gross": "180.0000"
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `422` — filter dəyəri yanlışdır.

### Sifariş yarat

**Endpoint** · `POST /api/v1/purchase-orders`

Yeni sifariş `draft` vəziyyətində yaradılır. `X-Document-Action: post` header-i göndərilərsə, sifariş yaradılıb dərhal təsdiqlənir (bunun üçün `purchase_orders.confirm` icazəsi də lazımdır).

**İcazə** · `purchase_orders.create`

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
    "currency_id": "66666666-6666-4666-8666-666666666666",
    "owner_id": "77777777-7777-4777-8777-777777777777",
    "date": "2026-12-15",
    "price_tax_mode": "excluded",
    "items": [
      {
        "product_id": "88888888-8888-4888-8888-888888888888",
        "quantity": 10,
        "price": 18,
        "taxes": [
          { "id": "99999999-9999-4999-8999-999999999999" }
        ]
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "PO-2026-0001",
    "supplier_id": "33333333-3333-4333-8333-333333333333",
    "supplier_name": "Demo təchizatçı",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "stock_name": "Əsas anbar",
    "owner_id": "77777777-7777-4777-8777-777777777777",
    "owner_name": "Nümunə Əməkdaş",
    "state": "draft",
    "version": 1,
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "product_name": "Arabica qəhvə",
        "unit_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "unit_name": "kq",
        "quantity": "10.0000",
        "price": "18.0000",
        "net_amount": "180.0000",
        "tax_amount": "32.4000",
        "gross_amount": "212.4000"
      }
    ],
    "total_net": "180.0000",
    "total_tax": "32.4000",
    "total_gross": "212.4000",
    "receipt_posting_status": "none",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_purchase_receipt": { "enabled": false, "reason": "Mənbə sənəd təsdiqlənməyib." }
    }
  }
}
```

`X-Document-Action: post` ilə cavab `{ "data": {...}, "meta": { "completed_action": "post" } }` formasında gəlir; təsdiq gözləyirsə status `202`, `completed_action` isə `null` olur.

**Xətalar** · `401/403` — giriş və ya icazə; `422` — validation keçmir.

### Sifarişi oxu

**Endpoint** · `GET /api/v1/purchase-orders/{purchase_order}`

Sifarişi sətirləri, qəbul vəziyyəti və təsdiq axını ilə qaytarır.

**İcazə** · `purchase_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "purchase_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış yükləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "PO-2026-0001",
    "supplier_name": "Demo təchizatçı",
    "stock_name": "Əsas anbar",
    "state": "confirmed",
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "product_name": "Arabica qəhvə",
        "quantity": "10.0000",
        "price": "18.0000"
      }
    ],
    "total_gross": "212.4000",
    "quantity_received_posted": "4.00000000",
    "quantity_available_to_receive": "6.00000000",
    "receipt_posting_status": "partial",
    "payment_status": "unpaid",
    "workflow_approval": null
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — sifariş tapılmır.

### Sifarişi yenilə

**Endpoint** · `PUT|PATCH /api/v1/purchase-orders/{purchase_order}`

`draft` və ya `confirmed` sifarişi yeniləyir. `supplier_id` və `stock_id` hər sorğuda göndərilməlidir; `items` göndərilərsə, sətirlər tam əvəz olunur (saxlanacaq sətirlər `id` ilə göndərilir). `X-Document-Action: post` ilə yeniləyib təsdiqləmək olar.

**İcazə** · `purchase_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchase_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "supplier_id": "33333333-3333-4333-8333-333333333333",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "items": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "quantity": 12,
        "price": 18
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "draft",
    "total_quantity": "12.0000",
    "total_gross": "254.8800",
    "version": 2
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — validation keçmir, vəziyyət uyğun deyil və ya sifarişin aktiv qəbzi var.

### Sifarişi sil

**Endpoint** · `DELETE /api/v1/purchase-orders/{purchase_order}`

Sifarişi silir. Ödənişi və ya aktiv qəbzi olan sifariş silinmir. Silmə üçün təsdiq qaydası varsa, cavab `202` olur.

**İcazə** · `purchase_orders.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchase_order": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış arxivləndi.",
  "data": null
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — bağlı sənəd silməyə icazə vermir.

### Sifarişin vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/purchase-orders/{purchaseOrderId}/state`

Sifarişi təsdiqləyir (`confirmed`), ləğv edir (`cancelled`) və ya qaralamaya qaytarır (`draft`). Təsdiq qaydası varsa, `confirmed` sorğusu `202` qaytarır və sənəd təsdiq gözləyir.

**İcazə** · `confirmed` üçün `purchase_orders.confirm`; `cancelled` və `draft` üçün `purchase_orders.cancel`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "purchaseOrderId": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "state": "confirmed"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Alış yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "state": "confirmed",
    "total_gross": "212.4000",
    "action_availability": {
      "create_payment": { "enabled": true, "reason": null },
      "create_purchase_receipt": { "enabled": true, "reason": null }
    }
  }
}
```

**Xətalar** · `401/403` — giriş və ya icazə; `404` — tapılmır; `422` — keçid mümkün deyil (məs. aktiv qəbz var).

### Arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/purchase-orders/{record}/archive`

Sifarişi siyahıdan gizlədir (`archived: true`) və ya geri qaytarır (`archived: false`). Arxivdəki sənədlər `archive_view=archived` ilə görünür.

**İcazə** · `purchase_orders.update`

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
