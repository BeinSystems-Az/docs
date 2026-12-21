---
sidebar_position: 6
title: POS satışları
---

# POS satışları

POS kassalarından gələn satış çekləridir. API-dən yalnız oxunur; çeklər POS cihazından yaranır.

:::info Kontekst
Integration token · `pos_sales.read`
:::

| State | Mənası |
| --- | --- |
| `draft` | Çek qəbul olunub, hələ uçota keçməyib. |
| `posted` | Çek uçota keçib; stok çıxışı və ödənişlər qeydə alınıb. |
| `review_required` | Çek yoxlama tələb edir və uçota keçməyib. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Satışın identifikatorudur. |
| `operation_id` | UUID | POS cihazındakı əməliyyatın unikal ID-sidir. |
| `receipt_number` | string/null | Çek nömrəsidir. |
| `occurred_at` | datetime | Satışın baş verdiyi vaxtdır. |
| `business_date` | date | Satışın uçot tarixidir. |
| `state` | enum | Satışın vəziyyətidir (yuxarıdakı cədvəl). |
| `branch_id` | UUID | Satışın filialıdır (siyahıda). |
| `register_id` / `register_name` | UUID / string | [Kassa](./pos-register). |
| `client_shift_id` | UUID | Cihazdakı növbənin ID-sidir. |
| `pos_shift_id` | UUID/null | ERP-dəki [növbə](./pos-shift). |
| `customer_id` / `customer_name` | UUID/null / string/null | Müştəri (partnyor). |
| `stock_id` / `stock_name` | UUID / string | Malın çıxdığı anbar. |
| `currency_id` / `currency_name` / `currency_code` | UUID / string / string | Çekin valyutası. |
| `price_type_id` / `price_type_name` | UUID/null / string/null | Qiymət tipi. |
| `total_quantity` | decimal string | Ümumi miqdardır. |
| `amount_untaxed` | decimal string | Vergisiz məbləğdir. |
| `amount_tax` | decimal string | Vergi məbləğidir. |
| `amount_total` | decimal string | Yekun məbləğdir. |
| `owner_id` / `owner_name` | UUID/null / string/null | Cavabdeh əməkdaş (kassir). |
| `items` | array | Çek sətirləri (yalnız oxu cavabında). |
| `payments` | array | Çekin ödənişləri (yalnız oxu cavabında). |

`items[]`: `id`, `product_id`, `product_name`, `tracking`, `unit_id`, `unit_name`, `price_type_id`, `price_type_name`, `tax_id`, `tax_name`, `quantity`, `price`, `net_amount`, `tax_amount`, `gross_amount`. İzlənən (lot/seriya) məhsullarda sətirlərə `commercial_line_id`, `lot_id`, `lot_name` əlavə olunur və cavabda `commercial_items` (kommersiya sətirləri üzrə qruplaşdırılmış) gəlir.

`payments[]`: `id`, `payment_type_id`, `payment_type_name`, `kind`, `amount`, `external_reference`.

## Endpointlər

### POS satışları siyahısını al

**Endpoint** · `GET /api/v1/pos-sales`

Satışları vaxta görə (ən yenisi əvvəl) səhifələnmiş qaytarır. `meta.totals` filtrə uyğun bütün sətirlər üzrə `total_quantity`, `amount_untaxed`, `amount_tax`, `amount_total` cəmlərini verir.

**İcazə** · `pos_sales.read`

Query: `page`, `per_page`, `state`, `register_id`, `q` (çek nömrəsi üzrə axtarış). Filterlər: `filter[occurred_at][from]`, `filter[occurred_at][to]`, `filter[customer_id]`, `filter[state]`, `filter[register_id]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[occurred_at][from]": "2026-12-01",
    "filter[occurred_at][to]": "2026-12-20",
    "state": "posted",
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
      "receipt_number": "K1-000125",
      "occurred_at": "2026-12-20T14:32:10+04:00",
      "business_date": "2026-12-20T00:00:00+04:00",
      "state": "posted",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "register_id": "22222222-2222-4222-8222-222222222222",
      "register_name": "Kassa 1",
      "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "pos_shift_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "customer_id": null,
      "stock_id": "55555555-5555-4555-8555-555555555555",
      "stock_name": "Mağaza anbarı",
      "currency_id": "66666666-6666-4666-8666-666666666666",
      "currency_name": "Azərbaycan manatı",
      "price_type_id": null,
      "total_quantity": "3.00000000",
      "amount_untaxed": "25.4237",
      "amount_tax": "4.5763",
      "amount_total": "30.0000",
      "owner_id": "77777777-7777-4777-8777-777777777777",
      "owner_name": "Aysel Məmmədova"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/pos-sales?page=1",
    "last": "https://<api-host>/api/v1/pos-sales?page=1",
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
      "total_quantity": "3.00000000",
      "amount_untaxed": "25.4237",
      "amount_tax": "4.5763",
      "amount_total": "30.0000"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.

### POS satışını oxu

**Endpoint** · `GET /api/v1/pos-sales/{id}`

Bir satışı sətirləri və ödənişləri ilə qaytarır.

**İcazə** · `pos_sales.read`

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
    "receipt_number": "K1-000125",
    "occurred_at": "2026-12-20T14:32:10+04:00",
    "business_date": "2026-12-20",
    "state": "posted",
    "customer_id": null,
    "customer_name": null,
    "stock_id": "55555555-5555-4555-8555-555555555555",
    "stock_name": "Mağaza anbarı",
    "currency_id": "66666666-6666-4666-8666-666666666666",
    "currency_name": "Azərbaycan manatı",
    "currency_code": "AZN",
    "price_type_id": null,
    "price_type_name": null,
    "total_quantity": "3.00000000",
    "amount_untaxed": "25.4237",
    "amount_tax": "4.5763",
    "amount_total": "30.0000",
    "items": [
      {
        "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
        "tracking": "quantity",
        "product_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
        "product_name": "Su 0.5 l",
        "unit_id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
        "unit_name": "ədəd",
        "price_type_id": null,
        "price_type_name": null,
        "tax_id": "12121212-1212-4212-8212-121212121212",
        "tax_name": "ƏDV 18%",
        "quantity": "3.00000000",
        "price": "10.0000",
        "net_amount": "25.4237",
        "tax_amount": "4.5763",
        "gross_amount": "30.0000"
      }
    ],
    "payments": [
      {
        "id": "13131313-1313-4313-8313-131313131313",
        "payment_type_id": "14141414-1414-4414-8414-141414141414",
        "payment_type_name": "Nağd",
        "kind": "cash",
        "amount": "30.0000",
        "external_reference": null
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — satış tapılmır və ya token-in filialına aid deyil.
