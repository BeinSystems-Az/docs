---
sidebar_position: 3
title: Əsas vəsait hesabatları
---

# Əsas vəsait hesabatları

Əsas vəsaitlərin reyestri, dövr üzrə hərəkəti, satılan vəsaitlər, bir vəsaitin hərəkət kartı, amortizasiya cədvəli və amortizasiyanın sınaq hesablaması. Hamısı yalnız oxuyur, heç nəyi dəyişmir.

:::info Kontekst
Integration token · `fixed_assets.read`
:::

Tarixlər `YYYY-MM-DD` formatındadır. Məbləğlər 4 onluq dəqiqliklə qaytarılır. `meta.totals.values` sütunlar üzrə cəmləri verir.

## Endpointlər

### Reyestr

**Endpoint** · `GET /api/v1/fixed-assets/reports/register`

Seçilmiş tarixə hər əsas vəsaitin ilkin dəyərini, yığılmış amortizasiyasını, qalıq dəyərini, yerləşdiyi anbarı və cavabdeh əməkdaşı qaytarır.

**İcazə** · `fixed_assets.read`

| Parametr | Tip | Məna |
| --- | --- | --- |
| `as_of_date` | date | Vəziyyət tarixi. Default bu gün. |
| `book` | enum | `financial` (default) və ya `tax`. |
| `category_id` | UUID | Kateqoriya. |
| `state` | enum | `draft`, `active`, `conserved`, `sold`, `scrapped`. |
| `owner_id` | UUID | Cavabdeh əməkdaş. |
| `placement_stock_id` | UUID | Yerləşdiyi anbar. |
| `value_filter` | enum | `all`, `zero`, `nonzero`, `writeoff`. |

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "as_of_date": "2026-12-21",
    "book": "financial",
    "state": "active"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "as_of_date": "2026-12-21",
    "rows": [
      {
        "id": "11111111-1111-4111-8111-111111111111",
        "code": "ƏV-0001",
        "name": "Noutbuk",
        "category_name": "Kompüter avadanlığı",
        "branch_name": "Mərkəz",
        "stock_name": "Ofis",
        "owner_id": "22222222-2222-4222-8222-222222222222",
        "owner_name": "Əli Məmmədov",
        "acquisition_date": "2026-01-10",
        "in_service_date": "2026-01-15",
        "handed_over_date": "2026-01-15",
        "cost": "2000.0000",
        "accumulated_depreciation": "450.0000",
        "carrying_amount": "1550.0000",
        "state": "active"
      }
    ],
    "totals": {
      "cost": "2000.0000",
      "accumulated_depreciation": "450.0000",
      "carrying_amount": "1550.0000"
    },
    "columns": {
      "code": "Inventar nömrəsi",
      "name": "Əsas vəsait",
      "cost": "İlkin dəyər",
      "accumulated_depreciation": "Yığılmış amortizasiya",
      "carrying_amount": "Qalıq dəyəri"
    },
    "meta": {
      "totals": {
        "values": { "cost": "2000.0000", "accumulated_depreciation": "450.0000", "carrying_amount": "1550.0000" },
        "by_currency": []
      }
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur · `403` — icazə yoxdur · `422` — parametr yanlışdır.

### Dövr üzrə reyestr

**Endpoint** · `GET /api/v1/fixed-assets/report`

Hər əsas vəsait üçün dövrün (çox illik dövrdə hər il üçün ayrıca) başlanğıc qalığını, daxilolmaları, satılan və silinən hissəni, amortizasiyanı və son qalığı qaytarır. Maliyyə uçotu üzrə hesablanır.

**İcazə** · `fixed_assets.read`. Dəyər sahələrinə giriş məhdudlaşdırılıbsa `403`.

| Parametr | Tip | Məna |
| --- | --- | --- |
| `date_from` | date | Zəruri. |
| `date_to` | date | Zəruri; `date_from`-dan kiçik ola bilməz. |
| `category_id` | UUID | Kateqoriya. |

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-31"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-31",
    "rows": [
      {
        "id": "11111111-1111-4111-8111-111111111111:2026-01-01",
        "period": "2026-01-01 — 2026-12-31",
        "code": "ƏV-0001",
        "name": "Noutbuk",
        "category_name": "Kompüter avadanlığı",
        "account_code": "111 — Torpaq, tikili və avadanlıqlar",
        "opening_cost": "0.0000",
        "opening_depreciation": "0.0000",
        "opening_balance": "0.0000",
        "additions": "2000.0000",
        "sales": "0.0000",
        "scraps": "0.0000",
        "depreciation": "450.0000",
        "closing_cost": "2000.0000",
        "closing_depreciation": "450.0000",
        "closing_balance": "1550.0000"
      }
    ],
    "columns": [
      { "key": "period", "label": "Dövr", "type": "text", "show": 1 },
      { "key": "additions", "label": "Daxilolma və əlavələr", "type": "money", "show": 1 },
      { "key": "closing_balance", "label": "Son qalıq", "type": "money", "show": 1 }
    ],
    "period_totals": [
      { "period": "2026-01-01 — 2026-12-31", "values": { "additions": "2000.0000", "depreciation": "450.0000", "closing_balance": "1550.0000" } }
    ],
    "meta": {
      "totals": { "values": { "additions": "2000.0000", "depreciation": "450.0000", "closing_balance": "1550.0000" }, "by_currency": [] }
    }
  }
}
```

Dövr bir ildən çoxdursa, `meta.totals` yalnız hərəkətləri (`additions`, `sales`, `scraps`, `depreciation`) cəmləyir; qalıqlar `period_totals`-dadır. Nəticə 10 000 sətirlə məhdudlaşır.

**Xətalar** · `401` · `403` · `422` — tarix yoxdur, formatı yanlışdır və ya nəticə çox böyükdür (filtri daraldın).

### Satılmış əsas vəsaitlər

**Endpoint** · `GET /api/v1/fixed-assets/reports/sold`

Dövr ərzində satılan əsas vəsaitləri satış məbləği, satış anındakı qalıq dəyəri və mənfəət/zərərlə qaytarır.

**İcazə** · `fixed_assets.read`

Parametrlər: `date_from` (zəruri), `date_to` (zəruri), `category_id`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-21"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-21",
    "rows": [
      {
        "id": "33333333-3333-4333-8333-333333333333",
        "fixed_asset_id": "11111111-1111-4111-8111-111111111111",
        "code": "ƏV-0002",
        "name": "Printer",
        "category_name": "Ofis avadanlığı",
        "acquisition_date": "2024-03-01",
        "in_service_date": "2024-03-05",
        "sale_date": "2026-11-20",
        "document_name": "SR-0042",
        "customer_name": "Müştəri MMC",
        "sale_amount": "300.0000",
        "carrying_amount": "250.0000",
        "gain_loss": "50.0000"
      }
    ],
    "columns": {
      "sale_date": "Satış tarixi",
      "sale_amount": "Satış məbləği",
      "gain_loss": "Mənfəət / zərər"
    },
    "meta": {
      "totals": { "values": { "sale_amount": "300.0000", "carrying_amount": "250.0000", "gain_loss": "50.0000" }, "by_currency": [] }
    }
  }
}
```

