---
title: İstehsal prosesləri
---

# İstehsal prosesləri

İstehsal prosesi aktiv tərkib və marşrut əsasında yaradılan icra sənədidir: hər mərhələdə hazır olan miqdar qeyd olunur, son mərhələdə məhsul hissə-hissə anbara qəbul edilir. Proses mövcud istehsal sifarişinə bağlana bilər.

:::info Kontekst
Integration token · filial konteksti · istehsal mərhələləri funksiyası aktiv olmalıdır · `manufacturing_orders`, `manufacturing_boms`, `manufacturing_outputs`, `manufacturing_material_consumptions`, `purchase_orders`
:::

Proses vəziyyətləri istehsal sifarişi ilə eynidir (`draft`, `confirmed`, `in_progress`, `completed`, `closed`, `cancelled`). İlk mərhələ qeydi `draft` prosesi avtomatik təsdiqləyir və mərhələni başladır. Prosesdə `close`, `declare`, `produce`, `transfer` əmrləri işləmir: bağlamaq üçün `finish-process` istifadə edin. Ləğv (`cancel`), keyfiyyət yoxlaması (`inspect`, `reinspect`), xərc (`cost`; prosesdə `batch_id` və `counter_account_id` opsionaldır), material qaytarma (`return`) və `reopen-fact` əmrləri [istehsal sifarişləri](./production-order.md) səhifəsindəki endpoint-lərlə göndərilir.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Prosesin identifikatoru. |
| `name` | string | Proses nömrəsi. |
| `state` | enum | Prosesin vəziyyəti. |
| `source_order_id` | UUID/null | Bağlı istehsal sifarişi. |
| `bom_id` | UUID | Tərkib. |
| `basis_output_id` | UUID | Plan miqdarının hansı tərkib çıxışı üzrə verildiyini göstərir. |
| `target_quantity` | decimal | Seçilmiş çıxış üzrə planlanan miqdar. |
| `stock_id` | UUID | Materialların çıxdığı anbar. |
| `destination_stock_id` | UUID | Hazır məhsulun qəbul olunduğu anbar; göndərilməsə `stock_id`. |
| `due_date` | date/null | Təhvil tarixi (`planned_end_at`-dan). |
| `is_late` | boolean | Təhvil tarixi keçib və proses hələ bağlanmayıb. |
| `lock_version` | integer | Paralel dəyişikliyə qarşı versiya; icra sorğularında göndərilərsə cari versiya ilə üst-üstə düşməlidir. |

## Endpointlər

### Proseslərin siyahısı

**Endpoint** · `GET /api/v1/manufacturing/processes`

Səhifələnmiş siyahı. Filtrlər: `filter[process_scope]` — `active` (standart, bağlanmamış), `attention` (keyfiyyət yoxlaması gözləyən), `late` (gecikən), `all`; həmçinin `state`, `source_order_id`, `search`, `per_page` (1–100, standart 25).

**İcazə** · `manufacturing_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[process_scope]": "active",
    "per_page": 25
  },
  "body": {}
}
```

**Response JSON · `200`** · Seçilmiş sahələr

```json
{
  "status": "success",
  "message": null,
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "İP-001",
      "state": "in_progress",
      "date": "2026-12-01",
      "source_order_id": null,
      "due_date": "2026-12-10",
      "is_late": false,
      "current_stage": "Yığma",
      "recipe_name": "Qapı",
      "routing_name": "Qapı marşrutu",
      "target_quantity": "17"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/processes?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/processes?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 25,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401`; `403`; `422` — `source_order_id` UUID deyil.

### Tərkibi hesabla

**Endpoint** · `GET /api/v1/manufacturing/processes/preview`

Proses yaratmazdan əvvəl tərkibi seçilmiş miqdar üçün hesablayır və mümkün `basis_outputs` siyahısını qaytarır. `stock_id` verilərsə, materiallara anbar qalığı əlavə olunur.

**İcazə** · `manufacturing_boms.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "bom_id": "22222222-2222-4222-8222-222222222222",
    "basis_output_id": "33333333-3333-4333-8333-333333333333",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "target_quantity": "17"
  },
  "body": {}
}
```

