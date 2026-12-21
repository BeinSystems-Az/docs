---
sidebar_position: 10
title: Xərc kateqoriyaları
---

# Xərc kateqoriyaları

Xərc kateqoriyası birbaşa xərc sətirlərini xərc hesabına bağlayır və xərcləri iyerarxik qruplaşdırır.

:::info Kontekst
Integration token · `expense_categories.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Kateqoriyanın ID-si (birbaşa xərc sətirlərində `expense_category_id`). |
| `code` | string, tələb olunur | Unikal kod (maks. 100). |
| `name` | string, tələb olunur | Kateqoriyanın adı (maks. 255). |
| `parent_id` | UUID/null | Yuxarı kateqoriya; özünə istinad edə bilməz. |
| `expense_account_id` | UUID, tələb olunur | Xərcin yazılacağı hesab; `internal_group = expense` olan hesab olmalıdır. |
| `active` | boolean | Yeni əməliyyatlarda seçilə bilməsi. |
| `parent`, `parent_name`, `expense_account` | yalnız oxunur | Yuxarı kateqoriya və xərc hesabının tam obyektləri. Detal cavabında alt kateqoriyalar `children` massivində gəlir. |
| `archived_at`, `archived_by` | datetime/null, UUID/null | Arxiv vaxtı və arxivləyən istifadəçi. |
| `deleted_at` | datetime/null | Silinmə vaxtı; aktiv qeydlərdə `null`. |

## Siyahı parametrləri

- `filter[parent_id]`, `filter[active]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Xərc kateqoriyaları siyahısını al

**Endpoint** · `GET /api/v1/expense-categories`

Xərc kateqoriyalarını səhifələnmiş qaytarır.

**İcazə** · `expense_categories.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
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
      "code": "ADM-RENT",
      "name": "İcarə",
      "parent_id": "22222222-2222-4222-8222-222222222222",
      "expense_account_id": "33333333-3333-4333-8333-333333333333",
      "active": true,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "deleted_at": null,
      "archived_at": null,
      "archived_by": null,
      "parent": {
        "id": "22222222-2222-4222-8222-222222222222",
        "code": "ADM",
        "name": "İnzibati",
        "parent_id": null,
        "expense_account_id": "33333333-3333-4333-8333-333333333333",
        "active": true
      },
      "expense_account": {
        "id": "33333333-3333-4333-8333-333333333333",
        "code": "721",
        "name": "İnzibati xərclər",
        "internal_group": "expense",
        "user_type_id": "expense",
        "reconcile": false,
        "active": true
      },
      "parent_name": "İnzibati"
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

### Xərc kateqoriyası yarat

**Endpoint** · `POST /api/v1/expense-categories`

Yeni xərc kateqoriyası yaradır.

**İcazə** · `expense_categories.create`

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
    "code": "ADM-RENT",
    "name": "İcarə",
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "expense_account_id": "33333333-3333-4333-8333-333333333333",
    "active": true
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
    "code": "ADM-RENT",
    "name": "İcarə",
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "expense_account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "code": "ADM",
      "name": "İnzibati",
      "parent_id": null,
      "expense_account_id": "33333333-3333-4333-8333-333333333333",
      "active": true
    },
    "expense_account": {
      "id": "33333333-3333-4333-8333-333333333333",
      "code": "721",
      "name": "İnzibati xərclər",
      "internal_group": "expense",
      "user_type_id": "expense",
      "reconcile": false,
      "active": true
    },
    "parent_name": "İnzibati",
    "children": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərc kateqoriyasını oxu

**Endpoint** · `GET /api/v1/expense-categories/{expense_category}`

Kateqoriyanı alt kateqoriyaları ilə birlikdə qaytarır.

**İcazə** · `expense_categories.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "expense_category": "11111111-1111-4111-8111-111111111111"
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
    "code": "ADM-RENT",
    "name": "İcarə",
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "expense_account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "code": "ADM",
      "name": "İnzibati",
      "parent_id": null,
      "expense_account_id": "33333333-3333-4333-8333-333333333333",
      "active": true
    },
    "expense_account": {
      "id": "33333333-3333-4333-8333-333333333333",
      "code": "721",
      "name": "İnzibati xərclər",
      "internal_group": "expense",
      "user_type_id": "expense",
      "reconcile": false,
      "active": true
    },
    "parent_name": "İnzibati",
    "children": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Xərc kateqoriyasını yenilə

**Endpoint** · `PATCH|PUT /api/v1/expense-categories/{expense_category}`

Kateqoriyanı yeniləyir. `code`, `name`, `expense_account_id` hər sorğuda göndərilməlidir.

**İcazə** · `expense_categories.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "expense_category": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "code": "ADM-RENT",
    "name": "İcarə",
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "expense_account_id": "33333333-3333-4333-8333-333333333333",
    "active": true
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
    "code": "ADM-RENT",
    "name": "İcarə",
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "expense_account_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "code": "ADM",
      "name": "İnzibati",
      "parent_id": null,
      "expense_account_id": "33333333-3333-4333-8333-333333333333",
      "active": true
    },
    "expense_account": {
      "id": "33333333-3333-4333-8333-333333333333",
      "code": "721",
      "name": "İnzibati xərclər",
      "internal_group": "expense",
      "user_type_id": "expense",
      "reconcile": false,
      "active": true
    },
    "parent_name": "İnzibati",
    "children": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Xərc kateqoriyasını sil

**Endpoint** · `DELETE /api/v1/expense-categories/{expense_category}`

Qeydi silir.

**İcazə** · `expense_categories.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "expense_category": "11111111-1111-4111-8111-111111111111"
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

### Xərc kateqoriyasını arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/expense-categories/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `expense_categories.update`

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
