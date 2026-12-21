# BEIN sənədləşdirmə standartı

Status: qəbul edilib, 2026-11-20. İstifadəçi və API sənədləşməsinin əsas mənbəyi bu repository-dir; yayımlanan ünvan https://docs.beinsystems.az-dır.

## Mənbə və əhatə

- İstifadəçi qaydalarını docs/user-guide/ altında, API kontraktını docs/api/ və docs/modules/ altında hazırlayın. ERP frontend public/docs/ altında paralel təlimat yaratmayın.
- Backend/frontend reposundakı docs/ mühəndislik, arxitektura və tətbiq sübutları üçündür. Daxili AGENTS, skill, test qeydi, private host, token və real müştəri məlumatını public təlimata köçürməyin.
- Mövcud səhifəni yeniləyin və public URL-i qoruyun. Yeni səhifə yalnız ayrıca real ekran/sənəd niyyəti üçün yaradılır. URL dəyişirsə mövcud sayt mexanizmi ilə redirect hazırlayın; 404 səhifəsini uğurlu keçid saymayın.
- ERP-də info ikonu konkret ekranın uyğun https://docs.beinsystems.az/docs/... səhifəsini yeni tabda açır. Tour qısa ekran yönləndirməsidir; tam istifadəçi təlimatının ikinci nüsxəsi deyil.

## İş ardıcıllığı