**Xətalar** · `401` · `403` · `422` — tarix yoxdur və ya formatı yanlışdır.

### Əsas vəsaitin hərəkət kartı

**Endpoint** · `GET /api/v1/fixed-assets/reports/movements`

Bir əsas vəsaitin dövr üzrə bütün hadisələrini (alış, uçota alınma, yerdəyişmə, əməkdaşa təhvil, əlavə xərc, amortizasiya, satış, silinmə) başlanğıc və son qalıqla qaytarır.

**İcazə** · `fixed_assets.read`

| Parametr | Tip | Məna |
| --- | --- | --- |
| `fixed_asset_id` | UUID | Zəruri. |
| `date_from`, `date_to` | date | Zəruri. |
| `book` | enum | `financial` (default) və ya `tax`. |

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "fixed_asset_id": "11111111-1111-4111-8111-111111111111",
    "date_from": "2026-01-01",
    "date_to": "2026-12-21",
    "book": "financial"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "book": "financial",
    "rows": [
      {
        "id": "opening-balance",
        "date": "2026-01-01",
        "kind": "Dövrün əvvəlinə qalıq",
        "code": "ƏV-0001",
        "name": "Noutbuk",
        "cost": "0.0000",
        "accumulated_depreciation": "0.0000",
        "carrying_amount": "0.0000"
      },
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "date": "2026-01-31",
        "kind": "Amortizasiya",
        "document_name": "AM-2026-01",
        "source_id": "55555555-5555-4555-8555-555555555555",
        "journal_entry_id": "66666666-6666-4666-8666-666666666666",
        "addition": "0.0000",
        "disposal": "0.0000",
        "depreciation": "37.5000",
        "write_off": "0.0000",
        "depreciation_total": "37.5000",
        "cost": "2000.0000",
        "accumulated_depreciation": "37.5000",
        "carrying_amount": "1962.5000",
        "branch_name": "Mərkəz",
        "stock_name": "Ofis"
      },
      {
        "id": "closing-balance",
        "date": "2026-12-21",
        "kind": "Dövrün sonuna qalıq",
        "code": "ƏV-0001",
        "name": "Noutbuk",
        "cost": "2000.0000",
        "accumulated_depreciation": "450.0000",
        "carrying_amount": "1550.0000"
      }
    ],
    "opening": { "cost": "0.0000", "accumulated_depreciation": "0.0000", "carrying_amount": "0.0000" },
    "closing": { "cost": "2000.0000", "accumulated_depreciation": "450.0000", "carrying_amount": "1550.0000" },
    "currency": { "code": "AZN", "symbol": "₼" },
    "columns": {
      "date": "Tarix",
      "document_name": "Sənəd",
      "kind": "Əməliyyat",
      "addition": "Daxilolma",
      "disposal": "Uçotdan çıxma",
      "depreciation_total": "Amortizasiya",
      "carrying_amount": "Qalıq dəyəri"
    },
    "meta": {
      "totals": { "values": { "addition": "2000.0000", "disposal": "0.0000", "depreciation": "450.0000", "write_off": "0.0000", "depreciation_total": "450.0000", "sale_amount": "0.0000" }, "by_currency": [] }
    }
  }
}
```

İlk və son sətir (`opening-balance`, `closing-balance`) dövrün qalıqlarıdır. `kind` oxunaqlı əməliyyat adıdır.

**Xətalar** · `401` · `403` · `404` — əsas vəsait tapılmadı · `422` — parametr yanlışdır.

### Amortizasiya cədvəli

**Endpoint** · `GET /api/v1/fixed-assets/reports/depreciation-schedule`

Dövr üzrə hər vəsaitin aylıq amortizasiya sətirlərini və vəziyyətini qaytarır.

**İcazə** · `fixed_assets.read`

| Parametr | Tip | Məna |
| --- | --- | --- |
| `date_from`, `date_to` | date | Zəruri. |
| `state` | enum | `planned`, `posted`, `cancelled`. |
| `category_id` | UUID | Kateqoriya. |

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-31",
    "state": "posted"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-31",
    "rows": [
      {
        "id": "44444444-4444-4444-8444-444444444444",
        "fixed_asset_id": "11111111-1111-4111-8111-111111111111",
        "asset_code": "ƏV-0001",
        "asset_name": "Noutbuk",
        "period_date": "2026-01-31",
        "amount": 37.5,
        "state": "posted",
        "journal_entry_id": "66666666-6666-4666-8666-666666666666"
      }
    ],
    "meta": {
      "totals": { "values": { "amount": "37.5000" }, "by_currency": [] }
    },
    "total": 37.5
  }
}
```

