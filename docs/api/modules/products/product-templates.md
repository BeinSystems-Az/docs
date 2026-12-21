---
sidebar_position: 5
slug: /api/catalog/product-templates
---

# Məhsul şablonları

Variantların ortaq məlumatını saxlayan şablon. Bu endpoint köhnə inteqrasiyalarla uyğunluq üçün saxlanılır; yeni inteqrasiyada məhsul və variantları [Məhsullar](./catalog-products.md) endpoint-i ilə yazın.

:::info Kontekst
Integration token · `product_templates.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Şablonun identifikatorudur; variant məhsullarda `product_template_id` kimi görünür. |
| `name` | string | Şablonun adıdır. **Request-də məcburidir**, maksimum 255 simvol. |
| `type` | integer/null | Məhsul növüdür: `1`, `2` və ya `3`; göndərilməzsə `1`. |
| `category_id` | UUID/null | Kateqoriyadır. |
| `category_name` | string/null | Response-da kateqoriyanın adıdır. |
| `unit_id` | UUID/null | Əsas ölçü vahididir. |
| `unit_name` | string/null | Response-da vahidin adıdır. |
| `price` | decimal/null | Default satış qiymətidir; göndərilməzsə `0`. |
| `tracking` | string/null | İzləmə rejimi: `none`, `lot` və ya `serial`; göndərilməzsə `none`. |
| `description` | string/null | Təsvir mətnidir. |
| `active` | boolean | Şablonun aktivliyidir; göndərilməzsə `true`. |
| `image` | string/null | Şəkil istinadıdır. |
| `variants_count` | integer | Response-da şablona bağlı variant sayıdır. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/product-templates`

Şablonları səhifə-səhifə qaytarır.

**İcazə** · `product_templates.read`

Query: `query` — ad üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `sort`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "futbolka",
    "page": 1,
    "per_page": 15
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product templates listed successfully.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Futbolka",
      "type": 1,
      "category_id": "33333333-3333-4333-8333-333333333333",
      "unit_id": "44444444-4444-4444-8444-444444444444",
      "price": "25.00",
      "tracking": "none",
      "description": null,
      "active": true,
      "image": null,
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00",
      "variants_count": 4,
      "category_name": "Geyim",
      "unit_name": "Ədəd"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/product-templates?page=1",
    "last": "https://<api-host>/api/v1/product-templates?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/product-templates",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/product-templates`

Yeni şablon yaradır.

**İcazə** · `product_templates.create`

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
    "name": "Futbolka",
    "type": 1,
    "category_id": "33333333-3333-4333-8333-333333333333",
    "unit_id": "44444444-4444-4444-8444-444444444444",
    "price": 25,
    "tracking": "none",
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Product template created successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Futbolka",
    "type": 1,
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category": "Geyim",
    "category_name": "Geyim",
    "unit_id": "44444444-4444-4444-8444-444444444444",
    "unit": "Ədəd",
    "unit_name": "Ədəd",
    "price": "25.00",
    "tracking": "none",
    "description": null,
    "active": true,
    "image": null,
    "variants_count": 0,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Oxu

**Endpoint** · `GET /api/v1/product-templates/{product_template}`

Bir şablonun məlumatını qaytarır.

**İcazə** · `product_templates.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product_template": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product template retrieved successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Futbolka",
    "type": 1,
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category": "Geyim",
    "category_name": "Geyim",
    "unit_id": "44444444-4444-4444-8444-444444444444",
    "unit": "Ədəd",
    "unit_name": "Ədəd",
    "price": "25.00",
    "tracking": "none",
    "description": null,
    "active": true,
    "image": null,
    "variants_count": 4,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/product-templates/{product_template}`

Şablonu yeniləyir. `PATCH` da eyni qaydada işləyir; `name` məcburidir. Dəyişən növ, kateqoriya, vahid, təsvir, aktivlik, şəkil, izləmə rejimi və ad bütün variantlara da tətbiq olunur.

**İcazə** · `product_templates.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_template": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Pambıq futbolka",
    "type": 1,
    "category_id": "33333333-3333-4333-8333-333333333333",
    "unit_id": "44444444-4444-4444-8444-444444444444",
    "price": 25,
    "tracking": "none",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product template updated successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Pambıq futbolka",
    "type": 1,
    "category_id": "33333333-3333-4333-8333-333333333333",
    "category": "Geyim",
    "category_name": "Geyim",
    "unit_id": "44444444-4444-4444-8444-444444444444",
    "unit": "Ədəd",
    "unit_name": "Ədəd",
    "price": "25.00",
    "tracking": "none",
    "description": null,
    "active": true,
    "image": null,
    "variants_count": 4,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Sil

**Endpoint** · `DELETE /api/v1/product-templates/{product_template}`

Şablonu bütün variant məhsulları ilə birlikdə silir. `expected_variants_count` göndərilərsə və variant sayı fərqlidirsə silmə dayandırılır.

**İcazə** · `product_templates.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_template": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "expected_variants_count": 4
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Product template deleted successfully.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.
