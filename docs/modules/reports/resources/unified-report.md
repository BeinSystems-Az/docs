---
sidebar_position: 5
title: Vahid hesabat kataloqu
---

# Vahid hesabat kataloqu

İdarəetmə hesabatlarının (stok, satış, satınalma, borclar, maliyyə, idxal, rəhbərlik paneli) kataloqu və hər hesabatın icrası. Hər hesabat sabit `h-XXX` açarı ilə çağırılır. Hamısı yalnız oxuyur.

:::info Kontekst
Integration token · hesabata görə icazə (`reports.read`, `stock_reports.read`, `sale_receipts.read` və s.)
:::

Bu endpoint-lərin ümumi icazəsi yoxdur: hər hesabat öz mənbə resursunun `read` icazəsini tələb edir (məsələn `h-101` — `stock_reports.read`, `h-401` — `reports.read`). Bəzi hesabatlar bir neçə icazə tələb edir (məsələn `h-508` — `reports`, `purchase_receipts`, `stock_reports`). Kataloq yalnız token-in oxuya bildiyi və aktiv modullara aid hesabatları qaytarır. İcazə ilə gizlədilmiş sahələr nəticədən çıxarılır.

## Endpointlər

### Hesabat kataloqu

**Endpoint** · `GET /api/v1/reports`

Token üçün əlçatan hesabatları kateqoriyalar üzrə qaytarır.

**İcazə** · hər hesabat üçün onun tələb etdiyi `read` icazəsi; icazə olmayan hesabat siyahıda görünmür.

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
    "categories": [
      {
        "key": "warehouse-material",
        "tabs": [
          {
            "key": "h-101",
            "canonical_key": null,
            "category": "warehouse-material",
            "title": "Stok vəziyyəti və dəyəri",
            "description": "Məhsul və anbar üzrə faktiki, rezerv və sərbəst stok dəyəri.",
            "status": "active",
            "view": "report_h_101:list",
            "read_only": true,
            "row_drilldown": true,
            "kpi_interactive": false,
            "presentation": "table",
            "dynamic_columns": false,
            "group_key": null,
            "group_label": null,
            "column_groups": [],
            "mode_control": null,
            "questions": [
              { "title": "Anbarda nə qədər mal var və dəyəri nə qədərdir", "description": "Məhsul və anbar üzrə faktiki, rezerv və sərbəst stok dəyəri.", "query": {} }
            ]
          }
        ]
      }
    ]
  }
}
```

Kateqoriyalar: `warehouse-material`, `sales-analytics`, `procurement-supply`, `receivables-payables`, `finance-treasury`, `foreign-trade`, `executive-reports`. `questions[].query` — hesabatı həmin sual üçün çağırarkən göndəriləcək hazır parametrlərdir.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur · `403` — token-in heç bir filiala girişi yoxdur.

### Hesabatı icra et

**Endpoint** · `GET /api/v1/reports/{reportKey}`

Hesabatı verilmiş filtrlərlə hesablayır və sütunları, sətirləri, yekunları qaytarır. `reportKey` — `h-` və üç rəqəm (məsələn `h-101`).

**İcazə** · hesabatın tələb etdiyi `read` icazə(lər)i.

Query parametrləri hesabata görə dəyişir. Dəqiq siyahı cavabdakı `filters.fields` massivindədir (`key`, `label`, `type`, `options`, `value`). Ümumi parametrlər:

| Parametr | Tip | Məna |
| --- | --- | --- |
| `date_from`, `date_to` | date | Dövr. Göndərilməsə əksər hesabatlarda cari ayın əvvəlindən bu günə qədər götürülür. |
| `branch_id` | UUID | Filial. Token-in girişi olmayan filial `422` qaytarır. Göndərilməsə bütün icazəli filiallar. |
| `stock_id`, `product_id`, `category_id` | UUID | Stok hesabatlarında (`h-1xx`). |
| `partner_id` | UUID | Satış, satınalma və borc hesabatlarında. |
| `page`, `per_page` | integer | Səhifələmə; `per_page` default 50, maks. 200. |

Kataloqda olmayan, yalnız API üçün iki hesabat da var: `h-405` — açıq faktura detalları, `h-502` — baş kitab sətirləri.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "reportKey": "h-401"
  },
  "query": {
    "date_to": "2026-12-21",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "page": 1,
    "per_page": 50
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
    "report": {
      "key": "h-401",
      "canonical_key": null,
      "category": "receivables-payables",
      "title": "Debitor borclarına nəzarət",
      "description": "Müştəri borclarının yaşlandırılması və gecikmə nəzarəti.",
      "status": "active",
      "presentation": "table"
    },
    "filters": {
      "fields": [
        { "key": "date_from", "label": "Tarix aralığı", "type": "date", "pinned": true, "value": "2026-12-01" },
        { "key": "partner_id", "label": "Tərəf-müqabil", "type": "relation", "pinned": false, "value": "33333333-3333-4333-8333-333333333333" }
      ],
      "values": {
        "date_from": "2026-12-01",
        "date_to": "2026-12-21",
        "partner_id": "33333333-3333-4333-8333-333333333333"
      },
      "apply_mode": "explicit"
    },
    "columns": [
      { "key": "partner_name", "label": "Müştəri", "type": "text", "align": "left" },
      { "key": "total_debt", "label": "Ümumi borc", "type": "money", "align": "right" }
    ],
    "rows": [
      {
        "partner_id": "33333333-3333-4333-8333-333333333333",
        "partner_name": "Müştəri MMC",
        "current": 300,
        "days_1_30": 200,
        "days_31_60": 0,
        "days_61_90": 0,
        "days_90_plus": 0,
        "total_debt": 500
      }
    ],
    "totals": {
      "current": 300,
      "days_1_30": 200,
      "days_31_60": 0,
      "days_61_90": 0,
      "days_90_plus": 0,
      "total_debt": 500,
      "overdue_partners": 1
    },
    "pagination": { "page": 1, "per_page": 50, "total": 1, "last_page": 1 },
    "status": "active",
    "totals_complete": true,
    "warnings": [],
    "currency": null,
    "recognition_method": null,
    "context_notices": [],
    "presentation": "table",
    "dynamic_columns": [],
    "group_key": null,
    "group_label": null,
    "column_groups": [],
    "meta": {
      "page": 1,
      "per_page": 50,
      "total": 1,
      "last_page": 1,
      "current_page": 1,
      "from": 1,
      "to": 1,
      "totals": { "values": { "total_debt": 500 }, "by_currency": [] }
    }
  },
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 1,
    "last_page": 1,
    "current_page": 1,
    "from": 1,
    "to": 1,
    "totals": { "values": { "total_debt": 500 }, "by_currency": [] }
  }
}
```

