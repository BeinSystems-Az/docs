---
sidebar_position: 3
title: İstehsal sifarişləri
---

# İstehsal sifarişləri

İstehsal sifarişi tərkib (BOM) əsasında material, çıxış və mərhələ planını saxlayır; icra əmrləri ilə material sərfi, faktiki çıxış, qəbul və maya xərcləri qeyd olunur. Sorğular cari filial kontekstində işləyir.

:::info Kontekst
Integration token · filial konteksti · `manufacturing_orders`, `manufacturing_cancellations`, `manufacturing_material_consumptions`, `manufacturing_outputs`, `manufacturing_cost_entries`, `manufacturing_quality_inspections`
:::

| State | Mənası | Keçid |
| --- | --- | --- |
| `draft` | Qaralama | Plan redaktə edilə və sifariş silinə bilər. `confirm` → `confirmed`. |
| `confirmed` | Təsdiqlənib | Materiallar rezerv olunur. `start` → `in_progress`. |
| `in_progress` | İcradadır | İcra əmrləri qəbul olunur. `complete` → `completed`. |
| `completed` | Tamamlanıb | Məcburi mərhələlər və faktiki çıxış qeyd olunub. `close` → `closed`. |
| `closed` | Bağlı | Yeni icra qəbul olunmur; `reopen` ilə qaralamaya qaytarıla bilər. |
| `cancelled` | Ləğv edilib | `draft`, `confirmed`, `in_progress`, `completed` vəziyyətindən `cancel` ilə. |

`reopen` sifarişi `confirmed`, `in_progress`, `completed` və ya `closed` vəziyyətindən `draft`-a qaytarır. Bağlı icra faktı olan sifariş əvvəlcə həmin faktlar açılmadan ləğv edilə və ya qaralamaya qaytarıla bilməz.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Sifarişin identifikatoru. |
| `name` | string | Sifariş adı/nömrəsi, maks. 100 simvol. |
| `state` | enum | Yuxarıdakı vəziyyətlərdən biri. |
| `branch_id` | UUID | Filial; cari filial kontekstindən təyin olunur. |
| `bom_id` | UUID/null | Tərkib. Verilərsə, materiallar, çıxışlar və mərhələlər ondan götürülür; tərkib aktiv və həmin filiala aid olmalıdır. |
| `stock_id` | UUID | Materialların çıxdığı anbar. |
| `destination_stock_id` | UUID | Hazır məhsulun qəbul olunduğu anbar; göndərilməsə `stock_id` götürülür. |
| `date` | date | Sənəd tarixi; göndərilməsə bugünkü tarix. |
| `planned_quantity` | decimal | Tərkibin neçə dəfə istehsal olunacağını göstərən əmsal; göndərilməsə `1`. |
| `planned_start_at`, `planned_end_at` | datetime/null | Planlanan başlama və bitmə vaxtı. |
| `actual_start_at`, `actual_end_at` | datetime/null | Faktiki başlama/bitmə; sistem təyin edir. |
| `actual_material_cost` | decimal | Faktiki material maya dəyəri; yalnız oxunur. |
| `materials[]` | array | Material sətirləri: `product_id`, `unit_id`, `planned_quantity`, `consumed_quantity`, `actual_cost`, `product_name`, `unit_name`. |
| `planned_outputs[]` | array | Planlanan çıxışlar: `product_id`, `unit_id`, `planned_quantity`, `cost_share_percent`, `output_role` (`product`, `byproduct`, `reusable`). |
| `operations[]` | array | Mərhələlər: `code`, `name`, `state`, `work_center_id`, `predecessor_codes`, `planned_minutes`, `quality_check_required`. |
| `batches[]` | array | İcra partiyaları (`id`, `name`, `state`); yaradılanda birinci partiya avtomatik açılır. |
| `progress` | object | İcra gedişi: `materials`, `outputs`, `operations`, `blockers`, `current_stage`. |
| `cost_summary` | object | `material`, `labor_and_expenses`, `received`, `loss`, `valuation_variance`, `wip`. |
| `lock_version` | integer | Paralel dəyişikliyə qarşı versiya; yazma sorğusunda göndərilərsə cari versiya ilə üst-üstə düşməlidir. |
| `note` | string/null | Qeyd. |
| `is_archived` | boolean | Sifariş arxivdədirsə `true`. |
| `user_id` | UUID | Sənədi yaradan istifadəçi; yalnız oxunur. |
| `owner_id` | UUID/null | Cavabdeh əməkdaşın Employee ID-si. |

## Endpointlər

