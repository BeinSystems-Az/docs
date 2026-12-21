---
sidebar_position: 2
title: Hesab planı
---

# Hesab planı

Hesab planı jurnal sətirlərində istifadə olunan mühasibat hesablarını, onların iyerarxiyasını və uçot rolunu saxlayır.

:::info Kontekst
Integration token · `accounts.read/create/update/delete`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Hesabın ID-si. |
| `code` | string, tələb olunur | Unikal hesab kodu (maks. 64). Boşluq və `-` olmamalıdır; səviyyələr nöqtə ilə ayrıla bilər (`223.1`). |
| `name` | string, tələb olunur | Hesabın adı (maks. 255). |
| `internal_group` | enum, tələb olunur | `asset`, `liability`, `equity`, `income`, `expense`. |
| `user_type_id` | enum, tələb olunur | Hesabın rolu: `receivable`, `payable`, `liquidity`, `expenses`, `income`, `standard`, `asset_cash`, `asset_receivable`, `asset_current`, `asset_non_current`, `liability_current`, `liability_payable`, `equity`, `expense`. |
| `reconcile` | boolean/null | Hesabın açıq sətirlərinin uzlaşdırıla bilməsi. |
| `active` | boolean/null | Yeni əməliyyatlarda seçilə bilməsi. |
| `parent_id` | UUID/null, yalnız oxunur | Yuxarı hesab. Göndərilən dəyər nəzərə alınmır: server onu koda görə özü təyin edir (`223` → `22`). |
| `parent`, `parent_name` | object/null, string/null | Yuxarı hesabın tam obyekti və adı. |
| `package_code`, `package_version`, `template_key` | string/null, yalnız oxunur | Hesab lokalizasiya paketindən gəlibsə paket kodu, versiyası və şablon açarı. |
| `effective_from`, `effective_to` | datetime/null, yalnız oxunur | Paket hesabının qüvvədə olduğu dövr. |
| `is_statutory` | boolean, yalnız oxunur | Hesabın rəsmi hesab planından gəldiyini göstərir. |
| `archived_at`, `archived_by` | datetime/null, UUID/null | Arxiv vaxtı və arxivləyən istifadəçi. |
| `deleted_at` | datetime/null | Silinmə vaxtı; aktiv qeydlərdə `null`. |

## Siyahı parametrləri

- `q` — kod və ya ad üzrə axtarış.
- `ids` — vergüllə ayrılmış hesab ID-ləri; yalnız bu hesablar koda görə sıralanıb qaytarılır.
- `filter[parent_id]`, `filter[code]`, `filter[internal_group]`, `filter[user_type_id]`, `filter[reconcile]`, `filter[active]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `sort` — eyni sahələr üzrə, məs. `sort=-created_at`. Default: ən yenisi əvvəl.
- `archive_view` — `current` (default), `archived`, `all`.
- `page`, `per_page` — səhifələmə.

## Endpointlər

### Hesablar siyahısını al

**Endpoint** · `GET /api/v1/accounts`

Hesab planını səhifələnmiş qaytarır. `q` göndərildikdə nəticə koda görə sıralanır.

**İcazə** · `accounts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "223",
    "filter[internal_group]": "asset",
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
      "code": "223",
      "name": "Bank hesablaşma hesabları",
      "internal_group": "asset",
      "user_type_id": "liquidity",
      "reconcile": false,
      "active": true,
      "created_at": "2026-12-21T00:00:00+04:00",
      "updated_at": "2026-12-21T00:00:00+04:00",
      "package_code": null,
      "package_version": null,
      "template_key": null,
      "effective_from": null,
      "effective_to": null,
      "is_statutory": false,
      "parent_id": "22222222-2222-4222-8222-222222222222",
      "deleted_at": null,
      "archived_at": null,
      "archived_by": null,
      "parent": {
        "id": "22222222-2222-4222-8222-222222222222",
        "parent_id": null,
        "code": "22",
        "name": "Kassa",
        "internal_group": "asset",
        "user_type_id": "liquidity",
        "reconcile": false,
        "active": true
      },
      "parent_name": "Kassa"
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

### Hesab yarat

**Endpoint** · `POST /api/v1/accounts`

Yeni hesab yaradır; yuxarı hesab koda görə avtomatik bağlanır.

**İcazə** · `accounts.create`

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
    "code": "223",
    "name": "Bank hesablaşma hesabları",
    "internal_group": "asset",
    "user_type_id": "liquidity",
    "reconcile": false,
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
    "code": "223",
    "name": "Bank hesablaşma hesabları",
    "internal_group": "asset",
    "user_type_id": "liquidity",
    "reconcile": false,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "package_code": null,
    "package_version": null,
    "template_key": null,
    "effective_from": null,
    "effective_to": null,
    "is_statutory": false,
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "parent_id": null,
      "code": "22",
      "name": "Kassa",
      "internal_group": "asset",
      "user_type_id": "liquidity",
      "reconcile": false,
      "active": true
    },
    "parent_name": "Kassa"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Hesabı oxu

**Endpoint** · `GET /api/v1/accounts/{account}`

Bir qeydi qaytarır.

**İcazə** · `accounts.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "account": "11111111-1111-4111-8111-111111111111"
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
    "code": "223",
    "name": "Bank hesablaşma hesabları",
    "internal_group": "asset",
    "user_type_id": "liquidity",
    "reconcile": false,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "package_code": null,
    "package_version": null,
    "template_key": null,
    "effective_from": null,
    "effective_to": null,
    "is_statutory": false,
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "parent_id": null,
      "code": "22",
      "name": "Kassa",
      "internal_group": "asset",
      "user_type_id": "liquidity",
      "reconcile": false,
      "active": true
    },
    "parent_name": "Kassa"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.

### Hesabı yenilə

**Endpoint** · `PATCH|PUT /api/v1/accounts/{account}`

Hesabı yeniləyir. `code`, `name`, `internal_group`, `user_type_id` hər sorğuda göndərilməlidir; kod dəyişsə yuxarı hesab yenidən təyin olunur.

**İcazə** · `accounts.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "account": "11111111-1111-4111-8111-111111111111"
  },
  "query": {},
  "body": {
    "code": "223",
    "name": "Bank hesablaşma hesabları",
    "internal_group": "asset",
    "user_type_id": "liquidity",
    "reconcile": false,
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
    "code": "223",
    "name": "Bank hesablaşma hesabları",
    "internal_group": "asset",
    "user_type_id": "liquidity",
    "reconcile": false,
    "active": true,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00",
    "package_code": null,
    "package_version": null,
    "template_key": null,
    "effective_from": null,
    "effective_to": null,
    "is_statutory": false,
    "parent_id": "22222222-2222-4222-8222-222222222222",
    "deleted_at": null,
    "archived_at": null,
    "archived_by": null,
    "parent": {
      "id": "22222222-2222-4222-8222-222222222222",
      "parent_id": null,
      "code": "22",
      "name": "Kassa",
      "internal_group": "asset",
      "user_type_id": "liquidity",
      "reconcile": false,
      "active": true
    },
    "parent_name": "Kassa"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Hesabı sil

**Endpoint** · `DELETE /api/v1/accounts/{account}`

Qeydi silir.

**İcazə** · `accounts.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "account": "11111111-1111-4111-8111-111111111111"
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

### Hesabı arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/accounts/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `accounts.update`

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
