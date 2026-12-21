---
sidebar_position: 6
title: Valyuta məzənnələri
---

# Valyuta məzənnələri

Valyuta məzənnəsi xarici valyutanın müəyyən tarixdə əsas valyutada qiymətini saxlayır. Valyutanın detal endpoint-i də məzənnələri birlikdə idarə edə bilər.

:::info Kontekst
Integration token · `currency_rates.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Məzənnə qeydinin ID-si. |
| `currency_id` | UUID, tələb olunur | Xarici valyuta. Əsas valyuta üçün məzənnə daxil edilə bilməz (həmişə 1-dir). |
| `date` | date, tələb olunur | Məzənnənin qüvvəyə mindiyi tarix; cavabda datetime kimi qaytarılır. |
| `rate` | number > 0, tələb olunur | 1 vahid valyutanın əsas valyutada qiyməti (məs. USD = 1.7 AZN). Cavabda 6 onluqlu string. |
| `rate_type` | enum, tələb olunur | `official`, `market`, `interbank`. Sənədlərdə `official` məzənnə üstünlük alır. |
| `currency_name`, `currency_code`, `currency_symbol`, `currency_decimal_places` | yalnız oxunur | Valyutanın göstərmə məlumatları. |

## Siyahı parametrləri

- `q` — məzənnə tipi üzrə axtarış.
- `filter[date]`, `filter[currency_id]`, `filter[rate_type]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Valyuta məzənnələri siyahısını al

**Endpoint** · `GET /api/v1/currency-rates`

Məzənnələri səhifələnmiş qaytarır.

**İcazə** · `currency_rates.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[currency_id]": "22222222-2222-4222-8222-222222222222",
    "filter[date][from]": "2026-12-01",
    "filter[date][to]": "2026-12-31",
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
      "currency_id": "22222222-2222-4222-8222-222222222222",
      "date": "2026-12-21T00:00:00+04:00",
      "rate": "1.700000",
      "rate_type": "official",
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "currency_name": "ABŞ dolları",
      "currency_code": "USD",
      "currency_symbol": "$",
      "currency_decimal_places": 2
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

### Valyuta məzənnəsi yarat

**Endpoint** · `POST /api/v1/currency-rates`

Valyuta üçün tarixli məzənnə əlavə edir.

**İcazə** · `currency_rates.create`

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
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "date": "2026-12-21",
    "rate": 1.7,
    "rate_type": "official"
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
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "date": "2026-12-21T00:00:00+04:00",
    "rate": "1.700000",
    "rate_type": "official",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "ABŞ dolları",
    "currency_code": "USD",
    "currency_symbol": "$",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — yoxlama xətası, `CURRENCY_RATE_INVALID` və ya `BASE_CURRENCY_RATE_FORBIDDEN`.

### Valyuta məzənnəsini oxu

**Endpoint** · `GET /api/v1/currency-rates/{currency_rate}`

Bir qeydi qaytarır.

**İcazə** · `currency_rates.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "currency_rate": "11111111-1111-4111-8111-111111111111"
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
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "date": "2026-12-21T00:00:00+04:00",
    "rate": "1.700000",
    "rate_type": "official",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "ABŞ dolları",
    "currency_code": "USD",
    "currency_symbol": "$",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Valyuta məzənnəsini yenilə

**Endpoint** · `PATCH|PUT /api/v1/currency-rates/{currency_rate}`

Məzənnəni yeniləyir. Bütün dörd sahə göndərilməlidir.

**İcazə** · `currency_rates.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "currency_rate": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "date": "2026-12-21",
    "rate": 1.7,
    "rate_type": "official"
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
    "currency_id": "22222222-2222-4222-8222-222222222222",
    "date": "2026-12-21T00:00:00+04:00",
    "rate": "1.700000",
    "rate_type": "official",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "currency_name": "ABŞ dolları",
    "currency_code": "USD",
    "currency_symbol": "$",
    "currency_decimal_places": 2
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — yoxlama xətası, `CURRENCY_RATE_INVALID` və ya `BASE_CURRENCY_RATE_FORBIDDEN`.

### Valyuta məzənnəsini sil

**Endpoint** · `DELETE /api/v1/currency-rates/{currency_rate}`

Qeydi silir.

**İcazə** · `currency_rates.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "currency_rate": "11111111-1111-4111-8111-111111111111"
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.
