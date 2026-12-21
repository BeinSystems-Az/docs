---
sidebar_position: 1
title: Versiya və əsas URL
---

# Versiya və əsas URL

Bütün API sorğuları bu əsas ünvana göndərilir:

```text
https://<api-host>/api/v1
```

`<api-host>` dəyəri inteqrasiya başlayanda sizə təqdim olunur. Sorğular və cavablar JSON formatındadır; `Accept: application/json` header-ini göndərin.

Onlayn mağaza üçün açıq (token tələb etməyən) endpoint-lər ayrıca `/api/store/v1/{store}/...` yolundadır və öz səhifələrində göstərilib.

Geriyə uyğun olmayan dəyişiklik yalnız yeni API versiyası ilə və ya əvvəlcədən elan edilməklə edilir.
