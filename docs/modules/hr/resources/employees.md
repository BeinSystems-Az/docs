---
title: Əməkdaşlar
---

# Əməkdaşlar

Əməkdaş kartı: şəxsi məlumatlar və cari iş təyinatı (şöbə, vəzifə, filial, başlama/bitmə tarixi). Əməkdaş yaratmaq login hesabı yaratmır. Silmə endpoint-i yoxdur; işdən çıxan əməkdaş `active: false` və ya `ended_on` ilə bağlanır.

:::info Kontekst
Integration token · `employees`
:::

## Field-lər

| Field | Tip | Məna və istifadə |
| --- | --- | --- |
| `id` | UUID | Əməkdaşın identifikatorudur. |
| `partner_id` | UUID/null | Bağlı fiziki şəxs (partner). Göndərilməsə, `name` məcburidir. |
| `name`, `surname` | string | Ad və soyad, maks. 100 simvol. |
| `phone`, `email` | string/null | Telefon (maks. 50) və e-poçt (maks. 150). |
| `physical_address`, `gender`, `birth_date`, `fin` | mixed | Ünvan, cins (`male`/`female`), doğum tarixi (`Y-m-d`), FİN (maks. 20). |
| `pin` | string/null | Yalnız rəqəmlərdən ibarət unikal PIN. |
| `barcode` | string/null | Əməkdaş barkodu, maks. 256 simvol. |
| `active` | boolean | Aktivlik. |
| `started_on`, `ended_on` | date | Cari iş təyinatının başlama və bitmə tarixi. Yaradılarkən `started_on` məcburidir (kadr sənədi ilə idarə olunan əməkdaş və ekspeditor istisna). |
| `department_id`, `job_id`, `branch_id` | UUID/null | Cari təyinatın şöbəsi, vəzifəsi, filialı. Aktiv qeyd seçilməlidir. Cavabda `department_name`, `job_name`, `branch_name` də qayıdır. |
| `manager_id` | UUID/null | Rəhbər əməkdaş; özü ola bilməz. Cavabda `manager_name` də qayıdır. |
| `employment_status` | string | Yalnız cavabda: `not_hired`, `not_started`, `employed`, `ended`. |
| `assignments` | array | Yalnız cavabda: bütün iş təyinatları (`id`, `started_on`, `ended_on`, `department_name`, `job_name`, `branch_name`). |
| `personnel_managed` | boolean | `true` olduqda iş qrafiki və tarif yalnız kadr sənədləri ilə dəyişir. |
| `marital_status` | string/null | `single`, `married`, `divorced`, `widowed`. |
| `children_count` | integer/null | 0–100. |
| `emergency_contact_name`, `emergency_contact_phone` | string/null | Təcili əlaqə şəxsi. |
| `identity_number`, `identity_issued_on`, `identity_expires_on` | mixed | Şəxsiyyət vəsiqəsi nömrəsi və tarixləri. |
| `education_level` | string/null | `secondary`, `vocational`, `college`, `higher`, `postgraduate`. Əlavə: `education_institution`, `education_specialty`, `graduation_year`. |
| `bank_iban`, `social_insurance_number` | string/null | Maaş hesabı IBAN-ı və SSN, maks. 64. |
| `tax_profile`, `tax_relief_code`, `primary_workplace` | mixed | Maaş vergisi profili, güzəşt kodu və əsas iş yeri əlaməti; kodlar şirkətin ölkə paketində olmalıdır. |
| `leave_opening_balance` | decimal/null | Başlanğıc məzuniyyət qalığı (gün), 0–9999. |
| `schedule_version` | object | Yalnız yazmada, opsional: `effective_from`, `days` — [İş qrafikləri](./schedules) ilə eyni format. |
| `pay_rate_version` | object | Yalnız yazmada, opsional: `effective_from`, `basis`, `amount`, `official_amount` — [Əməkhaqqı tarifləri](./pay-rates) ilə eyni qaydalar. |
| `is_expeditor` | boolean | Əməkdaşın ekspeditor olması. Ekspeditor sahələri: `expeditor_stock_id`, `expeditor_wallet_id`, `expeditor_commission_percent`, `expeditor_commission_price_type_id`, `expeditor_handover_price_type_id`. |

Tək qeyd (`GET /{employee}`, create, update) cavabında profil sahələri də qayıdır. HR modulu aktivdirsə, əlavə olaraq `personnel_documents` (kadr sənədləri tarixçəsi) və `current_contract_id` qayıdır.

## Endpointlər

### Əməkdaşları siyahıla

**Endpoint** · `GET /api/v1/hr/employees`

Səhifələnmiş siyahı qaytarır.

**İcazə** · `employees.read`

