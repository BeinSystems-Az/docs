---
sidebar_position: 2
title: Public Store Checkout
---

# Public Store Checkout

Mağaza saytından səbəti sifariş kimi göndərir. Sifariş ERP-də `draft` vəziyyətində satış sifarişi kimi yaranır; müştəri telefon nömrəsinə görə tapılır, yoxdursa yeni müştəri yaradılır.

:::info Kontekst
Token tələb olunmur · `{store}` — mağazanın `slug` dəyəri · limit: dəqiqədə 10 checkout sorğusu · təkrar göndərişdən qorunma `checkout_token` ilə
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `checkout_token` | UUID | Səbətin unikal açarı. Eyni token ilə təkrar sorğu yeni sifariş yaratmır, mövcud sifarişi `200` ilə qaytarır. Zorunlu. |
| `name` | string | Müştərinin adı (maks. 100). Zorunlu. |
| `surname` | string/null | Müştərinin soyadı (maks. 100). |
| `phone` | string | Azərbaycan mobil nömrəsi (`+994XXXXXXXXX`, `0XXXXXXXXX` və ya 9 rəqəm). Zorunlu. |
| `email` | string/null | E-poçt (maks. 150). |
| `delivery_address` | string | Çatdırılma ünvanı (maks. 1000). Zorunlu. |
| `note` | string/null | Müştəri qeydi (maks. 1000). |
| `items` | array | 1–100 sətir. Zorunlu. |
| `items[].product_id` | UUID | Mağazada dərc edilmiş məhsul; sətirlərdə təkrarlanmamalıdır. |
| `items[].quantity` | decimal | Miqdar, `0`-dan böyük. |

Response: `id`, `number` (sifariş nömrəsi), `state`, `total_quantity`, `total_net`, `total_tax`, `total_gross`, `currency_code`, `currency_symbol`, `idempotent_replay` (təkrar sorğuda `true`), `created_at`.

## Endpointlər

### Sifariş göndər

**Endpoint** · `POST /api/store/v1/{store}/checkout`

Səbəti satış sifarişi kimi qeyd edir. Qiymətlər və stok server tərəfindən yoxlanılır.

**İcazə** · Public

**Request JSON**

```json
{
  "headers": {},
  "path": {
    "store": "numune-magaza"
  },
  "query": {},
  "body": {
    "checkout_token": "11111111-1111-4111-8111-111111111111",
    "name": "Nümunə",
    "surname": "Müştəri",
    "phone": "+994501234567",
    "email": "demo@example.test",
    "delivery_address": "Bakı, Nümunə küç. 1",
    "note": "Zəng edin",
    "items": [
      {
        "product_id": "44444444-4444-4444-8444-444444444444",
        "quantity": 2
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": "Sifarişiniz qəbul edildi.",
  "data": {
    "id": "88888888-8888-4888-8888-888888888888",
    "number": "SO-000123",
    "state": "draft",
    "total_quantity": "2.00000000",
    "total_net": "25.00",
    "total_tax": "0.00",
    "total_gross": "25.00",
    "currency_code": "AZN",
    "currency_symbol": "₼",
    "idempotent_replay": false,
    "created_at": "2026-09-22T10:30:00+04:00"
  }
}
```

Eyni `checkout_token` təkrar göndərilsə, `200`, `"message": "Sifariş artıq qəbul edilib."` və `"idempotent_replay": true` qaytarılır.

**Xətalar** · `404` — mağaza tapılmır; `422` — validation, telefon formatı səhvdir, məhsul mağazada satışda deyil və ya stok kifayət etmir; `429` — sorğu limiti aşılıb.
