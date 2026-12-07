# API sənədləşdirmə standardı

Bu daxili qaydalar API bölməsini yaradan və yeniləyən developer-lər üçündür.

## Fakt mənbəyi

- Route, middleware, controller, request validation, DTO, action/service, presenter və testlər API kontraktının mənbəyidir. Backend dəyişmirsə, onu yalnız oxuyun.
- Kodla təsdiqlənməyən path, field, tip, məcburilik, status, permission, xəta və nəticə yazmayın.
- src/generated/api-routes.json avtomatik route snapshot-ıdır; əl ilə redaktə etməyin. Backend route-u dəyişəndə npm run generate:reference işlədin.

## Sabit API quruluşu

Menyu ardıcıllığı: versiya və əsas URL, autentifikasiya və kontekst, ümumi kontrakt, sonra ERP frontend menyusunu izləyən API kateqoriyaları. Eyni menyu ekranında idarə olunan hər API resursu ayrıca səhifədə olmalıdır; fərqli biznes sənəd növləri ortaq endpoint işlətsə belə, hər növ üçün ayrıca API səhifəsi yaradın və uyğun type/filter nümunələrini verin. Ayarların çoxsaylı açarları bir xüsusi API resursundan idarə olunursa, onları bir API səhifəsində saxlayın. API bölməsində istifadəçi interfeysi təlimatı və təkrarlanan biznes workflow-u saxlanmır. API-si olmayan frontend bölməsi üçün saxta endpoint kateqoriyası yaratmayın.

Modul səhifəsi həmin modulun API resurslarına indeks verir. Bir resurs səhifəsi resursun bütün endpointlərini bir yerdə saxlayır. Mövcud public URL-ləri qoruyun; URL dəyişikliyi zəruridirsə, köhnə URL üçün redirect yaradın.

API reference əhatəsindən qəsdən çıxarılan resurs və route-ları internal/api-doc-exclusions.json-da əsaslandırması ilə qeyd edin; route audit-i bu siyahını yoxlamalıdır. Yeni resurs səhifələri internal/resource-page-template.md şablonuna uyğun olmalıdır. Giriş qısa API məqsədini və lazım olduqda auth, permission, tenant və filial kontekstini bildirir. Təkrarlanan biznes xülasələri məcburi deyil. State keçidini yalnız konkret API davranışını anlamaq üçün lazım olduqda saxlayın.

## Endpoint məzmunu

- Hər operation ayrıca başlıq, HTTP metodu və tam endpoint yolu ilə göstərilir.
- Hər operation üçün ayrıca sintetik request və success response JSON nümunəsi verin. Request headers, path, query və body hissələrini aydın ayırır; istifadə olunmayan hissələr boş obyektdir.
- Permission və həmin operation-a aid, backend-də təsdiqlənmiş əsas xətaları göstərin.
- Field cədvəlini yalnız inteqrasiya üçün vacib field-ləri bir yerdə anlamağa kömək etdikdə saxlayın. Field adı, tipi və qısa texniki məna verin.
- Stok, rezerv, jurnal, vergi və state təsirini yalnız konkret API nəticəsi üçün vacib və backend-də təsdiqlənmiş olduqda yazın.
- İzahlar Azərbaycan dilində, endpoint və JSON field adları ingiliscədir. Nümunələrdə real token və ya müştəri məlumatı işlətməyin.

## Yoxlama

Handoff-dan əvvəl npm run check işlədin. Route audit-i backend snapshot-ı ilə müqayisə etməli, qırıq link və etibarsız JSON saxlanmamalıdır.

Ətraflı qərarlar: internal/decisions/001-api-reference-structure.md, internal/decisions/002-api-docs-follow-frontend-navigation.md


## Sənədləşdirmə

İstifadəçi təlimatı və sənəd hazırlanması üçün [vahid sənədləşdirmə standartını](internal/documentation-standard.md)
və [BEIN docs skill-ini](skills/bein-docs/SKILL.md) tətbiq edin. Public sənədlərin əsas ünvanı
https://docs.beinsystems.az-dır; istifadəçi qaydalarını ERP frontend-də ayrıca saxlamayın.
