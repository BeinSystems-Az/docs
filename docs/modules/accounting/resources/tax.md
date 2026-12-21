---
sidebar_position: 24
title: Vergilər
---

# Vergilər

Vergilər lokalizasiya paketinin təqdim etdiyi vergi təriflərini (ƏDV, aksiz və s.) göstərir. Sənəd sətirlərində vergi seçmək üçün ID-lər buradan götürülür.

:::info Kontekst
Integration token · `taxes.read/update`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Verginin ID-si; sənəd sətirlərində vergi seçmək üçün istifadə olunur. |
| `code` | string | Paket daxilində sabit vergi kodu. |
| `name`, `label` | string | Verginin adı və göstərmə mətni. |
| `active` | boolean | Siyahıda yalnız aktiv vergilər qaytarılır. |
| `scheme` | enum | `vat`, `gst`, `sales_tax`, `excise`, `withholding`, `turnover_tax`, `other`. |
| `treatment` | enum | `standard`, `reduced`, `zero_rated`, `exempt`, `out_of_scope`, `reverse_charge`. |
| `calculation_method` | enum | `percentage`, `fixed`, `none`. |
| `rate` | decimal string/null | Vergi dərəcəsi (faiz və ya sabit məbləğ). |
| `impact` | enum | Məbləğə təsiri: `add` (üstünə gəlir), `included` (qiymətə daxildir), `withhold` (tutulur), `report_only` (yalnız hesabat). |
| `usage` | enum | `document` — sənəddə seçilir, `report` — yalnız hesabat üçündür. |
| `applicability` | enum | `sale`, `purchase`, `both`. |
| `selection_group` | string/null | Eyni qrupdan sətirdə yalnız bir vergi seçilə bilər. |
| `sequence` | integer | Hesablama və sıralama ardıcıllığı. |
| `base_mode` | enum | `line_net` — sətrin xalis məbləği, `prior_additions` — əvvəlki vergilər daxil. |
| `reporting_code` | string/null | Vergi hesabatı kodu. |
| `posting_account_id` | UUID/null | Verginin yazıldığı hesab. |
| `effective_from`, `effective_to` | date/null | Verginin qüvvədə olduğu dövr. |
| `required_registrations` | array | Bu vergini istifadə etmək üçün tələb olunan vergi qeydiyyatları (məs. `vat`). |
| `reason_required` | boolean | `zero_rated` və `exempt` vergilərdə azadolma səbəbi tələb olunur. |
| `reasons` | array | Seçilə bilən azadolma səbəbləri: `code`, `label`, `legal_basis`. |

## Siyahı parametrləri

Vergilər tenantın lokalizasiya paketindən gəlir və yalnız oxunur. Siyahı səhifələnmir.

- `document_date` — bu tarixdə qüvvədə olan vergilər (default: bu gün).
- `direction` — `sale` və ya `purchase`; `both` olanlar da daxildir.
- `usage` — `document` və ya `report`.
- `filter[scheme]`, `filter[treatment]`, `filter[applicability]`, `filter[active]`, `filter[created_at]` — filtr. Formalar: `filter[f]=v`, `filter[f][value]=v&filter[f][operator]=gte`, `filter[f][from]=…&filter[f][to]=…`.
- `archive_view` — `current` (default), `archived`, `all`.

## Endpointlər

### Vergiləri siyahıla

**Endpoint** · `GET /api/v1/taxes`

Verilən tarixdə və istiqamətdə seçilə bilən vergiləri ardıcıllıqla qaytarır.

**İcazə** · `taxes.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "direction": "sale",
    "document_date": "2026-12-21",
    "usage": "document"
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
      "code": "az.vat.standard_18",
      "name": "ƏDV 18%",
      "active": true,
      "scheme": "vat",
      "treatment": "standard",
      "calculation_method": "percentage",
      "rate": "18.0000",
      "impact": "add",
      "usage": "document",
      "selection_group": "vat",
      "applicability": "both",
      "sequence": 10,
      "base_mode": "line_net",
      "reporting_code": null,
      "posting_account_id": "22222222-2222-4222-8222-222222222222",
      "label": "ƏDV 18%",
      "effective_from": "2026-01-01",
      "effective_to": null,
      "required_registrations": [
        "vat"
      ],
      "reason_required": false,
      "reasons": []
    }
  ]
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Vergini oxu

**Endpoint** · `GET /api/v1/taxes/{tax}`

Bir vergini qaytarır. Siyahı ilə eyni `document_date`, `direction`, `usage` parametrlərini qəbul edir; vergi həmin şərtlərdə qüvvədə deyilsə `404` qaytarır.

**İcazə** · `taxes.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "tax": "11111111-1111-4111-8111-111111111111"
  },
  "query": {
    "document_date": "2026-12-21"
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
    "id": "11111111-1111-4111-8111-111111111111",
    "code": "az.vat.standard_18",
    "name": "ƏDV 18%",
    "active": true,
    "scheme": "vat",
    "treatment": "standard",
    "calculation_method": "percentage",
    "rate": "18.0000",
    "impact": "add",
    "usage": "document",
    "selection_group": "vat",
    "applicability": "both",
    "sequence": 10,
    "base_mode": "line_net",
    "reporting_code": null,
    "posting_account_id": "22222222-2222-4222-8222-222222222222",
    "label": "ƏDV 18%",
    "effective_from": "2026-01-01",
    "effective_to": null,
    "required_registrations": [
      "vat"
    ],
    "reason_required": false,
    "reasons": []
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır; `422` — göndərilən məlumat yoxlamadan keçmir.

### Vergini arxivlə və ya arxivdən çıxar

**Endpoint** · `PATCH /api/v1/taxes/{record}/archive`

`archived: true` qeydi arxivə göndərir, `false` geri qaytarır. Arxivdəki qeydlər siyahıda yalnız `archive_view=archived` və ya `all` ilə görünür.

**İcazə** · `taxes.update`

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