Query: `search` (və ya `q`) — ad, soyad üzrə axtarış; `active`; `pin`; `department_id`, `job_id`, `branch_id` — cari təyinat üzrə; `is_expeditor`; `page`, `per_page`.

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {},
  "query": {
    "search": "Aysel",
    "active": true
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
      "id": "22222222-2222-4222-8222-222222222222",
      "partner_id": "33333333-3333-4333-8333-333333333333",
      "name": "Aysel",
      "surname": "Əliyeva",
      "phone": "+994500000000",
      "pin": "1234",
      "barcode": null,
      "active": true,
      "is_expeditor": false,
      "personnel_managed": false,
      "employment_status": "employed",
      "department_id": "44444444-4444-4444-8444-444444444444",
      "department_name": "Satış",
      "job_id": "55555555-5555-4555-8555-555555555555",
      "job_name": "Satış meneceri",
      "branch_id": "66666666-6666-4666-8666-666666666666",
      "branch_name": "Mərkəz",
      "manager_id": null,
      "manager_name": null,
      "started_on": "2026-08-01",
      "ended_on": null,
      "assignments": [
        {
          "id": "77777777-7777-4777-8777-777777777777",
          "started_on": "2026-08-01",
          "ended_on": null,
          "department_name": "Satış",
          "job_name": "Satış meneceri",
          "branch_name": "Mərkəz"
        }
      ],
      "created_at": "2026-07-25T10:00:00+04:00",
      "updated_at": "2026-07-25T10:00:00+04:00"
    }
  ],
  "links": {
    "first": "https://erp.example.test/api/v1/hr/employees?page=1",
    "last": "https://erp.example.test/api/v1/hr/employees?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://erp.example.test/api/v1/hr/employees",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

**Xətalar** · `401` — token etibarsızdır; `403` — icazə və ya seçilmiş filiala icazə yoxdur; `422` — `pin` formatı səhvdir.

### Əməkdaş yarat

**Endpoint** · `POST /api/v1/hr/employees`

Əməkdaş kartı və ilk iş təyinatını yaradır. İstəyə görə ilk qrafik və tarif də göndərilə bilər.

**İcazə** · `employees.create`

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
    "name": "Aysel",
    "surname": "Əliyeva",
    "phone": "+994500000000",
    "started_on": "2026-08-01",
    "department_id": "44444444-4444-4444-8444-444444444444",
    "job_id": "55555555-5555-4555-8555-555555555555",
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "pay_rate_version": {
      "effective_from": "2026-08-01",
      "basis": "monthly",
      "amount": 1500
    }
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əməkdaş yaradıldı.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "name": "Aysel",
    "surname": "Əliyeva",
    "active": true,
    "employment_status": "employed",
    "department_id": "44444444-4444-4444-8444-444444444444",
    "job_id": "55555555-5555-4555-8555-555555555555",
    "branch_id": "66666666-6666-4666-8666-666666666666",
    "started_on": "2026-08-01",
    "ended_on": null,
    "assignments": []
  },
  "meta": {
    "work_terms_saved": true
  }
}
```

**Xətalar** · `403` — icazə və ya filiala icazə yoxdur; `422` — məcburi sahə yoxdur, PIN təkrarlanır, seçilmiş şöbə/vəzifə/filial aktiv deyil, vergi kodu dəstəklənmir.

### Əməkdaşı oxu

**Endpoint** · `GET /api/v1/hr/employees/{employee}`

Əməkdaş kartını profil sahələri ilə birlikdə qaytarır.

**İcazə** · `employees.read`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>"
  },
  "path": {
    "employee": "22222222-2222-4222-8222-222222222222"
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
    "id": "22222222-2222-4222-8222-222222222222",
    "partner_id": "33333333-3333-4333-8333-333333333333",
    "name": "Aysel",
    "surname": "Əliyeva",
    "email": "aysel@example.test",
    "gender": "female",
    "birth_date": "1995-04-12",
    "fin": "AAA1111",
    "active": true,
    "employment_status": "employed",
    "department_id": "44444444-4444-4444-8444-444444444444",
    "department_name": "Satış",
    "started_on": "2026-08-01",
    "ended_on": null,
    "bank_iban": "AZ00TEST00000000000000000000",
    "tax_profile": null,
    "leave_opening_balance": "0.00",
    "assignments": [],
    "personnel_documents": [],
    "current_contract_id": null
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — əməkdaş tapılmadı.

### Əməkdaşı yenilə

**Endpoint** · `PUT|PATCH /api/v1/hr/employees/{employee}`

Yalnız göndərilən sahələri dəyişir. Passiv əməkdaşı `active: true` ilə yenidən aktivləşdirəndə `ended_on` təmizlənir.

**İcazə** · `employees.update`

**Request JSON**

```json
{
  "headers": {
    "Authorization": "Bearer bei_int_<public-id>.<secret>",
    "Idempotency-Key": "<unique-key>"
  },
  "path": {
    "employee": "22222222-2222-4222-8222-222222222222"
  },
  "query": {},
  "body": {
    "phone": "+994550000000",
    "ended_on": "2026-12-31"
  }
}
```

**Response JSON · `200`**

```json
{
  "status": "success",
  "message": "Əməkdaş yeniləndi.",
  "data": {
    "id": "22222222-2222-4222-8222-222222222222",
    "name": "Aysel",
    "surname": "Əliyeva",
    "phone": "+994550000000",
    "active": true,
    "started_on": "2026-08-01",
    "ended_on": "2026-12-31"
  },
  "meta": {
    "work_terms_saved": true
  }
}
```

**Xətalar** · `403` — icazə yoxdur; `404` — əməkdaş tapılmadı; `422` — məlumat yoxlamadan keçmir (məs. `ended_on` `started_on`-dan əvvəldir, `manager_id` özüdür).
