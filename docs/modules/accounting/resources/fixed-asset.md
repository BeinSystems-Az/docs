---
sidebar_position: 13
title: Əsas vəsaitlər
---

# Əsas vəsaitlər

Əsas vəsait kartları: yaratma, uçota alma, istismara vermə, konservasiya və əməkdaşa təhvil.

:::info Kontekst
Integration token · `fixed_assets.read` · `create` · `update` · `delete` · `confirm` · `reopen`
:::

## Həyat dövrü

| State | Mənası | Davranış |
| --- | --- | --- |
| `draft` | Hazırlanır | Kart redaktə edilə və silinə bilər; `confirm` ilə uçota alınır. |
| `active` | Uçotdadır | İstismara verilə, əməkdaşa təhvil verilə və konservasiya edilə bilər. |
| `conserved` | Konservasiyada | Amortizasiya dayanır (`depreciation_state` = `stopped`); `resume` ilə `active`-ə qayıdır. |
| `sold` | Satılıb | Satış sənədi ilə uçotdan çıxarılıb. |
| `scrapped` | Silinib | Silinmə sənədi ilə istismardan çıxarılıb. |

`depreciation_state`: `not_started`, `running`, `completed`, `non_depreciable`, `stopped`.
`custody_status` (yalnız `active`/`conserved` üçün): `warehouse` — anbardadır, `assigned` — əməkdaşdadır; digər hallarda `null`.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kartın ID-si. |
| `code` | string | Kartın unikal kodu. |
| `name` | string | Əsas vəsaitin adı. |
| `barcode` | string/null | Unikal barkod. |
| `state` | enum | Kartın vəziyyəti (yuxarıdakı cədvəl). |
| `depreciation_state` | enum/null | Amortizasiyanın vəziyyəti. |
| `depreciation_mode` | enum | Hansı amortizasiyanın hesablandığı: `financial`, `tax`, `both`, `none`. |
| `financial_depreciation_enabled` | boolean | Maliyyə amortizasiyası hesablanırmı. |
| `tax_depreciation_enabled` | boolean | Vergi amortizasiyası hesablanırmı. |
| `branch_id` | UUID | Kartın aid olduğu filial. |
| `category_id` | UUID | Əsas vəsait kateqoriyası; hesablar və amortizasiya qaydası buradan gəlir. |
| `acquisition_mode` | enum | Alınma mənbəyi: `pending`, `journal`, `stock`, `opening`, `inventory`. |
| `product_id` | UUID/null | Anbar mənbəli kartda məhsul. |
| `stock_id` | UUID/null | Məhsulun götürüldüyü anbar. |
| `stock_source_id` | string/null | Anbar mənbəyi: `purchase_receipt:<uuid>` və ya `stock_receipt:<uuid>`. |
| `stock_document_id` | UUID/null | Kart anbar qalığından ayrılanda yaranan anbar çıxış sənədi. |
| `placement_stock_id` | UUID/null | Vəsaitin yerləşdiyi yer (anbar). |
| `custodian_employee_id` | UUID/null | Vəsait təhvil verilmiş əməkdaş. |
| `handed_over_date` | date/null | Son təhvil tarixi. |
| `owner_id` | UUID/null | Cavabdeh əməkdaş. |
| `acquisition_date` | datetime/null | Alınma tarixi. |
| `in_service_date` | datetime/null | İstismara verilmə tarixi. |
| `cost` | decimal | İlkin dəyər. |
| `salvage_value` | decimal | Ləğv (qalıq) dəyəri. |
| `accumulated_depreciation` | decimal | Yığılmış amortizasiya. |
| `carrying_amount` | decimal | Balans dəyəri: `cost − accumulated_depreciation`. |
| `method` | enum/null | Amortizasiya metodu: `straight_line`, `declining_balance`. |
| `useful_life_months` | integer/null | Faydalı istifadə müddəti (ay). |
| `asset_account_id` | UUID/null | Əsas vəsait hesabı. |
| `accumulated_depreciation_account_id` | UUID/null | Yığılmış amortizasiya hesabı. |
| `depreciation_expense_account_id` | UUID/null | Amortizasiya xərci hesabı. |
| `disposal_date` | datetime/null | Satış və ya silinmə tarixi. |
| `notes` | string/null | Qeyd. |
| `archived_at` | datetime/null | Arxivlənmə vaxtı; `null` — arxivdə deyil. |
| `can_*` | boolean | Hansı əməliyyatın indi mümkün olduğunu göstərir: `can_commission`, `can_edit_source`, `can_convert_to_asset`, `can_issue_custody`, `can_return_custody`, `can_commission_receipt`, `can_reopen_commission`. |

