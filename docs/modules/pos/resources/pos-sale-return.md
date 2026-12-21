---
sidebar_position: 7
title: POS satış qaytarışları
---

# POS satış qaytarışları

POS kassasında satış çekinə qarşı edilən qaytarışlardır. API-dən yalnız oxunur; qaytarışlar POS cihazından yaranır.

:::info Kontekst
Integration token · `pos_sale_returns.read`
:::

`/api/v1/pos-returns` və `/api/v1/pos-returns/{id}` eyni endpoint-lərin alias-ıdır; yeni inteqrasiyada `/api/v1/pos-sale-returns` istifadə edin.

| State | Mənası |
| --- | --- |
| `draft` | Qaytarış qəbul olunub, hələ uçota keçməyib. |
| `posted` | Qaytarış uçota keçib; mal anbara qayıdıb və pul qaytarılması qeydə alınıb. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Qaytarışın identifikatorudur. |
| `operation_id` | UUID | POS cihazındakı əməliyyatın unikal ID-sidir. |
| `receipt_number` | string/null | Qaytarış çekinin nömrəsidir. |
| `occurred_at` | datetime | Qaytarışın baş verdiyi vaxtdır. |
| `business_date` | datetime | Qaytarışın uçot tarixidir (siyahıda). |
| `state` | enum | Qaytarışın vəziyyətidir (yuxarıdakı cədvəl). |
| `branch_id` | UUID | Qaytarışın filialıdır (siyahıda). |
| `register_id` / `register_name` | UUID / string | [Kassa](./pos-register). |
| `client_shift_id` | UUID | Cihazdakı növbənin ID-sidir. |
| `pos_shift_id` | UUID/null | ERP-dəki [növbə](./pos-shift). |
| `pos_sale_id` / `pos_sale_name` | UUID/null / string/null | Qaytarılan [satış](./pos-sale) və onun çek nömrəsi. |
| `stock_id` / `stock_name` | UUID / string | Malın qayıtdığı anbar. |
| `currency_id` / `currency_name` / `currency_code` | UUID / string / string | Valyuta. |
| `total_quantity` | decimal string | Ümumi miqdardır. |
| `amount_untaxed` | decimal string | Vergisiz məbləğdir. |
| `amount_tax` | decimal string | Vergi məbləğidir. |
| `amount_total` | decimal string | Yekun məbləğdir. |
| `owner_id` / `owner_name` | UUID/null / string/null | Cavabdeh əməkdaş (kassir). |
| `items` | array | Qaytarış sətirləri (yalnız oxu cavabında). |
| `payments` | array | Qaytarılan ödənişlər (yalnız oxu cavabında). |

`items[]`: `id`, `product_id`, `product_name`, `unit_id`, `unit_name`, `price_type_id`, `price_type_name`, `tax_id`, `tax_name`, `quantity`, `price`, `net_amount`, `tax_amount`, `gross_amount`, `source_unit_cost`. İzlənən (lot/seriya) məhsullarda sətirlərə `commercial_line_id`, `lot_id`, `lot_name` əlavə olunur və cavabda `commercial_items` gəlir.

`payments[]`: `id`, `payment_type_id`, `payment_type_name`, `kind`, `amount`, `wallet_id`, `wallet_name`.

## Endpointlər

### POS satış qaytarışları siyahısını al

**Endpoint** · `GET /api/v1/pos-sale-returns`

Qaytarışları vaxta görə (ən yenisi əvvəl) səhifələnmiş qaytarır. `meta.totals` filtrə uyğun bütün sətirlər üzrə `total_quantity`, `amount_untaxed`, `amount_tax`, `amount_total` cəmlərini verir.

**İcazə** · `pos_sale_returns.read`

Query: `page`, `per_page`, `state`, `register_id`, `q` (çek nömrəsi üzrə axtarış). Filterlər: `filter[occurred_at][from]`, `filter[occurred_at][to]`, `filter[state]`, `filter[register_id]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[occurred_at][from]": "2026-12-01",
    "register_id": "22222222-2222-4222-8222-222222222222",
    "page": 1,
    "per_page": 20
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
      "id": "11111111-1111-4111-8111-111111111111",
      "operation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
      "receipt_number": "K1-R-000012",
      "occurred_at": "2026-12-20T16:05:00+04:00",
      "business_date": "2026-12-20T00:00:00+04:00",
      "state": "posted",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "register_id": "22222222-2222-4222-8222-222222222222",
      "register_name": "Kassa 1",
      "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "pos_shift_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "pos_sale_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
      "pos_sale_name": "K1-000125",
      "stock_id": "55555555-5555-4555-8555-555555555555",
      "stock_name": "Mağaza anbarı",
      "currency_id": "66666666-6666-4666-8666-666666666666",
      "currency_name": "Azərbaycan manatı",
      "total_quantity": "1.00000000",
      "amount_untaxed": "8.4746",
      "amount_tax": "1.5254",
      "amount_total": "10.0000",
      "owner_id": "77777777-7777-4777-8777-777777777777",
      "owner_name": "Aysel Məmmədova"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/pos-sale-returns?page=1",
    "last": "https://<api-host>/api/v1/pos-sale-returns?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "total_quantity": "1.00000000",
      "amount_untaxed": "8.4746",
      "amount_tax": "1.5254",
      "amount_total": "10.0000"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.

### POS satış qaytarışını oxu

**Endpoint** · `GET /api/v1/pos-sale-returns/{id}`

Bir qaytarışı sətirləri və ödənişləri ilə qaytarır.

**İcazə** · `pos_sale_returns.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "id": "11111111-1111-4111-8111-111111111111"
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
    "id": "11111111-1111-4111-8111-111111111111",
    "operation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "pos_shift_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "register_id": "22222222-2222-4222-8222-222222222222",
    "register_name": "Kassa 1",
    "pos_sale_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "pos_sale_name": "K1-000125",
    "receipt_number": "K1-R-000012",
    "occurred_at": "2026-12-20T16:05:00+04:00",
    "state": "posted",
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "stock_name": "Mağaza anbarı",
    "currency_id": "66666666-6666-4666-8666-666666666666",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "total_quantity": "1.00000000",
    "amount_untaxed": "8.4746",
    "amount_tax": "1.5254",
    "amount_total": "10.0000",
    "items": [
      {
        "id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
        "product_id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
        "product_name": "Su 0.5 l",
        "unit_id": "12121212-1212-4212-8212-121212121212",
        "unit_name": "ədəd",
        "price_type_id": null,
        "price_type_name": null,
        "tax_id": "13131313-1313-4313-8313-131313131313",
        "tax_name": "ƏDV 18%",
        "quantity": "1.00000000",
        "price": "10.0000",
        "net_amount": "8.4746",
        "tax_amount": "1.5254",
        "gross_amount": "10.0000",
        "source_unit_cost": "6.2000"
      }
    ],
    "payments": [
      {
        "id": "14141414-1414-4414-8414-141414141414",
        "payment_type_id": "15151515-1515-4515-8515-151515151515",
        "payment_type_name": "Nağd",
        "kind": "cash",
        "amount": "10.0000",
        "wallet_id": "16161616-1616-4616-8616-161616161616",
        "wallet_name": "Kassa 1 nağd"
      }
    ],
    "user_id": null,
    "owner_id": "77777777-7777-4777-8777-777777777777",
    "owner_name": "Aysel Məmmədova",
    "department_id": null,
    "department_name": null,
    "created_by_name": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qaytarış tapılmır və ya token-in filialına aid deyil.
