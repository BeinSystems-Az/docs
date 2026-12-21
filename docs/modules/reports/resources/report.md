---
sidebar_position: 4
title: Maliyyə hesabatları
---

# Maliyyə hesabatları

Baş kitab əsasında hazırlanan dövriyyə-saldo, hesab kartı, balans və mənfəət-zərər hesabatları. Hamısı yalnız oxuyur.

:::info Kontekst
Integration token · `reports.read`
:::

Nəticə token istifadəçisinin icazəli olduğu filiallar üzrə hesablanır. Hər hesabat yalnız aşağıda göstərilən query parametrlərini qəbul edir; tanınmayan parametr `422` qaytarır.

## Ümumi query parametrləri

| Parametr | Tip | Məna |
| --- | --- | --- |
| `date_from` | date | Dövrün başlanğıcı. |
| `date_to` | date | Dövrün sonu; `date_from`-dan kiçik ola bilməz. |
| `posted` | boolean | Yalnız təsdiqlənmiş yazılışlar. Default `true`. |
| `page`, `per_page` | integer | `per_page` maks. 1000. |

## Cavab quruluşu

| Field | Tip | Məna |
| --- | --- | --- |
| `report` | object | `key`, `title`, `category`, `type`. |
| `columns` | array | Sütunlar: `key`, `label`, `type` (`text`, `date`, `money`, `percentage`), `align`. |
| `rows` | array | Sətirlər. Hər sətirdə `key`, `label`, `item_type`, `level`, `parent_key`, `values`, `drilldown` və sütun dəyərləri var. |
| `totals` | object | Hesabat üzrə yekunlar. |
| `filters` | object | Tətbiq olunmuş filtrlər. |
| `warnings`, `context_notices` | array | Nəticəni şərh etmək üçün xəbərdarlıq və izahlar. |
| `currency` | object | Əsas valyuta: `code`, `symbol`. |
| `generated_at` | datetime | Hesabatın hazırlanma vaxtı. |
| `meta.totals.values` | object | Yekunlar; response-un yuxarı səviyyəsində də `meta` kimi təkrarlanır. |

Məbləğlər 4 onluq dəqiqliklə qaytarılır.

## Endpointlər

### Dövriyyə-saldo cədvəli

**Endpoint** · `GET /api/v1/reports/trial-balance`

Hər hesab üzrə başlanğıc, dövr və son debet/kredit qalıqlarını qaytarır. Tarix göndərilməsə dövr ilin əvvəlindən bu günə qədər götürülür.

**İcazə** · `reports.read`

Əlavə parametrlər: `account_group` (`asset`, `liability`, `equity`, `income`, `expense`, `other`), `account_id`, `account_ids[]`, `show_zero_balances` (boolean).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_from": "2026-01-01",
    "date_to": "2026-12-21",
    "account_group": "asset",
    "show_zero_balances": false
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Dövriyyə-qalıq cədvəli uğurla hazırlandı.",
  "data": {
    "report": { "key": "trial-balance", "title": "Dövriyyə-saldo cədvəli", "category": "ledger", "type": "ledger" },
    "columns": [
      { "key": "label", "label": "Hesab", "type": "text", "align": "left" },
      { "key": "opening_debit", "label": "Başlanğıc debet", "type": "money", "align": "right" },
      { "key": "closing_credit", "label": "Son kredit", "type": "money", "align": "right" }
    ],
    "rows": [
      {
        "key": "account_11111111-1111-4111-8111-111111111111",
        "label": "221 Kassa",
        "item_type": "account",
        "level": 0,
        "parent_key": null,
        "values": { "code": "221", "name": "Kassa", "internal_group": "asset", "opening_debit": 1000, "opening_credit": 0, "period_debit": 500, "period_credit": 300, "closing_debit": 1200, "closing_credit": 0 },
        "drilldown": { "report_key": "account-card", "account_id": "11111111-1111-4111-8111-111111111111", "account_code": "221", "internal_group": "asset" },
        "code": "221",
        "name": "Kassa",
        "internal_group": "asset",
        "opening_debit": 1000,
        "opening_credit": 0,
        "period_debit": 500,
        "period_credit": 300,
        "closing_debit": 1200,
        "closing_credit": 0
      }
    ],
    "totals": { "opening_debit": 1000, "opening_credit": 0, "period_debit": 500, "period_credit": 300, "closing_debit": 1200, "closing_credit": 0 },
    "meta": { "totals": { "values": { "closing_debit": 1200, "closing_credit": 0 }, "by_currency": [] } },
    "filters": { "date_from": "2026-01-01", "date_to": "2026-12-21", "posted": true, "show_zero_balances": false, "account_group": "asset" },
    "warnings": [],
    "context_notices": [],
    "currency": { "code": "AZN", "symbol": "₼" },
    "generated_at": "2026-12-21T10:00:00+04:00"
  },
  "meta": { "totals": { "values": { "closing_debit": 1200, "closing_credit": 0 }, "by_currency": [] } }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur · `403` — icazə yoxdur · `422` — parametr yanlışdır və ya tanınmır.