1. Oxucu və işi müəyyən edin: istifadəçi təlimatı, API inteqrasiyası, yoxsa daxili mühəndislik qeydi. İstənilən scope-u qoruyun; bir səhifə düzəlişi bütün modulların auditi deyil.
2. Mövcud sidebar və səhifəni tapın. Adlar üçün backend navigation_menu.php və metadata, real addımlar üçün frontend route/component, nəticə və məhdudiyyət üçün action/service/presenter/testləri izləyin. Cari kod, lokal ekran və serverdə yayımlanan versiya fərqli ola bilər; lokal imkanları avtomatik server faktı kimi yazmayın.
3. İstifadəçi mətnini aşağıdakı səhifə standartı ilə yazın. API sənədi üçün [API qaydalarını](../AGENTS.md#api-sənədləşdirmə-standardı) və [resurs şablonunu](resource-page-template.md) tətbiq edin. API route dəyişməyibsə generated reference-i səbəbsiz yeniləməyin.
4. Mətnin mənbədəki menyu/sahə/düymə adı, məcburilik, saxla/təsdiq fərqi, nəticə və düzəliş yolu ilə uyğunluğunu yoxlayın. Yeni fakt qeyri-müəyyəndirsə onu təsdiqlənmiş addım kimi təqdim etməyin.
5. Sidebar adını və əlaqəli info keçidini uyğunlaşdırın. Yalnız dəyişiklikdən təsirlənən mövcud təlimatları düzəldin; mövcud quruluşu genişləndirmək üçün uydurma qruplar yaratmayın.

## İstifadəçi təlimatı səhifə standartı

- İstifadəçi təlimatı sahibkar və ERP istifadəçisi üçündür; interfeysdə işi necə görməyi və hansı nəticəni gözləməyi addım-addım izah edir.
- İstifadəçi təlimatı sidebar-ı ERP frontend menyusunun güzgüsü olmalıdır: eyni qruplar, alt qruplar, ardıcıllıq və görünən səhifə adları. Menyu faktı üçün `/home/ali/Projects/erp-backend/database/system-metadata/navigation_menu.php`-ı, faktiki route və səhifə üçün frontend route/component-lərini yoxlayın. Sənədin `sidebar_label`-ı varsa, frontend-dəki menyu etiketi ilə eyni yazılmalıdır.
- Frontend-dəki hər işlək leaf route və biznes sənədi üçün ayrıca user-guide səhifəsi yaradın. Eyni səhifədəki bir sənədin mərhələləri bir sənəddə qala bilər, amma fərqli sənəd növlərini, siyahı səhifələrini və ya menyu bəndlərini bir ümumi təlimata yığmayın. Məsələn, anbar daxilolması, çıxışı, yerdəyişməsi, silinməsi və inventarizasiyası ayrı təlimatlardır.
- Sidebar-da frontend-də olmayan uydurma kateqoriya yaratmayın. Modul icmalı və “bütün əməliyyatlar” kimi redaksiya qrupları frontend menyusunu əvəz etməməlidir. Frontend marşrutu olmayan və ya `route_path`-ı boş olan menyu elementi üçün işlək təlimat uydurmayın; bunu uyğun səhifədə qısa məhdudiyyət kimi qeyd edin.
- Səhifənin H1 və front matter `title`-ı eyni, bir frontend ekranı və ya bir sənəd niyyətini ifadə edən ad olmalıdır. Girişdə həmin səhifənin nə üçün olduğunu və onun yaratdığı/yaratmadığı əsas nəticəni bir-iki aydın cümlə ilə izah edin.
- Səhifə bu ardıcıllıqla qurulur: giriş, `## İstifadə qaydası`, `## Lüğət`, `## FAQ`. Əlaqəli təlimatlara əsas addımın içində, uyğun kontekstdə keçid verin; əlavə bölmə yalnız həqiqətən kömək edirsə yaradın.
- `## İstifadə qaydası` həmin səhifənin əsas, ardıcıl iş axınıdır. İlk addımda dəqiq həmin frontend səhifəsini açdırın; istifadəçiyə bir neçə siyahı arasından “lazım olanı seçməyi” tapşırmayın. Addımları `###` ilə mərhələlərə bölün və konkret sahə, düymə, seçim, yadda saxlama/təsdiq əməliyyatı və nəticəni göstərin.
- Sənəd səhifəsi ən azı bunları cavablandırmalıdır: sənəd nədir və nə vaxt istifadə olunur; yeni sənəd necə yaradılır; başlıq və sətirlər necə doldurulur; hansı yoxlama/təsdiq əməliyyatı nə vaxt edilir; nəticə harada görünür; düzəliş və ləğv üçün hansı məhdudiyyətlər var. Yalnız həmin sənəd növünün sahələrini və nəticəsini izah edin.
- Ayrıca “Başlamazdan əvvəl” bölməsi yaratmayın. Lazım olan hazırlığı girişdə və ya aid olduğu addımın özündə izah edin. Sahənin məqsədini həmin sahədən istifadə edilən addımda yazın.
- Hər təlimat səhifəsində həmin axına aid `## Lüğət` və `## FAQ` olmalıdır. Lüğətdə səhifəyə xas terminləri izah edin; ümumi terminlər üçün ümumi [Lüğət](/docs/glossary) səhifəsinə keçid verin. FAQ yalnız həmin əməliyyatla bağlı real suallara qısa və aydın cavab versin.
- FAQ-da hər sualı `###` başlığı, cavabı isə dərhal altındakı adi mətn kimi yazın. Bu, hər sual üçün başlıq üslubunu və Docusaurus-un birbaşa keçidini verir. Accordion məcburi deyil; yalnız sual sayı və cavabların uzunluğu bunu əsaslandıranda, sayt dizaynına uyğunluğu yoxlanaraq istifadə edin.
- Ekran görüntüsü və video qeydlərini ayrıca qalereyaya yığmayın. Fayllar Docusaurus-a məxsus qovluqda deyil, repository kökündən nisbi və başqa sistemə köçürülə bilən `media/user-guide/` ağacında saxlanmalıdır: `media/user-guide/<module-path>/<page-id>/images/<english-name>.png` və `media/user-guide/<module-path>/<page-id>/videos/<english-name>.mp4`. Modul yolu ERP menyusundakı ingiliscə slug-ları, səhifə ID-si isə təlimat faylının adını izləyir. Markerin yolu dəqiq server hədəfini göstərməli, şəkil və videonun nəyi göstərdiyi eyni sətirdə aydın yazılmalıdır. Adlar kiçik ingilis hərfləri və defislə yazılır; hər səhifədə şəkillər üçün `screen-01`, videolar üçün `walkthrough-01` ardıcıllığı işlədilir. Media faylları hazır deyilsə, yalnız marker yazılır; boş asset faylı yaradılmır.
- Menyu, düymə, tab və sahə adlarını, məcburilik və nəticələri backend metadata-sı və frontend davranışı ilə tutuşdurun. Təsdiqlənməyən addımı fakt kimi yazmayın; modula və icazəyə bağlı sahələri bunu açıq qeyd etməklə izah edin.
- Standart dəyişəndə əvvəlcə bu bölməni yeniləyin, sonra ona uyğun bütün mövcud istifadəçi təlimatı səhifələrini və sidebar quruluşunu eyni tapşırıqda uyğunlaşdırın.

## Yekun yoxlama və yayım

- Handoff-dan əvvəl npm run check işlədin. Bu, navigation, API facts/resource audit və Docusaurus build-i işlədir. Qırıq link, MDX və JSON xətasını aradan qaldırın; həll olunmayan və scope-dan kənar nasazlığı dəqiq bildirin.
- Lokal preview lazımdırsa README-dəki Docusaurus mexanizmini işlədin, hazır compile-dan sonra ayrıca HTTP və brauzer yoxlaması edin. Məqalənin başlığını, addımlarını, məzmun keçidlərini və media-nı görünən ekranda yoxlayın.
- Lokal source/build, lokal preview və canlı domain-də yayımlanma ayrı sübutlardır. Dəyişən canlı URL üçün HTTP uğuru ilə yanaşı yeni məzmunu da yoxlayın; köhnə səhifənin HTTP 200 cavabı yeni məzmunun yayımlandığı demək deyil.
- Yayım README və .github/workflows/deploy.yml üzrədir: master push deploy-u işə salır. Sənəd yazmaq ayrıca deployment və ya birbaşa cluster dəyişikliyi icazəsi deyil. İstifadəçinin mövcud yayım icazəsini nəzərə alın; icazə yoxdursa yoxlanmış dəyişikliyi hazırlayın və yayım statusunu dürüst bildirin.

