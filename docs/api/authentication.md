---
sidebar_position: 1
title: Autentifikasiya
---

# Autentifikasiya

## Integration token

Hər sorğuda integration token göndərin:

```http
Authorization: Bearer bei_int_<public-id>.<secret>
```

- Token-i ERP administratoru **Tənzimləmələr → Sistem → API açarları** bölməsində yaradır və sizə verir. Token yalnız yaradılanda və ya yenilənəndə (`rotate`) bir dəfə göstərilir; itərsə yenisi yaradılır.
- Yeni token-lər öz ayrıca texniki istifadəçisi (`API açarı: <ad>`) üzərindən işləyir və ona təyin edilmiş rolların icazələrini daşıyır; etdiyi yazılar və audit qeydləri həmin açarın adı ilə yazılır. Əvvəl yaradılmış köhnə token-lər bağlı olduqları ERP istifadəçisinin icazələri ilə işləməyə davam edir. Hər endpoint-in lazım olan icazəsi resurs səhifəsində **İcazə** sətrində göstərilib.
- Token-in sorğu limiti (dəqiqədə standart `300`, `10`–`10000` aralığında tənzimlənir), bitmə tarixi (`expires_at`) ola bilər və istənilən vaxt ləğv edilə və ya yenilənə bilər. Limit aşılarsa `429` (`INTEGRATION_RATE_LIMITED`) qaytarılır. Token yeniləndikdə köhnə token dərhal etibarsız olur.
- Şirkət token-dən avtomatik müəyyən olunur; əlavə `X-Tenant-Account` header-i lazım deyil.

Token-i gizli saxlayın, brauzer kodunda və ya açıq repozitoriyada saxlamayın.

## Filial seçimi

Bir çox məlumat filiala bağlıdır. Filial ID-lərini [Filiallar](/docs/modules/access/resources/branch) endpoint-indən alın.

- **Oxu (`GET`)** — konkret filial üçün `?filter[branch_id]=<branch-id>` göndərin. Göndərilməsə, token-ə icazəli olan bütün aktiv filialların məlumatı qaytarılır.
- **Yazma (`POST`, `PUT`, `PATCH`, `DELETE`)** — filialı body-də `branch_id` ilə göndərin. Göndərilməsə, bağlı istifadəçinin əsas filialı (`default_branch_id`, köhnə açarlarda) və ya ilk əlçatan aktiv filial seçilir.

Filial aktiv olmalı və token-in roluna (və ya köhnə açarlarda bağlı istifadəçisinə) açıq olmalıdır, əks halda `403` qaytarılır. `X-Branch-Id` filial seçimi kontraktının hissəsi deyil.

## Dəyişiklik sorğularında `Idempotency-Key`

Hər `POST`, `PUT`, `PATCH` və `DELETE` sorğusunda unikal `Idempotency-Key` (və ya uyğunluq üçün `X-Idempotency-Key`) header-i (8–200 simvol, məsələn UUID) göndərin:

```http
Idempotency-Key: 6f1c2a9e-3b7d-4c1e-9a2f-8d5e4b3c2a10
```

Header göndərilməsə və ya uzunluğu uyğun deyilsə `422` və `IDEMPOTENCY_KEY_REQUIRED` kodu qaytarılır. Bu header şəbəkə xətasından sonra sorğunu təkrar göndərəndə eyni qeydin iki dəfə yaranmasının qarşısını alır. Saxlanılan qəbzlər standart olaraq 24 saat saxlanır. Ətraflı: [Təkrar sorğular](./contract#təkrar-sorğular).

## Cavab dili

Xəta və bildiriş mətnlərinin dilini `X-Locale: az|en|ru` və ya `Accept-Language` header-i ilə seçin. Default dil `az`-dır.
