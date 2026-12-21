---
sidebar_position: 4
title: İstehsal marşrutları
---

# İstehsal marşrutları

Marşrut istehsalın hansı mərhələlərdən (əməliyyatlardan), hansı ardıcıllıqla və hansı iş mərkəzlərində keçdiyini təsvir edir. BOM marşruta bağlana bilər və onun materialları/çıxışları mərhələlərə paylana bilər.

:::info Kontekst
Integration token · `manufacturing_routings.read/create/update/delete`
:::

Bütün marşrut endpoint-ləri üçün Ayarlar → İstehsalat bölməsində mərhələlər (`stages`) imkanı aktiv olmalıdır, əks halda `422` qaytarılır.

| State | Mənası | Keçid |
| --- | --- | --- |
| `draft` | Qaralama | `new-version` ilə yaranır; `activate` ilə `active` olur. |
| `active` | Aktiv | Yaratma və yeniləmədən sonra marşrut `active` olur. `archive` ilə `archived` olur. |
| `archived` | Arxivlənib | Son vəziyyətdir. |

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Marşrutun identifikatorudur. |
| `branch_id` | UUID | Marşrutun aid olduğu filialdır. Yazmada göndərilməsə istifadəçinin əsas filialı götürülür. |
| `code` | string | Marşrutun kodudur (maks. 64). Göndərilməsə avtomatik `RT-...` kodu verilir. Eyni kodlu marşrutlar bir marşrutun versiyalarıdır. |
| `name` | string | Marşrutun adıdır. Yaradarkən məcburidir. |
| `version` | integer | Versiya nömrəsidir. |
| `state` | enum | `draft`, `active`, `archived`. |
| `effective_from` | datetime/null | Qüvvəyə mindiyi tarixdir. |
| `effective_to` | datetime/null | Qüvvədən düşdüyü tarixdir; `effective_from`-dan əvvəl ola bilməz. |
| `lock_version` | integer | Paralel dəyişikliyə qarşı yoxlama nömrəsidir. Yeniləmədə köhnə dəyər göndərilsə `409` qaytarılır. |
| `operations` | array | Marşrutun mərhələləridir. Göndərildikdə köhnə siyahını tam əvəz edir; ardıcıllıq massivdəki sıraya görə təyin olunur. Sahələri: [Marşrut əməliyyatları](./routing-operation.md). |
| `operations[].name` | string | Mərhələnin adıdır (maks. 255). Məcburidir. |
| `operations[].code` | string/null | Mərhələnin kodudur (maks. 64), marşrut daxilində təkrarlanmamalıdır. Göndərilməsə `OP-10`, `OP-20`... verilir. |
| `operations[].work_center_id` | UUID/null | Mərhələnin icra olunduğu iş mərkəzidir. |
| `operations[].setup_minutes`, `run_minutes`, `queue_minutes`, `move_minutes`, `wait_minutes` | number | Hazırlıq, icra, növbə, daşınma və gözləmə müddətləridir (dəqiqə, ≥ 0). |
| `operations[].labor_count`, `operations[].machine_count` | integer | Lazım olan işçi və avadanlıq sayıdır (≥ 0). |
| `operations[].required` | boolean | Mərhələnin məcburi olub-olmadığını göstərir. |
| `operations[].instructions` | string/null | İcra təlimatıdır. |
| `operations[].execution_steps` | array/null | İcra zamanı işarələnən yoxlama addımlarıdır (maks. 50): `id` (UUID, opsional), `title`, `type` (`boolean`), `required`. |
| `operations[].document_name`, `operations[].document_url` | string/null | Mərhələyə əlavə edilən sənədin adı və `http/https` linkidir. |

## Endpointlər

### Marşrut siyahısını al

**Endpoint** · `GET /api/v1/manufacturing/routings`

Marşrutları yaradılma tarixinə görə (yenidən köhnəyə) səhifələnmiş qaytarır. Siyahı sətirlərində mərhələlər olmur.

**İcazə** · `manufacturing_routings.read`

