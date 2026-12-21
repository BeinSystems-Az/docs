---
title: Kadr sənədləri
---

# Kadr sənədləri

Bütün kadr sənədlərinin (əmək müqaviləsi, işə qəbul, kadr dəyişikliyi, məzuniyyət, xitam) ümumi jurnalı. Yalnız oxu üçündür.

:::info Kontekst
Integration token · filial konteksti · `hr_personnel_journal`, `hr_payroll_runs.read` · HR modulu aktiv olmalıdır
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Kadr sənədinin identifikatorudur. |
| `name` | string/null | Sənəd nömrəsi. |
| `date` | date | Sənəd tarixi. |
| `effective_from` | date | Qüvvəyə minmə tarixi. |
| `kind` | string | `contract`, `hiring`, `change`, `leave`, `termination`. |
| `state` | string | `draft` və ya `posted`. |
| `employee_id`, `employee_name` | UUID, string | Əməkdaş. |
| `record_path` | string | Sənədin öz resursundakı yolu, məs. `/hirings/{id}` → `GET /api/v1/hr/hirings/{id}`. |

## Endpointlər

### Kadr sənədlərini siyahılamaq

**Endpoint** · `GET /api/v1/hr/personnel-documents`

Tarixə görə yenidən köhnəyə sıralı, səhifələnmiş siyahı qaytarır.

**İcazə** · `hr_personnel_journal.read` və `hr_payroll_runs.read` (tam əhatə ilə). Nəticə yalnız tam oxu hüququ olan sənəd növləri və icazəli filiallarla məhdudlaşır.

Query: `kind`, `state`, `employee_id` (birbaşa və ya `filter[kind]` formasında); `q` (və ya `search`) — sənəd nömrəsi və əməkdaş adı üzrə axtarış, maks. 255; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "kind": "hiring",
    "state": "posted",
    "page": 1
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
      "id": "88888888-8888-4888-8888-888888888888",
      "name": "HR/IN/2026/000001",
      "date": "2026-11-01",
      "effective_from": "2026-11-02",
      "kind": "hiring",
      "state": "posted",
      "employee_id": "22222222-2222-4222-8222-222222222222",
      "employee_name": "Sınaq əməkdaşı",
      "record_path": "/hirings/88888888-8888-4888-8888-888888888888"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/hr/personnel-documents?page=1",
    "last": "https://erp.example.test/api/v1/hr/personnel-documents?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/hr/personnel-documents",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə və ya filial icazəsi yoxdur; `422` — parametr dəyəri səhvdir.
