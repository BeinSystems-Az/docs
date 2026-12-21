---
sidebar_position: 7
slug: /api/catalog/product-attributes
---

# Məhsul atributları

Variantlı məhsullar üçün atributlar (rəng, ölçü və s.) və onların dəyərləri. Məhsula dəyər `attribute_value_ids` ilə bağlanır.

:::info Kontekst
Integration token · `product_attributes.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Atributun identifikatorudur. |
| `name` | string | Atributun adıdır (məs. “Rəng”, “Ölçü”). **Request-də məcburidir**, maksimum 100 simvol, unikaldır. |
| `display_type` | string | Seçim görünüşüdür: `select`, `radio` və ya `color`. **Request-də məcburidir.** |
| `values` | array | Atributun dəyərləri. Detail response-da gəlir; siyahı sətrində gəlmir. |
| `values[].id` | UUID/null | Mövcud dəyərin identifikatorudur. Request-də göndərilərsə həmin dəyər yenilənir, göndərilməzsə yeni dəyər yaranır. |
| `values[].name` | string | Dəyərin adıdır; maksimum 100 simvol. |
| `values[].hex_color` | string/null | `color` tipi üçün rəng kodudur; maksimum 20 simvol. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/product-attributes`

Atributları qaytarır. `paginate=false` göndərilərsə bütün atributlar dəyərləri ilə birlikdə, səhifələnmədən gəlir.

**İcazə** · `product_attributes.read`

Query: `query` — ad üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `paginate=false` — səhifələnməmiş tam siyahı.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "rəng",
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
  "message": "Attributes listed successfully.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Rəng",
      "display_type": "color",
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/product-attributes?page=1",
    "last": "https://<api-host>/api/v1/product-attributes?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/product-attributes",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/product-attributes`

Atributu dəyərləri ilə birlikdə yaradır.

**İcazə** · `product_attributes.create`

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
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "name": "Qırmızı",
        "hex_color": "#E53935"
      },
      {
        "name": "Mavi",
        "hex_color": "#1E88E5"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Attribute created successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Qırmızı",
        "hex_color": "#E53935"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "name": "Mavi",
        "hex_color": "#1E88E5"
      }
    ],
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Oxu

**Endpoint** · `GET /api/v1/product-attributes/{product_attribute}`

Atributu dəyərləri ilə qaytarır.

**İcazə** · `product_attributes.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "product_attribute": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Attribute shown successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Qırmızı",
        "hex_color": "#E53935"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "name": "Mavi",
        "hex_color": "#1E88E5"
      }
    ],
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/product-attributes/{product_attribute}`

Atributu yeniləyir. `PATCH` da eyni qaydada işləyir; `name` və `display_type` məcburidir. `values` göndərilərsə dəyər siyahısı tam əvəzlənir: siyahıda olmayan köhnə dəyərlər silinir. Məhsullarda istifadə olunan dəyər silinə bilməz.

**İcazə** · `product_attributes.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_attribute": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Tünd qırmızı",
        "hex_color": "#B71C1C"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "name": "Mavi",
        "hex_color": "#1E88E5"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Attribute updated successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Tünd qırmızı",
        "hex_color": "#B71C1C"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "name": "Mavi",
        "hex_color": "#1E88E5"
      }
    ],
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya məhsullarda istifadə olunan dəyər silinmək istənir.

### Dəyər əlavə et

**Endpoint** · `POST /api/v1/product-attributes/{product_attribute}/values`

Mövcud dəyərlərə toxunmadan yeni dəyərlər əlavə edir. Eyni adlı dəyər artıq varsa təkrar yaranmır.

**İcazə** · `product_attributes.update`

Body: `values` — 1–100 element; `values[].name` məcburidir, maksimum 100 simvol, siyahıda təkrarlanmamalıdır.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_attribute": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "values": [
      {
        "name": "Yaşıl"
      }
    ]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Rəng",
    "display_type": "color",
    "values": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "name": "Qırmızı",
        "hex_color": "#E53935"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "name": "Mavi",
        "hex_color": "#1E88E5"
      },
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "name": "Yaşıl",
        "hex_color": null
      }
    ],
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Sil

**Endpoint** · `DELETE /api/v1/product-attributes/{product_attribute}`

Atributu dəyərləri ilə silir. Dəyərlərindən biri məhsulda istifadə olunursa silinmir.

**İcazə** · `product_attributes.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "product_attribute": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Attribute deleted successfully.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir və ya məhsullarda istifadə olunan dəyər silinmək istənir.