`bom_id` məcburidir; qalanları opsionaldır.

**Response JSON · `200`** · Seçilmiş sahələr

```json
{
  "status": "success",
  "message": null,
  "data": {
    "basis_output_id": "33333333-3333-4333-8333-333333333333",
    "basis_outputs": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "product_name": "Qapı",
        "unit_name": "ədəd",
        "planned_quantity": "17"
      }
    ],
    "routing": {
      "id": "55555555-5555-4555-8555-555555555555",
      "code": "QAPI",
      "name": "Qapı marşrutu",
      "version": 1
    },
    "materials": [],
    "planned_outputs": []
  }
}
```

**Xətalar** · `401`; `403`; `422` — tərkib bu filialda keçərli deyil və ya miqdar səhvdir.

### Proses yarat

**Endpoint** · `POST /api/v1/manufacturing/processes`

`draft` proses yaradır. `Idempotency-Key` UUID olmalıdır: eyni açarla təkrar sorğu yaradılmış prosesi qaytarır, eyni açarla fərqli plan rədd edilir. `source_order_id` göndərilərsə, əlavə olaraq `manufacturing_orders.update` icazəsi tələb olunur.

**İcazə** · `manufacturing_orders.create` + `manufacturing_boms.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "66666666-6666-4666-8666-666666666666"
  },
  "path": {},
  "query": {},
  "body": {
    "bom_id": "22222222-2222-4222-8222-222222222222",
    "basis_output_id": "33333333-3333-4333-8333-333333333333",
    "target_quantity": "17",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "destination_stock_id": null,
    "source_order_id": null,
    "planned_end_at": "2026-12-10"
  }
}
```

`bom_id`, `basis_output_id`, `target_quantity` (>0), `stock_id` məcburidir; `destination_stock_id`, `source_order_id`, `planned_end_at` (`Y-m-d`) opsionaldır.

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "İP-001",
    "state": "draft",
    "source_order_id": null
  }
}
```

**Xətalar** · `401`; `403`; `422` — yoxlama xətası, açar UUID deyil və ya başqa proses üçün istifadə olunub, bağlı sifarişdə yeni proses başlana bilməz.

### Prosesi oxu

**Endpoint** · `GET /api/v1/manufacturing/processes/{order}`

Prosesi mərhələlər, materiallar, məhsullar, qəbullar və keyfiyyət yoxlamaları ilə qaytarır. Material qalıqları `stocks.read`, alış sifarişləri `purchase_orders.read` icazəsi olduqda əlavə olunur.

**İcazə** · `manufacturing_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`** · Seçilmiş sahələr

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "name": "İP-001",
    "state": "in_progress",
    "source_order_id": null,
    "bom_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "44444444-4444-4444-8444-444444444444",
    "destination_stock_id": "44444444-4444-4444-8444-444444444444",
    "lock_version": 3,
    "due_date": "2026-12-10",
    "is_late": false,
    "can_cancel": true,
    "target_quantity": "17",
    "recipe_name": "Qapı",
    "routing_name": "Qapı marşrutu",
    "operations": [],
    "materials": [
      {
        "id": "77777777-7777-4777-8777-777777777777",
        "operation_id": "88888888-8888-4888-8888-888888888888",
        "product_id": "99999999-9999-4999-8999-999999999999",
        "name": "Taxta lövhə",
        "planned_quantity": "34.00000000",
        "consumed_quantity": "20.00000000",
        "fixed": false
      }
    ],
    "products": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "product_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "name": "Qapı",
        "planned_quantity": "17.00000000",
        "received": "10"
      }
    ],
    "receipts": [
      {
        "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "quantity": "10.00000000",
        "product_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "batch_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
        "posting_state": "posted",
        "effective_at": "2026-12-03T15:00:00+04:00",
        "stock_document_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee"
      }
    ],
    "inspections": [],
    "batches": [
      {
        "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
        "name": "1",
        "state": "posted"
      }
    ],
    "purchase_orders": []
  }
}
```

**Xətalar** · `401`; `403`; `404` — proses tapılmır və ya bu ID istehsal sifarişinə aiddir.

