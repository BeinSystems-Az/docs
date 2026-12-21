---
sidebar_position: 12
title: Əsas vəsait kateqoriyaları
---

# Əsas vəsait kateqoriyaları

Əsas vəsait kartları üçün hesab və amortizasiya qaydalarını təyin edən kateqoriyalar. Kart yaradılarkən kateqoriyanın hesabları və amortizasiya parametrləri karta keçir.

:::info Kontekst
Integration token · `fixed_asset_categories.read` · `create` · `update` · `delete`
:::

Kateqoriya yaradıldıqdan sonra redaktə edilmir: `PATCH/PUT` həmişə `403` qaytarır. Lazım olmayan kateqoriyanı arxivləşdirin və ya istifadə olunmursa silin.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kateqoriyanın identifikatorudur. |
| `code` | string | Unikal qısa kod (maks. 100). |
| `name` | string | Kateqoriyanın adı (maks. 255). |
| `depreciation_mode` | enum | Hansı uçotda amortizasiya hesablanır: `financial`, `tax`, `both`, `none`. Göndərilməsə `depreciable` dəyərinə görə `both` və ya `none` olur. |
| `financial_depreciation_enabled` | boolean | Maliyyə uçotunda amortizasiya aktivdir. `depreciation_mode` ilə birlikdə göndərməyin. |
| `tax_depreciation_enabled` | boolean | Vergi uçotunda amortizasiya aktivdir. |
| `depreciable` | boolean | Ən azı bir uçotda amortizasiya varsa `true`. Response-da avtomatik hesablanır. |
| `depreciation_method` | enum | Maliyyə amortizasiyası metodu: `straight_line` və ya `declining_balance` (default). |
| `useful_life_months` | integer/null | Faydalı istifadə müddəti, ayla (min. 1). |
| `annual_rate` | decimal/null | İllik amortizasiya faizi (0-dan böyük, maks. 100). |
| `tax_category` | enum/null | Vergi amortizasiyası qrupu: `buildings` (7%), `machinery` (20%), `computing` (25%), `vehicles` (25%), `working_animals` (20%), `other` (20%). |
| `asset_account_id` | UUID | Əsas vəsaitin uçot hesabı (aktiv qrupu, aktiv hesab). |
| `capitalization_account_id` | UUID/null | Kapitallaşma hesabı (aktiv qrupu). Göndərilməsə sistemin default hesabı yazılır. |
| `accumulated_depreciation_account_id` | UUID | Yığılmış amortizasiya hesabı (aktiv qrupu). |
| `depreciation_expense_account_id` | UUID | Amortizasiya xərci hesabı (xərc qrupu). |
| `auto_create_assets` | boolean | Bu hesablara alış daxil olanda kartın avtomatik yaradılması. Eyni hesab üçün yalnız bir aktiv belə kateqoriya ola bilər. |
| `active` | boolean | Yeni kartlarda seçilə bilər. Default `true`. |
| `archived_at` | datetime/null | Arxivlənmə vaxtı; `null` — arxivdə deyil. |
| `*_account_name` | string/null | Hesabların adları: `asset_account_name`, `capitalization_account_name`, `accumulated_depreciation_account_name`, `depreciation_expense_account_name`. |

Hesablar aktiv olmalıdır. `depreciation_mode` yalnız tək kateqoriya cavabında qaytarılır; siyahıda `financial_depreciation_enabled` və `tax_depreciation_enabled` istifadə edin.

## Endpointlər

### Kateqoriyaların siyahısını al

**Endpoint** · `GET /api/v1/fixed-asset-categories`

Kateqoriyaları ada görə sıralanmış səhifələnmiş siyahı kimi qaytarır. Filtrlər: `q` — ad və ya kod üzrə axtarış; `filter[active]`; `archive_view` — `current` (default), `archived`, `all`; `page`, `per_page` (maks. 100).

