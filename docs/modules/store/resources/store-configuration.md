---
sidebar_position: 4
title: Mağaza konfiqurasiyası
---

# Mağaza konfiqurasiyası

Şirkətin onlayn mağazasının adı, ünvanı (`slug`), satış filialı, stok anbarı və görünüş parametrləri. Hər şirkətin bir mağazası olur.

:::info Kontekst
Integration token · `store.manage` icazəsi · "Onlayn mağaza" modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Mağazanın identifikatorudur. |
| `slug` | string | Mağazanın public ünvanıdır (`/api/store/v1/{slug}`); kiçik hərf, rəqəm və `-`, 3–63 simvol, unikal. |
| `name` | string | Mağazanın adıdır (maks. 160). |
| `description` | string/null | Mağaza təsviri (maks. 2000). |
| `logo` | string/null | Logo şəklinin URL-i. |
| `banner` | string/null | Əsas banner şəklinin URL-i (`banners` siyahısının birincisi). |
| `banners` | string[] | Banner şəkli URL-ləri (maks. 10, təkrarsız). |
| `branch_id` | UUID | Mağaza sifarişlərinin və qiymətlərin götürüldüyü aktiv filial. |
| `stock_id` | UUID | Mövcud miqdarın hesablandığı anbar. |
| `out_of_stock_policy` | string | Stokda olmayan məhsul: `show_disabled` — göstərilir, amma alınmır; `hide` — gizlədilir. |
| `stock_safety_buffer` | decimal | Mövcud miqdardan çıxılan ehtiyat miqdar. |
| `active` | boolean | `false` olduqda public mağaza `404` qaytarır. |
| `url` | string | Mağazanın public sayt ünvanıdır (yalnız response). |
| `created_at` | datetime/null | Yaradılma vaxtı. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtı. |

## Endpointlər

### Konfiqurasiyanı oxu

**Endpoint** · `GET /api/v1/store/configuration`

Mağaza konfiqurasiyasını qaytarır; mağaza hələ qurulmayıbsa `data` `null` olur.

**İcazə** · `store.manage`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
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
    "slug": "numune-magaza",
    "name": "Nümunə mağaza",
    "description": "Sintetik nümunə təsviri",
    "logo": "https://cdn.example.test/store/logo.png",
    "banner": "https://cdn.example.test/store/banner-1.jpg",
    "banners": [
      "https://cdn.example.test/store/banner-1.jpg"
    ],
    "branch_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "out_of_stock_policy": "show_disabled",
    "stock_safety_buffer": "0.00000000",
    "active": true,
    "url": "https://store.example.test/numune-magaza",
    "created_at": "2026-09-22T10:30:00+04:00",
    "updated_at": "2026-09-22T10:30:00+04:00"
  }
}
```

**Xətalar** · `401/403` — giriş və icazə; `404` — modul aktiv deyil.

### Konfiqurasiyanı saxla

**Endpoint** · `PUT /api/v1/store/configuration`

Mağazanı yaradır və ya mövcud konfiqurasiyanı yeniləyir.

**İcazə** · `store.manage`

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
    "slug": "numune-magaza",
    "name": "Nümunə mağaza",
    "description": "Sintetik nümunə təsviri",
    "logo": "https://cdn.example.test/store/logo.png",
    "banners": [
      "https://cdn.example.test/store/banner-1.jpg"
    ],
    "branch_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "out_of_stock_policy": "show_disabled",
    "stock_safety_buffer": 0,
    "active": true
  }
}
```

Zorunlu: `slug`, `name`, `branch_id`, `stock_id`, `active`. Qalanları opsionaldır.

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Store konfiqurasiyası yadda saxlanıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "slug": "numune-magaza",
    "name": "Nümunə mağaza",
    "description": "Sintetik nümunə təsviri",
    "logo": "https://cdn.example.test/store/logo.png",
    "banner": "https://cdn.example.test/store/banner-1.jpg",
    "banners": [
      "https://cdn.example.test/store/banner-1.jpg"
    ],
    "branch_id": "22222222-2222-4222-8222-222222222222",
    "stock_id": "33333333-3333-4333-8333-333333333333",
    "out_of_stock_policy": "show_disabled",
    "stock_safety_buffer": "0.00000000",
    "active": true,
    "url": "https://store.example.test/numune-magaza",
    "created_at": "2026-09-22T10:30:00+04:00",
    "updated_at": "2026-09-22T11:00:00+04:00"
  }
}
```

**Xətalar** · `401/403` — giriş və icazə; `404` — modul aktiv deyil; `422` — validation, `slug` başqa mağazada istifadə olunur, filial aktiv deyil və ya anbar tapılmır.
