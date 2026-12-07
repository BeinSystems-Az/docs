---
title: İstehsal sənədi ilə işləmək
sidebar_label: İstehsal sənədləri
---

# İstehsal sənədi ilə işləmək

İstehsal sənədi material sərfini və hazır məhsulun anbara qəbulunu qeyd edir. **Əvvəlcədən istehsal sifarişi yaratmaq məcburi deyil.** Sənədi qaralama saxlamaqla istehsalı təsdiqləmək fərqli nəticə yaradır.

## İstifadə qaydası

### Yeni sənəd açın

1. **İstehsalat → İstehsal sənədləri** səhifəsini açıb **Yeni istehsal** seçin.
2. **Tarix** sahəsini yoxlayın. **Xammal anbarı**nda materialın çıxacağı, **Hazır məhsul anbarı**nda isə məhsulun qəbul ediləcəyi anbarı seçin.
3. İstehsalı mövcud plana bağlamaq istəyirsinizsə **Sifariş (istəyə bağlı)** sahəsini doldurun. Planın hazırlanması ayrıca [İstehsal sifarişləri](orders.md) səhifəsindədir.

### Materialları və alınacaq məhsulu daxil edin

4. Hazır siyahınız varsa, **Tərkib** sahəsindən seçin. Miqdarlar tərkibdən olduğu kimi köçürülür. Məsələn, 1 stol üçün tərkiblə 100 stol hazırlayanda həm hazır məhsul, həm material miqdarlarını uyğunlaşdırın. [Tərkib](boms.md)
5. **Hazır məhsullar** tabında alınacaq məhsulları və **Miqdar**larını yazın. Bir neçə hazır məhsul varsa **Maya payı (%)** cəmi **100%** olmalıdır.
6. **Tərkib** tabında sərf olunacaq materialları və miqdarları yoxlayın. Tərkib seçməmisinizsə, sətirləri özünüz doldurun.

> **Şəkil əlavə ediləcək —** `media/user-guide/manufacturing/productions/images/screen-01.png`: Xammal və hazır məhsul anbarları, istəyə bağlı sifariş və məhsul/material tabları olan istehsal sənədi.

### Sadə istehsalı saxlayın və təsdiqləyin

7. İşi sonra davam etdirmək üçün **Qaralamanı saxla** seçin. Sadə istehsalda bu addım anbar qalığını dəyişmir.
8. Miqdarlar düzgündürsə **Təsdiq** seçin. Materiallar xammal anbarından çıxır, hazır məhsullar qəbul anbarına daxil olur və material mayası məhsullara bölünür.
9. Sənədin **İstehsal edilib** vəziyyətinə keçdiyini, məhsullardakı **Faktiki maya**nı və sənədin material maya yekunlarını yoxlayın. Qalıqları uyğun [anbar qalığı təlimatı](../stock/on-hand.md) ilə tutuşdurmaq üçün həmin hesabatı açın.

Bu sənəddə maya material sərfindən hesablanır; işçilik və əlavə xərc həmin məbləğə daxil deyil.

### Mərhələli istehsalı icra edin

Bu axın şirkətdə mərhələli istehsal aktivdirsə istifadə olunur. İstehsal sənədi marşrutu seçilmiş tərkibdən götürür. [Tərkib](boms.md)

1. Marşrutlu tərkib seçdikdən sonra **Qaralamanı saxla** seçin.
2. **Gediş** tabında hazır mərhələni başladın. Faktiki material sərfini qeyd edin, sonra mərhələni tamamlayın.
3. Material sərfi **dərhal anbarı azaldır**. Mərhələni tamamlamaq hazır məhsulu hələ anbara qəbul etmir.
4. Məcburi mərhələləri və faktiki sərfi yoxlayıb yekun **Təsdiq** edin. Hazır məhsul qəbul edilir; əvvəl qeydə alınmış material sərfi ikinci dəfə yazılmır.

Sex operator ekranı aktivdirsə **Sexə burax** mərhələlər üçün iş tapşırıqları yaradır; operatorlar həmin tapşırıqlarda işləyir.

> **Şəkil əlavə ediləcək —** `media/user-guide/manufacturing/productions/images/screen-02.png`: Gediş tabında mərhələlər, faktiki sərf və tamamlanma vəziyyəti.

### Səhvi düzəldin

Təsdiqlənmiş sənədi açıb **Qaralamaya qaytar** seçin və əməliyyatın nəticəsini təsdiq pəncərəsində oxuyun. Sənəd saxlanır, onun yaratdığı anbar və uçot təsirləri geri alınır. Dəyişiklikdən sonra sənədi yenidən təsdiqləyin.

Hazır məhsul sonrakı sənəddə istifadə edilibsə və ya aktiv operator işi varsa sistem geri qaytarmanı bloklayır. Əvvəl həmin asılılığı aradan qaldırın. Açıq mərhələli sənəddə yanlış sərf üçün **Gediş** tabının əlavə əməliyyatlarında **Sərfi geri al** seçin.

## Lüğət

| Termin | Bu səhifədəki mənası |
| --- | --- |
| İstehsal sənədi | Faktiki material sərfini və hazır məhsul qəbulunu birləşdirən sənəddir. |
| Tərkib | Təkrar istifadə olunan material və hazır məhsul siyahısıdır. |
| Maya payı | Material mayasının hazır məhsullar arasında bölünmə faizidir. |
| Mərhələ | Mərhələli istehsalda ayrıca başladılan və tamamlanan iş addımıdır. |

Ümumi terminlər üçün [Lüğət](../../../glossary.md) səhifəsinə baxın.

## FAQ

### Sifariş olmadan istehsal edə bilərəm?

Bəli. **İstehsal sənədləri → Yeni istehsal** ilə başlayın. Sifariş istəyə bağlıdır.

### Tərkibdən gələn miqdarlar avtomatik artırılır?

Xeyr. Miqdarlar olduğu kimi köçürülür. Hazır məhsul və material miqdarlarını hazırlayacağınız həcmə uyğun yoxlayın.

### Qaralama saxlamaqla təsdiqləməyin fərqi nədir?

Sadə istehsalda qaralama saxlamaq anbar hərəkəti yaratmır. **Təsdiq** material sərfini və hazır məhsul qəbulunu yaradır. Mərhələli istehsalda ayrıca qeyd edilən material sərfi isə yekun təsdiqdən əvvəl də anbarı azaldır.

### Ekran turunu yenidən necə açım?

Sənədin yuxarı hissəsində marşrut işarəli **Turu başlat** düyməsini seçin. **Növbəti**, **Geri**, bağlama düyməsi və ya **Escape** ilə idarə edin. Tur məlumat yazmır və sənədi təsdiqləmir. Yanındakı info düyməsi bu təlimatı ayrıca tabda açır.

### Gediş tabı niyə görünmür?

Mərhələli istehsal şirkətdə aktiv olduqda və marşrutlu tərkib seçildikdə bu tab görünür.