Sifariş cavabı (`present`) bütün yazma və oxuma endpoint-lərində eyni formadadır; aşağıda bir dəfə tam göstərilir.

### Sifarişlərin siyahısı

**Endpoint** · `GET /api/v1/manufacturing/orders`

Səhifələnmiş siyahı qaytarır. Filtrlər: `search` (ad üzrə), `state`, `archive_view` (`current`, `archived`, `all`; standart `current`), `per_page` (1–100, standart 25).

**İcazə** · `manufacturing_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "in_progress",
    "search": "İS-",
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
      "id": "11111111-1111-4111-8111-111111111111",
      "name": "İS-0001",
      "state": "in_progress",
      "bom_id": "22222222-2222-4222-8222-222222222222",
      "stock_id": "33333333-3333-4333-8333-333333333333",
      "destination_stock_id": "33333333-3333-4333-8333-333333333333",
      "date": "2026-12-01",
      "planned_quantity": "10.00000000",
      "planned_end_at": "2026-12-05T18:00:00+04:00",
      "lock_version": 3
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/orders?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/orders?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 25,
    "to": 1,
    "total": 1,
    "totals": {
      "planned_quantity": "10.00000000"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### Sifarişi oxu

**Endpoint** · `GET /api/v1/manufacturing/orders/{order}`

Sifarişi plan sətirləri, partiyalar, icra faktları, gediş və maya xülasəsi ilə qaytarır.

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
    "name": "İS-0001",
    "state": "confirmed",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "bom_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "destination_stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-01",
    "planned_quantity": "10.00000000",
    "planned_start_at": "2026-12-02T09:00:00+04:00",
    "planned_end_at": "2026-12-05T18:00:00+04:00",
    "actual_start_at": null,
    "actual_end_at": null,
    "actual_material_cost": "0.0000",
    "lock_version": 2,
    "note": null,
    "materials": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Taxta lövhə",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "planned_quantity": "20.00000000",
        "consumed_quantity": "0.00000000",
        "actual_cost": "0.0000",
        "operation_id": null
      }
    ],
    "planned_outputs": [
      {
        "id": "88888888-8888-4888-8888-888888888888",
        "product_id": "99999999-9999-4999-8999-999999999999",
        "product_name": "Qapı",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "unit_name": "ədəd",
        "planned_quantity": "10.00000000",
        "cost_share_percent": "100.0000",
        "output_role": "product"
      }
    ],
    "operations": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "code": "CUT",
        "name": "Kəsmə",
        "state": "waiting",
        "work_center_id": null,
        "predecessor_codes": "",
        "planned_minutes": "60.00"
      }
    ],
    "batches": [
      {
        "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "name": "1",
        "state": "open"
      }
    ],
    "parameters": [],
    "cost_summary": {
      "material": "0.0000",
      "labor_and_expenses": "0.0000",
      "received": "0.0000",
      "loss": "0.0000",
      "valuation_variance": "0.0000",
      "wip": "0.0000"
    },
    "is_archived": false,
    "user_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "owner_id": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — sifariş tapılmır.

### Sifariş yarat

**Endpoint** · `POST /api/v1/manufacturing/orders`

`draft` vəziyyətində sifariş yaradır. `materials`, `planned_outputs`, `operations` göndərilməsə, `bom_id` tərkibindən `planned_quantity` əmsalı ilə hesablanır.

**İcazə** · `manufacturing_orders.create`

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
    "name": "İS-0001",
    "bom_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "destination_stock_id": "33333333-3333-4333-8333-333333333333",
    "date": "2026-12-01",
    "planned_quantity": "10",
    "planned_start_at": "2026-12-02T09:00:00+04:00",
    "planned_end_at": "2026-12-05T18:00:00+04:00",
    "note": null
  }
}
```

Body sahələri: `name` (məcburi, string ≤100), `stock_id` (məcburi, UUID), `bom_id`, `destination_stock_id`, `date`, `planned_quantity` (>0), `planned_start_at`, `planned_end_at`, `note`, `parameters` — opsional. Tərkibsiz və ya fərdi plan üçün:

- `materials[]` / `planned_outputs[]`: `product_id`, `unit_id`, `planned_quantity` məcburi; `operation_code`, `quantity_formula`, `quality_plan_id`, `cost_share_percent` (0–100), `output_role`, `required` opsional.
- `operations[]`: `name` məcburi; `code`, `work_center_id`, `predecessor_codes`, `planned_minutes`, `quality_check_required`, `quality_plan_id`, `instructions` opsional.