**İcazə** · `fixed_asset_categories.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "kompüter",
    "filter[active]": true,
    "archive_view": "current",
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
      "code": "IT",
      "name": "Kompüter avadanlığı",
      "depreciable": true,
      "financial_depreciation_enabled": true,
      "tax_depreciation_enabled": true,
      "depreciation_method": "declining_balance",
      "useful_life_months": 48,
      "annual_rate": null,
      "tax_category": "computing",
      "asset_account_id": "33333333-3333-4333-8333-333333333333",
      "asset_account_name": "Əsas vəsaitlər",
      "capitalization_account_id": "44444444-4444-4444-8444-444444444444",
      "capitalization_account_name": "Kapital qoyuluşları",
      "accumulated_depreciation_account_id": "55555555-5555-4555-8555-555555555555",
      "accumulated_depreciation_account_name": "Yığılmış amortizasiya",
      "depreciation_expense_account_id": "66666666-6666-4666-8666-666666666666",
      "depreciation_expense_account_name": "Amortizasiya xərcləri",
      "auto_create_assets": false,
      "active": true,
      "archived_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/fixed-asset-categories?page=1",
    "last": "https://erp.example.test/api/v1/fixed-asset-categories?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — `archive_view` yanlışdır.

### Kateqoriyanı oxu

**Endpoint** · `GET /api/v1/fixed-asset-categories/{fixedAssetCategory}`

Bir kateqoriyanın tam məlumatını qaytarır.

**İcazə** · `fixed_asset_categories.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "fixedAssetCategory": "22222222-2222-4222-8222-222222222222"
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
    "code": "IT",
    "name": "Kompüter avadanlığı",
    "depreciation_mode": "both",
    "depreciable": true,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "depreciation_method": "declining_balance",
    "useful_life_months": 48,
    "annual_rate": null,
    "tax_category": "computing",
    "asset_account_id": "33333333-3333-4333-8333-333333333333",
    "asset_account_name": "Əsas vəsaitlər",
    "capitalization_account_id": "44444444-4444-4444-8444-444444444444",
    "capitalization_account_name": "Kapital qoyuluşları",
    "accumulated_depreciation_account_id": "55555555-5555-4555-8555-555555555555",
    "accumulated_depreciation_account_name": "Yığılmış amortizasiya",
    "depreciation_expense_account_id": "66666666-6666-4666-8666-666666666666",
    "depreciation_expense_account_name": "Amortizasiya xərcləri",
    "auto_create_assets": false,
    "active": true,
    "archived_at": null,
    "created_at": "2026-09-22T08:00:00.000000Z",
    "updated_at": "2026-09-22T08:00:00.000000Z"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Kateqoriya yarat

**Endpoint** · `POST /api/v1/fixed-asset-categories`

Yeni kateqoriya yaradır. Zəruri: `code`, `name`, `asset_account_id`, `accumulated_depreciation_account_id`, `depreciation_expense_account_id`; qalanları istəyə bağlıdır.

**İcazə** · `fixed_asset_categories.create`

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
    "code": "IT",
    "name": "Kompüter avadanlığı",
    "depreciation_mode": "both",
    "depreciation_method": "declining_balance",
    "useful_life_months": 48,
    "tax_category": "computing",
    "asset_account_id": "33333333-3333-4333-8333-333333333333",
    "capitalization_account_id": "44444444-4444-4444-8444-444444444444",
    "accumulated_depreciation_account_id": "55555555-5555-4555-8555-555555555555",
    "depreciation_expense_account_id": "66666666-6666-4666-8666-666666666666",
    "auto_create_assets": false,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Əsas vəsait kateqoriyası yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "code": "IT",
    "name": "Kompüter avadanlığı",
    "depreciation_mode": "both",
    "depreciable": true,
    "financial_depreciation_enabled": true,
    "tax_depreciation_enabled": true,
    "depreciation_method": "declining_balance",
    "useful_life_months": 48,
    "tax_category": "computing",
    "asset_account_id": "33333333-3333-4333-8333-333333333333",
    "asset_account_name": "Əsas vəsaitlər",
    "capitalization_account_id": "44444444-4444-4444-8444-444444444444",
    "capitalization_account_name": "Kapital qoyuluşları",
    "accumulated_depreciation_account_id": "55555555-5555-4555-8555-555555555555",
    "accumulated_depreciation_account_name": "Yığılmış amortizasiya",
    "depreciation_expense_account_id": "66666666-6666-4666-8666-666666666666",
    "depreciation_expense_account_name": "Amortizasiya xərcləri",
    "auto_create_assets": false,
    "active": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — validasiya xətası (məs. `code` artıq var, hesab aktiv deyil və ya uyğun qrupda deyil, eyni hesab üçün başqa `auto_create_assets` kateqoriyası var).

### Kateqoriyanı yenilə

**Endpoint** · `PATCH|PUT /api/v1/fixed-asset-categories/{fixedAssetCategory}`

Dəstəklənmir: kateqoriyalar yaradıldıqdan sonra redaktə edilmir və sorğu həmişə rədd olunur.

**İcazə** · `fixed_asset_categories.update`

**Xətalar** · `403` — kateqoriya redaktə edilə bilməz.

### Kateqoriyanı arxivləşdir

**Endpoint** · `PATCH /api/v1/fixed-asset-categories/{record}/archive`

`archived: true` kateqoriyanı arxivə göndərir, `false` arxivdən çıxarır. Arxivdəki kateqoriya default siyahıda görünmür.

**İcazə** · `fixed_asset_categories.update`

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

### Kateqoriyanı sil

**Endpoint** · `DELETE /api/v1/fixed-asset-categories/{fixedAssetCategory}`

Kateqoriyanı silir. Ona bağlı əsas vəsait kartı varsa silinmir.

**İcazə** · `fixed_asset_categories.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "fixedAssetCategory": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əsas vəsait kateqoriyası silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — kateqoriya kartlarda istifadə olunur.
