---
sidebar_position: 4
title: Stok tamamlanması
---

# Stok tamamlanması

Stok tamamlanması aktiv sifariş qaydalarına görə hansı məhsuldan nə qədər alınmalı olduğunu hesablayır və hazır təkliflərdən qaralama alış sifarişləri yaradır.

:::info Kontekst
Integration token · `stock_reports.read` və `purchase_orders.create` (hər iki endpoint üçün)
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `status` | string | `ready` — alış lazımdır; `covered` — qalıq kifayətdir; `blocked` — məlumat çatışmır. |
| `reason_codes` | array | `blocked` səbəbləri: `missing_minimum`, `invalid_target`, `missing_supplier`, `missing_price`, `invalid_uom`. |
| `projected_available_quantity` | number | Mövcud − rezerv + yolda olan alış miqdarı. |
| `suggested_inventory_quantity` | number | Hədəfə çatmaq üçün lazım olan miqdar, məhsulun əsas vahidində. |
| `purchase_quantity` | number | Alış vahidində, minimum sifariş və sifariş mislinə görə yuvarlaqlaşdırılmış miqdar. |
| `estimated_arrival_date` | date/null | Bu gün + təchizatçının çatdırılma müddəti. |
| `preview_hash` | string | Təklif siyahısının imzası. Sifariş yaradanda `expected_preview_hash` kimi göndərilə bilər. |

## Endpointlər

### Təklifləri hesabla

**Endpoint** · `POST /api/v1/stock-replenishments/preview`

Aktiv qaydalar üzrə təklifləri hesablayır, heç nə yaratmır. Bütün filtrlər isteğe bağlıdır.

**İcazə** · `stock_reports.read` və `purchase_orders.create`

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
    "stock_ids": [
      "33333333-3333-4333-8333-333333333333"
    ],
    "product_ids": [
      "66666666-6666-4666-8666-666666666666"
    ],
    "rule_ids": [
      "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "preview_hash": "0000000000000000000000000000000000000000000000000000000000000000",
    "summary": {
      "total": 1,
      "ready": 1,
      "covered": 0,
      "blocked": 0,
      "suggested_quantity": 85
    },
    "proposals": [
      {
        "rule_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
        "branch_id": "11111111-1111-4111-8111-111111111111",
        "stock_id": "33333333-3333-4333-8333-333333333333",
        "stock_name": "Əsas anbar",
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Nümunə məhsul",
        "supplier_id": "55555555-5555-4555-8555-555555555555",
        "supplier_name": "Nümunə MMC",
        "currency_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
        "currency_code": "AZN",
        "purchase_unit_id": "77777777-7777-4777-8777-777777777777",
        "purchase_unit_name": "ədəd",
        "unit_price": "2.500000",
        "on_hand_quantity": 15,
        "reserved_quantity": 0,
        "available_quantity": 15,
        "incoming_quantity": 0,
        "projected_available_quantity": 15,
        "minimum_quantity": "20.00000000",
        "target_quantity": "100.00000000",
        "suggested_inventory_quantity": 85,
        "purchase_quantity": 85,
        "estimated_arrival_date": "2026-12-24",
        "status": "ready",
        "reason_codes": []
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir.

### Alış sifarişləri yarat

**Endpoint** · `POST /api/v1/stock-replenishments/purchase-orders`

Seçilmiş qaydaların `ready` təkliflərindən təchizatçı, anbar və valyuta üzrə qruplaşdırılmış qaralama alış sifarişləri yaradır. Eyni `idempotency_key` təkrar göndərilsə əvvəlki nəticə qayıdır. `ready` olmayan təkliflər `skipped`-də gəlir.

**İcazə** · `stock_reports.read` və `purchase_orders.create`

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
    "rule_ids": [
      "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
    ],
    "idempotency_key": "replenish-2026-12-21-01",
    "expected_preview_hash": "0000000000000000000000000000000000000000000000000000000000000000"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "run_id": "12121212-1212-4121-8121-121212121212",
    "orders": [
      {
        "id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
        "name": "PO/2026/0001",
        "supplier_id": "55555555-5555-4555-8555-555555555555",
        "supplier_name": "Nümunə MMC",
        "stock_id": "33333333-3333-4333-8333-333333333333",
        "stock_name": "Əsas anbar",
        "items_count": 1,
        "state": "draft"
      }
    ],
    "skipped": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `409` — `idempotency_key` başqa sorğuya aiddir (`STOCK_REPLENISHMENT_IDEMPOTENCY_CONFLICT`) və ya təkliflər dəyişib (`STOCK_REPLENISHMENT_PREVIEW_CHANGED`); `422` — məlumat yoxlamadan keçmir.