Rəqəmlər ən çox 12 tam və 8 kəsr rəqəmli ola bilər.

**Response JSON · `201`** — sifariş cavabı ("Sifarişi oxu" ilə eyni forma), `state: "draft"`.

**Xətalar** · `401`; `403`; `422` — yoxlama xətası, tərkib aktiv deyil və ya başqa filiala aiddir.

### Sifarişi yenilə

**Endpoint** · `PATCH|PUT /api/v1/manufacturing/orders/{order}`

Yalnız `draft` sifarişin planını dəyişir. Sahələr yaratma ilə eynidir, hamısı opsionaldır. Göndərilən `materials`, `planned_outputs`, `operations` siyahıları mövcud sətirləri əvəz edir; sətri saxlamaq üçün onun `id`-sini göndərin.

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
    "planned_quantity": "12",
    "planned_end_at": "2026-12-06T18:00:00+04:00",
    "lock_version": 1
  }
}
```

**Response JSON · `200`** — yenilənmiş sifariş cavabı.

**Xətalar** · `401`; `403`; `404`; `422` — sifariş `draft` deyil, `lock_version` köhnədir və ya çıxış anbarı dəyişdirilir.

### Sifarişi sil

**Endpoint** · `DELETE /api/v1/manufacturing/orders/{order}`

Yalnız icra faktı olmayan `draft` sifariş silinir.

**İcazə** · `manufacturing_orders.delete`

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

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": null
}
```

**Xətalar** · `401`; `403`; `404`; `422` — sifariş `draft` deyil və ya bağlı icra sənədləri var.

### Arxivə göndər / arxivdən çıxar

**Endpoint** · `PATCH /api/v1/manufacturing-orders/{record}/archive`

`archived: true` sifarişi arxivə göndərir, `false` geri qaytarır. Arxivdəki sifarişlər siyahıda yalnız `archive_view=archived|all` ilə görünür.

**İcazə** · `manufacturing_orders.update`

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

**Xətalar** · `401`; `403`; `404`; `422` — `archived` boolean deyil.

### Vəziyyət keçidləri

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/{confirm|start|complete|close|cancel|reopen}`

Sifarişi növbəti vəziyyətə keçirir (cədvələ bax). `Idempotency-Key` məcburidir (≤120 simvol); eyni açarla təkrar sorğu eyni nəticəni qaytarır, eyni açarla fərqli məlumat rədd olunur. `close` zamanı plan–fakt fərqi varsa `note` məcburidir.

**İcazə** · `cancel` üçün `manufacturing_cancellations.update`; digərləri üçün `manufacturing_orders.update`.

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
    "lock_version": 2,
    "note": "Plan–fakt fərqi: 1 ədəd brak."
  }
}
```

**Response JSON · `200`** — yeni vəziyyətli sifariş cavabı.

**Xətalar** · `401`; `403`; `404`; `422` — vəziyyət keçidə uyğun deyil, açar yoxdur, `lock_version` köhnədir, məcburi mərhələ tamamlanmayıb, faktiki çıxış yoxdur, gözləyən keyfiyyət yoxlaması və ya bağlı açıq proses var.

### Mərhələni başlat / dayandır / tamamla

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/operations/{operation}/{start|pause|complete}`

Sifarişin mərhələsinin vəziyyətini dəyişir. `Idempotency-Key` məcburidir.

**İcazə** · `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "order": "11111111-1111-4111-8111-111111111111",
    "operation": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "produced_quantity": "10",
    "scrap_quantity": "0",
    "quality_result": "passed",
    "quality_note": null,
    "note": null
  }
}
```

Bütün body sahələri opsionaldır; `quality_result` — `passed` və ya `failed`.

**Response JSON · `200`** — sifariş cavabı.

**Xətalar** · `401`; `403`; `404` — mərhələ bu sifarişə aid deyil; `422` — sifariş və ya mərhələ uyğun vəziyyətdə deyil.

### Material sərf et

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/consume`

Açıq partiyaya material sərfi qeyd edir; materialı anbardan çıxarır.

**İcazə** · `manufacturing_material_consumptions.create`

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
    "batch_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "material_id": "55555555-5555-4555-8555-555555555555",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "lot_id": null,
    "quantity": "20",
    "effective_at": "2026-12-02T10:00:00+04:00",
    "note": null,
    "lock_version": 2
  }
}
```

`batch_id`, `material_id` (sifarişin material sətri), `stock_id`, `quantity` (>0) məcburidir; `lot_id`, `effective_at`, `note`, `fact_id`, `lock_version` opsionaldır.

**Response JSON · `200`** — sifariş cavabı.

**Xətalar** · `401`; `403`; `404`; `422` — sifariş icra vəziyyətində deyil, partiya açıq deyil və ya anbarda kifayət qədər qalıq yoxdur.

### Digər icra əmrləri

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/{command}`

