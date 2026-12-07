---
title: İstehsal tərkibi yaratmaq
sidebar_label: Tərkiblər
---

# İstehsal tərkibi yaratmaq

Tərkib eyni istehsal üçün təkrar istifadə olunan materialları, hazır məhsulları və maya paylarını saxlayır. Faktiki material sərfi və hazır məhsul qəbulu [istehsal sənədində](productions.md) aparılır.

## İstifadə qaydası

### Yeni tərkib açın

1. **İstehsalat → Tərkiblər** səhifəsini açıb **Yeni** seçin.
2. **Filial**, **Ad** və **Kod** sahələrini doldurun. Adı «1 stol üçün tərkib» yazmaq miqdarların hansı həcm üçün hazırlandığını göstərir.
3. Mərhələli istehsal istifadə edirsinizsə **İstehsal marşrutu** seçin. Bu imkan şirkətdə aktiv olmalıdır; marşrutu əvvəl [İstehsal marşrutları](routings.md) səhifəsində hazırlayın. Sadə istehsal üçün marşrut məcburi deyil.

### Material və hazır məhsulları daxil edin

4. **Materiallar** tabında sərf ediləcək komponenti, ölçü vahidini və miqdarı yazın. Ən azı bir material olmalıdır.
5. **Çıxışlar və maya bölgüsü** tabında alınacaq məhsulları, miqdarlarını və maya paylarını daxil edin. Ən azı bir hazır məhsul və cəmi **100%** maya payı tələb olunur.
6. Eyni hazır məhsulu öz tərkibinin materialı kimi seçməyin. Material və çıxışın miqdarı və ölçü vahidi fərqli ola bilər.

> **Şəkil əlavə ediləcək —** `media/user-guide/manufacturing/boms/images/screen-01.png`: Tərkibin adı, material sətirləri, hazır məhsullar və maya payları.

### Saxlayıb istehsalda istifadə edin

7. Formanı saxlayın və tərkibin siyahıda göründüyünü yoxlayın.
8. [İstehsal sənədində](productions.md) **Tərkib** sahəsindən bu qeydi seçin. Materiallar və hazır məhsullar sənədə köçürülür. Marşrut bağlanıbsa, mərhələ planı da həmin marşrutdan gəlir.
9. Miqdarlar olduğu kimi köçürülür. Məsələn, 1 stol üçün tərkiblə 100 stol hazırlayırsınızsa, material və çıxış miqdarlarını faktiki həcmə uyğunlaşdırın.

Tərkibi dəyişdikdən sonra əvvəl saxlanmış istehsalı düzəltmək üçün həmin sənədi açın. Düzəliş imkanı sənədin vəziyyətindən və icazənizdən asılıdır.

## Lüğət

| Termin | Bu səhifədəki mənası |
| --- | --- |
| Tərkib | Materialları, hazır məhsulları və maya paylarını birləşdirən təkrar istifadə olunan siyahıdır. |
| Komponent | İstehsalda sərf ediləcək materialdır. |
| Çıxış | İstehsal nəticəsində alınacaq hazır məhsuldur. |
| Maya payı | Material mayasının həmin hazır məhsula ayrılan faizidir. |

Ümumi terminlər üçün [Lüğət](../../../glossary.md) səhifəsinə baxın.

## FAQ

### Tərkib seçmək istehsal üçün məcburidir?

Xeyr. İstehsal sənədində material və hazır məhsul sətirlərini özünüz də doldura bilərsiniz.

### Bir tərkibdə bir neçə hazır məhsul ola bilər?

Bəli. Hər məhsulun miqdarını və maya payını daxil edin; payların cəmi 100% olmalıdır.

### Tərkibdə məhsul miqdarını dəyişmək materialları avtomatik artırır?

İstehsal sənədinə seçiləndə miqdarlar olduğu kimi köçürülür. İstehsal həcminə uyğun material və çıxış miqdarlarını həmin sənəddə yoxlayın.

### Tərkibi dəyişəndə əvvəl yaradılmış istehsal dəyişir?

Avtomatik yenilənmiş sayılmır. Mövcud istehsal sənədinin saxlanmış planını açıb yoxlayın; icra başlamış sənəddə plan dəyişiklikləri məhdudlaşa bilər.