Əlaqəli qeydlərin adları `*_name` sahələrində qaytarılır (`category_name`, `product_name`, `placement_stock_name`, `custodian_employee_name` və s.). Tək kart cavabında əlaqəli qeydlər həm də iç-içə obyekt kimi gəlir.

## Endpointlər

### Əsas vəsaitlərin siyahısını al

**Endpoint** · `GET /api/v1/fixed-assets`

Kartları səhifələnmiş siyahı kimi qaytarır; `meta.totals` dəyər cəmlərini verir. Filtrlər: `q`, `state`, `category_id`, `owner_id`, `custody_status`, `custodian_employee_id`, `placement_stock_id`, `in_service_date`, `in_service_date_from`, `in_service_date_to`.

**İcazə** · `fixed_assets.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "noutbuk",
    "filter[state]": "active",
    "filter[category_id]": "33333333-3333-4333-8333-333333333333",
    "filter[custody_status]": "assigned",
    "in_service_date_from": "2026-01-01",
    "in_service_date_to": "2026-12-31",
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
      "id": "22222222-2222-4222-8222-222222222222",
      "code": "EV-000001",
      "name": "Noutbuk Dell Latitude",
      "state": "active",
      "depreciation_state": "running",
      "custody_status": "assigned",
      "category_id": "33333333-3333-4333-8333-333333333333",
      "category_name": "Kompüter avadanlığı",
      "placement_stock_id": "77777777-7777-4777-8777-777777777777",
      "placement_stock_name": "Ofis",
      "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
      "custodian_employee_name": "Əli Məmmədov",
      "in_service_date": "2026-09-22",
      "cost": "2400.0000",
      "accumulated_depreciation": "200.0000",
      "carrying_amount": "2200.0000",
      "archived_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/fixed-assets?page=1",
    "last": "https://erp.example.test/api/v1/fixed-assets?page=1",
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
      "values": {
        "cost": "2400.0000",
        "accumulated_depreciation": "200.0000",
        "salvage_value": "0.0000",
        "carrying_amount": "2200.0000"
      },
      "by_currency": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr dəyəri yanlışdır.

### Əsas vəsait kartını oxu

**Endpoint** · `GET /api/v1/fixed-assets/{asset}`

Bir kartın tam məlumatını qaytarır.

**İcazə** · `fixed_assets.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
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
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": "assigned",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "custodian_employee_name": "Əli Məmmədov",
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": true,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Əsas vəsait kartı yarat

**Endpoint** · `POST /api/v1/fixed-assets`

`draft` vəziyyətində kart yaradır. Məcburi: `name`, `category_id`. `code` və `barcode` unikal olmalıdır. Mənbə `acquisition_mode` ilə seçilir: `stock` üçün `stock_id`, `product_id`, `stock_source_id`; `journal` üçün `source_journal_item_id`; `opening` üçün `opening_date`, `manual_cost`, `opening_financial_depreciation`, `opening_tax_depreciation`. Digər sahələr: `method`, `useful_life_months`, `annual_rate`, `depreciation_mode`, `salvage_value`, hesab ID-ləri, `placement_stock_id`, `notes`.

**İcazə** · `fixed_assets.create`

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
    "name": "Noutbuk Dell Latitude",
    "code": "EV-000001",
    "barcode": "869000000001",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "acquisition_mode": "stock",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "stock_source_id": "purchase_receipt:cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "method": "straight_line",
    "useful_life_months": 36,
    "depreciation_mode": "both",
    "salvage_value": 0,
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "notes": "Sintetik qeyd"
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Əsas vəsait kartı yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "draft",
    "depreciation_state": "not_started",
    "depreciation_mode": "both",
    "custody_status": null,
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": null,
    "handed_over_date": null,
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": null,
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "0.0000",
    "carrying_amount": "2400.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": true,
    "can_issue_custody": false,
    "can_return_custody": false,
    "can_reopen_commission": false,
    "can_convert_to_asset": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir.

