---
sidebar_position: 5
title: Marşrut əməliyyatları
---

# Marşrut əməliyyatları

Marşrut əməliyyatı marşrutun bir mərhələsidir: harada (iş mərkəzi), nə qədər vaxtda və hansı resurslarla icra olunduğunu göstərir. Bu endpoint-lər yalnız oxumaq üçündür; mərhələlər [İstehsal marşrutları](./routing.md) endpoint-ləri ilə `operations` massivi vasitəsilə yaradılır və dəyişdirilir.

:::info Kontekst
Integration token · `manufacturing_routings.read`
:::

Ayarlar → İstehsalat bölməsində mərhələlər (`stages`) imkanı aktiv olmalıdır, əks halda `422` qaytarılır.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Mərhələnin identifikatorudur; BOM sətirlərində `routing_operation_id` kimi istifadə olunur. |
| `routing_id` | UUID | Mərhələnin aid olduğu marşrutdur. |
| `work_center_id` | UUID/null | Mərhələnin icra olunduğu iş mərkəzidir. |
| `sequence` | integer | Marşrut daxilində sıra nömrəsidir (0-dan başlayır). |
| `code` | string | Mərhələnin marşrut daxilində kodudur. |
| `name` | string | Mərhələnin adıdır. |
| `setup_minutes` | decimal string | Hazırlıq müddətidir (dəqiqə). |
| `run_minutes` | decimal string | İcra müddətidir (dəqiqə). |
| `queue_minutes` | decimal string | Növbədə gözləmə müddətidir (dəqiqə). |
| `move_minutes` | decimal string | Növbəti mərhələyə daşınma müddətidir (dəqiqə). |
| `wait_minutes` | decimal string | Digər gözləmə müddətidir (dəqiqə). |
| `planned_minutes` | decimal string | Yuxarıdakı beş müddətin cəmidir. |
| `labor_count` | integer | Lazım olan işçi sayıdır. |
| `machine_count` | integer | Lazım olan avadanlıq sayıdır. |
| `required` | boolean | Mərhələnin məcburi olub-olmadığını göstərir. |
| `instructions` | string/null | İcra təlimatıdır. |
| `execution_steps` | array | İcra zamanı işarələnən yoxlama addımlarıdır: `id`, `title`, `type` (`boolean`), `required`. |
| `document_name` | string/null | Mərhələyə əlavə edilən sənədin adıdır. |
| `document_url` | string/null | Həmin sənədin linkidir. |

## Endpointlər

### Marşrut əməliyyatlarının siyahısını al

**Endpoint** · `GET /api/v1/manufacturing/routing-operations`

Silinməmiş marşrutların mərhələlərini `sequence` üzrə səhifələnmiş qaytarır. Siyahı sətirlərinə `routing_name` və `work_center_name` əlavə olunur.

**İcazə** · `manufacturing_routings.read`

Filtrlər: `routing_id` (və ya `filter[routing_id]`), `per_page` (1–100, default 25), `page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "routing_id": "33333333-3333-4333-8333-333333333333",
    "page": 1,
    "per_page": 25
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
      "id": "55555555-5555-4555-8555-555555555555",
      "routing_id": "33333333-3333-4333-8333-333333333333",
      "routing_name": "Tort istehsalı",
      "work_center_id": "22222222-2222-4222-8222-222222222222",
      "work_center_name": "Qarışdırma sexi",
      "sequence": 0,
      "code": "OP-10",
      "name": "Xəmirin hazırlanması",
      "planned_minutes": "45.0000",
      "setup_minutes": "10.0000",
      "run_minutes": "30.0000",
      "queue_minutes": "0.0000",
      "move_minutes": "5.0000",
      "wait_minutes": "0.0000",
      "labor_count": 2,
      "machine_count": 1,
      "required": true,
      "instructions": "Temperatur 22°C olmalıdır.",
      "execution_steps": [
        {
          "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
          "title": "Tərəzi yoxlanılıb",
          "type": "boolean",
          "required": true
        }
      ],
      "document_name": "Texnoloji xəritə",
      "document_url": "https://files.example.test/op-10.pdf"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/routing-operations?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/routing-operations?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 25,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — `stages` imkanı aktiv deyil.

### Marşrut əməliyyatını oxu

**Endpoint** · `GET /api/v1/manufacturing/routing-operations/{routing_operation}`

Bir mərhələni iş mərkəzi obyekti ilə birlikdə qaytarır.

**İcazə** · `manufacturing_routings.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "routing_operation": "55555555-5555-4555-8555-555555555555"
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
    "id": "55555555-5555-4555-8555-555555555555",
    "routing_id": "33333333-3333-4333-8333-333333333333",
    "work_center_id": "22222222-2222-4222-8222-222222222222",
    "sequence": 0,
    "code": "OP-10",
    "name": "Xəmirin hazırlanması",
    "planned_minutes": "45.0000",
    "setup_minutes": "10.0000",
    "run_minutes": "30.0000",
    "queue_minutes": "0.0000",
    "move_minutes": "5.0000",
    "wait_minutes": "0.0000",
    "labor_count": 2,
    "machine_count": 1,
    "required": true,
    "instructions": "Temperatur 22°C olmalıdır.",
    "execution_steps": [],
    "document_name": null,
    "document_url": null,
    "work_center": {
      "id": "22222222-2222-4222-8222-222222222222",
      "code": "WC-MIX",
      "name": "Qarışdırma sexi"
    }
  }
}
```

`work_center` obyekti iş mərkəzinin bütün sahələrini qaytarır; nümunədə qısaldılıb.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — mərhələ tapılmır və ya marşrutu silinib.
