---
sidebar_position: 2
title: Material spesifikasiyaları (BOM)
---

# Material spesifikasiyaları (BOM)

BOM bir məhsulun istehsalı üçün hansı materialların (komponentlərin) hansı miqdarda sərf olunduğunu və nəticədə hansı məhsulların (çıxışların) alındığını təsvir edir. İstehsal sifarişləri bu tərkibdən planlanır.

:::info Kontekst
Integration token · `manufacturing_boms.read/create/update/delete`
:::

Yaradılan və yenilənən BOM avtomatik `active` vəziyyətinə keçir. `state` dəyərləri: `draft`, `active`, `archived`.

Marşrut (`routing_id`) seçmək üçün Ayarlar → İstehsalat bölməsində mərhələlər (`stages`) imkanı aktiv olmalıdır, əks halda `422` qaytarılır.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | BOM-un identifikatorudur. |
| `branch_id` | UUID | BOM-un aid olduğu filialdır. Yazmada göndərilməsə istifadəçinin əsas filialı götürülür. |
| `routing_id` | UUID/null | BOM-un bağlı olduğu istehsal marşrutudur. |
| `code` | string | BOM-un qısa kodudur (maks. 64). Yaradarkən məcburidir. |
| `name` | string | BOM-un adıdır. Yaradarkən məcburidir. |
| `version` | integer | BOM-un versiya nömrəsidir. |
| `state` | enum | `draft`, `active`, `archived`. Saxlanılanda `active` olur. |
| `effective_from` | datetime/null | BOM-un qüvvəyə mindiyi tarixdir. |
| `effective_to` | datetime/null | BOM-un qüvvədən düşdüyü tarixdir; `effective_from`-dan əvvəl ola bilməz. |
| `lock_version` | integer | Paralel dəyişikliyə qarşı yoxlama nömrəsidir. Yeniləmədə köhnə dəyər göndərilsə `409` qaytarılır. Hər saxlanmada artır. |
| `parameters` | array/null | Miqdar formullarında istifadə olunan ədədi parametrlərdir: `[{ "name": "width", "value": "2.5" }]`. Ad hərf və ya `_` ilə başlamalıdır. |
| `components` | array | Sərf olunan materiallardır. Ən azı bir sətir tələb olunur. Göndərildikdə köhnə siyahını tam əvəz edir. |
| `components[].product_id` | UUID | Material məhsuludur. Məcburidir. |
| `components[].unit_id` | UUID | Ölçü vahididir. Məcburidir. |
| `components[].quantity` | number | Miqdardır, `0`-dan böyük olmalıdır. Məcburidir. |
| `components[].quantity_formula` | string/null | Miqdarı `parameters` əsasında hesablayan formuladır (maks. 500). |
| `components[].quantity_basis` | enum | `batch` — miqdar sifariş həcminə görə vurulur; `fixed` — sabit qalır. Default `batch`. |
| `components[].routing_operation_id` | UUID/null | Materialın sərf olunduğu marşrut mərhələsidir. Yalnız BOM-un marşrutundakı mərhələ ola bilər; marşrut yoxdursa göndərilməməlidir. |
| `components[].sequence` | integer | Sıra nömrəsidir. Göndərilməsə 10, 20, 30... verilir. |
| `components[].required` | boolean | Materialın məcburi olub-olmadığını göstərir. |
| `components[].supply_mode` | enum | `stock` — anbardan götürülür; `shortage` — çatışmayan hissə alt istehsalla təmin olunur; `always` — həmişə alt istehsalla təmin olunur. Default `stock`. |
| `components[].supply_bom_id` | UUID/null | `shortage`/`always` üçün alt istehsal BOM-udur. Eyni filialda olmalı və bu məhsulu eyni vahiddə çıxarmalıdır. |
| `components[].alternative_ids` | UUID[] | Əvəzedici məhsulların ID-ləridir. |
| `components[].quality_plan_id` | UUID/null | Keyfiyyət yoxlaması planıdır. |
| `components[].product_name` | string | Məhsulun adıdır (yalnız response). |
| `outputs` | array | İstehsalın nəticəsində alınan məhsullardır. Ən azı bir sətir tələb olunur. Göndərildikdə köhnə siyahını tam əvəz edir. |
| `outputs[].product_id` | UUID | Çıxış məhsuludur. Məcburidir. Komponentlər arasında ola bilməz. |
| `outputs[].unit_id` | UUID | Ölçü vahididir. Məcburidir. |
| `outputs[].quantity` | number | Miqdardır, `0`-dan böyük olmalıdır. Məcburidir. |
| `outputs[].cost_share_percent` | number | Mayanın bu çıxışa düşən payıdır (0–100). Bütün çıxışların cəmi `100` olmalıdır. Məcburidir. |
| `outputs[].output_role` | enum | `product` (əsas məhsul), `byproduct` (yan məhsul), `reusable` (təkrar istifadə olunan). |
| `outputs[].quantity_formula`, `outputs[].quantity_basis`, `outputs[].routing_operation_id`, `outputs[].quality_plan_id` | — | Komponentlərdəki eyni adlı sahələr kimidir. |

