---
title: Əməkdaş üçün şəxslər
---

# Əməkdaş üçün şəxslər

Hələ heç bir əməkdaşa bağlanmamış aktiv fiziki şəxs partnerləri. Mövcud şəxsdən əməkdaş yaradanda onun `id`-si [Əməkdaşlar](./employees) sorğusunda `partner_id` kimi göndərilir.

:::info Kontekst
Integration token · `employees`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Partner (fiziki şəxs) identifikatorudur. |
| `name` | string | Ad və soyad birlikdə. |
| `phone` | string/null | Telefon. |
| `created_at`, `updated_at` | datetime | Yalnız siyahıda: yaradılma və son dəyişmə vaxtı. |

## Endpointlər

### Uyğun şəxsləri siyahıla

**Endpoint** · `GET /api/v1/hr/employee-partners`

Əməkdaşa bağlanmamış aktiv fiziki şəxsləri ada görə sıralı, səhifələnmiş qaytarır.

**İcazə** · `employees.read`

Query: `q` (və ya `search`) — ad, soyad, telefon üzrə axtarış; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "q": "Aysel"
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
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel Əliyeva",
      "phone": "+994500000000",
      "created_at": "2026-07-25T10:00:00+04:00",
      "updated_at": "2026-07-25T10:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/hr/employee-partners?page=1",
    "last": "https://erp.example.test/api/v1/hr/employee-partners?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/hr/employee-partners",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur.

### Şəxsi oxu

**Endpoint** · `GET /api/v1/hr/employee-partners/{partner}`

Bir fiziki şəxsi qaytarır.

**İcazə** · `employees.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "partner": "33333333-3333-4333-8333-333333333333"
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
    "id": "33333333-3333-4333-8333-333333333333",
    "name": "Aysel Əliyeva",
    "phone": "+994500000000"
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — fiziki şəxs tapılmadı.