**Xətalar** · `401` · `403` · `422` — tarix yoxdur və ya yanlışdır.

### Amortizasiyanın sınaq hesablaması

**Endpoint** · `POST /api/v1/fixed-assets/reports/preview`

Seçilmiş dövr üçün amortizasiyanı aylar üzrə hesablayır, amma heç bir sənəd və ya yazılış yaratmır.

**İcazə** · `fixed_assets.read`

| Body field | Tip | Məna |
| --- | --- | --- |
| `date_from` | date | Zəruri. |
| `date_to` | date | Zəruri; `date_from` ilə eyni təqvim ilində olmalıdır. |
| `book` | enum | Zəruri: `financial` və ya `tax`. |
| `category_id` | UUID | Bir kateqoriya. |
| `category_ids` | UUID[] | Bir neçə kateqoriya. |
| `fixed_asset_id` | UUID | Yalnız bir vəsait. |
| `method` | enum | `declining_balance` və ya `straight_line`. |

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
    "date_from": "2026-01-01",
    "date_to": "2026-12-31",
    "book": "financial",
    "category_ids": ["77777777-7777-4777-8777-777777777777"]
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Sınaq hesablaması hazırdır. Mühasibat yazılışı yaradılmayıb.",
  "data": {
    "parameters": {
      "year": 2026,
      "date_from": "2026-01-01",
      "date_to": "2026-12-31",
      "book": "financial",
      "category_ids": ["77777777-7777-4777-8777-777777777777"]
    },
    "rows": [
      {
        "fixed_asset_id": "11111111-1111-4111-8111-111111111111",
        "code": "ƏV-0001",
        "name": "Noutbuk",
        "acquisition_date": "2026-01-10",
        "in_service_date": "2026-01-15",
        "cost": "2000.0000",
        "opening_balance": "2000.0000",
        "method": "straight_line",
        "annual_rate": "25",
        "annual_amount": "450.0000",
        "write_off": "0.0000",
        "closing_balance": "1550.0000",
        "eligible": true,
        "month_1": "37.5000",
        "month_2": "37.5000"
      }
    ],
    "columns": {
      "name": "Əsas vəsait",
      "opening_balance": "Dövrün əvvəlinə qalıq",
      "annual_amount": "Dövrün amortizasiyası",
      "closing_balance": "Dövrün sonuna qalıq"
    },
    "monthly_columns": {
      "name": "Əsas vəsait",
      "opening_balance": "Dövrün əvvəlinə qalıq",
      "month_1": "Yanvar",
      "month_2": "Fevral",
      "annual_amount": "Dövrün amortizasiyası",
      "closing_balance": "Dövrün sonuna qalıq"
    },
    "meta": {
      "totals": { "values": { "opening_balance": "2000.0000", "annual_amount": "450.0000", "write_off": "0.0000", "closing_balance": "1550.0000" }, "by_currency": [] }
    }
  }
}
```

`month_1` … `month_12` — ayın amortizasiya məbləğidir; yalnız dövrə düşən aylar `monthly_columns`-da göstərilir. Vergi uçotunda (`tax`) ilin sonunda qalıq dəyəri kiçik olan vəsait `write_off` ilə tam silinə bilər.

**Xətalar** · `401` · `403` · `422` — parametr yanlışdır, tarixlər eyni ildə deyil və ya `Idempotency-Key` yoxdur.