### Hesab kartı

**Endpoint** · `GET /api/v1/reports/account-card`

Bir hesabın dövr üzrə yazılışlarını müxbir hesab, tərəf-müqabil və yekun qalıqla birlikdə qaytarır.

**İcazə** · `reports.read`

Əlavə parametr: `account_id` (UUID, zəruri).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "account_id": "11111111-1111-4111-8111-111111111111",
    "date_from": "2026-12-01",
    "date_to": "2026-12-21"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Hesab kartı uğurla hazırlandı.",
  "data": {
    "report": { "key": "account-card", "title": "Hesab kartı", "category": "ledger", "type": "ledger" },
    "account": { "id": "11111111-1111-4111-8111-111111111111", "code": "221", "name": "Kassa" },
    "columns": [
      { "key": "date", "label": "Tarix", "type": "date", "align": "left" },
      { "key": "ref", "label": "Sənəd nömrəsi", "type": "text", "align": "left" },
      { "key": "counterpart_account", "label": "Müxbir hesab", "type": "text", "align": "left" },
      { "key": "partner", "label": "Tərəf müqabil", "type": "text", "align": "left" },
      { "key": "description", "label": "Açıqlama", "type": "text", "align": "left" },
      { "key": "debit", "label": "Debet", "type": "money", "align": "right" },
      { "key": "credit", "label": "Kredit", "type": "money", "align": "right" },
      { "key": "ending_balance", "label": "Yekun qalıq", "type": "money", "align": "right" }
    ],
    "rows": [
      {
        "key": "journal_correspondence_22222222-2222-4222-8222-222222222222",
        "label": "SR-0001",
        "item_type": "movement",
        "level": 0,
        "parent_key": null,
        "drilldown": {
          "journal_entry_id": "33333333-3333-4333-8333-333333333333",
          "source_type": "sale_receipt",
          "source_id": "44444444-4444-4444-8444-444444444444"
        },
        "journal_entry_id": "33333333-3333-4333-8333-333333333333",
        "date": "2026-12-05",
        "ref": "SR-0001",
        "counterpart_account": "601 Satış",
        "partner": "Müştəri MMC",
        "partner_id": "55555555-5555-4555-8555-555555555555",
        "description": "Satış",
        "debit": 200,
        "credit": 0,
        "ending_balance": 1200
      }
    ],
    "totals": { "opening_balance": 1000, "debit": 200, "credit": 0, "period_balance": 200, "closing_balance": 1200 },
    "filters": { "account_id": "11111111-1111-4111-8111-111111111111", "date_from": "2026-12-01", "date_to": "2026-12-21", "posted": true },
    "warnings": [],
    "context_notices": [],
    "currency": { "code": "AZN", "symbol": "₼" },
    "generated_at": "2026-12-21T10:00:00+04:00"
  }
}
```

**Xətalar** · `401` · `403` · `422` — `account_id` yoxdur, hesab tapılmadı və ya parametr tanınmır.

### Balans

**Endpoint** · `GET /api/v1/reports/balance-sheet`

`date_to` tarixinə (göndərilməsə bu günə) aktiv, öhdəlik və kapital maddələrini bir il əvvəlki tarixlə müqayisədə qaytarır. Sətirlər iyerarxikdir: alt maddələr `children` massivindədir.

**İcazə** · `reports.read`

Əlavə parametr: `show_zero_balances` (boolean).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "date_to": "2026-12-21"
  },
  "body": {}
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Mühasibat balansı uğurla hazırlandı.",
  "data": {
    "report": { "key": "balance-sheet", "title": "Balans hesabatı", "category": "statement", "type": "statement" },
    "columns": [
      { "key": "item_name", "label": "Maddənin / Qrupun adı", "type": "text", "align": "left" },
      { "key": "item_code", "label": "Maddə kodu", "type": "text", "align": "left" },
      { "key": "current_period", "label": "Cari dövr", "type": "money", "align": "right" },
      { "key": "previous_period", "label": "Əvvəlki dövr", "type": "money", "align": "right" },
      { "key": "change", "label": "Dəyişmə (Δ)", "type": "money", "align": "right" },
      { "key": "change_percent", "label": "Dəyişmə (%)", "type": "percentage", "align": "right" }
    ],
    "rows": [
      {
        "key": "statement_assets",
        "label": "Aktivlər",
        "item_type": "section",
        "level": 0,
        "parent_key": null,
        "item_name": "Aktivlər",
        "item_code": "1.0",
        "current_period": 5000,
        "previous_period": 4000,
        "change": 1000,
        "change_percent": 25,
        "children": []
      }
    ],
    "totals": {
      "assets": 5000,
      "liabilities": 2000,
      "equity": 3000,
      "total_liabilities_equity": 5000,
      "previous_assets": 4000,
      "previous_total_liabilities_equity": 4000,
      "equation_difference": 0,
      "equation_check_passed": true
    },
    "recognition_method": "accrual",
    "income_expense_recognition_method": "accrual",
    "filters": { "date_to": "2026-12-21", "posted": true, "show_zero_balances": false },
    "warnings": [],
    "context_notices": [],
    "currency": { "code": "AZN", "symbol": "₼" },
    "generated_at": "2026-12-21T10:00:00+04:00"
  }
}
```

