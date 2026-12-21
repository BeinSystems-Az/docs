---
sidebar_position: 3
title: Anbarlar
---

# Anbarlar

Anbarlar stokun saxlandığı yerlərdir. Anbarın içindəki zona və rəflər ayrıca resurs deyil: onlar `parent_id` ilə üst anbara bağlanan alt anbarlar kimi yaradılır.

:::info Kontekst
Integration token · `stocks.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Anbarın identifikatorudur. Anbar sənədlərində `stock_id` kimi istifadə olunur. |
| `name` | string | Anbarın adı. Məcburidir, maksimum 100 simvol. |
| `code` | string/null | Qısa kod, maksimum 50 simvol. |
| `parent_id` | UUID/null | Üst anbar. Zona və rəflər üçün istifadə olunur; dövr yaradıla bilməz. |
| `parent` | object/null | Üst anbar `{id, name}`. Yalnız oxunur. |
| `active` | boolean | Anbarın yeni əməliyyatlarda seçilə bilməsi. |
| `consignment_partner_id` | UUID/null | Konsiqnasiya anbarının tərəfdaşı. Yalnız yaradarkən verilir; belə anbarın üst və alt anbarı olmur. |
| `owner_id` | UUID/null | Cavabdeh aktiv əməkdaş. |
| `department_id` | UUID/null | Aid olduğu şöbə. |
| `branch_id`, `branch_name` | UUID/string | Anbarın filialı. Yaradarkən tokenin filial kontekstindən götürülür; göndərilən dəyər nəzərə alınmır. |
| `allowed_branch_ids` | array | Anbara bağlı filiallar. Yalnız oxunur. |
| `created_at`, `updated_at`, `deleted_at` | datetime/null | Yaradılma, dəyişmə və arxivlənmə vaxtı. |

## Endpointlər

### Siyahını al

**Endpoint** · `GET /api/v1/stocks`

Anbarları səhifələnmiş qaytarır. `query` ada görə axtarır, `consignment_only=1` yalnız konsiqnasiya anbarlarını qaytarır, `filter[parent_id]` kimi sütun filtrləri də işləyir.

**İcazə** · `stocks.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "query": "Əsas",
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
  "message": "stock::messages.stocks_listed",
  "data": [
    {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar",
      "branch_id": "11111111-1111-4111-8111-111111111111",
      "branch_name": "Mərkəz",
      "code": "WH1",
      "parent_id": null,
      "consignment_partner_id": null,
      "owner_id": null,
      "department_id": null,
      "active": true,
      "created_at": "2026-12-21T10:00:00+04:00",
      "updated_at": "2026-12-21T10:00:00+04:00",
      "deleted_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/stocks?page=1",
    "last": "https://erp.example.test/api/v1/stocks?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/stocks",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur

### Anbar yarat

**Endpoint** · `POST /api/v1/stocks`

Yeni anbar və ya alt anbar (zona, rəf) yaradır.

**İcazə** · `stocks.create`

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
    "name": "Rəf A",
    "code": "WH1-A",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "stock::messages.stock_created",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Rəf A",
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "allowed_branch_ids": [
      "11111111-1111-4111-8111-111111111111"
    ],
    "branch_name": "Mərkəz",
    "code": "WH1-A",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "consignment_partner_id": null,
    "owner_id": null,
    "department_id": null,
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar"
    },
    "active": true,
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — məlumat yoxlamadan keçmir (məs. `STOCK_PARENT_INVALID`, `STOCK_PARENT_CYCLE`).

### Anbarı oxu

**Endpoint** · `GET /api/v1/stocks/{stock}`

Bir anbarı qaytarır.

**İcazə** · `stocks.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "stock": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "stock::messages.stock_shown",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Rəf A",
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "allowed_branch_ids": [
      "11111111-1111-4111-8111-111111111111"
    ],
    "branch_name": "Mərkəz",
    "code": "WH1-A",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "consignment_partner_id": null,
    "owner_id": null,
    "department_id": null,
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar"
    },
    "active": true,
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır.

### Anbarı yenilə

**Endpoint** · `PUT|PATCH /api/v1/stocks/{stock}`

Anbarın məlumatlarını yeniləyir. `name` hər sorğuda məcburidir.

**İcazə** · `stocks.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stock": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {
    "name": "Rəf A1",
    "active": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "stock::messages.stock_updated",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Rəf A1",
    "branch_id": "11111111-1111-4111-8111-111111111111",
    "allowed_branch_ids": [
      "11111111-1111-4111-8111-111111111111"
    ],
    "branch_name": "Mərkəz",
    "code": "WH1-A",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "consignment_partner_id": null,
    "owner_id": null,
    "department_id": null,
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Əsas anbar"
    },
    "active": true,
    "created_at": "2026-12-21T10:00:00+04:00",
    "updated_at": "2026-12-21T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — məlumat yoxlamadan keçmir.

### Anbarı arxivlə

**Endpoint** · `DELETE /api/v1/stocks/{stock}`

Anbarı arxivləyir. Alt anbarı, stok tarixçəsi və ya qalığı olan anbar arxivlənmir.

**İcazə** · `stocks.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "stock": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "stock::messages.stock_archived",
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — qeyd tapılmır; `422` — alt anbar (`STOCK_HAS_CHILDREN`) və ya stok hərəkəti (`STOCK_IN_USE`) var.
