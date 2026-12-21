---
sidebar_position: 2
title: Şöbələr
---

# Şöbələr

Şirkətin şöbə ağacı. Əməkdaşın iş təyinatında, sənəd başlıqlarında və icazə əhatəsində (öz şöbəsi / alt şöbələr) istifadə olunur. HR modulu aktiv olmasa da işləyir.

:::info Kontekst
Integration token · `departments`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Şöbənin identifikatorudur. |
| `name` | string | Ad, maks. 100 simvol, aktiv şöbələr arasında unikal. Yaradılarkən və yenilənərkən məcburidir. |
| `parent_id` | UUID/null | Üst şöbə. Şöbə özünün və ya alt şöbəsinin altına qoyula bilməz. |
| `parent` | object/null | Tək qeyd cavabında üst şöbə: `{id, name}`. Siyahıda əvəzinə `parent_name` qayıdır. |
| `description` | string/null | Təsvir, maks. 2000 simvol. |
| `manager_id` | UUID/null | Şöbə rəhbəri (əməkdaş). |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı. |
| `deleted_at` | datetime/null | Arxivləşdirilmə vaxtı. |

Cavabda mesaj sahəsi (`message`) tərcümə açarı kimi qayıda bilər; ona əsaslanmayın.

## Endpointlər

### Şöbə siyahısını al

**Endpoint** · `GET /api/v1/departments`

Səhifələnmiş siyahı qaytarır.

**İcazə** · `departments.read`

Query: `search` (və ya `q`) — ad üzrə axtarış; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "search": "Satış"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "hr::messages.departments_listed",
  "data": [
    {
      "id": "44444444-4444-4444-8444-444444444444",
      "name": "Satış",
      "parent_id": "33333333-3333-4333-8333-333333333333",
      "parent_name": "Kommersiya",
      "description": "Topdan və pərakəndə satış",
      "manager_id": "22222222-2222-4222-8222-222222222222",
      "created_at": "2026-07-25T10:00:00+04:00",
      "updated_at": "2026-07-25T10:00:00+04:00",
      "deleted_at": null
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/departments?page=1",
    "last": "https://erp.example.test/api/v1/departments?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/departments",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Şöbə yarat

**Endpoint** · `POST /api/v1/departments`

Yeni şöbə yaradır.

**İcazə** · `departments.create`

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
    "name": "Satış",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "description": "Topdan və pərakəndə satış",
    "manager_id": "22222222-2222-4222-8222-222222222222"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "hr::messages.department_created",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Satış",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Kommersiya"
    },
    "description": "Topdan və pərakəndə satış",
    "manager_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — `name` yoxdur və ya təkrarlanır, `parent_id`/`manager_id` tapılmadı.

### Şöbəni oxu

**Endpoint** · `GET /api/v1/departments/{department}`

Bir şöbəni qaytarır.

**İcazə** · `departments.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "department": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "hr::messages.department_shown",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Satış",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Kommersiya"
    },
    "description": "Topdan və pərakəndə satış",
    "manager_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — şöbə tapılmadı.

### Şöbəni yenilə

**Endpoint** · `PATCH|PUT /api/v1/departments/{department}`

Şöbəni yeniləyir; `name` hər dəfə göndərilməlidir.

**İcazə** · `departments.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "department": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {
    "name": "Satış",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "description": "Topdan və pərakəndə satış",
    "manager_id": "22222222-2222-4222-8222-222222222222"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "hr::messages.department_updated",
  "data": {
    "id": "44444444-4444-4444-8444-444444444444",
    "name": "Satış",
    "parent_id": "33333333-3333-4333-8333-333333333333",
    "parent": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Kommersiya"
    },
    "description": "Topdan və pərakəndə satış",
    "manager_id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-07-25T10:00:00+04:00",
    "updated_at": "2026-07-25T10:00:00+04:00",
    "deleted_at": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — şöbə tapılmadı; `422` — `name` yoxdur və ya təkrarlanır, üst şöbə seçimi dövr yaradır.

### Şöbəni arxivləşdir

**Endpoint** · `DELETE /api/v1/departments/{department}`

Şöbəni arxivləşdirir. Alt şöbəsi, aktiv əməkdaşı, açıq iş dövrü və ya kadr sənədi olan şöbə arxivləşdirilə bilməz.

**İcazə** · `departments.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "department": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "hr::messages.department_archived",
  "data": null
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — şöbə tapılmadı; `422` — şöbə istifadədədir.

### Arxiv vəziyyətini dəyiş

**Endpoint** · `PATCH /api/v1/departments/{record}/archive`

`archived: true` şöbəni arxivə göndərir, `archived: false` arxivdən qaytarır.

**İcazə** · `departments.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "record": "44444444-4444-4444-8444-444444444444"
  },
  "query": {},
  "body": {
    "archived": false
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

**Xətalar** · `403` — icazə yoxdur; `404` — şöbə tapılmadı; `422` — `archived` yoxdur və ya dəyişiklik mümkün deyil.