## Endpointlər

### BOM siyahısını al

**Endpoint** · `GET /api/v1/manufacturing/boms`

BOM-ları yaradılma tarixinə görə (yenidən köhnəyə) səhifələnmiş qaytarır. Siyahı sətirlərində komponent və çıxışlar olmur; `branch_name` və `routing_name` əlavə olunur.

**İcazə** · `manufacturing_boms.read`

Filtrlər: `q` (ad və ya kod üzrə axtarış), `filter[state]`, `filter[branch_id]`, `filter[process_ready]=true` (yalnız aktiv və mərhələsi olan marşruta bağlı BOM-lar), `per_page` (1–100, default 25), `page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "TORT",
    "filter[state]": "active",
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
      "id": "11111111-1111-4111-8111-111111111111",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəzi filial",
      "routing_id": "33333333-3333-4333-8333-333333333333",
      "routing_name": "Tort istehsalı",
      "code": "BOM-TORT",
      "name": "Şokoladlı tort",
      "version": 1,
      "state": "active",
      "effective_from": "2026-09-22T00:00:00.000000Z",
      "effective_to": null,
      "lock_version": 2,
      "parameters": null,
      "created_at": "2026-09-22T08:00:00.000000Z",
      "updated_at": "2026-09-22T08:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/boms?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/boms?page=1",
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### BOM yarat

**Endpoint** · `POST /api/v1/manufacturing/boms`

Komponentləri və çıxışları ilə birlikdə yeni BOM yaradır və onu `active` edir.

**İcazə** · `manufacturing_boms.create`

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
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "routing_id": "33333333-3333-4333-8333-333333333333",
    "code": "BOM-TORT",
    "name": "Şokoladlı tort",
    "effective_from": "2026-09-22",
    "effective_to": null,
    "parameters": [
      { "name": "weight", "value": "1.5" }
    ],
    "components": [
      {
        "routing_operation_id": "55555555-5555-4555-8555-555555555555",
        "product_id": "66666666-6666-4666-8666-666666666666",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "quantity": 0.4,
        "quantity_formula": "weight * 0.25",
        "quantity_basis": "batch",
        "sequence": 10,
        "required": true,
        "supply_mode": "stock"
      }
    ],
    "outputs": [
      {
        "routing_operation_id": "55555555-5555-4555-8555-555555555555",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "unit_id": "99999999-9999-4999-8999-999999999999",
        "quantity": 1,
        "cost_share_percent": 100,
        "output_role": "product"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "routing_id": "33333333-3333-4333-8333-333333333333",
    "code": "BOM-TORT",
    "name": "Şokoladlı tort",
    "version": 1,
    "state": "active",
    "effective_from": "2026-09-22T00:00:00.000000Z",
    "effective_to": null,
    "lock_version": 2,
    "parameters": [
      { "name": "weight", "value": "1.5" }
    ],
    "components": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "routing_operation_id": "55555555-5555-4555-8555-555555555555",
        "product_id": "66666666-6666-4666-8666-666666666666",
        "product_name": "Un",
        "unit_id": "77777777-7777-4777-8777-777777777777",
        "quantity": "0.40000000",
        "quantity_formula": "weight * 0.25",
        "quantity_basis": "batch",
        "sequence": 10,
        "required": true,
        "supply_mode": "stock",
        "supply_bom_id": null,
        "alternative_ids": [],
        "quality_plan_id": null,
        "product": {
          "id": "66666666-6666-4666-8666-666666666666",
          "name": "Un"
        }
      }
    ],
    "outputs": [
      {
        "id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "routing_operation_id": "55555555-5555-4555-8555-555555555555",
        "product_id": "88888888-8888-4888-8888-888888888888",
        "product_name": "Şokoladlı tort",
        "unit_id": "99999999-9999-4999-8999-999999999999",
        "quantity": "1.00000000",
        "cost_share_percent": "100.0000",
        "output_role": "product",
        "quality_plan_id": null,
        "product": {
          "id": "88888888-8888-4888-8888-888888888888",
          "name": "Şokoladlı tort"
        }
      }
    ],
    "routing": {
      "id": "33333333-3333-4333-8333-333333333333",
      "code": "RT-TORT",
      "name": "Tort istehsalı",
      "state": "active",
      "operations": []
    }
  }
}
```