### Əsas vəsait kartını yenilə

**Endpoint** · `PATCH /api/v1/fixed-assets/{asset}`

Kartı yeniləyir; `PUT` da qəbul olunur. Sahələr yaratma ilə eynidir, `name` və `category_id` yenə məcburidir. Mənbə sahələri yalnız `can_edit_source` = `true` olanda dəyişir.

**İcazə** · `fixed_assets.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Noutbuk Dell Latitude",
    "code": "EV-000001",
    "barcode": "869000000001",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "acquisition_mode": "stock",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "stock_source_id": "purchase_receipt:cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "method": "straight_line",
    "useful_life_months": 36,
    "depreciation_mode": "both",
    "salvage_value": 0,
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "notes": "Yenilənmiş qeyd"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait kartı yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "draft",
    "depreciation_state": "not_started",
    "depreciation_mode": "both",
    "custody_status": null,
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": null,
    "handed_over_date": null,
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": null,
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "0.0000",
    "carrying_amount": "2400.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": "Yenilənmiş qeyd",
    "archived_at": null,
    "can_commission": true,
    "can_issue_custody": false,
    "can_return_custody": false,
    "can_reopen_commission": false,
    "can_convert_to_asset": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Əsas vəsait kartını sil

**Endpoint** · `DELETE /api/v1/fixed-assets/{asset}`

Kartı silir. Əməliyyatı olan kart silinməyə bilər; onu arxivləşdirin.

**İcazə** · `fixed_assets.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait kartı silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Əsas vəsait kartını arxivləşdir

**Endpoint** · `PATCH /api/v1/fixed-assets/{record}/archive`

`archived: true` kartı arxivə göndərir, `false` arxivdən çıxarır. Arxivdəki kart təhvil əməliyyatlarında istifadə olunmur.

**İcazə** · `fixed_assets.update`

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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `archived` göndərilməyib.

### Əsas vəsaiti uçota al

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/confirm`

`draft` kartı `active` edir. `in_service_date` boşdursa bugünkü tarix yazılır; amortizasiya planı qurulur.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait uçota alındı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": null,
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": null,
    "handed_over_date": null,
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "0.0000",
    "carrying_amount": "2400.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": false,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Anbar qalığından ayır

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/convert`

Anbar mənbəli `draft` kart üçün məhsulun 1 vahidini anbardan çıxarır və `cost`-u bu çıxışın dəyəri ilə yeniləyir; `stock_document_id` doldurulur. Təkrar çağırış kartı dəyişmir.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Məhsul anbar qalığından ayrıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "draft",
    "depreciation_state": "not_started",
    "depreciation_mode": "both",
    "custody_status": null,
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": null,
    "handed_over_date": null,
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": null,
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "0.0000",
    "carrying_amount": "2400.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": true,
    "can_issue_custody": false,
    "can_return_custody": false,
    "can_reopen_commission": false,
    "can_convert_to_asset": false,
    "stock_document_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### İstismara ver

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/commission`

Alış sənədi ilə uçota alınmış `active` kartı istismara verir (`can_commission_receipt` = `true` olmalıdır). Body: `date` (məcburi, `Y-m-d`), `placement_stock_id`, `note`. Əməkdaşa təhvil burada deyil, `issue-custody` ilə edilir.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-09-22",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "note": "Ofisə quraşdırıldı"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait istismara verildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": "warehouse",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": null,
    "custodian_employee_name": null,
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": true,
    "can_return_custody": false,
    "can_reopen_commission": true,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### İstismara verilməni geri al

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/reopen-commission`

`commission` ilə edilmiş istismara verilməni ləğv edir; `in_service_date` təmizlənir. Əvvəlcə bağlı amortizasiya və digər əməliyyatlar geri açılmalıdır.

