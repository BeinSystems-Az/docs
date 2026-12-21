---
title: Maaş hesabları
---

# Maaş hesabları

Hər əməkdaş üçün ay üzrə bir maaş hesabı yaranır: bruto, vergi və sığorta tutulmaları, xalis məbləğ, işəgötürən xərci və ödənişlər. Hesab `draft` kimi hazırlanır, yoxlanılır, `approve` ilə təsdiqlənir, sonra ödənişlər yazılır.

:::info Kontekst
Integration token · filial konteksti · `hr_salary_statements` · HR modulu aktiv olmalıdır. Bütün əməliyyatlar `hr_salary_statements` üzrə tam əhatəli icazə tələb edir.
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Maaş hesabının identifikatorudur. |
| `name`, `date` | string, date | Sənəd nömrəsi və tarixi. |
| `month` | string | Ay, `Y-m`. |
| `status` | string | `draft` və ya `approved`. `state` eyni vəziyyəti `draft`/`posted` kimi göstərir. |
| `employee_id`, `employee_name` | UUID, string | Əməkdaş. |
| `branch_id`, `currency_id` | UUID/null | Filial və valyuta. |
| `gross_amount` | decimal | Bruto məbləğ. |
| `income_tax`, `employee_social`, `employee_medical`, `employee_unemployment` | decimal | İşçidən tutulan vergi və sığortalar. `insurance_amount` — işçi sığortalarının cəmi. |
| `net_amount` | decimal | Xalis (ödəniləcək) məbləğ. |
| `employer_social`, `employer_medical`, `employer_unemployment`, `employer_total_cost` | decimal | İşəgötürən sığortaları və ümumi xərc. |
| `partial_period`, `gross_adjustment_reason` | boolean, string/null | Qismən ay əlaməti və bruto düzəlişinin səbəbi. |
| `lines` | array | Hesablama sətirləri: `kind` (`earning`/`deduction`), `code`, `amount`, `tax_treatment` (`taxable`, `separate_base`, `exempt`), `details`. Əl ilə əlavə olunan sətirdə `id` də olur. |
| `paid_amount`, `advance_amount`, `remaining_amount` | decimal | Ödənilmiş, avansdan çıxılmış və qalan məbləğ. |
| `payments` | array | Ödəniş qeydləri (`id`, `amount`, `paid_on`, `method`, `reference`, `voided_at`). |
| `advance_applications` | array | Bu hesaba tətbiq olunmuş avanslar. |
| `personnel_documents` | array | Ay üzrə nəzərə alınan kadr sənədləri. |
| `approved_at` | datetime/null | Təsdiq vaxtı. |
| `payment_status`, `accounting_status`, `journal_entry_id` | mixed | Ödəniş və uçot vəziyyəti, yaranmış müxabirləşmənin ID-si. |

## Endpointlər

### Ayın maaş hesablarını al

**Endpoint** · `GET /api/v1/hr/salary-statements/{month}`

Seçilmiş ayın bütün maaş hesablarını əməkdaş adına görə sıralı və cəmlərlə qaytarır.

