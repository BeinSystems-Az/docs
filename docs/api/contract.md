---
sidebar_position: 2
title: Ümumi qaydalar
---

# Ümumi qaydalar

## Uğurlu cavab

```json
{
  "status": "success",
  "message": null,
  "data": {}
}
```

## Siyahılar və pagination

Siyahı endpoint-ləri `page` və `per_page` query parametrlərini qəbul edir. Cavabda əlavə olaraq `links` və `meta` gəlir:

```json
{
  "status": "success",
  "message": null,
  "data": [],
  "links": {
    "first": "https://<api-host>/api/v1/stock-documents?page=1",
    "last": "https://<api-host>/api/v1/stock-documents?page=3",
    "prev": null,
    "next": "https://<api-host>/api/v1/stock-documents?page=2"
  },
  "meta": {
    "current_page": 1,
    "last_page": 3,
    "per_page": 20,
    "total": 55
  }
}
```

Bütün səhifələri oxumaq üçün `links.next` boş olana qədər davam edin. Filterlər `filter[<field>]=<value>` formatındadır; hər resursun dəstəklədiyi filterlər öz səhifəsindədir.

## Xətalar

Nəticəni həmişə HTTP status kodu müəyyən edir:

| Status | Mənası |
| --- | --- |
| `401` | Token yoxdur, yanlışdır, vaxtı bitib və ya ləğv edilib. |
| `403` | Token-in (rolunun və ya köhnə açarlarda bağlı istifadəçisinin) bu əməliyyata və ya filiala icazəsi yoxdur. |
| `404` | Qeyd tapılmadı. |
| `409` | Konflikt: qeydin vəziyyəti əməliyyata icazə vermir və ya `Idempotency-Key` yanlış istifadə olunub. |
| `422` | Göndərilən məlumat yoxlamadan keçmədi. |
| `429` | Token-in sorğu limiti aşılıb; bir az gözləyib təkrar edin. |
| `5xx` | Server tərəfində müvəqqəti problem; bir az sonra təkrar edin. |

Xəta cavabı:

```json
{
  "status": "error",
  "message": "Human-readable error message",
  "code": "PERMISSION_DENIED",
  "request_id": "11111111-1111-4111-8111-111111111111"
}
```

Field yoxlaması (`422`) xətası hansı field-in səhv olduğunu göstərir:

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "partner_id": ["The partner id field is required."]
  },
  "request_id": "11111111-1111-4111-8111-111111111111"
}
```

Dəstəyə müraciət edəndə `request_id` dəyərini göndərin.

## Təkrar sorğular

Dəyişiklik sorğusu cavabsız qalarsa (timeout, şəbəkə xətası), onu **eyni** `Idempotency-Key` və **eyni** body ilə təkrar göndərin:

- Əvvəlki sorğu tamamlanıbsa, ilk nəticə yenidən qaytarılır və cavabda `X-Idempotent-Replay: true` olur. Qeyd ikinci dəfə yaranmır.
- Əvvəlki sorğu hələ işləyirsə, `409` və `IDEMPOTENCY_REQUEST_PROCESSING` kodu gəlir; bir az sonra təkrar edin.
- Eyni açar fərqli body, istifadəçi, scope və ya filial konteksti ilə göndərilərsə, `409` və `IDEMPOTENCY_KEY_REUSED` kodu gəlir.
- Tranzaksiya daxilindən qaytarılan `5xx` cavabı qəbzi bağlayır və replay zamanı `INTEGRATION_OPERATION_UNCERTAIN` kodu qaytarır; avtomatik yeni açarla təkrar yazmadan əvvəl ilkin əməliyyatın nəticəsini ERP-də yoxlayın.
- Cari icazəni təhlükəsiz yenidən yoxlamaq mümkün olmayan mürəkkəb cavablarda `403` və `INTEGRATION_REPLAY_UNAVAILABLE` qaytarılır.

Hər yeni əməliyyat üçün yeni açar yaradın. Qəbzlər standart olaraq 24 saat saxlanır.

## Webhook-lar

ERP-də baş verən dəyişiklikləri sizin HTTPS ünvanınıza göndərmək mümkündür. Webhook-u ERP administratoru **Tənzimləmələr → Sistem → Webhook-lar** bölməsində qurur: ünvanı (yalnız ictimai IPv4/IPv6 hədəfi), hadisə növlərini və imza sirrini (signing secret) təyin edir.

Hər hadisə JSON body ilə `POST` sorğusu kimi gəlir. Header-lər:

| Header | Mənası |
| --- | --- |
| `X-Bein-Event-Id` | Hadisənin unikal ID-si. Eyni hadisə təkrar gələ bilər; bu ID ilə təkrarları ayırın. |
| `X-Bein-Event-Type` | Hadisə növü. |
| `X-Bein-Timestamp` | Göndərilmə vaxtı (Unix saniyə). |
| `X-Bein-Signature` | `v1=<imza>` formatında HMAC-SHA256 imzası. |
| `X-Bein-Test` | Yalnız test göndərişində `true`. |

İmzanı yoxlamaq üçün `<timestamp>.<raw body>` mətnini imza sirri ilə HMAC-SHA256 hesablayın və `v1=`-dən sonrakı dəyərlə müqayisə edin:

```js
const crypto = require('crypto');

function isValid(rawBody, headers, secret) {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(`${headers['x-bein-timestamp']}.${rawBody}`)
    .digest('hex');
  const received = (headers['x-bein-signature'] || '').replace(/^v1=/, '');
  return received.length === expected.length
    && crypto.timingSafeEqual(Buffer.from(received), Buffer.from(expected));
}
```

Hadisəni qəbul etdikdə tez bir `2xx` cavabı qaytarın. Uğursuz göndərişlər sonradan təkrar edilir.