`product` obyekti məhsulun bütün sahələrini qaytarır; nümunədə qısaldılıb. `routing` obyekti marşrutu mərhələləri ilə birlikdə verir ([İstehsal marşrutları](./routing.md)).

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — yoxlama xətası: komponent və ya çıxış yoxdur (`BOM_COMPONENTS_REQUIRED`, `BOM_OUTPUTS_REQUIRED`), maya payları cəmi 100 deyil (`BOM_OUTPUT_COST_SHARE_INVALID`), məhsul öz tərkibində və ya BOM-lar arasında dövr var (`BOM_CYCLE_DETECTED`), mərhələ marşruta uyğun deyil (`BOM_STAGE_ASSIGNMENT_REQUIRED`, `BOM_STAGE_ASSIGNMENT_INVALID`), alt istehsal BOM-u uyğun deyil (`PRODUCTION_SUPPLY_INVALID`).

### BOM-u oxu

**Endpoint** · `GET /api/v1/manufacturing/boms/{bom}`

BOM-u komponentləri, çıxışları və marşrutu (mərhələlər və iş mərkəzləri ilə) birlikdə qaytarır.

**İcazə** · `manufacturing_boms.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "bom": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — BOM tapılmır.

### BOM-u yenilə

**Endpoint** · `PATCH|PUT /api/v1/manufacturing/boms/{bom}`

Göndərilən sahələri yeniləyir. `components` və ya `outputs` göndərilsə, uyğun siyahı tam əvəz olunur. BOM yenidən `active` olur.

**İcazə** · `manufacturing_boms.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "bom": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "name": "Şokoladlı tort (1.5 kq)",
    "lock_version": 2,
    "outputs": [
      {
        "product_id": "88888888-8888-4888-8888-888888888888",
        "unit_id": "99999999-9999-4999-8999-999999999999",
        "quantity": 1,
        "cost_share_percent": 90,
        "output_role": "product"
      },
      {
        "product_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "unit_id": "99999999-9999-4999-8999-999999999999",
        "quantity": 0.1,
        "cost_share_percent": 10,
        "output_role": "byproduct"
      }
    ]
  }
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır; `lock_version` bir vahid artır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — BOM tapılmır; `409` — `lock_version` köhnədir (`OPTIMISTIC_LOCK_FAILED`); `422` — yoxlama xətası (yaratmadakı kimi).

### BOM-u sil

**Endpoint** · `DELETE /api/v1/manufacturing/boms/{bom}`

BOM-u silir; o, siyahıda daha görünmür.

**İcazə** · `manufacturing_boms.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "bom": "11111111-1111-4111-8111-111111111111"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — BOM tapılmır.
