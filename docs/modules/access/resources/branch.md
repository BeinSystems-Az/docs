---
sidebar_position: 8
title: Filiallar
---

# Filiallar

Şirkətin filiallarını idarə edir. Filial ID-si (`branch_id`) digər sorğularda filial seçmək üçün istifadə olunur.

:::info Kontekst
Integration token · `branches`, `me`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Filialın identifikatorudur. |
| `name` | string | Filialın adıdır. Yaradarkən məcburidir, maks. 255 simvol. |
| `code` | string | Filialın unikal kodudur. Yaradarkən məcburidir, maks. 50 simvol. |
| `address` | string/null | Ünvan, maks. 500 simvol. |
| `phone` | string/null | Telefon, maks. 50 simvol. |
| `manager_user_id` | UUID/null | Filial rəhbəri olan istifadəçi. |
| `manager_user_name` | string/null | Rəhbərin adı və soyadı (yalnız response). |
| `active` | boolean | Filialın aktiv olub-olmadığı. |
| `is_default` | boolean | Əsas filial. Eyni anda yalnız bir filial əsas ola bilər. |
| `created_at`, `updated_at` | datetime | Yaradılma və son dəyişmə vaxtı (yalnız response). |

Tenantda əlavə sahələr (custom fields) qurulubsa, onlar da eyni səviyyədə göndərilir və qaytarılır.

## Endpointlər

### Filialların siyahısı

**Endpoint** · `GET /api/v1/branches`

Bütün filialları qaytarır: əvvəl əsas filial, sonra ada görə. Səhifələnmir. `filter[active]=true` ilə yalnız aktivləri almaq olar.

**İcazə** · `branches.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[active]": "true"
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
      "created_at": "2026-01-15T09:00:00+04:00",
      "updated_at": "2026-01-15T09:00:00+04:00",
      "name": "Mərkəz filialı",
      "code": "MRK",
      "address": "Bakı, Nümunə küçəsi 1",
      "phone": "+994501234567",
      "manager_user_id": "33333333-3333-4333-8333-333333333333",
      "manager_user_name": "Nümunə İstifadəçi",
      "active": true,
      "is_default": true
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur.

### Filial yarat

**Endpoint** · `POST /api/v1/branches`

Yeni filial yaradır.

**İcazə** · `branches.create`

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
    "name": "Mərkəz filialı",
    "code": "MRK",
    "address": "Bakı, Nümunə küçəsi 1",
    "phone": "+994501234567",
    "manager_user_id": "33333333-3333-4333-8333-333333333333",
    "active": true,
    "is_default": false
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
    "created_at": "2026-01-15T09:00:00+04:00",
    "updated_at": "2026-01-15T09:00:00+04:00",
    "name": "Mərkəz filialı",
    "code": "MRK",
    "address": "Bakı, Nümunə küçəsi 1",
    "phone": "+994501234567",
    "manager_user_id": "33333333-3333-4333-8333-333333333333",
    "manager_user_name": "Nümunə İstifadəçi",
    "active": true,
    "is_default": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir (məs. `code` artıq istifadə olunur).

### Filialı oxu

**Endpoint** · `GET /api/v1/branches/{branch}`

Bir filialı qaytarır.

**İcazə** · `branches.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "branch": "22222222-2222-4222-8222-222222222222"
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
    "id": "22222222-2222-4222-8222-222222222222",
    "created_at": "2026-01-15T09:00:00+04:00",
    "updated_at": "2026-01-15T09:00:00+04:00",
    "name": "Mərkəz filialı",
    "code": "MRK",
    "address": "Bakı, Nümunə küçəsi 1",
    "phone": "+994501234567",
    "manager_user_id": "33333333-3333-4333-8333-333333333333",
    "manager_user_name": "Nümunə İstifadəçi",
    "active": true,
    "is_default": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır.

### Filialı yenilə

**Endpoint** · `PATCH|PUT /api/v1/branches/{branch}`

Yalnız göndərilən sahələri yeniləyir; bütün sahələr opsionaldır.

**İcazə** · `branches.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "branch": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "phone": "+994507654321",
    "active": true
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
    "created_at": "2026-01-15T09:00:00+04:00",
    "updated_at": "2026-01-15T09:00:00+04:00",
    "name": "Mərkəz filialı",
    "code": "MRK",
    "address": "Bakı, Nümunə küçəsi 1",
    "phone": "+994507654321",
    "manager_user_id": "33333333-3333-4333-8333-333333333333",
    "manager_user_name": "Nümunə İstifadəçi",
    "active": true,
    "is_default": true
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Filialı sil

**Endpoint** · `DELETE /api/v1/branches/{branch}`

Filialı deaktiv edib arxivə çıxarır. Əsas filial və ya istifadəçilərin standart filialı olan filial silinmir.

**İcazə** · `branches.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "branch": "22222222-2222-4222-8222-222222222222"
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
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — qeyd tapılmır; `422` — `BRANCH_DEFAULT_IN_USE`: əvvəlcə başqa filialı əsas təyin edin.

### Mənim filiallarım

**Endpoint** · `GET /api/v1/me/branches`

Tokenin istifadəçisinin işləyə bildiyi filialları və standart filialı qaytarır.

**İcazə** · `me.system`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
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
    "branches": [
      {
        "id": "22222222-2222-4222-8222-222222222222",
        "created_at": "2026-01-15T09:00:00+04:00",
        "updated_at": "2026-01-15T09:00:00+04:00",
        "name": "Mərkəz filialı",
        "code": "MRK",
        "address": "Bakı, Nümunə küçəsi 1",
        "phone": "+994501234567",
        "manager_user_id": "33333333-3333-4333-8333-333333333333",
        "manager_user_name": "Nümunə İstifadəçi",
        "active": true,
        "is_default": true
      }
    ],
    "default_branch_id": "22222222-2222-4222-8222-222222222222"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.
