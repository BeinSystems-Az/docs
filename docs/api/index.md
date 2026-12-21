---
sidebar_position: 1
title: API
---

# BEIN ERP API

Bu bölmə BEIN ERP ilə inteqrasiya edən xarici sistemlər üçündür: REST API ilə məlumat oxumaq və yazmaq, webhook ilə dəyişikliklərdən xəbər tutmaq.

## Başlamaq üçün

1. [Versiya və əsas URL](../intro) — sorğuların göndəriləcəyi ünvan.
2. [Autentifikasiya](./authentication) — integration token, filial və dil seçimi.
3. [Ümumi qaydalar](./contract) — cavab formatı, pagination, xətalar, təkrar sorğular və webhook-lar.
4. Lazım olan resursu sol menyudan seçin. Hər resurs səhifəsində endpoint-lər, icazələr və request/response nümunələri var.

## İlk sorğu

```bash
curl https://<api-host>/api/v1/branches \
  -H "Authorization: Bearer bei_int_<public-id>.<secret>" \
  -H "Accept: application/json"
```

API host-u və integration token-i sizə BEIN və ya müştəri şirkətin ERP administratoru verir.
