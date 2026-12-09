# Metabolizma

Aile içi kullanım için iPhone'a uygun sağlık takip uygulaması. Tahlil kâğıdındaki **bozuk değerleri** girersin ya da fotoğraftan aktarırsın; uygulama her değeri genel kılavuz aralıklarıyla karşılaştırır, ne anlama gelebileceğini anlatır, birlikte bakılması gereken testleri gösterir ve bu değerlere göre **günlük yaşam tarzı programını kendiliğinden oluşturur.** Beslenme günlüğüyle kalori, makro, lif, doymuş yağ ve eklenmiş şeker kaba taslak hesaplanır.

> **Bu uygulama tıbbi tavsiye değildir.** Kişisel ve aile içi takip ile bilgilendirme amaçlıdır; tanı, tedavi veya doktor muayenesinin yerine geçmez.

## Özellikler

| Sekme | İçerik |
|---|---|
| **Bugün** | Program: bozuk değerlerden otomatik oluşan günlük adımlar ("Neden" satırıyla), takviyeler · Beslenme: öğün öğün yemek günlüğü, kalori halkası, makro çubukları, kişisel hedefler · Takvim: 90 günlük ızgara, son 7 gün |
| **Tahlil** | Düzeltilecekler (zaman grafiğiyle), sınırda ve takipteki değerler, düzelenler, otomatik hesaplamalar; fotoğraftan/PDF'ten aktarma, elle ekleme, geçmiş, kilo ve bel |
| **Ana Sayfa** | Sabit, kaydırmasız özet ekranı: aile üyesi seçimi, program / uyum / kalori halkaları, bozuk değer sayısı, kontrole kalan gün, şekersiz seri, düzelen değerler, tek dokunuşla "sıradaki adım" |
| **Rehber** | Besin listesi, 13 vitamin (seçili kişinin değeriyle), tatlı krizi sayacı, etiket hesaplayıcı |
| **Profil** | Kişi bilgileri (cinsiyet, doğum yılı, boy, kilo, hareket düzeyi, hedef, kalp-damar riski), beslenme takibi anahtarı, takviyeler, kendi yemekleri, aile üyeleri, yedekleme, KVKK |

### Test kapsamı (~80 test)

Vitaminler, mineraller ve eser elementler, şeker metabolizması, lipidler, karaciğer, böbrek, hemogram, tiroid, hormonlar, inflamasyon ve kas, takip belirteçleri (PSA, CEA: yalnızca kayıt, yorum yok).

### Beslenme günlüğü

- **560 yemek ve besin, 770'ten fazla arama adı:** Türk mutfağı ağırlıklı (çorbalar, zeytinyağlılar, etli yemekler, pilavlar, hamur işleri, kahvaltılıklar, tatlılar, içecekler, hazır yemekler). Değerler 100 g başınadır ve yaklaşıktır.
- **Ev ölçüleri:** kepçe, kase, dilim, adet, su bardağı, yemek kaşığı, avuç vb.; istenirse gram.
- **Akıllı arama:** Yazım hatalarını tanır ("mercmek corba" → Mercimek çorbası).
- **Bulunamazsa:** Malzemelerden tarif kurma (porsiyon başına otomatik hesap) veya ürün etiketinden ekleme.
- **Favoriler, son yenenler, dünkü öğünü kopyalama.**
- **Kişisel hedefler:** Mifflin-St Jeor ile kalori; protein 1,0–1,2 g/kg; yağ %30; lif 25–30 g; doymuş yağ enerjinin %10'u (kolesterol yüksekse %7); eklenmiş şeker 25 g.
- **Programla bağlantı:** Günlükteki eklenmiş şeker ve ekmek dilimi, Bugün sekmesindeki ilgili maddelere kendiliğinden işlenir.
- Kişi bazında **kapatılabilir**; ton bilgilendiricidir, ceza dili kullanılmaz.

### Fotoğraftan / PDF'ten tahlil aktarma