**İcazə** · `hr_salary_statements.read` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "month": "2026-08"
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
    "month": "2026-08",
    "statements": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "name": "MAAŞ-0001",
        "date": "2026-08-31",
        "month": "2026-08",
        "status": "draft",
        "state": "draft",
        "employee_id": "22222222-2222-4222-8222-222222222222",
        "employee_name": "Aysel Əliyeva",
        "branch_id": "66666666-6666-4666-8666-666666666666",
        "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "partial_period": false,
        "gross_adjustment_reason": null,
        "gross_amount": "1500.00",
        "income_tax": "0.00",
        "employee_social": "45.00",
        "employee_medical": "30.00",
        "employee_unemployment": "7.50",
        "insurance_amount": "82.50",
        "net_amount": "1417.50",
        "employer_social": "300.00",
        "employer_medical": "30.00",
        "employer_unemployment": "7.50",
        "employer_total_cost": "1837.50",
        "approved_at": null,
        "paid_amount": "0.00",
        "advance_amount": "0.00",
        "remaining_amount": "1417.50",
        "payment_status": null,
        "accounting_status": "draft",
        "journal_entry_id": null,
        "lines": [
          {
            "kind": "earning",
            "code": "base_salary",
            "amount": "1500.00",
            "tax_treatment": "taxable",
            "source_type": null,
            "source_id": null,
            "details": null
          }
        ],
        "payments": [],
        "advance_applications": [],
        "personnel_documents": []
      }
    ],
    "meta": {
      "totals": {
        "gross_amount": "1500.00",
        "income_tax": "0.00",
        "insurance_amount": "82.50",
        "net_amount": "1417.50",
        "paid_amount": "0.00",
        "advance_amount": "0.00",
        "remaining_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə yoxdur; `422` — `month` formatı `Y-m` deyil.

### Ay üzrə maaşları hazırla

**Endpoint** · `POST /api/v1/hr/salary-statements/{month}`

Ayda işləyən əməkdaşlar üçün qaralama maaş hesablarını yaradır və ya yenidən hesablayır (tarif, qrafik, tabel, kadr sənədləri əsasında). Hesablana bilməyən əməkdaşlar `skipped` siyahısında səbəblə qayıdır. 2026-01-dən əvvəlki aylar qəbul olunmur.

**İcazə** · `hr_salary_statements.create` (tam əhatə ilə)

Body: `standard_profile_confirmed` (opsional, `true`).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "month": "2026-08"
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
    "month": "2026-08",
    "statements": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "name": "MAAŞ-0001",
        "date": "2026-08-31",
        "month": "2026-08",
        "status": "draft",
        "state": "draft",
        "employee_id": "22222222-2222-4222-8222-222222222222",
        "employee_name": "Aysel Əliyeva",
        "branch_id": "66666666-6666-4666-8666-666666666666",
        "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "partial_period": false,
        "gross_adjustment_reason": null,
        "gross_amount": "1500.00",
        "income_tax": "0.00",
        "employee_social": "45.00",
        "employee_medical": "30.00",
        "employee_unemployment": "7.50",
        "insurance_amount": "82.50",
        "net_amount": "1417.50",
        "employer_social": "300.00",
        "employer_medical": "30.00",
        "employer_unemployment": "7.50",
        "employer_total_cost": "1837.50",
        "approved_at": null,
        "paid_amount": "0.00",
        "advance_amount": "0.00",
        "remaining_amount": "1417.50",
        "payment_status": null,
        "accounting_status": "draft",
        "journal_entry_id": null,
        "lines": [
          {
            "kind": "earning",
            "code": "base_salary",
            "amount": "1500.00",
            "tax_treatment": "taxable",
            "source_type": null,
            "source_id": null,
            "details": null
          }
        ],
        "payments": [],
        "advance_applications": [],
        "personnel_documents": []
      }
    ],
    "meta": {
      "totals": {
        "gross_amount": "1500.00",
        "income_tax": "0.00",
        "insurance_amount": "82.50",
        "net_amount": "1417.50",
        "paid_amount": "0.00",
        "advance_amount": "0.00",
        "remaining_amount": "1417.50"
      }
    },
    "skipped": [
      {
        "employee_id": "cccccccc-cccc-4ccc-8ccc-cccccccccccc",
        "employee_name": "Elvin Həsənov",
        "reason": "Bu ay üçün qüvvədə olan tarif yoxdur."
      }
    ]
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — ay formatı səhvdir və ya 2026-01-dən əvvəldir.

### Maaş sənədləri siyahısı

**Endpoint** · `GET /api/v1/hr/salary-documents`

Ayın maaş hesablarını səhifələnmiş siyahı kimi qaytarır.

**İcazə** · `hr_salary_statements.read` (tam əhatə ilə)

