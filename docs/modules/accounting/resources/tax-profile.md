---
sidebar_position: 25
title: Vergi profili
---

# Vergi profili

Vergi profili təşkilatın ödəyici növünü, vergi rejimini və ƏDV qeydiyyatını tarix üzrə saxlayır. Sənədlərdə hansı vergilərin seçilə biləcəyi buna əsaslanır.

:::info Kontekst
Integration token · `tax_profile.read/update`
:::

## Field-lər

| Field | Tip | Məna |
| --- | --- | --- |
| `id` | UUID | Profil versiyasının ID-si. |
| `package_code`, `package_version` | string | Lokalizasiya paketi (məs. `az.kos`). |
| `taxpayer_kind` | string, tələb olunur | Ödəyici növü; icazəli dəyərlər `schema` endpoint-indən (`legal_entity`, `individual_entrepreneur`). |
| `primary_regime` | string, tələb olunur | Əsas vergi rejimi; ödəyici növünə uyğun olmalıdır (`profit_tax`, `income_tax`, `simplified`, `simplified_public_catering`). |
| `vat_registered` | boolean, tələb olunur | ƏDV qeydiyyatı. Sadələşdirilmiş rejimlərdə `true` ola bilməz. |
| `horizontal_monitoring` | boolean | Üfüqi monitorinqdə olma. |
| `effective_from` | date (`Y-m-d`) | Profilin qüvvəyə mindiyi tarix; göndərilməzsə bu gün. Vergi kilidi tarixindən sonra olmalıdır. |
| `effective_to` | datetime/null, yalnız oxunur | Növbəti profil versiyası başlayanda server bağlayır. |
| `status` | enum, yalnız oxunur | `active`, `needs_review`, `superseded`, `closed`. |
| `review_state` | enum, yalnız oxunur | `confirmed` və ya `pending`. |
| `confirmed` | boolean, yalnız yazılır | `true` — profil təsdiqlənir (`active`), `false`/yoxdursa `needs_review` qalır. |
| `confirmed_at` | datetime/null | Təsdiq vaxtı. |

## Endpointlər

### Vergi profilini oxu

**Endpoint** · `GET /api/v1/tax-profile`

Verilən tarixdə qüvvədə olan profili qaytarır; profil yoxdursa `data` `null` olur.

**İcazə** · `tax_profile.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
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
    "package_code": "az.kos",
    "package_version": "1",
    "taxpayer_kind": "legal_entity",
    "primary_regime": "profit_tax",
    "vat_registered": true,
    "horizontal_monitoring": false,
    "effective_from": "2026-01-01T00:00:00+04:00",
    "effective_to": null,
    "status": "active",
    "review_state": "confirmed",
    "confirmed_at": "2026-12-21T00:00:00+04:00",
    "settings": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — göndərilən məlumat yoxlamadan keçmir.

### Vergi profilini təyin et

**Endpoint** · `PUT /api/v1/tax-profile`

`effective_from` tarixindən yeni profil versiyası yaradır (eyni tarixli versiya varsa onu yeniləyir); əvvəlki versiya bir gün əvvəl bağlanır.

**İcazə** · `tax_profile.update`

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
    "effective_from": "2026-01-01",
    "taxpayer_kind": "legal_entity",
    "primary_regime": "profit_tax",
    "vat_registered": true,
    "horizontal_monitoring": false,
    "confirmed": true
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": null,
  "data": {
    "id": "11111111-1111-4111-8111-111111111111",
    "package_code": "az.kos",
    "package_version": "1",
    "taxpayer_kind": "legal_entity",
    "primary_regime": "profit_tax",
    "vat_registered": true,
    "horizontal_monitoring": false,
    "effective_from": "2026-01-01T00:00:00+04:00",
    "effective_to": null,
    "status": "active",
    "review_state": "confirmed",
    "confirmed_at": "2026-12-21T00:00:00+04:00",
    "settings": null,
    "created_at": "2026-12-21T00:00:00+04:00",
    "updated_at": "2026-12-21T00:00:00+04:00"
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `422` — ödəyici növü/rejim uyğunsuzdur, rejimdə ƏDV icazəli deyil və ya tarix vergi kilidindən əvvəldir.

### Vergi hazırlığını yoxla

**Endpoint** · `GET /api/v1/tax-profile/readiness`

Profilin vergi əməliyyatları üçün hazır olub-olmadığını yoxlayır. `blocking` tapıntı varsa `ready = false` olur.

**İcazə** · `tax_profile.read`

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
    "ready": true,
    "profile_status": "active",
    "findings": [
      {
        "code": "vat_registration_threshold",
        "severity": "warning",
        "message": "Son 12 aylıq dövriyyə ƏDV qeydiyyatı həddinə çatıb; rəsmi status təsdiqlənməlidir.",
        "amount": "215000.0000",
        "threshold": "200000.0000",
        "confirmation_required": true
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur.

### Profil seçimlərini al

**Endpoint** · `GET /api/v1/tax-profile/schema`

Aktiv paketin icazə verdiyi ödəyici növlərini və vergi rejimlərini qaytarır. `package_code` ilə başqa paket seçilə bilər.

**İcazə** · `tax_profile.read`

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
    "package_code": "az.kos",
    "taxpayer_kinds": {
      "legal_entity": "Hüquqi şəxs",
      "individual_entrepreneur": "Fərdi sahibkar"
    },
    "regimes": [
      {
        "code": "profit_tax",
        "label": "Mənfəət vergisi",
        "taxpayer_kinds": [
          "legal_entity"
        ],
        "vat_allowed": true,
        "registrations": [
          "profit_tax"
        ]
      },
      {
        "code": "simplified",
        "label": "Sadələşdirilmiş vergi",
        "taxpayer_kinds": [
          "legal_entity",
          "individual_entrepreneur"
        ],
        "vat_allowed": false,
        "registrations": [
          "simplified_tax"
        ]
      }
    ],
    "fields": [
      {
        "key": "taxpayer_kind",
        "label": "Təşkilati struktur forma",
        "type": "select",
        "required": true,
        "options": {
          "legal_entity": "Hüquqi şəxs",
          "individual_entrepreneur": "Fərdi sahibkar"
        }
      }
    ]
  }
}
```

**Xətalar** · `401` — token etibarsızdır və ya yoxdur; `403` — tokenin bu əməliyyata icazəsi yoxdur; `404` — qeyd tapılmır.
