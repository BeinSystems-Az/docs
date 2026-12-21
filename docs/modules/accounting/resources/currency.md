---
sidebar_position: 5
title: Valyutalar
---

# Valyutalar

Valyutalar sənəd məbləğlərinin pul vahidini, göstərilmə dəqiqliyini və tarixli məzənnələrini saxlayır.

:::info Kontekst
Integration token · `currencies.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Valyutanın ID-si. |
| `code` | string, tələb olunur | Üç böyük hərfli unikal ISO kodu (`USD`). |
| `name` | string, tələb olunur | Valyutanın adı (maks. 255). |
| `symbol` | string, tələb olunur | Göstərmə simvolu (maks. 10). |
| `decimal_places` | integer/null | Onluq mərtəbə sayı, 0–6. Default 2. |
| `active` | boolean/null | Yeni əməliyyatlarda seçilə bilməsi. |
| `rates` | array/null | Valyutanın məzənnələri. Detal cavabında ən yenisi əvvəl qaytarılır; siyahıda yoxdur. |
| `rates[].id` | UUID/null | Mövcud məzənnəni yeniləmək üçün; boş olarsa yeni məzənnə yaradılır. |
| `rates[].date` | date, tələb olunur | Məzənnənin qüvvəyə mindiyi tarix. |
| `rates[].rate` | number > 0, tələb olunur | 1 vahid valyutanın əsas valyutada qiyməti (məs. USD = 1.7 AZN). |
| `rates[].rate_type` | enum/null | `official` (default), `market`, `interbank`. Eyni tarix və tip üçün bir məzənnə ola bilər. |
| `system_key` | string/null, yalnız oxunur | Sistem valyutalarının açarı. |
| `archived_at`, `archived_by` | datetime/null, UUID/null | Arxiv vaxtı və arxivləyən istifadəçi. |

## Siyahı parametrləri

- `q` — kod, ad və ya simvol üzrə axtarış.
- `filter[code]`, `filter[name]`, `filter[active]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Valyutalar siyahısını al

**Endpoint** · `GET /api/v1/currencies`

Valyutaları səhifələnmiş qaytarır (məzənnələrsiz).

**İcazə** · `currencies.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "USD",
    "filter[active]": true,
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
  "message": "Qeydlər uğurla siyahılandı.",
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "code": "USD",
      "name": "ABŞ dolları",
      "symbol": "$",
      "decimal_places": 2,
      "active": true,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "system_key": null,
      "archived_at": null,
      "archived_by": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/...?page=1",
    "last": "https://erp.example.test/api/v1/...?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/...",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Valyuta yarat

**Endpoint** · `POST /api/v1/currencies`

Valyutanı və göndərilibsə məzənnələrini birlikdə yaradır.

**İcazə** · `currencies.create`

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
    "code": "USD",
    "name": "ABŞ dolları",
    "symbol": "$",
    "decimal_places": 2,
    "active": true,
    "rates": [
      {
        "date": "2026-12-21",
        "rate": 1.7,
        "rate_type": "official"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yaradıldı.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "USD",
    "name": "ABŞ dolları",
    "symbol": "$",
    "decimal_places": 2,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null,
    "archived_at": null,
    "archived_by": null,
    "rates": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "currency_id": "11111111-1111-4111-8111-111111111111",
        "date": "2026-12-21T00:00:00+04:00",
        "rate": "1.700000",
        "rate_type": "official",
        "created_at": "2026-12-21T00:00:00+04:00",
        "updated_at": "2026-12-21T00:00:00+04:00"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — kod, məzənnə və ya eyni tarix/tip təkrarı yanlışdır; əsas valyutaya məzənnə göndərilə bilməz.

### Valyutanı oxu

**Endpoint** · `GET /api/v1/currencies/{currency}`

Valyutanı məzənnələri ilə birlikdə qaytarır.

**İcazə** · `currencies.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "currency": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla gətirildi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "USD",
    "name": "ABŞ dolları",
    "symbol": "$",
    "decimal_places": 2,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null,
    "archived_at": null,
    "archived_by": null,
    "rates": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "currency_id": "11111111-1111-4111-8111-111111111111",
        "date": "2026-12-21T00:00:00+04:00",
        "rate": "1.700000",
        "rate_type": "official",
        "created_at": "2026-12-21T00:00:00+04:00",
        "updated_at": "2026-12-21T00:00:00+04:00"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Valyutanı yenilə

**Endpoint** · `PATCH|PUT /api/v1/currencies/{currency}`

Valyutanı yeniləyir. `rates` göndərilərsə tam sinxronlaşdırılır: massivdə olmayan köhnə məzənnələr silinir. `rates` göndərilməzsə məzənnələrə toxunulmur.

**İcazə** · `currencies.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "currency": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "code": "USD",
    "name": "ABŞ dolları",
    "symbol": "$",
    "decimal_places": 2,
    "active": true,
    "rates": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "date": "2026-12-21",
        "rate": 1.7,
        "rate_type": "official"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla yeniləndi.",
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "USD",
    "name": "ABŞ dolları",
    "symbol": "$",
    "decimal_places": 2,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "system_key": null,
    "archived_at": null,
    "archived_by": null,
    "rates": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "currency_id": "11111111-1111-4111-8111-111111111111",
        "date": "2026-12-21T00:00:00+04:00",
        "rate": "1.700000",
        "rate_type": "official",
        "created_at": "2026-12-21T00:00:00+04:00",
        "updated_at": "2026-12-21T00:00:00+04:00"
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Valyutanı sil

**Endpoint** · `DELETE /api/v1/currencies/{currency}`

Valyutanı silir. Əsas valyuta və maliyyə sənədlərində istifadə olunan valyuta silinmir.

**İcazə** · `currencies.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "currency": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Qeyd uğurla silindi.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — `BASE_CURRENCY_DELETE_FORBIDDEN` və ya `USED_CURRENCY_DELETE_FORBIDDEN`.

### Valyutanı arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/currencies/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `currencies.update`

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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Rəsmi məzənnələri cbar.az-dan yüklə

**Endpoint** · `POST /api/v1/currencies/import-cbar-rates`

Mərkəzi Bankın gündəlik bülletenindən `official` məzənnələri yükləyir. `currency_id` göndərilərsə yalnız o valyuta, əks halda bütün aktiv valyutalar yoxlanılır. Yalnız əsas valyutası AZN olan təşkilatda işləyir; yalnız fərqli olan məzənnələr əlavə olunur.

**İcazə** · `currencies.update`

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
    "currency_id": "11111111-1111-4111-8111-111111111111"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "date": "2026-12-21",
    "added": 1,
    "checked": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — `CBAR_UNAVAILABLE` (bülleten alınmadı) və ya `CBAR_BASE_CURRENCY` (əsas valyuta AZN deyil).