Query: `month` (`Y-m`, məcburi); `q` (və ya `search`) — əməkdaş adı və sənəd nömrəsi üzrə axtarış; `filter[employee_id]`; `sort`; `page`; `per_page` (maks. 200, default 50). `data` elementləri maaş hesabı obyektidir.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "month": "2026-08",
    "filter[employee_id]": "22222222-2222-4222-8222-222222222222",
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
  "data": [
    "..."
  ],
  "meta": {
    "current_page": 1,
    "per_page": 50,
    "total": 1,
    "last_page": 1,
    "totals": {
      "net_amount": "1417.50",
      "remaining_amount": "1417.50"
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — `month` yoxdur və ya parametr səhvdir.

### Maaş hesabını oxu

**Endpoint** · `GET /api/v1/hr/salary-documents/{statement}`

Bir maaş hesabını sətirləri, ödənişləri və uçot hərəkətləri (`ledger_items`) ilə qaytarır.

**İcazə** · `hr_salary_statements.read` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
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
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "name": "MAAŞ-0001",
    "date": "2026-08-31",
    "month": "2026-08",
    "status": "draft",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "partial_period": false,
    "gross_adjustment_reason": null,
    "gross_amount": "1500.00",
    "income_tax": "0.00",
    "employee_social": "45.00",
    "employee_medical": "30.00",
    "employee_unemployment": "7.50",
    "insurance_amount": "82.50",
    "net_amount": "1417.50",
    "employer_social": "300.00",
    "employer_medical": "30.00",
    "employer_unemployment": "7.50",
    "employer_total_cost": "1837.50",
    "approved_at": null,
    "paid_amount": "0.00",
    "advance_amount": "0.00",
    "remaining_amount": "1417.50",
    "payment_status": null,
    "accounting_status": "draft",
    "journal_entry_id": null,
    "lines": [
      {
        "kind": "earning",
        "code": "base_salary",
        "amount": "1500.00",
        "tax_treatment": "taxable",
        "source_type": null,
        "source_id": null,
        "details": null
      }
    ],
    "payments": [],
    "advance_applications": [],
    "personnel_documents": [],
    "ledger_items": []
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — maaş hesabı tapılmadı.

### Bruto məbləği düzəlt

**Endpoint** · `PUT /api/v1/hr/salary-statements/{statement}`

Qaralama maaş hesabının bruto məbləğini səbəblə dəyişir; vergilər və xalis məbləğ yenidən hesablanır. Cavabda bütün ay qayıdır.

**İcazə** · `hr_salary_statements.update` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "gross_amount": 1600,
    "reason": "Qismən ay üzrə düzəliş"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "month": "2026-08",
    "statements": [
      "..."
    ],
    "meta": {
      "totals": {
        "net_amount": "1417.50",
        "remaining_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — tapılmadı; `422` — hesab qaralama deyil, kadr məlumatları dəyişib (əvvəlcə ayı yenidən hazırlayın), `reason` yoxdur.

### Əlavə ödəniş və ya tutulma sətri əlavə et

**Endpoint** · `POST /api/v1/hr/salary-statements/{statement}/lines`

Qaralama maaş hesabına əl ilə sətir əlavə edir. Vergi rejimi koddan müəyyən olunur.

**İcazə** · `hr_salary_statements.update` (tam əhatə ilə)

Body: `kind` (`earning`/`deduction`, məcburi); `code` (məcburi) — `earning` üçün `bonus`, `allowance`, `overtime`, `severance`, `notice_compensation`, `life_insurance`, `material_aid`, `per_diem`; `deduction` üçün `alimony`, `court_writ`, `trade_union`, `voluntary_insurance`, `damage_recovery`, `deduction`; `amount` (`0`-dan böyük, məcburi); `label` və ya `reason` (maks. 500).

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "kind": "earning",
    "code": "bonus",
    "amount": 200,
    "label": "Rüblük bonus"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "name": "MAAŞ-0001",
    "date": "2026-08-31",
    "month": "2026-08",
    "status": "draft",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "partial_period": false,
    "gross_adjustment_reason": null,
    "gross_amount": "1500.00",
    "income_tax": "0.00",
    "employee_social": "45.00",
    "employee_medical": "30.00",
    "employee_unemployment": "7.50",
    "insurance_amount": "82.50",
    "net_amount": "1417.50",
    "employer_social": "300.00",
    "employer_medical": "30.00",
    "employer_unemployment": "7.50",
    "employer_total_cost": "1837.50",
    "approved_at": null,
    "paid_amount": "0.00",
    "advance_amount": "0.00",
    "remaining_amount": "1417.50",
    "payment_status": null,
    "accounting_status": "draft",
    "journal_entry_id": null,
    "lines": [
      {
        "kind": "earning",
        "code": "base_salary",
        "amount": "1500.00",
        "tax_treatment": "taxable",
        "source_type": null,
        "source_id": null,
        "details": null
      }
    ],
    "payments": [],
    "advance_applications": [],
    "personnel_documents": [],
    "ledger_items": []
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — hesab qaralama deyil, kod bu növ üçün yanlışdır.

### Əl ilə əlavə olunmuş sətri sil

**Endpoint** · `DELETE /api/v1/hr/salary-statements/{statement}/lines/{line}`

Qaralama hesabdan əl ilə əlavə edilmiş sətri silir. Avtomatik sətirlər silinmir.

**İcazə** · `hr_salary_statements.update` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "line": "dddddddd-dddd-4ddd-8ddd-dddddddddddd"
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
    "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "name": "MAAŞ-0001",
    "date": "2026-08-31",
    "month": "2026-08",
    "status": "draft",
    "state": "draft",
    "employee_id": "22222222-2222-4222-8222-222222222222",
    "employee_name": "Aysel Əliyeva",
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
    "partial_period": false,
    "gross_adjustment_reason": null,
    "gross_amount": "1500.00",
    "income_tax": "0.00",
    "employee_social": "45.00",
    "employee_medical": "30.00",
    "employee_unemployment": "7.50",
    "insurance_amount": "82.50",
    "net_amount": "1417.50",
    "employer_social": "300.00",
    "employer_medical": "30.00",
    "employer_unemployment": "7.50",
    "employer_total_cost": "1837.50",
    "approved_at": null,
    "paid_amount": "0.00",
    "advance_amount": "0.00",
    "remaining_amount": "1417.50",
    "payment_status": null,
    "accounting_status": "draft",
    "journal_entry_id": null,
    "lines": [
      {
        "kind": "earning",
        "code": "base_salary",
        "amount": "1500.00",
        "tax_treatment": "taxable",
        "source_type": null,
        "source_id": null,
        "details": null
      }
    ],
    "payments": [],
    "advance_applications": [],
    "personnel_documents": [],
    "ledger_items": []
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — hesab qaralama deyil və ya sətir avtomatikdir.

### Maaş hesabını təsdiqlə

**Endpoint** · `POST /api/v1/hr/salary-statements/{statement}/approve`

Qaralama hesabı `approved` edir və uçota alır. Təsdiqdən sonra həmin əməkdaşın bu ayı üçün tabel, tarif, qrafik və kadr sənədləri dəyişdirilə bilməz. Cavabda bütün ay qayıdır.

**İcazə** · `hr_salary_statements.approve` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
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
    "month": "2026-08",
    "statements": [
      {
        "id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "name": "MAAŞ-0001",
        "date": "2026-08-31",
        "month": "2026-08",
        "status": "approved",
        "state": "posted",
        "employee_id": "22222222-2222-4222-8222-222222222222",
        "employee_name": "Aysel Əliyeva",
        "branch_id": "66666666-6666-4666-8666-666666666666",
        "currency_id": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
        "partial_period": false,
        "gross_adjustment_reason": null,
        "gross_amount": "1500.00",
        "income_tax": "0.00",
        "employee_social": "45.00",
        "employee_medical": "30.00",
        "employee_unemployment": "7.50",
        "insurance_amount": "82.50",
        "net_amount": "1417.50",
        "employer_social": "300.00",
        "employer_medical": "30.00",
        "employer_unemployment": "7.50",
        "employer_total_cost": "1837.50",
        "approved_at": "2026-09-01 10:00:00+04",
        "paid_amount": "0.00",
        "advance_amount": "0.00",
        "remaining_amount": "1417.50",
        "payment_status": null,
        "accounting_status": "posted",
        "journal_entry_id": null,
        "lines": [
          {
            "kind": "earning",
            "code": "base_salary",
            "amount": "1500.00",
            "tax_treatment": "taxable",
            "source_type": null,
            "source_id": null,
            "details": null
          }
        ],
        "payments": [],
        "advance_applications": [],
        "personnel_documents": []
      }
    ],
    "meta": {
      "totals": {
        "net_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — kadr məlumatları və ya tarif dəyişib (ayı yenidən hazırlayın), qüvvədə olan iş dövrü/tarif yoxdur, qismən ay üçün bruto səbəbi tələb olunur.

### Toplu təsdiq

**Endpoint** · `POST /api/v1/hr/salary-statements/bulk-approve`

Bir neçə hesabı ayrı-ayrılıqda təsdiqləyir; uğursuzlar səbəblə `failed`-də qayıdır.

**İcazə** · `hr_salary_statements.approve` (tam əhatə ilə)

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
    "statement_ids": [
      "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
    ],
    "month": "2026-08"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "approved": [
      "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
    ],
    "failed": []
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — `statement_ids` boşdur və ya 500-dən çoxdur.

### Maaş hesabını qaralamaya qaytar

**Endpoint** · `POST /api/v1/hr/salary-statements/{statement}/reopen`

Təsdiqlənmiş hesabı səbəblə yenidən `draft` edir. Cavabda bütün ay qayıdır.

**İcazə** · `hr_salary_statements.update` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "reason": "Bonus əlavə olunmalıdır"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "month": "2026-08",
    "statements": [
      "..."
    ],
    "meta": {
      "totals": {
        "net_amount": "1417.50",
        "remaining_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — `reason` yoxdur və ya bu maaşdan asılı məzuniyyət/son haqq-hesab maaşları əvvəlcə qaralamaya qaytarılmalıdır.

### Maaş ödənişi yaz

**Endpoint** · `POST /api/v1/hr/salary-statements/{statement}/payments`

Təsdiqlənmiş hesab üzrə kassa və ya bankdan ödəniş yazır. Ödəniş xalis maaşın qalığından çox ola bilməz. Cavabda bütün ay qayıdır.

**İcazə** · `hr_salary_statements.create` (tam əhatə ilə)

Body: `amount` (məcburi); `paid_on` (`Y-m-d`, bu gündən gec olmamalı, məcburi); `wallet_id` (kassa/bank hesabı, məcburi); `method` (`bank`/`cash`; göndərilməsə hesabın növündən götürülür); `reference` (maks. 160); `client_key` (UUID; göndərilməsə `Idempotency-Key` header-i götürülür, ona görə bu halda header UUID olmalıdır). Eyni `client_key` ilə təkrar sorğu yeni ödəniş yaratmır.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "statement": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  },
  "query": {},
  "body": {
    "amount": 1417.5,
    "paid_on": "2026-09-05",
    "wallet_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "reference": "Avqust maaşı",
    "client_key": "ffffffff-ffff-4fff-8fff-ffffffffffff"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "month": "2026-08",
    "statements": [
      "..."
    ],
    "meta": {
      "totals": {
        "net_amount": "1417.50",
        "remaining_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — hesab təsdiqlənməyib, `wallet_id` yoxdur, məbləğ qalıqdan çoxdur, `client_key` başqa ödənişdə istifadə olunub.

### Maaş ödənişini ləğv et

**Endpoint** · `POST /api/v1/hr/salary-payments/{payment}/void`

Yazılmış ödənişi səbəblə ləğv edir. Cavabda bütün ay qayıdır.

**İcazə** · `hr_salary_statements.update` (tam əhatə ilə)

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "payment": "12121212-1212-4121-8121-121212121212"
  },
  "query": {},
  "body": {
    "reason": "Səhv məbləğ"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "month": "2026-08",
    "statements": [
      "..."
    ],
    "meta": {
      "totals": {
        "net_amount": "1417.50",
        "remaining_amount": "1417.50"
      }
    }
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — ödəniş tapılmadı və ya `reason` yoxdur.

### Toplu ödəniş

**Endpoint** · `POST /api/v1/hr/salary-statements/bulk-pay`

Seçilmiş hər hesabın ödənilməmiş qalığını bir kassa/bank hesabından ödəyir. Uğursuzlar səbəblə `failed`-də qayıdır. Eyni `client_key` ilə təkrar sorğu ikinci ödəniş yaratmır.

**İcazə** · `hr_salary_statements.approve` (tam əhatə ilə)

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
    "statement_ids": [
      "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
    ],
    "paid_on": "2026-09-05",
    "method": "bank",
    "wallet_id": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "reference": "Avqust maaşı",
    "client_key": "ffffffff-ffff-4fff-8fff-ffffffffffff"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "paid": [
      {
        "statement_id": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
        "amount": "1417.50"
      }
    ],
    "failed": []
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `422` — məcburi sahə yoxdur, `statement_ids` 500-dən çoxdur, `paid_on` gələcək tarixdir.
