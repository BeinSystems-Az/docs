---
title: İstehsal prosesləri
---

# İstehsal prosesləri

Hazır marşrutdan müstəqil icra prosesi yaradın, mərhələdə hazır olan miqdarı ötürün və məhsulu hissə-hissə anbara qəbul edin. Sorğular cari şirkət, filial və istifadəçinin resurs icazələri ilə işləyir.

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `source_order_id` | UUID/null | Mövcud sifarişlə istəyə bağlı əlaqə. |
| `basis_output_id` | UUID | Planın ölçü vahidini müəyyən edən tərkib çıxışı. |
| `target_quantity` | decimal | Seçilmiş çıxış üzrə planlanan miqdar. |
| `lock_version` | integer | Dəyişiklik zamanı istifadə olunan son icra versiyası. |

## Endpointlər

### Prosesləri tap

**Endpoint** · `GET /api/v1/manufacturing/processes`

Aktiv, yoxlama gözləyən və bütün proseslər üçün seçimlər müvafiq olaraq `active`, `attention`, `all` dəyərləridir.

**İcazə** · `manufacturing_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>"
  },
  "path": {},
  "query": {
    "filter[process_scope]": "active"
  },
  "body": {}
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": [
    {
      "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
      "name": "İP-001",
      "state": "in_progress",
      "recipe_name": "Qapı",
      "target_quantity": "17"
    }
  ]
}
```

### Tərkibi hesabla

**Endpoint** · `GET /api/v1/manufacturing/processes/preview`

Aktiv marşrut və tərkib filialda keçərli olmalıdır. Cavabda mərhələlər, hesablanmış materiallar və çıxışlar verilir.

**İcazə** · `manufacturing_boms.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>"
  },
  "path": {},
  "query": {
    "bom_id": "67a84dc0-a0a8-4ade-80dd-bb05ebc56d73",
    "target_quantity": "17"
  },
  "body": {}
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "basis_output_id": "12727af3-d0c5-469d-8612-ee068c4bb714",
    "routing": {
      "name": "Qapı marşrutu"
    }
  }
}
```

### Proses yarat

**Endpoint** · `POST /api/v1/manufacturing/processes`

Eyni sorğu açarı ilə təkrar göndəriş yaradılmış prosesi qaytarır. Eyni açarla fərqli plan rədd edilir.

**İcazə** · `manufacturing_orders.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>",
    "Idempotency-Key": "d44b12d1-e2ac-4443-bcb2-216aaa1f34e6"
  },
  "path": {},
  "query": {},
  "body": {
    "bom_id": "67a84dc0-a0a8-4ade-80dd-bb05ebc56d73",
    "stock_id": "e4b8b087-c8a1-4af5-b876-ae2683c48b0c",
    "basis_output_id": "12727af3-d0c5-469d-8612-ee068c4bb714",
    "target_quantity": "17"
  }
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
    "name": "İP-001",
    "state": "draft",
    "source_order_id": null
  }
}
```

### Prosesi oxu

**Endpoint** · `GET /api/v1/manufacturing/processes/{order}`

Cavabda icra mərhələləri, materiallar, məhsullar, yoxlamalar və anbar qəbulları qaytarılır.

**İcazə** · `manufacturing_orders.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>"
  },
  "path": {
    "order": "7f492bd0-8b65-48db-8130-f489ba2bd245"
  },
  "query": {},
  "body": {}
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
    "name": "İP-001",
    "state": "draft",
    "target_quantity": "17",
    "lock_version": 1,
    "receipts": []
  }
}
```

### Mərhələ miqdarını təsdiqlə

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/record-stage`

Material sərfi üçün `manufacturing_material_consumptions.create`, son mərhələdə qəbul üçün `manufacturing_outputs.update` tələb olunur. Səhv və ya əlçatmaz miqdar bütün əməliyyatı geri qaytarır.

**İcazə** · `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>",
    "Idempotency-Key": "d44b12d1-e2ac-4443-bcb2-216aaa1f34e6"
  },
  "path": {
    "order": "7f492bd0-8b65-48db-8130-f489ba2bd245"
  },
  "query": {},
  "body": {
    "operation_id": "5313a1c3-77e2-407d-94c5-b10b61702160",
    "quantity": "10",
    "materials": [],
    "lock_version": 1
  }
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
    "state": "in_progress",
    "lock_version": 2
  }
}
```

### Qəbul miqdarını düzəlt

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/correct-receipt`

Sifarişin yenilənməsi icazəsi də tələb olunur. Məhsul üzrə aktiv asılılıq qəbulu açmağa mane ola bilər.

**İcazə** · `manufacturing_outputs.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>",
    "Idempotency-Key": "d44b12d1-e2ac-4443-bcb2-216aaa1f34e6"
  },
  "path": {
    "order": "7f492bd0-8b65-48db-8130-f489ba2bd245"
  },
  "query": {},
  "body": {
    "receipt_id": "12727af3-d0c5-469d-8612-ee068c4bb714",
    "quantity": "9",
    "lock_version": 2
  }
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
    "state": "in_progress",
    "lock_version": 3
  }
}
```

### Prosesi bağla

**Endpoint** · `POST /api/v1/manufacturing/orders/{order}/finish-process`

Natamam planda `reduction` və ya `scrap` səbəbini və izahını göndərin. Bağlanma faktiki maya bölgüsünü tamamlayır.

**İcazə** · `manufacturing_orders.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer <token>",
    "Idempotency-Key": "d44b12d1-e2ac-4443-bcb2-216aaa1f34e6"
  },
  "path": {
    "order": "7f492bd0-8b65-48db-8130-f489ba2bd245"
  },
  "query": {},
  "body": {
    "reason": "reduction",
    "note": "Qalan miqdar plandan çıxarıldı.",
    "lock_version": 3
  }
}
```

**Response JSON** · Seçilmiş sahələr

```json
{
  "status": "success",
  "data": {
    "id": "7f492bd0-8b65-48db-8130-f489ba2bd245",
    "state": "closed",
    "lock_version": 4
  }
}
```