**Xətalar** · `401` · `403` · `422` — parametr yanlışdır və ya tanınmır.

### Mənfəət və zərər

**Endpoint** · `GET /api/v1/reports/profit-loss`

Dövr üzrə gəlir və xərc maddələrini əvvəlki ilin eyni dövrü ilə müqayisədə qaytarır. `date_from` göndərilməsə ilin əvvəli, `date_to` göndərilməsə bu gün götürülür. Gəlir və xərclər təşkilatın seçdiyi metodla (`accrual` və ya `cash`) tanınır.

**İcazə** · `reports.read`

Əlavə parametr: `show_zero_balances` (boolean).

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
  "message": "Mənfəət və Zərər hesabatı uğurla hazırlandı.",
  "data": {
    "report": { "key": "profit-loss", "title": "Mənfəət və Zərər hesabatı", "category": "statement", "type": "statement" },
    "columns": [
      { "key": "item_name", "label": "Maddənin / Qrupun adı", "type": "text", "align": "left" },
      { "key": "current_period", "label": "Cari dövr", "type": "money", "align": "right" },
      { "key": "previous_period", "label": "Əvvəlki dövr", "type": "money", "align": "right" }
    ],
    "rows": [
      {
        "key": "statement_revenue",
        "label": "Gəlirlər",
        "item_type": "section",
        "level": 0,
        "parent_key": null,
        "item_name": "Gəlirlər",
        "item_code": "1.0",
        "current_period": 12000,
        "previous_period": 10000,
        "change": 2000,
        "change_percent": 20,
        "children": []
      }
    ],
    "totals": {
      "net_profit_loss": 3000,
      "previous_net_profit_loss": 2500,
      "period_from": "2026-01-01",
      "period_to": "2026-12-21",
      "previous_period_from": "2025-01-01",
      "previous_period_to": "2025-12-21",
      "recognition_method": "accrual",
      "previous_recognition_method": "accrual"
    },
    "recognition_method": "accrual",
    "filters": { "date_from": "2026-01-01", "date_to": "2026-12-21", "posted": true, "show_zero_balances": false },
    "warnings": [],
    "context_notices": [
      { "type": "info", "title": "Hesablama metodu aktivdir", "message": "Gəlir və xərclər sənədin və ya əməliyyatın tarixinə görə göstərilir. Ödəniş tarixi nəticəni dəyişmir." }
    ],
    "currency": { "code": "AZN", "symbol": "₼" },
    "generated_at": "2026-12-21T10:00:00+04:00"
  }
}
```

**Xətalar** · `401` · `403` · `422` — parametr yanlışdır və ya tanınmır.
