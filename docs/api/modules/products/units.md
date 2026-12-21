---
sidebar_position: 4
slug: /api/catalog/units
---

# Ölçü vahidləri

:::info Kontekst
Integration token · `units.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Vahidin identifikatorudur; sənəd sətirlərində `unit_id` kimi istifadə olunur. |
| `name` | string | Vahidin adıdır. **Request-də məcburidir**, maksimum 100 simvol, unikaldır. |
| `relative_unit_id` | UUID/null | Bu vahidin əsaslandığı başqa vahid (məs. “Qutu” → “Ədəd”). Vahid özünə istinad edə bilməz. |
| `relative_unit_name` | string/null | Response-da əsas vahidin adıdır. |
| `relative_unit` | object/null | Detail response-da əsas vahid `{id, name}` kimi. |
| `relative_factor` | decimal/null | Bir vahidin neçə `relative_unit` etdiyini göstərir; 0-dan böyük olmalıdır. |
| `factor` | decimal | Response-da hesablanmış çevirmə əmsalıdır; request-də göndərilmir. |
| `rounding_precision` | decimal/null | Miqdarın yuvarlaqlaşdırma addımıdır; 0-dan böyük olmalıdır. |
| `sequence` | integer/null | Siyahıda sıralama üçündür; 0 və ya daha böyük. |
| `active` | boolean | Vahidin yeni əməliyyatlarda seçilə bilməsini idarə edir. |
| `created_at` | datetime/null | Yaradılma vaxtıdır. |
| `updated_at` | datetime/null | Son dəyişiklik vaxtıdır. |

## Endpointlər

### Siyahıla

**Endpoint** · `GET /api/v1/units`

Vahidləri səhifə-səhifə qaytarır. Siyahı sətrində yalnız qeydin öz sahələri və əlaqələrin `*_name` adları gəlir; tam görünüş üçün detail endpoint-indən istifadə edin.

**İcazə** · `units.read`

Query: `query` — ad üzrə axtarış; `page`, `per_page` (default 15, maksimum 100); `filter[<field>]` — `id`, `name`, `relative_unit_id`, `relative_factor`, `factor`, `active`, `created_at`; `sort` — eyni field-lər, azalan sıra üçün `-` prefiksi (məs. `sort=-created_at`); `archive_view` — `current` (default), `archived`, `all`. `filter[product_id]` göndərilərsə yalnız həmin məhsulun əsas vahidi və aktiv qablaşdırma vahidləri qaytarılır.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "qutu",
    "page": 1,
    "per_page": 15,
    "filter[active]": true
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Units listed successfully.",
  "data": [
    {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Qutu",
      "relative_unit_id": "33333333-3333-4333-8333-333333333333",
      "relative_unit_name": "Ədəd",
      "relative_factor": "12.000000000000",
      "factor": "12.000000000000",
      "rounding_precision": "1.00000000",
      "sequence": 10,
      "active": true,
      "created_at": "2026-01-15T09:30:00+00:00",
      "updated_at": "2026-01-15T09:30:00+00:00"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/units?page=1",
    "last": "https://<api-host>/api/v1/units?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://<api-host>/api/v1/units",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Yarat

**Endpoint** · `POST /api/v1/units`

Yeni ölçü vahidi yaradır.

**İcazə** · `units.create`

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
    "name": "Qutu",
    "relative_unit_id": "33333333-3333-4333-8333-333333333333",
    "relative_factor": 12,
    "rounding_precision": 1,
    "sequence": 10,
    "active": true
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Unit created successfully.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Qutu",
    "relative_unit_id": "33333333-3333-4333-8333-333333333333",
    "relative_unit_name": "Ədəd",
    "relative_unit": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Ədəd"
    },
    "relative_factor": "12.000000000000",
    "factor": "12.000000000000",
    "rounding_precision": "1.00000000",
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Oxu

**Endpoint** · `GET /api/v1/units/{unit}`

Bir vahidin tam məlumatını qaytarır.

**İcazə** · `units.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "unit": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Unit details.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Qutu",
    "relative_unit_id": "33333333-3333-4333-8333-333333333333",
    "relative_unit_name": "Ədəd",
    "relative_unit": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Ədəd"
    },
    "relative_factor": "12.000000000000",
    "factor": "12.000000000000",
    "rounding_precision": "1.00000000",
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Yenilə

**Endpoint** · `PUT /api/v1/units/{unit}`

Vahidi yeniləyir. `PATCH` da eyni qaydada işləyir; hər iki halda `name` məcburidir.

**İcazə** · `units.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "unit": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "name": "Böyük qutu",
    "relative_unit_id": "33333333-3333-4333-8333-333333333333",
    "relative_factor": 24,
    "rounding_precision": 1,
    "sequence": 10,
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Unit updated.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Böyük qutu",
    "relative_unit_id": "33333333-3333-4333-8333-333333333333",
    "relative_unit_name": "Ədəd",
    "relative_unit": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Ədəd"
    },
    "relative_factor": "24.000000000000",
    "factor": "24.000000000000",
    "rounding_precision": "1.00000000",
    "sequence": 10,
    "active": true,
    "created_at": "2026-01-15T09:30:00+00:00",
    "updated_at": "2026-01-15T09:30:00+00:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Sil

**Endpoint** · `DELETE /api/v1/units/{unit}`

Vahidi silir.

**İcazə** · `units.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "unit": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Unit deleted.",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Arxivlə / arxivdən çıxar

**Endpoint** · `PATCH /api/v1/units/{record}/archive`

Vahid qeydini arxivə köçürür (`archived: true`) və ya arxivdən qaytarır (`archived: false`). Arxivlənmiş qeydlər siyahıda default görünmür; onları `archive_view=archived` və ya `archive_view=all` ilə oxuyun.

**İcazə** · `units.update`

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

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `archived` göndərilməyib.
