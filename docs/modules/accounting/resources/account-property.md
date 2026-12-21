---
sidebar_position: 3
title: Hesab xüsusiyyətləri
---

# Hesab xüsusiyyətləri

Hesab xüsusiyyətləri tərəfdaş, məhsul və vergi kimi resursların hansı hesablara yazılacağını təyin edir (gəlir, xərc, debitor, stok və s.).

:::info Kontekst
Integration token · `account_properties.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Xəritə qeydinin ID-si. |
| `res_model` | enum, tələb olunur | Xəritənin aid olduğu resurs növü: `partner`, `product`, `account_tax`. |
| `res_id` | UUID/null | Konkret qeyd (tərəfdaş, məhsul və ya vergi). `null` olarsa xəritə həmin növ üçün ümumi (default) qaydadır. Cavabda `{value, label}` obyekti kimi qaytarılır. |
| `res_name` | string, yalnız oxunur | Konkret qeydin adı. |
| `property_name` | enum, tələb olunur | Hesab rolu, məs. `property_account_income`, `property_account_expense`, `property_account_receivable`, `property_account_payable`, `property_stock_valuation`, `property_account_tax_payable`, `property_account_fixed_asset`. Tam siyahı serverdəki sabit kataloqdur; tanınmayan dəyər `422` qaytarır. |
| `account_id` | UUID, tələb olunur | Bu rol üçün istifadə olunacaq hesab. |
| `account_name` | string, yalnız oxunur | Hesabın adı. |

## Siyahı parametrləri

- `q` — rol və ya resurs növü üzrə axtarış.
- `filter[res_model]`, `filter[property_name]`, `filter[account_id]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Hesab xüsusiyyətləri siyahısını al

**Endpoint** · `GET /api/v1/account-properties`

Resurs–hesab xəritələrini səhifələnmiş qaytarır.

**İcazə** · `account_properties.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[res_model]": "product",
    "filter[property_name]": "property_account_income",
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
      "res_model": "product",
      "res_id": {
        "value": "33333333-3333-4333-8333-333333333333",
        "label": "Su 0.5 L"
      },
      "property_name": "property_account_income",
      "account_id": "22222222-2222-4222-8222-222222222222",
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "account_name": "Satışdan gəlir",
      "res_name": "Su 0.5 L"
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

### Hesab xüsusiyyəti yarat

**Endpoint** · `POST /api/v1/account-properties`

Resurs üçün hesab rolunu təyin edir.

**İcazə** · `account_properties.create`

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
    "res_model": "product",
    "res_id": "33333333-3333-4333-8333-333333333333",
    "property_name": "property_account_income",
    "account_id": "22222222-2222-4222-8222-222222222222"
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
    "res_model": "product",
    "res_id": {
      "value": "33333333-3333-4333-8333-333333333333",
      "label": "Su 0.5 L"
    },
    "property_name": "property_account_income",
    "account_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "account_name": "Satışdan gəlir",
    "res_name": "Su 0.5 L"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Hesab xüsusiyyətini oxu

**Endpoint** · `GET /api/v1/account-properties/{account_property}`

Bir qeydi qaytarır.

**İcazə** · `account_properties.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "account_property": "11111111-1111-4111-8111-111111111111"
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
    "res_model": "product",
    "res_id": {
      "value": "33333333-3333-4333-8333-333333333333",
      "label": "Su 0.5 L"
    },
    "property_name": "property_account_income",
    "account_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "account_name": "Satışdan gəlir",
    "res_name": "Su 0.5 L"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Hesab xüsusiyyətini yenilə

**Endpoint** · `PATCH|PUT /api/v1/account-properties/{account_property}`

Qeydi yeniləyir. Tələb olunan sahələr hər sorğuda göndərilməlidir.

**İcazə** · `account_properties.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "account_property": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "res_model": "product",
    "res_id": "33333333-3333-4333-8333-333333333333",
    "property_name": "property_account_income",
    "account_id": "22222222-2222-4222-8222-222222222222"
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
    "res_model": "product",
    "res_id": {
      "value": "33333333-3333-4333-8333-333333333333",
      "label": "Su 0.5 L"
    },
    "property_name": "property_account_income",
    "account_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "account_name": "Satışdan gəlir",
    "res_name": "Su 0.5 L"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Hesab xüsusiyyətini sil

**Endpoint** · `DELETE /api/v1/account-properties/{account_property}`

Qeydi silir.

**İcazə** · `account_properties.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "account_property": "11111111-1111-4111-8111-111111111111"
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