| Field | Məna |
| --- | --- |
| `report` | Hesabatın metadata-sı (kataloqdakı ilə eyni). |
| `filters.fields` | Bu hesabatın qəbul etdiyi filtrlər və cari dəyərləri. |
| `filters.values` | Hesablamada istifadə olunan faktiki filtr dəyərləri (default-lar daxil). |
| `columns` | Sütunlar: `key`, `label`, `type`, `align`. |
| `rows` | Cari səhifənin sətirləri. |
| `totals` | Bütün nəticə üzrə yekunlar. `totals_complete: false` olarsa yekunlar natamamdır. |
| `pagination`, `meta` | Səhifələmə; `meta` yuxarı səviyyədə də təkrarlanır. |
| `warnings`, `context_notices` | Nəticəni şərh etmək üçün xəbərdarlıqlar. |
| `currency` | Məbləğlərin valyutası (hesabata görə `null` ola bilər). |

Köhnəlmiş açarlar (`h-104`, `h-105`, `h-204`, `h-205`, `h-208`, `h-303`, `h-403`, `h-404`, `h-602`–`h-604`) hələ işləyir, amma `status: "deprecated"` qaytarır və əsas hesabata hazır filtrlə yönəlir. Yeni inteqrasiyada `canonical_key`-dəki açarı istifadə edin.

**Xətalar** · `401` · `403` — hesabat üçün icazə yoxdur və ya modul aktiv deyil · `404` — belə hesabat yoxdur · `422` — filtr yanlışdır və ya filiala giriş yoxdur.
