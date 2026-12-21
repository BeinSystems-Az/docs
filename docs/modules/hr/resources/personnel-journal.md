---
title: Kadr sənədləri
---

# Kadr sənədləri

Filial və sənəd növü üzrə oxu hüququ olan kadr sənədlərinin səhifələnmiş siyahısını qaytarır.

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Mövcud kadr sənədinin identifikatoru. |
| `kind` | string | Kadr sənədinin növü. |
| `state` | string | Sənədin cari statusu. |
| `effective_from` | date | Sənədin qüvvəyə minmə tarixi. |
| `record_path` | string | Sənədin ERP-də açıldığı ünvan. |

## Endpointlər

### Kadr sənədlərini siyahılamaq

**Endpoint** · `GET /api/v1/hr/personnel-documents`

**İcazə** · `hr_personnel_journal.read` və `hr_payroll_runs.read`. Nəticə hər sənəd növünün oxu hüququ və giriş verilmiş filiallarla məhdudlaşır.

`kind` üçün `contract`, `hiring`, `change`, `leave`, `termination`, `state` üçün `draft` və `posted` dəyərləri qəbul olunur. `employee_id` UUID formatındadır. Nömrə və ad üzrə axtarış üçün `q` parametrindən istifadə edin.

**Request JSON**

```json
{
  "headers": {"Authorization": "Bearer <token>"},
  "path": {},
  "query": {"kind": "hiring", "state": "posted", "page": 1},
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
      "id": "320f3bac-bf94-4eaf-ba2d-f087a3dfe14f",
      "name": "HR/IN/2026/000001",
      "date": "2026-11-01",
      "effective_from": "2026-11-02",
      "kind": "hiring",
      "state": "posted",
      "employee_id": "310f3bac-bf94-4eaf-ba2d-f087a3dfe14f",
      "employee_name": "Sınaq əməkdaşı",
      "record_path": "/hirings/320f3bac-bf94-4eaf-ba2d-f087a3dfe14f"
    }
  ],
  "links": {
    "first": "https://api.example.com/api/v1/hr/personnel-documents?page=1",
    "last": "https://api.example.com/api/v1/hr/personnel-documents?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.example.com/api/v1/hr/personnel-documents",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `403` — səlahiyyət və ya filial girişi yoxdur. `422` — parametrin dəyəri etibarsızdır.
