---
sidebar_position: 2
title: POS kassa hərəkətləri
---

# POS kassa hərəkətləri

Növbə ərzində kassaya pul mədaxili (`deposit`) və kassadan pul məxaricidir (`withdraw`), məsələn inkassasiya və ya xərdə pul. API-dən yalnız oxunur; hərəkətlər POS cihazından yaranır.

:::info Kontekst
Integration token · `pos_cash_movements.read`
:::

`/api/v1/pos-deposits` və `/api/v1/pos-withdrawals` (və onların `/{id}` endpoint-ləri) eyni siyahını yalnız `deposit` və ya yalnız `withdraw` istiqaməti ilə qaytarır; başqa istiqamətli qeydin ID-si göndərilərsə `404` gəlir. Ümumi inteqrasiya üçün `/api/v1/pos-cash-movements` və `direction` filtrini istifadə edin.

| State | Mənası |
| --- | --- |
| `draft` | Hərəkət qəbul olunub, hələ uçota keçməyib. |
| `posted` | Hərəkət uçota keçib. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Hərəkətin identifikatorudur. |
| `operation_id` | UUID | POS cihazındakı əməliyyatın unikal ID-sidir. |
| `direction` | enum | `deposit` — mədaxil, `withdraw` — məxaric. |
| `amount` | decimal string | Məbləğdir. |
| `state` | enum | Hərəkətin vəziyyətidir. |
| `occurred_at` | datetime | Hərəkətin baş verdiyi vaxtdır. |
| `business_date` | datetime | Uçot tarixidir. |
| `note` | string/null | Kassirin qeydidir. |
| `branch_id` | UUID | Filialdır. |
| `register_id` / `register_name` | UUID / string | [Kassa](./pos-register). |
| `client_shift_id` | UUID | Cihazdakı növbənin ID-sidir. |
| `pos_shift_id` | UUID/null | ERP-dəki [növbə](./pos-shift). |
| `cash_reason_id` / `reason_name` | UUID / string | [Kassa səbəbi](./pos-cash-reason). |
| `cash_account_id` | UUID | Kassanın uçot hesabıdır. |
| `counterpart_account_id` | UUID | Qarşı uçot hesabıdır. |
| `currency_id` | UUID | Valyutadır. |
| `register` | object | `{id, name}` (yalnız oxu cavabında). |
| `reason` | object | `{id, name, code, counterpart_account_id, counterpart_account_name, counterpart_account: {id, name, code}}` (yalnız oxu cavabında). |
| `shift` | object/null | `{id, client_shift_id, state, reconciliation_state}` (yalnız oxu cavabında). |

## Endpointlər

### POS kassa hərəkətləri siyahısını al

**Endpoint** · `GET /api/v1/pos-cash-movements`

Hərəkətləri vaxta görə (ən yenisi əvvəl) səhifələnmiş qaytarır. `meta.totals.amount` filtrə uyğun bütün sətirlərin cəmidir.

**İcazə** · `pos_cash_movements.read`

Query: `page`, `per_page`, `register_id`, `client_shift_id`, `direction`. Filterlər: `filter[occurred_at][from]`, `filter[occurred_at][to]`, `filter[register_id]`, `filter[direction]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "direction": "withdraw",
    "filter[occurred_at][from]": "2026-12-20",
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
  "message": null,
  "data": [
    {
      "id": "11111111-1111-4111-8111-111111111111",
      "operation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
      "direction": "withdraw",
      "amount": "40.0000",
      "state": "posted",
      "occurred_at": "2026-12-20T18:10:00+04:00",
      "business_date": "2026-12-20T00:00:00+04:00",
      "note": "İnkassasiya",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "register_id": "22222222-2222-4222-8222-222222222222",
      "register_name": "Kassa 1",
      "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "pos_shift_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "cash_reason_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
      "reason_name": "İnkassasiya",
      "cash_account_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
      "counterpart_account_id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
      "currency_id": "66666666-6666-4666-8666-666666666666"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/pos-cash-movements?page=1",
    "last": "https://<api-host>/api/v1/pos-cash-movements?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1,
    "totals": {
      "amount": "40.0000"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.

### POS kassa hərəkətini oxu

**Endpoint** · `GET /api/v1/pos-cash-movements/{id}`

Bir hərəkəti kassa, səbəb və növbə məlumatı ilə qaytarır.

**İcazə** · `pos_cash_movements.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "id": "11111111-1111-4111-8111-111111111111"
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
    "id": "11111111-1111-4111-8111-111111111111",
    "operation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "direction": "withdraw",
    "amount": "40.0000",
    "state": "posted",
    "occurred_at": "2026-12-20T18:10:00+04:00",
    "business_date": "2026-12-20T00:00:00+04:00",
    "note": "İnkassasiya",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "register_id": "22222222-2222-4222-8222-222222222222",
    "register_name": "Kassa 1",
    "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "pos_shift_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
    "cash_reason_id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
    "reason_name": "İnkassasiya",
    "cash_account_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "counterpart_account_id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
    "currency_id": "66666666-6666-4666-8666-666666666666",
    "register": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Kassa 1"
    },
    "reason": {
      "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
      "name": "İnkassasiya",
      "code": "INKASSO",
      "counterpart_account_id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
      "counterpart_account_name": "Yolda olan pul vəsaitləri",
      "counterpart_account": {
        "id": "ffffffff-ffff-4fff-8fff-ffffffffffff",
        "name": "Yolda olan pul vəsaitləri",
        "code": "225"
      }
    },
    "shift": {
      "id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
      "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "state": "closed",
      "reconciliation_state": "finalized"
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — hərəkət tapılmır və ya token-in filialına aid deyil.