Filtrlər: `state`, `branch_id`, `search` (ad və ya kod üzrə), `per_page` (1–100, default 25), `page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "state": "active",
    "search": "tort",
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
      "id": "33333333-3333-4333-8333-333333333333",
      "branch_id": "44444444-4444-4444-8444-444444444444",
      "branch_name": "Mərkəzi filial",
      "code": "RT-TORT",
      "name": "Tort istehsalı",
      "version": 1,
      "state": "active",
      "effective_from": null,
      "effective_to": null,
      "lock_version": 2,
      "created_at": "2026-09-22T08:00:00.000000Z",
      "updated_at": "2026-09-22T08:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/manufacturing/routings?page=1",
    "last": "https://erp.example.test/api/v1/manufacturing/routings?page=1",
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

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — filtr dəyəri yanlışdır və ya `stages` imkanı aktiv deyil.

### Marşrut yarat

**Endpoint** · `POST /api/v1/manufacturing/routings`

Mərhələləri ilə birlikdə yeni marşrut yaradır və onu `active` edir.

**İcazə** · `manufacturing_routings.create`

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
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "RT-TORT",
    "name": "Tort istehsalı",
    "effective_from": null,
    "effective_to": null,
    "operations": [
      {
        "code": "OP-10",
        "name": "Xəmirin hazırlanması",
        "work_center_id": "22222222-2222-4222-8222-222222222222",
        "setup_minutes": 10,
        "run_minutes": 30,
        "queue_minutes": 0,
        "move_minutes": 5,
        "wait_minutes": 0,
        "labor_count": 2,
        "machine_count": 1,
        "required": true,
        "instructions": "Temperatur 22°C olmalıdır.",
        "execution_steps": [
          { "title": "Tərəzi yoxlanılıb", "type": "boolean", "required": true }
        ],
        "document_name": "Texnoloji xəritə",
        "document_url": "https://files.example.test/op-10.pdf"
      }
    ]
  }
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "33333333-3333-4333-8333-333333333333",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "RT-TORT",
    "name": "Tort istehsalı",
    "version": 1,
    "state": "active",
    "effective_from": null,
    "effective_to": null,
    "lock_version": 2,
    "created_at": "2026-09-22T08:00:00.000000Z",
    "updated_at": "2026-09-22T08:00:00.000000Z",
    "operations": [
      {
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
        "execution_steps": [
          {
            "id": "dddddddd-dddd-4ddd-8ddd-dddddddddddd",
            "title": "Tərəzi yoxlanılıb",
            "type": "boolean",
            "required": true
          }
        ],
        "document_name": "Texnoloji xəritə",
        "document_url": "https://files.example.test/op-10.pdf",
        "work_center": {
          "id": "22222222-2222-4222-8222-222222222222",
          "code": "WC-MIX",
          "name": "Qarışdırma sexi"
        }
      }
    ]
  }
}
```

`work_center` obyekti iş mərkəzinin bütün sahələrini qaytarır; nümunədə qısaldılıb.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `422` — yoxlama xətası, icra addımları yanlışdır (`ROUTING_STEPS_INVALID`) və ya `stages` imkanı aktiv deyil.

### Marşrutu oxu

**Endpoint** · `GET /api/v1/manufacturing/routings/{routing}`

Marşrutu mərhələləri və onların iş mərkəzləri ilə birlikdə qaytarır.