Hamısında `Idempotency-Key` məcburidir; body-də əlavə olaraq `note` (≤5000), `lock_version` və düzəliş üçün `fact_id` (əvəz olunan faktın ID-si) göndərilə bilər. Cavab sifariş cavabıdır. Bağlı və ya ləğv edilmiş sifarişdə yalnız `reopen`, `reopen-batch`, `reopen-fact`, `unlink-supply`, `correct-receipt` qəbul olunur.

| `command` | İcazə | Body (məcburi **qalın**) | Nə edir |
| --- | --- | --- | --- |
| `batch` | `manufacturing_orders.update` | `name` | Yeni icra partiyası açır. |
| `return` | `manufacturing_material_consumptions.update` | **`consumption_id`**, **`quantity`** | Sərf olunmuş materialın bir hissəsini anbara qaytarır. |
| `cost` | `manufacturing_cost_entries.update` | **`batch_id`**, **`kind`** (`labor`, `expense`), **`basis`** (`fixed`, `hour`, `piece`), **`quantity`**, **`rate`**, **`counter_account_id`**, `operation_id`, `employee_id`, `planned_output_id`, `source_reference` | Əmək və ya əlavə xərc qeyd edir. |
| `declare` | `manufacturing_outputs.update` | **`batch_id`**, **`planned_output_id`**, **`stock_id`**, **`quantity`**, `lot_id`, `scrap_quantity`, `cost_share_percent` | Faktiki çıxışı qeyd edir. |
| `inspect` | `manufacturing_quality_inspections.update` | **`inspection_id`**, **`accepted_quantity`**, **`results`** (array) | Keyfiyyət yoxlamasının nəticəsini yazır. |
| `reinspect` | `manufacturing_quality_inspections.update` | **`inspection_id`** | Yoxlamanı təkrarlayır. |
| `receive` | `manufacturing_outputs.update` | **`batch_id`**, `loss_cost` | Partiyanı bağlayır və qəbul olunmuş çıxışı anbara mədaxil edir. |
| `reopen-batch` | `manufacturing_orders.update` | **`batch_id`** | Bağlı partiyanı yenidən açır. |
| `operation` | `manufacturing_orders.update` | **`operation_id`**, **`action`** (`start`, `pause`, `complete`, `progress`), `quantity`, `quality_result`, `quality_note` | Mərhələ əməliyyatı (yuxarıdakı endpoint-in ümumi forması). |
| `transfer` | `manufacturing_orders.update` | **`from_operation_id`**, **`to_operation_id`**, **`quantity`** | Hazır miqdarı növbəti mərhələyə ötürür. |
| `supply` | `manufacturing_orders.update` | **`material_id`**, **`supply_order_id`**, **`planned_output_id`**, **`quantity`** | Materialı başqa istehsal sifarişinin çıxışı ilə təmin edir. |
| `unlink-supply` | `manufacturing_orders.update` | **`supply_id`** | Təminat bağlantısını ayırır. |
| `child` | `manufacturing_orders.create` | **`material_id`**, **`quantity`**, **`order.bom_id`**, **`order.name`**, `order.planned_quantity` | Material üçün alt istehsal sifarişi yaradır və bağlayır. |
| `revise-material` | `manufacturing_orders.update` | **`material_id`**, **`quantity`**, `product_id`, `unit_id` | İcra zamanı material sətrini dəyişir. |
| `reopen-fact` | `manufacturing_orders.update` + növə görə `manufacturing_material_consumptions`, `manufacturing_cost_entries` və ya `manufacturing_outputs` `.update` | **`kind`** (`consumption`, `cost`, `declaration`), **`fact_id`** | Qeyd olunmuş faktı düzəliş üçün açır. |

**Request JSON** · `declare` nümunəsi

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
    "batch_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "planned_output_id": "88888888-8888-4888-8888-888888888888",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "quantity": "10",
    "scrap_quantity": "0",
    "lock_version": 3
  }
}
```

**Response JSON · `200`** — sifariş cavabı.

**Xətalar** · `401`; `403` — əsas və ya əlavə icazə yoxdur; `404`; `422` — yoxlama xətası, açar yoxdur, `lock_version` köhnədir və ya sifariş əmrə uyğun vəziyyətdə deyil.
