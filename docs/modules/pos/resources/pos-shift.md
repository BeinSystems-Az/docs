---
sidebar_position: 8
title: POS növbələri
---

# POS növbələri

Kassada açılıb bağlanan iş növbələridir. Növbə satış, qaytarış və kassa hərəkətlərini birləşdirir və bağlananda kassadakı pulun uzlaşdırılması aparılır. API-dən yalnız oxunur.

:::info Kontekst
Integration token · `pos_shifts.read`
:::

| `state` | Mənası |
| --- | --- |
| `open` | Növbə açıqdır, kassa əməliyyat qəbul edir. |
| `closed` | Növbə bağlanıb. |

| `reconciliation_state` | Mənası |
| --- | --- |
| `pending` | Uzlaşdırma gözləyir (növbənin bütün əməliyyatları hələ gəlməyib və ya emal olunmayıb). |
| `finalized` | POS və ERP rəqəmləri uzlaşdırılıb. |
| `review_required` | Fərq və ya problem var; `review_issues`-a baxın. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Növbənin ERP identifikatorudur. |
| `client_shift_id` | UUID | Cihazdakı növbə ID-sidir; satış və qaytarışlarda da gəlir. |
| `branch_id` / `branch_name` | UUID / string | Filial. |
| `register_id` / `register_name` | UUID / string | [Kassa](./pos-register). |
| `user_id` | UUID/null | Növbəni açan istifadəçi. |
| `opened_by_name` / `closed_by_name` | string/null | Növbəni açan/bağlayan şəxsin adı (siyahıda). |
| `state` | enum | Növbənin vəziyyəti. |
| `reconciliation_state` | enum | Uzlaşdırmanın vəziyyəti. |
| `opened_at` / `closed_at` | datetime/null | Açılma və bağlanma vaxtı. |
| `reconciled_at` | datetime/null | Uzlaşdırmanın tamamlandığı vaxt. |
| `opening_cash` | decimal string | Açılışda kassadakı nağd. |
| `counted_cash` | decimal string/null | Bağlanışda sayılmış nağd. |
| `pos_expected_cash` / `pos_variance` | decimal string/null | POS-un hesabladığı gözlənilən nağd və fərq. |
| `erp_expected_cash` / `erp_variance` | decimal string/null | ERP-nin hesabladığı gözlənilən nağd və fərq. |
| `pos_totals` / `pos_payment_totals` | object/null | POS-un göndərdiyi yekunlar və ödəniş tipləri üzrə cəmlər. |
| `erp_totals` / `erp_payment_totals` | object/null | ERP-də qeydə alınmış yekunlar və ödəniş tipləri üzrə cəmlər. |
| `operation_manifest` | object/null | Bağlanışda cihazın bildirdiyi növbə əməliyyatlarının siyahısı. |
| `pending_operations` | array/null | Hələ ERP-yə çatmamış əməliyyatlar. |
| `review_issues` | array/null | Uzlaşdırmada tapılan problemlər. |

## Endpointlər

### POS növbələri siyahısını al

**Endpoint** · `GET /api/v1/pos-shifts`

Növbələri səhifələnmiş qaytarır: əvvəlcə açıq növbələr, sonra bağlanma vaxtına görə ən yenisi.

**İcazə** · `pos_shifts.read`