**İcazə** · `manufacturing_routings.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "routing": "33333333-3333-4333-8333-333333333333"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır.

### Marşrutu yenilə

**Endpoint** · `PATCH|PUT /api/v1/manufacturing/routings/{routing}`

Göndərilən sahələri yeniləyir və marşrutu `active` edir. `operations` göndərilsə mərhələlər tam əvəz olunur; eyni `code`-lu mərhələdə `execution_steps` göndərilməsə köhnə addımlar saxlanılır.

**İcazə** · `manufacturing_routings.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "routing": "33333333-3333-4333-8333-333333333333"
  },
  "query": {},
  "body": {
    "name": "Tort istehsalı (yeni)",
    "lock_version": 2,
    "operations": [
      {
        "code": "OP-10",
        "name": "Xəmirin hazırlanması",
        "work_center_id": "22222222-2222-4222-8222-222222222222",
        "run_minutes": 35
      },
      {
        "code": "OP-20",
        "name": "Bişirmə",
        "work_center_id": "23232323-2323-4323-8323-232323232323",
        "run_minutes": 50
      }
    ]
  }
}
```

**Response JSON · `200`**

Cavab `POST` cavabı ilə eyni quruluşdadır; `lock_version` bir vahid artır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır; `409` — `lock_version` köhnədir (`OPTIMISTIC_LOCK_FAILED`); `422` — yoxlama xətası.

### Marşrutu sil

**Endpoint** · `DELETE /api/v1/manufacturing/routings/{routing}`

Marşrutu silir; o, siyahıda daha görünmür.

**İcazə** · `manufacturing_routings.delete`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "routing": "33333333-3333-4333-8333-333333333333"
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
  "data": null
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır.

### Marşrutu aktivləşdir

**Endpoint** · `POST /api/v1/manufacturing/routings/{routing}/activate`

`draft` marşrutu `active` edir. Marşrutda ən azı bir mərhələ olmalıdır və eyni kodlu başqa aktiv versiya ilə tarix aralığı üst-üstə düşməməlidir.

**İcazə** · `manufacturing_routings.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "routing": "34343434-3434-4434-8434-343434343434"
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
    "id": "34343434-3434-4434-8434-343434343434",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "RT-TORT",
    "name": "Tort istehsalı",
    "version": 2,
    "state": "active",
    "effective_from": null,
    "effective_to": null,
    "lock_version": 2,
    "operations": []
  }
}
```

`operations` mərhələləri iş mərkəzi obyekti olmadan qaytarır.

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır; `422` — marşrut `draft` deyil (`MANUFACTURING_VERSION_IMMUTABLE`), mərhələ yoxdur (`ROUTING_OPERATIONS_REQUIRED`) və ya tarix aralığında aktiv versiya var (`MANUFACTURING_VERSION_OVERLAP`).

### Marşrutu arxivləşdir

**Endpoint** · `POST /api/v1/manufacturing/routings/{routing}/archive`

`active` marşrutu `archived` edir.

**İcazə** · `manufacturing_routings.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "routing": "33333333-3333-4333-8333-333333333333"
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
    "id": "33333333-3333-4333-8333-333333333333",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "RT-TORT",
    "name": "Tort istehsalı",
    "version": 1,
    "state": "archived",
    "effective_from": null,
    "effective_to": null,
    "lock_version": 3
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır; `422` — marşrut `active` deyil (`MANUFACTURING_VERSION_NOT_ACTIVE`).

### Marşrutun yeni versiyasını yarat

**Endpoint** · `POST /api/v1/manufacturing/routings/{routing}/new-version`

`active` marşrutun mərhələləri ilə birlikdə surətini çıxarır. Yeni versiya eyni `code` ilə, növbəti `version` nömrəsi ilə, `draft` vəziyyətində və tarixləri boş yaranır.

**İcazə** · `manufacturing_routings.create`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "routing": "33333333-3333-4333-8333-333333333333"
  },
  "query": {},
  "body": {}
}
```

**Response JSON · `201`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "34343434-3434-4434-8434-343434343434",
    "branch_id": "44444444-4444-4444-8444-444444444444",
    "code": "RT-TORT",
    "name": "Tort istehsalı",
    "version": 2,
    "state": "draft",
    "effective_from": null,
    "effective_to": null,
    "lock_version": 1,
    "operations": []
  }
}
```

`operations` köçürülmüş mərhələləri iş mərkəzləri ilə birlikdə qaytarır (quruluş `POST` cavabındakı kimidir).

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — icazə yoxdur; `404` — marşrut tapılmır; `422` — mənbə marşrut `active` deyil (`MANUFACTURING_VERSION_SOURCE_NOT_ACTIVE`).
