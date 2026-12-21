---
sidebar_position: 1
title: Mühasibatlıq və maliyyə
---

# Mühasibatlıq və maliyyə

Bu modulun API resursları aşağıdadır. Endpoint kontraktı üçün resurs səhifəsini açın.

## Resurslar

### Uçot quruluşu və master məlumatlar

| Resurs | Nə üçün istifadə olunur |
| --- | --- |
| [Hesab planı](./resources/account) | Baş kitab sətirlərində istifadə olunan hesab iyerarxiyası və uçot rolları. |
| [Hesab xüsusiyyətləri](./resources/account-property) | Məhsul, tərəfdaş və vergi üçün hansı hesabların (gəlir, xərc, debitor və s.) istifadə olunacağını təyin edir. |
| [Xərc kateqoriyaları](./resources/expense-category) | Birbaşa xərc sətirlərini xərc hesabı və vergi davranışı ilə bağlayır. |
| [Pul hesabları](./resources/wallet) | Kassa və bank hesablarını valyuta, uçot hesabı və cari qalıqla saxlayır. |
| [Valyutalar](./resources/currency) | ISO valyuta kodlarını, göstərilmə dəqiqliyini və bağlı məzənnələri saxlayır. |
| [Valyuta məzənnələri](./resources/currency-rate) | Xarici valyutanın tarix üzrə əsas valyutada qiyməti (məs. 1 USD = 1.7 AZN). |
| [Vergilər](./resources/tax) | Lokalizasiya paketinin təqdim etdiyi vergi təriflərini oxumaq üçündür. |
| [Vergi profili](./resources/tax-profile) | Tenantın vergi ödəyicisi tipi, rejimi və lokalizasiya hazırlığını saxlayır. |
| [Ölkələr](./resources/country) | Tərəfdaş və təşkilat məlumatlarında istifadə olunan ölkə kataloqudur. |

### Gündəlik maliyyə sənədləri

| Resurs | Nə üçün istifadə olunur |
| --- | --- |
| [Jurnal yazılışları](./resources/journal-entry) | Manual debet/kredit yazılışları, jurnal hesabatı və jurnal sətirləri. |
| [Birbaşa xərclər](./resources/direct-expense) | Fakturasız xərci xərc kateqoriyası, pul hesabı və məbləğ sətirləri ilə uçota alır. |
| [Ödənişlər](./resources/payment) | Daxil olan və çıxan ödənişi pul hesabı və açıq sənədlərə bölgü ilə idarə edir. |
| [Pul hesabı transferləri](./resources/wallet-transfer) | İki pul hesabı arasında daxili pul köçürməsini idarə edir. |
| [Satış qaytarışları](./resources/sale-return) | Satış sənədi əsasında malın müştəridən geri qaytarılması. |
| [Alış qaytarışları](./resources/purchase-return) | Alış sənədi əsasında malın təchizatçıya geri qaytarılması. |

### Borc və uzlaşdırma

| Resurs | Nə üçün istifadə olunur |
| --- | --- |
| [Borclar](./resources/debt) | Tərəf-müqabil üzrə debitor və kreditor qalığını və borc tarixçəsini oxumaq üçündür. |
| [Maliyyə uzlaşdırması](./resources/finance) | Açıq jurnal sətirlərini göstərir, uzlaşdırır və tərəfdaş qalıqlarını qaytarır. |

### Əsas vəsaitlər

| Resurs | Nə üçün istifadə olunur |
| --- | --- |
| [Əsas vəsait kateqoriyaları](./resources/fixed-asset-category) | Kartlar üçün hesabları və amortizasiya qaydalarını təyin edir; yaradıldıqdan sonra redaktə olunmur. |
| [Əsas vəsaitlər](./resources/fixed-asset) | Əsas vəsait kartları: uçota alma, istismara vermə, konservasiya və əməkdaşa təhvil. |
| [Əsas vəsait transferləri](./resources/fixed-asset-transfer) | Aktivi başqa istifadə yerinə (anbara) və ya maddi-məsul şəxsə keçirir. |
| [Əsas vəsait satışları](./resources/fixed-asset-sale) | Aktivləri müştəriyə satır; təsdiqdə kart `sold` olur və borc yaranır. |
| [Əsas vəsait silinmələri](./resources/fixed-asset-scrap) | Yararsız aktivləri uçotdan silir; təsdiqdə kart `scrapped` olur. |