iPhone'un **Canlı Metin** özelliğiyle fotoğraftaki metin kopyalanıp uygulamaya yapıştırılır. Uygulama Türk laboratuvarlarının yazımlarını ("GLUKOZ (AÇLIK)", "ALT (SGPT)", "GAMA GT", "25-OH Vitamin D", "WBC", "PLT" vb.), ondalık virgülü, laboratuvar aralığını ("70 - 100", "< 200") ve yüzde/mutlak sayı ayrımını tanır. Kaydetmeden önce önizleme ve düzeltme ekranı gösterilir. **Fotoğraf uygulamaya alınmaz ve hiçbir yere gönderilmez.**

### Görünüm ve tasarım sistemi

- Oura, Apple Sağlık ve Linear çizgisinde tek tasarım sistemi: Ana Sayfa tek büyük günlük skor etrafında kurulu, metrikler gruplanmış listede, sekme çubuğu düz; sabit tipografi ölçeği (34 / 22 / 17 / 15 / 13).
- Sade, tek vurgulu tasarım: zümrüt yeşili (#0E9F6E açık / #10B981 koyu) tek vurgu rengi; kırmızı yalnızca bozuk/kritik değerler, turuncu yalnızca "sınırda" etiketi için.
- Saf beyaz ve siyah kullanılmaz; katmanlı yüzeyler (açık: #F6F7F9 / #FCFCFD / #EFF1F4, koyu: #0B0E14 / #141923 / #1C2331).
- Renk, köşe yuvarlaklığı ve boşluklar merkezi CSS değişkenleriyle (token) tanımlıdır; sayılarda eşit genişlikli rakam (tabular-nums) kullanılır.
- Profil sekmesinden **Otomatik / Açık / Koyu** görünüm seçilebilir; ayar cihaza özeldir.

### Otomatik hesaplamalar

HOMA-IR, eGFR (CKD-EPI 2021, ırk içermeyen), FIB-4, Mentzer indeksi, transferrin satürasyonu, albüminle düzeltilmiş kalsiyum, non-HDL kolesterol, TG/HDL oranı.

### Güvenlik kuralları

- **Kritik değer uyarısı:** Sodyum, potasyum, kalsiyum, magnezyum, glukoz, hemoglobin, lökosit, nötrofil, trombosit, trigliserid, CK, D vitamini, selenyum ve B6 için kritik eşik aşılırsa kırmızı uyarı ve "hemen doktora başvur / 112" mesajı.
- **Laboratuvar aralığı önceliği:** Kullanıcı tahlil kâğıdındaki aralığı girerse varsayılan aralık yerine o kullanılır.
- **Girilmeyen test = değerlendirilmedi:** Uygulama girilmeyen testleri "normal" saymaz.
- **Cinsiyet ve yaş:** Aralıklar kişinin cinsiyetine ve yaşına göre seçilir; LDL, non-HDL ve ApoB hedefleri kişinin kalp-damar riskine göre değişir.
- **Döngüye bağlı hormonlar:** Kadınlarda östradiol, FSH, LH; herkes için serbest testosteron, DHEA-S ve AMH, laboratuvar aralığı girilmeden yorumlanmaz.

## Kaynaklar

Referans aralıkları ve öneriler şu kılavuzlara dayanır: ADA Standards of Care 2026, ESC/EAS 2019 dislipidemi kılavuzu ve 2025 güncellemesi, KDIGO 2024 CKD, ACR 2020 gut, WHO 2024 hemoglobin, WHO 2020 ferritin, WHO folat eşikleri, NICE NG239 (B12), Endocrine Society 2024 D vitamini, ETA 2013 ve RACGP subklinik hipotiroidi, ACG karaciğer testleri, AASLD/AAFP MASLD, IZiNCG çinko eşikleri.

> İçerik, ailenin kullanımına açılmadan önce bir iç hastalıkları uzmanı veya biyokimya uzmanı tarafından gözden geçirilmelidir.

## Kurulum

### GitHub Pages

1. `index.html` ve `README.md` dosyalarını bir depoya yükle (önerilen ad: `metabolizma`).
2. **Settings → Pages** bölümünde kaynak olarak `main` dalını ve `/ (root)` klasörünü seç.
3. Uygulama `https://<kullanıcı-adın>.github.io/metabolizma/` adresinde açılır.

### iPhone ana ekranı

Safari'de adresi aç → Paylaş → **Ana Ekrana Ekle**.

## Gizlilik ve KVKK

Uygulama 6698 sayılı Kişisel Verilerin Korunması Kanunu göz önünde bulundurularak tasarlanmıştır.

- **Açık rıza:** İlk açılışta aydınlatma metni gösterilir; üç onay verilmeden uygulama çalışmaz ve onaydan önce hiçbir veri kaydedilmez.
- **Aile üyeleri:** Her yeni kişi için, o kişinin açık rızasının alındığının onaylanması zorunludur. 18 yaş altı için profil açılamaz.
- **Özel nitelikli veri:** Tahlil sonuçları, ölçümler ve alışkanlıklar KVKK md. 6 kapsamında sağlık verisidir.
- **Yalnızca cihazda:** Tüm veriler tarayıcının yerel deposunda tutulur. Sunucu, hesap, veritabanı yoktur.
- **Dışarıya istek yok:** Çerez, analitik, reklam, harici yazı tipi veya üçüncü taraf betik yoktur. İçerik Güvenliği Politikası (CSP) internete isteği engeller.
- **Kullanıcı hakları (KVKK md. 11):** Görme, düzeltme, kişi bazında ve tamamen silme, rızayı geri çekme Profil sekmesindedir.
- **Girdi güvenliği:** Kullanıcı metinleri (ad, takviye, yemek ve tarif adları) ekrana basılmadan önce kaçışlanır; yedekten gelen veriler türüne ve biçimine göre doğrulanır, bilinmeyen alanlar atılır.
- **Fotoğraftan aktarma:** Metin tanıma iPhone'da yapılır; uygulama yalnızca yapıştırılan metni cihazda işler ve saklamaz.

### Kullanıcının sorumluluğu

- Ortak kullanılan cihazlarda kullanılmamalı, ekran kilidi açık olmalıdır.
- Yedek metni ailenin sağlık verilerini içerir; güvenli saklanmalı, paylaşılmamalıdır.
- Tarayıcı verileri silinirse kayıtlar da silinir; düzenli yedek alınmalıdır.

## Sorumluluk reddi

Bu yazılım "olduğu gibi" sunulur. Besin değerleri yaklaşıktır; tarif, pişirme ve porsiyona göre değişir. Referans aralıkları yaklaşık ve genel kılavuz değerleridir; laboratuvara, yaşa, cinsiyete ve kişisel duruma göre değişir. Beslenme, egzersiz, takviye ve ilaç kararları mutlaka hekimle birlikte verilmelidir. Uygulamanın kullanımından doğabilecek sonuçlardan geliştirici sorumlu tutulamaz. Acil durumlarda **112**'yi arayın.

## Teknik bilgi

- Tek dosya: HTML, CSS, JavaScript; kütüphane veya derleme adımı yok
- Çevrimdışı çalışır
- Veri anahtarı: `maraton-v1` (localStorage; uygulama adı değişse de mevcut veriler korunsun diye aynı bırakıldı). Önceki sürüm verileri ilk açılışta otomatik olarak taşınır.
- Sürüm: 7.6 (ana ekrandan açılınca başlıkların durum çubuğu altında kalması düzeltildi; uygulama adı Metabolizma oldu; sabit başlık ve sekme seçici, yalnızca içerik kayar; bento ana sayfa; Rehber: tahlile göre beslenme önerileri, açıklamalı ve porsiyonlu besin listeleri, sağlıklı alternatifler, örnek günlük plan; resmi başlık dili)

## Lisans

Kişisel ve aile içi kullanım içindir. Tüm hakları saklıdır.