**İcazə** · `fixed_assets.reopen`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "İstismara verilmə geri alındı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "not_started",
    "depreciation_mode": "both",
    "custody_status": "assigned",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "custodian_employee_name": "Əli Məmmədov",
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": null,
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": true,
    "can_reopen_commission": false,
    "can_convert_to_asset": false,
    "can_commission_receipt": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Əməkdaşa təhvil ver

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/issue-custody`

İstismardakı `active` kartı əməkdaşa verir. Məcburi: `date`, `custodian_employee_id`, `placement_stock_id`; `expected_custodian_employee_id` və `expected_placement_stock_id` kartın indiki dəyərləri ilə göndərilməlidir (`null` ola bilər) — uyğun gəlməsə `422` qayıdır.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-09-25",
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "expected_custodian_employee_id": null,
    "expected_placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "note": null
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait əməkdaşa verildi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": "assigned",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "custodian_employee_name": "Əli Məmmədov",
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": true,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Anbara qaytar

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/return-custody`

Əməkdaşdakı kartı anbara qaytarır. Body `issue-custody` ilə eynidir, amma `custodian_employee_id` göndərilmir.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "date": "2026-12-01",
    "placement_stock_id": "66666666-6666-4666-8666-666666666666",
    "expected_custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "expected_placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "note": "Məzuniyyət"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait anbara qaytarıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": "warehouse",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "66666666-6666-4666-8666-666666666666",
    "placement_stock_name": "Əsas anbar",
    "owner_id": null,
    "custodian_employee_id": null,
    "custodian_employee_name": null,
    "handed_over_date": "2026-12-01",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": true,
    "can_return_custody": false,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Konservasiya et

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/conserve`

`active` kartı bugünkü tarixlə `conserved` edir və amortizasiyanı dayandırır. Bu ilin amortizasiya sənədləri təsdiqlənibsə əvvəlcə qaralamaya qaytarılmalıdır.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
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
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "conserved",
    "depreciation_state": "stopped",
    "depreciation_mode": "both",
    "custody_status": "assigned",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "custodian_employee_name": "Əli Məmmədov",
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": true,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.

### Konservasiyadan çıxar

**Endpoint** · `POST /api/v1/fixed-assets/{asset}/resume`

`conserved` kartı bugünkü tarixlə yenidən `active` edir və amortizasiya davam edir.

**İcazə** · `fixed_assets.confirm`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "asset": "22222222-2222-4222-8222-222222222222"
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
    "code": "EV-000001",
    "name": "Noutbuk Dell Latitude",
    "barcode": "869000000001",
    "state": "active",
    "depreciation_state": "running",
    "depreciation_mode": "both",
    "custody_status": "assigned",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "branch_name": "Mərkəz filialı",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category_name": "Kompüter avadanlığı",
    "product_id": "55555555-5555-4555-8555-555555555555",
    "product_name": "Noutbuk",
    "stock_id": "66666666-6666-4666-8666-666666666666",
    "stock_name": "Əsas anbar",
    "placement_stock_id": "77777777-7777-4777-8777-777777777777",
    "placement_stock_name": "Ofis",
    "owner_id": null,
    "custodian_employee_id": "88888888-8888-4888-8888-888888888888",
    "custodian_employee_name": "Əli Məmmədov",
    "handed_over_date": "2026-09-25",
    "acquisition_mode": "stock",
    "acquisition_date": "2026-09-20",
    "in_service_date": "2026-09-22",
    "cost": "2400.0000",
    "salvage_value": "0.0000",
    "accumulated_depreciation": "200.0000",
    "carrying_amount": "2200.0000",
    "method": "straight_line",
    "useful_life_months": 36,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "asset_account_id": "99999999-9999-4999-8999-999999999999",
    "accumulated_depreciation_account_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "depreciation_expense_account_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "disposal_date": null,
    "notes": null,
    "archived_at": null,
    "can_commission": false,
    "can_issue_custody": false,
    "can_return_custody": true,
    "can_reopen_commission": false,
    "can_convert_to_asset": false
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya kartın cari vəziyyəti bu əməliyyata icazə vermir.