### Təhvil tarixini dəyiş

**Endpoint** · `PATCH /api/v1/manufacturing/processes/{order}/delivery-date`

Prosesin təhvil tarixini dəyişir və ya `null` ilə təmizləyir. Bağlanmış prosesdə dəyişmir.

**İcazə** · `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "planned_end_at": "2026-12-12",
    "lock_version": 3
  }
}
```

`planned_end_at` (`Y-m-d` və ya `null`) və `lock_version` məcburidir.

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "lock_version": 4
  }
}
```

**Xətalar** · `401`; `403`; `404`; `409` — `lock_version` köhnədir; `422` — proses bağlanıb.

### Çatışmayan material üçün alış sifarişi yarat

**Endpoint** · `POST /api/v1/manufacturing/processes/{order}/purchase-order`

Prosesin çatışmayan və hələ sifariş olunmamış materialları üçün göstərilən təchizatçıya qaralama alış sifarişi yaradır.

**İcazə** · `purchase_orders.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "supplier_id": "ffffffff-ffff-4fff-8fff-ffffffffffff"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "12121212-1212-4121-8121-121212121212",
    "name": "AS-0001"
  }
}
```

**Xətalar** · `401`; `403`; `404`; `422` — proses tamamlanıb/bağlanıb və ya çatışmayan material yoxdur.

### Mərhələ miqdarını qeyd et

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/record-stage`

Mərhələdə hazır olan miqdarı və sərf olunan materialları qeyd edir. Son mərhələdə məhsul avtomatik anbara qəbul olunur. Xəta olarsa heç bir dəyişiklik saxlanmır.

**İcazə** · `manufacturing_orders.update`; material sərfi varsa + `manufacturing_material_consumptions.create`; son mərhələdə + `manufacturing_outputs.update`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "operation_id": "88888888-8888-4888-8888-888888888888",
    "quantity": "10",
    "materials": [
      {
        "material_id": "77777777-7777-4777-8777-777777777777",
        "quantity": "20",
        "lot_id": null
      }
    ],
    "output_lots": [],
    "note": null,
    "lock_version": 3
  }
}
```

`operation_id`, `quantity` (>0) məcburidir. `materials[]`: `material_id` (həmin mərhələyə aid, təkrarsız), `quantity` (≥0) məcburi, `lot_id` opsional. `output_lots[]`: `planned_output_id`, `lot_id` — izlənən məhsul üçün lot.

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "state": "in_progress",
    "lock_version": 4
  }
}
```

**Xətalar** · `401`; `403`; `404`; `422` — proses deyil, mərhələdə keyfiyyət yoxlaması gözlənilir, material mərhələyə aid deyil, qalıq çatmır və ya `lock_version` köhnədir.

### Qəbul miqdarını düzəlt

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/correct-receipt`

Anbara qəbul olunmuş miqdarı düzəldir. Bağlı prosesdə də işləyir. Yeni miqdar son mərhələdə hazır olan miqdardan çox ola bilməz.

**İcazə** · `manufacturing_outputs.update` + `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "receipt_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "quantity": "9",
    "note": null,
    "lock_version": 4
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "state": "in_progress",
    "lock_version": 5
  }
}
```

**Xətalar** · `401`; `403`; `404`; `422` — miqdar hazır miqdardan çoxdur və ya qəbul asılı sənədə görə dəyişdirilə bilmir.

### Prosesi bağla

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/finish-process`

`in_progress` və ya `completed` prosesi bağlayır (`closed`). Plan tam yerinə yetirilməyibsə `reason` (`reduction` — plan azaldılır, `scrap` — qalan hissə itki kimi yazılır) və `note` məcburidir. Açıq mərhələlər icrada olmalıdır; onlar avtomatik tamamlanır.

**İcazə** · `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "reason": "reduction",
    "note": "Qalan miqdar plandan çıxarıldı.",
    "lock_version": 5
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "state": "closed",
    "lock_version": 6
  }
}
```

**Xətalar** · `401`; `403`; `404`; `422` — proses uyğun vəziyyətdə deyil, səbəb/izah yoxdur və ya açıq mərhələ başlanmayıb.
