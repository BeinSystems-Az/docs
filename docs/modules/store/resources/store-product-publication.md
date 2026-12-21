---
sidebar_position: 5
title: Mağazada məhsul dərc edilməsi
---

# Mağazada məhsul dərc edilməsi

Hansı məhsulların onlayn mağazada göstəriləcəyini idarə edir. Yalnız dərc edilmiş, aktiv məhsullar public kataloqda görünür.

:::info Kontekst
Integration token · `store.manage` icazəsi · mağaza əvvəlcə [konfiqurasiya](./store-configuration) edilməlidir
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` / `product_id` | UUID | Məhsulun identifikatorudur. |
| `name` | string | Məhsulun adı (siyahıda). |
| `category_id` | UUID/null | Məhsulun kateqoriyası (siyahıda). |
| `category_name` | string/null | Kateqoriyanın adı (siyahıda). |
| `active` | boolean | Məhsulun ERP-də aktiv olub-olmaması (siyahıda). |
| `is_published` | boolean | Məhsul mağazada dərc edilibmi. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/store/products`

Bütün məhsulları dərc vəziyyəti ilə, ada görə sıralanmış qaytarır.

**İcazə** · `store.manage`

Query: `q` — ad, barkod və ya kod üzrə axtarış; `category_id`; `published` (`true`/`false`); `page`; `per_page` (maks. 100).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "qəhvə",
    "category_id": "33333333-3333-4333-8333-333333333333",
    "published": true,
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
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Qəhvə 250 q",
      "category_id": "33333333-3333-4333-8333-333333333333",
      "category_name": "İçkilər",
      "active": true,
      "is_published": true
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/store/products?page=1",
    "last": "https://<api-host>/api/v1/store/products?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "last_page": 1,
    "per_page": 25,
    "total": 1
  }
}
```

**Xətalar** · `401/403` — giriş və icazə; `404` — mağaza qurulmayıb (`STORE_NOT_FOUND`); `422` — query validation.

### Dərc vəziyyətini oxu

**Endpoint** · `GET /api/v1/store/products/{product}`

Bir məhsulun mağazada dərc edilib-edilmədiyini qaytarır.

**İcazə** · `store.manage`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product": "22222222-2222-4222-8222-222222222222"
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
    "product_id": "22222222-2222-4222-8222-222222222222",
    "is_published": true
  }
}
```

**Xətalar** · `401/403` — giriş və icazə; `404` — mağaza və ya məhsul tapılmır.

### Dərc et / dərcdən çıxar

**Endpoint** · `PATCH /api/v1/store/products/{product}`

`is_published: true` məhsulu mağazaya çıxarır, `false` mağazadan götürür.

**İcazə** · `store.manage`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "is_published": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "product_id": "22222222-2222-4222-8222-222222222222",
    "is_published": true
  }
}
```

**Xətalar** · `401/403` — giriş və icazə; `404` — mağaza və ya məhsul tapılmır; `422` — `is_published` boolean deyil.
