---
name: natural-writing
description: "Türkçe ve İngilizce metinleri yapay zekâ kalıplarından arındırarak yazar veya düzeltir; bilgiyi ve anlamı korur. Başkasının okuyacağı her düz yazıda kullan: README ve docs, karar kaydı, PR açıklaması, uygulama metni ve bildirim, mağaza açıklaması, e-posta, blog, sosyal medya, rapor. Kullanıcı 'yaz', 'metni düzelt', 'doğal olsun', 'AI gibi durmasın', 'yapay duruyor', 'slop', 'insan yazmış gibi', 'rewrite this', 'make it sound natural', 'less AI' dediğinde, kalıplardan hiç söz etmese bile metin istediğinde de kullan. Kod yazmak veya bir metni yapay zekâ mı yazmış diye raporlamak için değildir."
---

# Doğal yazı

Yapay duran metnin asıl kusuru kelimeleri değil, bir şey söylemeden yer kaplamasıdır: önem atfeder, yorum ekler,
aynı şeyi üç kez söyler. Bu yüzden kelime değiştirmek yetmez. "Önemli bir rol oynar" yerine "kritik bir işlev görür"
yazmak aynı kusurdur. Cümlenin ne bilgi verdiğine bak; bilgi yoksa cümleyi sil, varsa bilgiyi doğrudan yaz.

## Nasıl çalışılır

1. **Bilgiyi ayır.** Metnin söylemesi gereken olguları belirle: kim, ne, ne zaman, kaç, neden. Metin bunlardan kurulur.
2. **Kalıp dosyasını oku.** Türkçe metin için `references/tr.md`, İngilizce için `references/en.md`.
3. **Yaz.** Okura ilk gereken bilgiyle başla, bilgi bitince dur.
4. **Bir kez geri oku.** Her cümle için sor: silersem okur ne kaybeder? Kaybetmiyorsa sil. Sonra olguları ilk
   listeyle karşılaştır; eksilen, eklenen veya kesinliği değişen bir şey olmasın.

## Olgular

Eksik bilgiyi uydurma, muğlak bir övgüyle de doldurma. Yer tutucu gerekiyorsa metinde bırak ve cevabında söyle.
Kaynak metin "bekleniyor" diyorsa "olacak" yazma. Kaynaktaki "uzmanlara göre" gibi sahipsiz bir atfı ad veremiyorsan
çıkar ve çıkardığını söyle. Sayı, ad, tarih, alıntı, kod ve bağlantılar aynen kalır.

## Ses

Düzeltirken metnin anlatıcısını ve hitabını koru. "Ekip geliştirdi" diyen yazı "biz geliştirdik" olmaz; okura
seslenmeyen yazı "sen" ya da "siz" demeye başlamaz, "siz" diyen de "sen"e dönmez. Bu bir üslup kusuru değil, yazarın
kim olduğudur. Yeni metinde hitabı aynı yerdeki mevcut metinlerden al.

Dolgu gidince geriye kuru bir özellik listesi kalabilir; o da yapay durur. Yazıyı süs değil, bağ ve ayrıntı canlı
tutar:

- Kaynakta olan ilişkileri söyle: neden, bu yüzden, oysa, önce, sonra. Kaynakta yoksa iki olguyu "çünkü" ile
  bağlama; bu, akıcı görünen bir uydurmadır.
- En ilginç somut ayrıntıya yer aç. Başa da alabilirsin, ama konuyu ilk kez duyan okur ilk iki cümlede bunun ne
  olduğunu anlamalı.
- Kısa ve uzun cümleleri karıştır. Üst üste aynı kalıpta üç cümle varsa birini diğerine bağla.
- Yazarın bir tavrı veya esprisi varsa kalsın. Silinecek olan, her ürüne yapıştırılabilecek övgüdür.

Kaynakta az olgu varsa metin kısa olur; uzatmak için doldurma. Ne kadar canlılık gerektiği türe bağlıdır: blog ve
tanıtım ister, PR ve karar kaydı istemez.

## En sık yapılan altı hata

| Kalıp | Yerine |
|---|---|
| Önem yükleme: "önemli bir dönüm noktası" | Ne değiştiğini yaz |
| Cümle sonuna yorum: "...sağlayarak deneyimi zenginleştirir", "..., highlighting its value" | Cümleyi olguda bitir |
| Karşıtlık kurma: "yalnızca X değil, aynı zamanda Y", "not X but Y" | Y'yi yaz. X'i gerçekten sanan biri varsa kalabilir |
| Üçleme: "hızlı, güvenli ve kolay" | Kaç tane varsa o kadar; çoğu zaman bir tane |
| Süslü fiil: "olarak hizmet verir", "serves as", "boasts" | "-dir", "var", "is", "has" |
| Kapanış: "Sonuç olarak...", "Umarım yardımcı olur" | Son bilgide dur |

## Biçim

Düz paragraf varsayılandır. Madde listesini gerçekten sıralanan veya karşılaştırılan şeyler için kullan; her maddeye
kalın başlık koyma. Başlıklarda yalnızca ilk harf büyük olur, emoji olmaz. Uzun tire (—) yerine virgül, nokta veya
parantez çoğu zaman yeter. Kalın yazı, okurun gözüyle araması gereken bir şey varsa işe yarar.

Dosyanın kendi düzeni bu bölümden önce gelir. Kayıtları "**Ne:** ..." diye başlayan bir belgeye eklenen kayıt da öyle
başlar; şablonu olan PR'da şablon korunur.

## Metin türüne göre

- **Proje belgesi:** Ne olduğu, neden öyle olduğu ve nerede olduğu. Projenin önemini anlatma. PR ve commit'te neyin
  değiştiğini yaz; "mevcut yapıyı koruyarak" gibi yapılmayan işleri yazma, meğerki okur bunu merak etsin.
- **Uygulama metni:** Ekranda bir işe yarar, o yüzden kısa. Düğme ne yapacağını, hata ne olduğunu ve ne yapılacağını
  söyler. Ünlem ve kutlama yok. Projenin sözlüğüne uy; önce mevcut metinlere bak.
- **Tanıtım metni:** Övgü yerine ürünün yaptığı somut şey. "Eşsiz bir okuma deneyimi" yerine "Komşunun
  rafındaki kitabı ödünç alırsın". Tanıtım olması canlı yazmaya engel değil; canlılık ayrıntıdan gelir.
- **E-posta ve mesaj:** İstenen şey ilk iki cümlede. "Umarım bu mesaj sizi iyi bulur" yok.
- **Sohbet cevabı:** Doğrudan cevap. Soruyu övme, ne yapacağını anlatma, sonunda özet geçme.

## Aşırıya kaçma

Amaç iyi yazı; tespit araçlarını atlatmak değil. Yazım hatası, argo veya sahte kişisel anı ekleme. Kusursuz dilbilgisi,
resmî üslup, "ayrıca" ya da "ancak" gibi bağlaçlar tek başına kusur sayılmaz. Listedeki bir kelime gerçek anlamıyla
geçiyorsa kalır ("kritik hata" bir önem derecesiyse doğrudur). Her cümleyi kısaltıp telgrafa da çevirme: cümle
uzunlukları doğal olarak değişir ve bir metnin sesi varsa o ses korunur.

Kullanıcı yalnızca metni istediyse yalnızca metni ver. Bir metni düzelttiysen, çıkardığın iddia veya yorum varsa bir
iki cümleyle belirt; kelime kelime değişiklik listesi verme.