Query: `page`, `per_page`, `register_id`, `client_shift_id`. Filterlər: `filter[opened_at][from|to]`, `filter[closed_at][from|to]`, `filter[state]`, `filter[reconciliation_state]`, `filter[register_id]`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "filter[closed_at][from]": "2026-12-20",
    "filter[reconciliation_state]": "finalized",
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
      "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəz filialı",
      "register_id": "22222222-2222-4222-8222-222222222222",
      "register_name": "Kassa 1",
      "user_id": "33333333-3333-4333-8333-333333333333",
      "opened_by_name": "Aysel Məmmədova",
      "closed_by_name": "Aysel Məmmədova",
      "state": "closed",
      "reconciliation_state": "finalized",
      "opened_at": "2026-12-20T09:00:00+04:00",
      "closed_at": "2026-12-20T21:00:00+04:00",
      "reconciled_at": "2026-12-20T21:01:00+04:00",
      "opening_cash": "100.0000",
      "counted_cash": "1250.0000",
      "pos_expected_cash": "1250.0000",
      "pos_variance": "0.0000",
      "erp_expected_cash": "1250.0000",
      "erp_variance": "0.0000"
    }
  ],
  "links": {
    "first": "https://<api-host>/api/v1/pos-shifts?page=1",
    "last": "https://<api-host>/api/v1/pos-shifts?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur.

### POS növbəsini oxu

**Endpoint** · `GET /api/v1/pos-shifts/{id}`

Bir növbəni onun satışları, qaytarışları, kassa hərəkətləri və ödənişləri ilə qaytarır.

**İcazə** · `pos_shifts.read`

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
    "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "register_id": "22222222-2222-4222-8222-222222222222",
    "register": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Kassa 1"
    },
    "user_id": "33333333-3333-4333-8333-333333333333",
    "user": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel",
      "surname": "Məmmədova"
    },
    "state": "closed",
    "reconciliation_state": "finalized",
    "opened_at": "2026-12-20T09:00:00+04:00",
    "closed_at": "2026-12-20T21:00:00+04:00",
    "opening_cash": "100.0000",
    "counted_cash": "1250.0000",
    "pos_expected_cash": "1250.0000",
    "pos_variance": "0.0000",
    "erp_expected_cash": "1250.0000",
    "erp_variance": "0.0000",
    "review_issues": [],
    "sales": [
      {
        "id": "55555555-5555-4555-8555-555555555555",
        "pos_shift_id": "11111111-1111-4111-8111-111111111111",
        "operation_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "receipt_number": "K1-000125",
        "amount_total": "30.0000",
        "owner_id": "77777777-7777-4777-8777-777777777777"
      }
    ],
    "returns": [],
    "cash_movements": [
      {
        "id": "66666666-6666-4666-8666-666666666666",
        "pos_shift_id": "11111111-1111-4111-8111-111111111111",
        "operation_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "direction": "withdraw",
        "amount": "50.0000"
      }
    ],
    "pos_payments": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — növbə tapılmır və ya token-in filialına aid deyil.

### POS növbəsinin Z-hesabatını al

**Endpoint** · `GET /api/v1/pos-shifts/{id}/z-report`

Növbənin yekun hesabatını qaytarır: satış və qaytarışların sayı, məbləği və ödəniş tipləri üzrə bölgüsü, kassa mədaxil/məxaric cəmləri, nağd uzlaşdırması və növbənin əməliyyatları.

**İcazə** · `pos_shifts.read`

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
    "shift_id": "11111111-1111-4111-8111-111111111111",
    "client_shift_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "opened_at": "2026-12-20T09:00:00+04:00",
    "closed_at": "2026-12-20T21:00:00+04:00",
    "state": "closed",
    "reconciliation_state": "finalized",
    "user_id": "33333333-3333-4333-8333-333333333333",
    "user": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel",
      "surname": "Məmmədova"
    },
    "branch": {
      "id": "44444444-4444-4444-8444-444444444444",
      "name": "Mərkəz filialı",
      "code": "MRK"
    },
    "register": {
      "id": "22222222-2222-4222-8222-222222222222",
      "name": "Kassa 1"
    },
    "opened_by": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel",
      "surname": "Məmmədova"
    },
    "closed_by": {
      "id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel",
      "surname": "Məmmədova"
    },
    "summary": {
      "sales": {
        "count": 42,
        "amount": "1260.0000",
        "payment_types": [
          {
            "payment_type_id": "88888888-8888-4888-8888-888888888888",
            "name": "Nağd",
            "count": 30,
            "amount": "1200.0000"
          },
          {
            "payment_type_id": "99999999-9999-4999-8999-999999999999",
            "name": "Bank kartı",
            "count": 12,
            "amount": "60.0000"
          }
        ]
      },
      "returns": {
        "count": 1,
        "amount": "10.0000",
        "payment_types": [
          {
            "payment_type_id": "88888888-8888-4888-8888-888888888888",
            "name": "Nağd",
            "count": 1,
            "amount": "10.0000"
          }
        ]
      },
      "cash_deposits": {
        "count": 0,
        "amount": "0.0000"
      },
      "cash_withdrawals": {
        "count": 1,
        "amount": "40.0000"
      }
    },
    "opening_cash": "100.0000",
    "counted_cash": "1250.0000",
    "pos_expected_cash": "1250.0000",
    "erp_expected_cash": "1250.0000",
    "pos_variance": "0.0000",
    "erp_variance": "0.0000",
    "pos_payment_totals": {},
    "erp_payment_totals": {},
    "erp_totals": {},
    "operation_manifest": {},
    "pending_operations": [],
    "review_issues": [],
    "operations": {
      "sales": [],
      "returns": [],
      "cash_movements": [],
      "payments": []
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `404` — növbə tapılmır və ya token-in filialına aid deyil.
