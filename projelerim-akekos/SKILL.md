---
name: projelerim-akekos
description: AKEKOS (Arama Kurtarma Ekipman Kontrol ve Operasyon Sistemi) üzerinde çalışma kuralları. "AKEKOS'a devam ediyoruz", aramakurtarma.istanbul, porsuktasarim/akekos veya arama kurtarma ekipman/personel/MEL modülleriyle ilgili kod ve tasarım isteklerinde kullanılır; kullanılmadan önce projelerim-genel yeteneği mutlaka yüklenir.
---

# AKEKOS — proje kuralları

## 0. Zorunlu ön koşul: projelerim-genel

Bu yetenek tek başına kullanılmaz; genel kurallar (teslim, push, README, dil dosyası,
pasife alma, test) `projelerim-genel` yeteneğindedir ve **her AKEKOS işinde önce o
yüklenir.** Herhangi bir dosyayı okumadan, soru sormadan veya kod yazmadan önce:

1. `projelerim-genel` yeteneğini Skill aracıyla yükle ve kurallarını uygula.
2. Yetenek listende yoksa depodaki güncel hâlini oku:
   `https://github.com/porsuktasarim/projelerim-yetenegi/blob/main/projelerim-genel/SKILL.md`
   (depoya erişim varsa klonlayıp `projelerim-genel/SKILL.md` dosyasını oku) ve
   kullanıcıya bir cümleyle "projelerim-genel yüklü değil, Claude'a yüklemelisin" de.
3. İkisi de mümkün değilse işe başlama; kullanıcıdan `projelerim-genel`'i yüklemesini iste.

Bu dosya genelin üzerine AKEKOS'a özel kuralları ekler; çelişkide bu dosya geçerlidir.

## 1. Proje bilgisi

- Tam ad: AKEKOS — Arama Kurtarma Ekipman Kontrol ve Operasyon Sistemi.
- Depo: `porsuktasarim/akekos`. Canlı: `aramakurtarma.istanbul` (geliştirme aşaması,
  yalnız kullanıcı adıyla giriş).
- Kullanıcı canlıyı bu depodan **redeploy** eder. Değişiklik `main`'e gönderilmeden
  canlıda görünmez; işi bitirince commit + push yap ve "redeploy edebilirsin" de.
- Docker: `Dockerfile` + `docker-compose.yml` (app + mongo). Açılışta `app.js`
  Bakanlık kaydını ve seed'leri (ana kategoriler, ekipman tipleri) idempotent yükler.
- Uyum hedefi: INSARAG (BM) ve AFAD akreditasyon/raporlama standartları.

## 2. Kod yapısı (mevcut)

```
app.js                 Express, session, flash, method-override, auth, route bağlama
lang/tr.js             TÜM arayüz metinleri (res.locals.t)
models/                Organization, BirimTuru, AnaKategori, EkipmanTipi, Demirbase, BakimKaydi, Konum, KonumHareketi, Sarf, Aksesuar,
                       Personel, PersonelBelge, BelgeTuru, HizmetAlani, KkdKalemi, KkdStok, KkdZimmet, Ayar,
                       Akreditasyon, EkipGorevi, EkipUyelik, EkipMentor
routes/                auth, dashboard, organization, equipment, depot, supply, scan, settings, data (toplu aktarım),
                       personnel, personnelDocs (belgeler, /personnel/documents), personnelKkd (zimmet, tutanak),
                       accreditations (/accreditations: takip, kayıt, durum, dosya), teams (/teams: ekip, üye, görev, mentör)
utils/barcode.js       <birim-slug>-XXXXX barkod üretici
utils/dataIO.js        Excel/CSV/JSON içe-dışa aktarım çekirdeği
utils/gizli.js         TC/pasaport şifreleme (AES-256-GCM + HMAC + maske)
utils/belge.js         belge yükleme denetimi, özel dizine kayıt (kaydet(id, dosya, alt)), süre/eksik hesabı; utils/ozelEngel.js; utils/antet.js (çıktı anteti)
utils/akreditasyon.js  saf kurallar: süre önerisi, görünen durum, düzey sırası, üye uygunluğu, asgari üye
utils/ekip.js          veritabanı denetimleri: üyelik, aynı alan, görev sınırı, mentör, akrKaydet, ozetler
views/<modül>/*.ejs    partials/header + footer (sidebar header içinde)
seeds/                 anaKategori.js (10 sabit kategori), ekipmanTipi.js (AFAD listeleri), birimTuru.js, belgeTuru.js, kkdKalemi.js, ekipGorevi.js, hizmetAlani.js (eski düz düzeyleri {ad, asgariUye}'ye çevirir)
```

- Model alan adları şu an **Türkçe** (`ad`, `kademe`, `ust`, `seriNo`, `durum`…).
  Planlanan refactor: dosya/değişken/route adları İngilizce, arayüz Türkçe. Refactor
  kullanıcı istemeden yapılmaz; yeni kod mevcut adlandırmaya uyar.
- Hedef tema Gentelella (Bootstrap 5.3, Chart.js, jQuery'siz). Mevcut görünümler CDN
  Bootstrap 5.3 + kendi sidebar'ı ile çalışır; tema geçişi ayrı iş olarak yapılır.
- Kullanıcı yönetimi/yetki henüz yok; giriş yalnız kullanıcı adıyla.

## 3. Değişmez kurallar

- **Her metin `lang/tr.js`'de.** Menü başlıkları, düğmeler, flash ve hata mesajları,
  Excel kılavuz metinleri, sütun açıklamaları dahil. Yeni modülde önce dil anahtarlarını
  ekle, sonra view/route yaz.
- **Liste sıralaması.** Her liste tablosunun sütun başlığı tıklanınca sıralar. Sayfalamalı
  listeler sunucuda sıralanır (`utils/siralama.js`, görünümde `siraTh(alan, etiket)`,
  `?sirala=&yon=`, tabloya `data-siralama="sunucu"`, sayfalama bağlantılarına `siraEk`);
  diğer tablolar `views/partials/siralama.ejs` ile tarayıcıda sıralanır (`data-v` sıralama
  değeri, `data-sirala="hayir"` sütunu hariç tutar, `data-siralama="kapali"` tabloyu hariç
  tutar). Yeni liste görünümü bu düzene uyar.
- **Birim rengi.** Organizasyonda `renk` (#rrggbb, isteğe bağlı; boşsa kimlikten otomatik —
  `utils/renk.js`). Personel listesinde bağlı birimin yanında, aktif üyesi olunan her ekip için
  bir renkli nokta (title = ekip adı) gösterilir.
- **Kimlik kartı.** Personel kimlik kartı dikey **55 × 85 mm**, ön ve arka yüz tek yazdırma sayfasında (`/personnel/:id/kimlik`, `@page 55mm 85mm`, yazdır / PDF; pdfkit değil HTML). Ön: kırmızı bant (solda Türk bayrağı rozeti, sağda Bakanlık rozeti — `assets/kimlik/`; "T.C. / TARIM VE ORMAN BAKANLIĞI / ARAMA KURTARMA PERSONELİ / KİMLİK KARTI"), fotoğraf 25×30 mm, ad soyad (tek satır, sığmazsa küçülür), unvan, "Birimi": **AKE tam adı + (antet adı)** (antet yoksa yalnız tam ad), **karekod ön yüzde**. Kartta TC, ekip görevi, kart no yazmaz; görev herkese açık karekod sayfasında görünür. Arka: il müdürlüğü + "Arama Kurtarma Ekibi", üç kısa metin (haklar/devredilemez, ayrılışta iade, kayıp-buluntu), telefon, İl Müdürü imza alanı. Tüm kart metinleri `lang/tr.js`'dedir. Karekod `<APP_URL>/k/<kod>`; `Personel.kimlikKodu` rastgele 16 karakter (`utils/kimlik.js`), kimlik no/telefon içermez, **yenilenebilir** (gerekçeli, `yonet`; eski karekod geçersiz olur). Fotoğraf `uploads/_ozel/personel/<kişi>/` altında, yalnız kimlik doğrulamalı rotadan sunulur, 5:6 kırpılır, en az 240 px. Kişi bilgisi içeren herkese açık sayfada TC/telefon/adres/belge **asla** gösterilmez.
- **Eğitim ve sertifika.** Eğitim türleri (`EgitimTuru`: ad, `belgeTuru`, `zorunlu`, `sureli`, `gecerlilikYil`) Ayarlar › Eğitim Türleri'nde; kişi kayıtları `PersonelEgitim` (tarih, geçerlilik, veren, saat, belge no, `dosyalar[]`; dosyalar `uploads/_ozel/egitim/<kayıt>/`, yalnız kimlik doğrulamalı rotadan; silme yok, pasife alma). Türü bir belge türüne bağlıysa kayıt, kişinin belge kontrol listesinde o belgenin karşılığı sayılır (`utils/egitim.js` `belgeKayitlari` sahte belge kaydı üretir; detay ve `/personnel/documents` ikisinde de eklenir — yeni bir belge listesi yazılırsa bunu da ekle). **Akreditasyon düzeyi gerekli eğitimleri belirler:** `HizmetAlani.duzeyler[].gerekliEgitimler` (hizmet alanı formunda düzey başına sekme) ve `egitimDenetimi` (işaretliyse kişisel akreditasyon eksik eğitimde kaydedilmez; değilse yalnız uyarı). "Gerekli" = zorunlu türler (iç personel) + etkin kişisel akreditasyonların düzeyinin gerektirdikleri; durum belge takibiyle aynı hesaplanır (`B.ozet`). Eğitim Takibi `/trainings`; toplu aktarım `personnel_training` (`personel_egitimleri`). **Karekod sertifikası:** `EgitimTuru.karekodda` (varsayılan kapalı); işaretli türün yalnız geçerli en yeni kaydı `/k/<kod>`'da ad, tarih, geçerlilikle görünür, veren/saat/belge no/dosya asla. **Ekip bazlı toplu giriş:** `/teams/:id/egitim/new` (ekip `duzenle`), seçilen aktif üyelere tek kayıt, aynı kişi+tür+tarih atlanır; dosya kişi sayfasından.
- **Karekod sayfası `/k/<kod>`.** Giriş gerektirmeyen tek kişi sayfasıdır (app.js'de oturum denetiminden **önce** bağlanır; `noindex`, `no-store`, `no-referrer`; geçersiz kodda 404, dakikada 30'dan fazla geçersiz denemede 429). Sıra: aktif görev (operasyon modülü gelince `utils/kimlikAcik.js` `aktifGorev` bağlanır), ekip ve görev, akreditasyon, birim (AKE tam adı + antet; çalıştığı birim/kurum), il/bölge/enstitü müdürlüğü iletişimi (başlık birimin adından), AKE iletişimi. Kişi bloğunda fotoğraf, ad soyad, ünvan, **kan grubu** (kullanıcı kararı: herkese açık) ve varsa **amatör telsiz çağrı kodu** (`Personel.telsizCagriKodu`). Hiçbir zaman: TC/pasaport, kişisel telefon/e-posta/adres, doğum tarihi, acil kişi, belge, not. Pasif kişide yalnız "Kimlik geçersiz" (kişi bilgisi yok). "Kimlik geçerli" yalnız `Personel.aktif`'e bağlıdır; akreditasyon ayrı durumuyla gösterilir.
- **Toplu aktarım.** Neredeyse her modül Excel/CSV/JSON ile yüklenebilir ve aynı yapıyla
  dışa aktarılabilir olacak. Yeni bir modül eklerken:
  1. `utils/dataIO.js` → `STRUCTURE` içine sütunları (anahtar, zorunluluk Y/C/N/X, tip,
     seçenekler) ekle; `ORDER`'a bağımlılık sırasına göre yerleştir.
  2. `lang/tr.js` → `data_entities.<modül>` altına başlık, eşleştirme notu ve her alan
     için `[Türkçe ad, biçim, açıklama, örnek]` ekle.
  3. `PROCESSORS` içine ekle/güncelle (upsert) fonksiyonunu, `loadRows`'a dışa aktarımı yaz.
  4. Liste sayfasına İçe Aktar / Dışa Aktar düğmelerini koy.
  Kurallar: önce önizleme sonra onay; modül sayfasından yüklenen dosyadaki bağımlı
  sayfalar (ORDER'da önce gelenler) da önce işlenir; boş hücre mevcut değeri değiştirmez, `-` siler;
  silme içe aktarımla yapılmaz; eşleştirme anahtarı (slug/kod/barkod) kılavuzda yazar.
- **Seed'ler idempotent.** Ekipman tipi `slug`'ı benzersizdir; açılıştaki göç kodu aynı
  slug'lı ikinci kaydı siler. Yeni tip eklerken mevcut slug'ları kontrol et.
- Sistemle gelen 10 ana kategori (`iletisim`, `navigasyon`, `aydinlatma`,
  `tibbiilkyardim`, `teknik_kurtarma`, `arama_tespit`, `el_aletleri`, `kkd`, `barinma`,
  `bilisim`) seed'den gelir; ikonları açılışta sistem değerine döner.
- **AKE silinmez**, personel ve ekipman devredildikten sonra pasife alınır; pasif AKE'nin
  slug'ı başka birime verilmez. Pasife alma alt birimlere de iner.
- Gerçek ekipman/personel verisi (seri no, TC, sağlık bilgisi) depoya girmez; örnek
  dosyalar kullanıcıya ayrıca verilir.

## 4. Alan modeli (özet)

- **Organizasyon:** tek koleksiyon, `kademe`: `bakanlik → tasra → il_bolge → ake →
  alt_birim`, `ust` üst birimi gösterir. `merkezIl` il_bolge/ake/alt_birim için zorunlu.
  Slug otomatik: AKE `[il plaka 2][ake sıra 2]00` (ör. 340100), alt birim
  `[ake ilk 4][sıra 2]`. Planlanan: depo ve depo içi birimler (bölüm/raf/kutu/konteyner,
  taşınabilir olanlar ekipman grubu gibi davranır).
- **Ana kategori → Ekipman tipi → Demirbaş.** Tip: `altKategori`, `tipNotu` (aynı adlı
  tipleri ayırır), `slug` (uluslararası MEL etiketi, ör. `static-rope`), `melAciklama`,
  `ozellikSablonu` (alan, birim, tip, zorunlu), `bakimPeriyodu` (gün),
  `kalibrasyonGerekli`.
- **Demirbaş:** `barkod` (sistem üretir) + `nfcId` + `rfidEpc` — kimlik sistemi donanım
  bağımsızdır ve ileride tüm varlıklara (araç, personel, depo) uygulanır.
  `durum`: aktif | bakimda | hurda | kayip | gorevde. `orgId` AKE veya alt birim olmalı.
  Fiyat TL/EUR/USD; ana birim TL, diğerleri fatura tarihindeki TCMB kuruyla hesaplanır.
  Dinamik `ozellikler` tipin şablonuna göre doldurulur.
- **Barkod biçimi:** `<birim slug>-XXXXX` (ör. `340102-H8J2G`; tarih yok). Ön ek, ekipmanın
  kaydedildiği AKE/alt birimin slug'ıdır (slug yoksa `AKE`); ekipman devredilse de barkod
  **değişmez**. Sunucu kayıtta ön eki zorlar. Eski biçimli barkodlar açılışta `utils/barkodGoc.js` ile çevrilir (rastgele kısım korunur).
- **Etiket adresi:** NFC/RFID etiketine `<alan adı>/e/<barkod>` yazılır; `/e/<kod>` barkod, NFC
  kimliği veya RFID EPC ile ekipman sayfasına yönlendirir (oturum yoksa girişten sonra döner).
  Asıl kimlik barkoddur; NFC/RFID kodları ek anahtarlardır.
- Ekipman fotoğrafları `uploads/equipment/<id>/` altında tutulur, kimlik doğrulamalı rotadan
  sunulur; kaldırma pasife almadır. `akekos_uploads` birimi kalıcı olmalıdır.
- **Bakım akışı:** Bakım ekipman sayfasından açılır/kapatılır (`BakimKaydi` koleksiyonu). Açılınca
  ekipman `bakimda` olur, kapanınca önceki durumuna döner; sonuç `uygun_degil` ise `bakimda` kalır.
  Yalnız periyodik bakım ve kalibrasyon (sonucu uygun değil olmayan) son/sonraki bakım tarihini
  ilerletir (`utils/bakim.js`). Kayıt silinmez: yanlış açılan `iptal`, kapalı olan `aktif:false`.
  Hurda/kayıp ekipmana bakım açılmaz. Bakım kayıtları toplu aktarımda `maintenance` (sayfa
  `bakimKayitlari`) olarak yer alır; yalnız kapanmış kayıtlar aktarılır.
- **Depo ve konum (karar: grup ayrı kavram değil):** Depo, iç birimler ve ekipman grupları tek
  `Konum` koleksiyonudur (ağaç): Depo > bölüm/raf > kutu/konteyner/çanta/set. `depo` alanı kök
  depoyu gösterir; `tasinabilir` olanlar başka depoya/konuma (ileride araca) içindekilerle taşınır.
  Ekipmanın konumu `Demirbase.konumId`'dir (aynı anda tek yer). Her taşıma `KonumHareketi`'ne
  (transfer logu) düşer; içinde ekipman/aktif iç birim olan konum pasife alınamaz. Konumların
  barkodu ekipmanla aynı uzayı paylaşır; `/e/<kod>` ikisini de bulur. Depo organizasyon ağacında
  Konumda onaylı "Boşalt" vardır: alt ağaçtaki tüm ekipman başka konuma taşınır ya da konumsuz kalır, her biri için KonumHareketi yazılır; iç birimler silinmez.
  Taşınabilir birimler (çanta, kutu, set, ileride araç) operasyon sırasında da doldurulabilir; Operasyon Takibi modülü bunu hesaba katacak.
  Araç, `Konum` tipi `arac`'tır (taşınabilir; plaka/marka/model). Plaka araç kaydında zorunlu DEĞİL,
  ancak operasyona çıkarken zorunludur (Operasyon modülü bunu denetleyecek).
  Sarf ve Aksesuar ayrı modüldür (`/consumables`, `/accessories`; modeller `Sarf`, `SarfHareketi`, `Aksesuar`):
  ikisi de ekipman tipine (`ekipmanTipleri`) ve/veya tek tek ekipmana (`ekipmanlar`) çoka çok bağlanır;
  sarfta stok değişimi yalnız `SarfHareketi` ile (giriş/çıkış/sayım), eşik ve SKT/TETT uyarısı silinmez;
  SKT/TETT yalnız gıda ve içecekte zorunlu; barkod uzayı ekipman/konum ile ortaktır (`/e/<kod>` hepsini bulur);
  toplu aktarımda `consumables` (sayfa `sarflar`) ve `accessories` (`aksesuarlar`).
  Garanti: `garantiBitis` + 60 gün uyarı, bakım kaydında `garantiKapsaminda`. A4 künye `/equipment/:id/kunye`
  (ana görsel + bilgi; diğer dosyalar "Ekler"). İstatistik blokları ana sayfa/ekipman/depo sayfalarında.
  değil ayrı modüldür (`/depot`). Toplu aktarımda `locations` (sayfa `konumlar`), ekipmanda `konum` sütunu.
- Bir ekipman aynı anda tek yerde bulunur: grupta değilse depoda, gruptaysa grupta.
  Hareketler transfer loguna, bakım/kalibrasyon işlemleri bakım loguna işlenir.

## 5. Yol haritası ve tasarım kararları

- Modül sırası: Ekipman → Personel → Eğitim & Sertifika → Raporlama → Ayarlar →
  Operasyon Takibi (operasyon, sistem kullanılmaya başladıktan sonra).
- Diğer planlananlar: Sarf (stok takipli, uyarı eşiği, SKT/TETT; uyarı silinmez, üste
  devredilir), Aksesuar (tipe bağlı, stoksuz), Araç (depoya bağlı, göreve çıkışta plaka
  onayı), Tedarikçi, İş Grubu, MEL (INSARAG USAR Light/Medium/Heavy + AFAD şablonları;
  sistem MEL'i kilitli, kullanıcı klonlayabilir; değişiklik önerisi → admin onayı).
- Roller dinamik: sistem rolleri (Super Admin → Gözlemci) + ara roller; kişi birden çok
  role sahip olabilir, aynı anda biri aktif. Herkes kendinden aşağıdaki rolleri atar.
  Ortak standartları (sistem MEL'i vb.) yalnız Admin/Super Admin değiştirir.
- Personel: akreditasyon kişi ve AKE bazında; akredite ekibe akreditasyonsuz personel
  girmez; kişi ekipte birden çok göreve sahip olabilir (bkz. §7). Belge gerektiren alanlarda yükleme zorunlu
  ("daha sonra yükle" eksik belge uyarısı üretir). Sağlık beyanı 8 kategori.
- Personele alarm mesajı (kırmızı/sarı alarm) isteği düşünülüyor: kimseye ek uygulama
  kurdurulamaz, her birim farklı SMS sağlayıcısı kullanıyor — karar verilmedi.
- Raporlanabilecek her şey raporlanacak (teslim-tesellüm tutanakları dahil);
  audit log tutulacak.

## 5b. Operasyon Takibi ve AFAD formları (karar)

- **AFAD formları baştan çizilir** (karar değişti, Dec 2026: "şeklen değişmez" kuralı kalktı; mikro düzen değişikliği serbest):
  `utils/formlar/belge.js` (pdfkit) form tanımından (`tanim/<kod>.js`, `dsl.js`) A4 PDF çizer; şablon PDF'e yazma yöntemi bırakıldı.
  Başlıkta sol üstte AFAD logosu, sağ üstte AFAD Akredite rozeti (`assets/logolar/`), ortada form adı. Düzenleme alanları aynı tanımdan türer.
  Yeni form: `tanim/<kod>.js` + `index.js` + `lang/tr.js` içinde `opf.<kod>` + `ASAMALAR`.
- Her form boş ve dolu çıktı alınabilir; kayıt `OperasyonForm.degerler` içinde tutulur, sonradan tamamlanıp yeniden basılır.
- Tüm çıktılarda isteğe bağlı olarak ilgili AKE logosu **çok silik arka plan** olarak eklenir; kullanıcı onay kutusuyla seçer (varsayılan kapalı).
- "HİZMETE ÖZEL" AFAD kitaplarının metni depoya girmez (depo herkese açık); yalnız form yapıları kendi ifadelerimizle yazılır.
  Gerçek ad, telefon, TC, telsiz seri no ve kişisel belgeler depoya girmez; şablonlar boş olur ve kurum/ekip adı içermez.
- Operasyon: ekip (alt birim) başına görev; ceride adımları, göreve özel kadro (rol ve telsiz kodu kişiye değil göreve bağlı),
  ekip kimliği `TUR` + ekip no (ekip no = bağlı AKE'nin kısa adı, ör. İSTAR).
- Operasyon sayfası iki sütunlu: **sağda sıralı süreç** (toplanma → hazırlık/brifing → intikal → çalışma alanı → sonlandırma),
  solda seçilen işin düzenlemesi ve çıktısı. Süreçle ilgili her doldurulacak şey operasyona girildiğinde sağ listede görünür.
  Sıra: operasyon başlat → arama listesi (ekibin aktif üyelerinden yüklenir) → gelenler imza atar (katılım/imza listesi) → diğer belgeler.
  Yeni belge eklerken `utils/operasyon.js` içindeki `ASAMALAR` listesine eklenir. Yetki: ekipte `oku` görür/çıktı alır, `duzenle` (Ekip Lideri) kaydeder, `yonet` pasife alır.

## 6. Bu yeteneğin bakımı

- AKEKOS için yeni bir kural, karar veya değişmez gelince (kullanıcı söylediğinde ya da
  kodda kalıcı bir düzen kurulduğunda) `porsuktasarim/projelerim-yetenegi` deposunda
  **bu dosyayı** (`projelerim-akekos/SKILL.md`) güncelle, commit edip `main`'e gönder.
- Kullanıcı kural için "proje genelinde" derse kural `projelerim-genel/SKILL.md`'ye
  yazılır, bu dosyaya değil.
- Gönderimden sonra cevabın sonunda kullanıcıya açıkça **"Skill'i güncelle:
  projelerim-akekos"** (ya da hangisi değiştiyse) de ve neyin değiştiğini bir-iki cümleyle
  yaz; kullanıcı yüklü yeteneği kendisi yeniler.

Ayrıntılı kararlar için kullanıcının hafızasındaki AKEKOS notları ve depodaki kod
birincil kaynaktır; bu dosya güncel değilse kodu esas al ve farkı belirt.

## Ek karar: kurum logoları

- Her organizasyon kaydına (Bakanlık, taşra, il/bölge, AKE, alt birim) logo yüklenebilir (`Organization.logo`, `uploads/logos/`, yetkili rotayla sunulur). Logo yalnız sığdırılarak küçültülür; kırpılmaz, renk/efekt uygulanmaz; SVG kabul edilmez.
- Çıktılardaki logo kuralları tek tabloda tutulur: `utils/logo.js` → `KURALLAR`. Dayanak: Bakanlık Yayın Yönetmeliği md. 17(1) (birim yayınlarında Bakanlık adı ve logosu zorunlu) ve md. 24 (kurumsal kimlik kılavuzuna uygun kullanım). Künye/tutanak/rapor: Bakanlık logosu üst solda zorunlu, bağlı birimin (en yakın logolu üst birim) logosu üst sağda; etiket ve listelerde logo yok. Yeni resmî çıktı eklenince `LOGO.cikti('<tür>', orgId)` kullanılır.
- Kurumsal Kimlik Kılavuzu ayrıntıları (boşluk, renk, boyut) kılavuz PDF'i alınınca `KURALLAR`'a işlenir.

## Ek karar: birim türleri (Ayarlar), tam/kısa/antet adı, künye anteti

- Hiyerarşi türleri koda gömülü değildir: `BirimTuru` koleksiyonu, **Ayarlar › Birim Türleri**'nden yönetilir (`routes/settings.js`, `seeds/birimTuru.js` idempotent). Her türün: adı, `sonek` (resmî adın sonuna eklenir: "İl Tarım ve Orman Müdürlüğü", "Bölge Müdürlüğü", "Enstitü Müdürlüğü", "Arama Kurtarma Ekibi"), `uyari` (birim eklenirken ad alanının altında gösterilir), isteğe bağlı `ust` (bağlanabileceği üst türler; boşsa kısıt yok), `rol` (bakanlik | birim | ake | alt_birim; sistem türleri kilitli).
- Organizasyon kaydı `birimTuru` taşır; `kademe` türden ve üst birimden otomatik çıkar (Bakanlık altı → tasra, diğer ara birimler → il_bolge). `ad` tam addır, `kisaAd` kısa ad, `antetAdi` isteğe bağlı aynen basılacak ad. Resmî ad = `Organization.resmiAd` (antet adı varsa o, yoksa ad + tür soneki; ad zaten sonekle bitiyorsa tekrarlanmaz). AKE kaydının adına yalnız "İSTAR" yazılır.
- Künye anteti: üst satır AKE'nin bağlı olduğu birimin resmî adı (örn. "İstanbul İl Tarım ve Orman Müdürlüğü"), ikinci satır AKE'nin resmî adı, üçüncü satır "Ekipman Künyesi".
- Excel: `birimTuru` sütunu (tür kodu/adı); eski dosyalarda yalnız `kademe` varsa varsayılan tür atanır.
- Logo ölçüleri Kurumsal Kimlik Kılavuzu'ndan (`utils/logo.js` KURALLAR): en az 30 mm genişlik, 5 mm güvenli alan, oran/renk değiştirilmez.

## 7. Personel modülü kararları (Aralık 2026)

- **Kapsam:** iç personel (kendi AKE'si, yedek üye dahil) ve dış personel (kurum dışı, başka AKE, operasyonda geçici görevli). Her kişide kamu/özel ve "çalıştığı birim/kurum" (serbest metin) bulunur; imza satırlarında görünebilmeleri için dış/geçici kayıtlar da tutulur.
- **TC kimlik ve pasaport no:** isteğe bağlı; AES-256-GCM ile **şifreli** saklanır (`utils/gizli.js`), ayrıca HMAC-SHA256 ile mükerrer kontrolü yapılır. Listelerde maskeli görünür, tam hâli yalnız "göster" tıklamasıyla açılır ve günlüğe yazılır; dışa aktarımda **yazılmaz**. Anahtar `VERI_ANAHTARI` ortam değişkenidir (depoya girmez, en az 16 karakter, ayrıca yedeklenir). Roller gelince "göster" yetkiye bağlanır.
- **Hesap:** tüm iç personelin kullanıcı hesabı olur (bakım herkes tarafından girilir); dış/geçici personelde hesap isteğe bağlıdır.
- **Sağlık:** hastalık ayrıntısı serbest metin olarak sisteme girmez; yalnız belge + geçerlilik + uygunluk durumu tutulur.
- **Mentorluk (deneyimli programı):** mentorluk **ekip bazlıdır**, kişiye bağlanmaz. Yalnız akredite **olmayan** ekipler için görünür; bir ekibe birden çok akredite kişi mentör olarak atanır. Mentör o ekibin üyesi değildir (kendi akredite ekibinde üyedir; orada tanımlıysa ekip lideri / lider yardımcısı gibi bir görevi olabilir, mentörlük bundan ayrıdır). Akredite olma denetimi akreditasyon aşamasında yapılır; kişi kaydında yönlendirici alanı yoktur.
- **Belge türleri** Ayarlar'dan yönetilir (seed: Üye Bilgi Formu, İkametgâh, Sağlık Bilgi Formu, Üye Katılım Beyannamesi, KKD Teslim Tutanağı, Etik Hususlar, İlk Yardımcı Belgesi, Gönüllülük Başvurusu, Çalışma Belgesi, İş Yeri Sağlık Raporu, Aşı Kartı, Eğitim Sertifikaları). Zorunlu/süreli/iç-dış bayrakları vardır; belge yüklemesi "daha sonra yükle" ile boş bırakılabilir, eksik belge uyarı üretir.
- **KKD zimmeti (aşama 2B, yapıldı):** envanterden ayrı, Ayarlar'dan yönetilen **KKD kalemleri** listesi (kullanıcının zimmet tutanağındaki 25 kalem seed; bedenler bilerek boş, elle girilir); beden alanı tek satır virgüllü (`M,L,XL` / `40,42,44`), boşsa bedensiz, doluysa zimmette beden seçimi zorunlu. Kişi zimmeti bu listeden oluşur (kalem, beden, adet, teslim/iade tarihi; iade = geçmişe geçer, hatalı kayıt = pasife alma). Tutanak `/personnel/:id/kkd/tutanak` antetli A4; zimmetli kalemler "Var" sütununda beden/adetle işaretlenir; TC basılmaz. İmzalı taraması KKD Teslim Tutanağı belgesi olarak yüklenir.
- **KKD stoku:** her kalemin **stok girişleri** (`KkdStok`: marka, model, renk, miktar, alım tarihi, fatura no) Ayarlar › KKD Kalemleri › "Stok girişleri"nde tutulur. **Girişler düzenlenmez**: aynı markadan farklı tarihte alım yeni kayıt olur, hatalı kayıt pasife alınır. Kalem miktarı aktif girişlerin toplamıdır; zimmetli = iade edilmemiş aktif zimmetlerin adet toplamı; depoda = miktar − zimmetli (negatifse kırmızı). Stok sayfası giriş, çıkış (zimmet) ve iade hareketlerini tarih sırasıyla gösterir, her girişin çıkan/kalan adedini verir. Zimmet verirken isteğe bağlı stok girişi seçilir; marka/model/renk girişten gelir (elle de yazılır) ve zimmet kaydında **verildiği andaki bilgi olarak** saklanır. Tutanağın **2. sayfası** zimmetli her kalem için malzeme, beden, marka, model, renk, adet listeler (zimmet yoksa basılmaz). Zimmet aktarımında (`personel_kkd`) marka/model/renk sütunları vardır.
- **Akreditasyon (aşama 3A, yapıldı):** akredite "ekip" **alt birimdir**; tüm personel bir AKE'ye bağlıdır, AKE'nin kendisi akredite olmaz. Alt birim akreditasyonsuz (aday ekip) olabilir; bir alt birimin aynı anda **tek** yerli (etkin/askıda) akreditasyonu olur, yeni kayıt öncekini `kapali` yapar (silinmez). Kişi akreditasyonu ayrıdır: kişi **hizmet alanı başına** tek yerli akreditasyona sahip olur, farklı alanlarda ayrı akreditasyonu olabilir. Kişi birden çok alt birimde üye olabilir, ama **aynı hizmet alanında iki akredite ekipte olamaz**. Akredite ekibe yalnız aynı alanda **etkin** (süresi dolmamış, durumu etkin) kişisel akreditasyonu olan kişi alınır; ekip akreditasyonu girilirken mevcut üyelerin hepsi bu kurala uymalıdır. Hizmet alanlarında **düzey denetimi** onay kutusu (varsayılan kapalı): açıksa kişinin düzeyi ekibin düzeyine eşit/üstü olmalıdır (sıra Ayarlar'daki düşükten yükseğe sıradır); kapalıyken yalnız aynı alanda etkin akreditasyon aranır. **Asgari üye sayısı düzey başına** hizmet alanında tanımlanır (`duzeyler: [{ad, asgariUye}]`, formda tek satır `Hafif:20, Orta:30`); ekibin düzeyine göre otomatik uygulanır, altında uyarı çıkar. Durumlar: aktif, askıda, iptal, çekildi, kapalı; "yaklaşıyor/doldu" hesaplanır (yönetmelik: AFAD Afet ve Acil Durumlara İlişkin Hizmet Standartları ve Akreditasyon Esasları). Geçişler: aktif→askıda/iptal/çekildi, askıda→aktif/iptal/çekildi; diğerleri kilitli. **Tarihler elle girilir** (bitiş, giriş/çıkış, mentörlük başlangıç/bitiş, durum tarihi zorunlu; içe aktarımda da zorunlu, kendiliğinden doldurulmaz; formda yalnız tıklanınca dolduran "+N yıl" düğmeleri olur). Süre/eşik değerleri **mevzuat varsayılanlı ama Ayarlar › Akreditasyon'dan değiştirilebilir** (AFAD Akreditasyon Yönetmeliği): `akrYil` 3 (md.20/1), `akrYilUzatma` 5 (md.23/1), `akrUyariGun` 90 (md.23/5), `akrGiderGun` 90 ve `akrAskiGun` 365 (md.23/4), `akrBildirimGun` 15 (md.14/3, 21/2). Çekilme (30 gün önceden bildirim, 2 yıl başvuru yasağı) uygulanmadı. **Düzeltme yerine yeni kayıt:** düzenlemede hizmet alanı ve düzey değişmez; hatalı kayıt pasife alınır. Dosyalar `_ozel/akreditasyon/<id>/`. Hizmet alanları seed'siz, Ayarlar'dan girilir. Yönetmeliğin 15 günlük bildirim yükümlülüğü için tarih alanı yapılmadı (onaylanmadı).
- **Değişiklik açıklaması (kural):** akreditasyon düzenleme/durum değişikliği/pasife alma, ekip üyesi görev değişikliği/çıkarma, mentörlük bitirme **yazılı açıklama (en az 5 karakter) ister**; `utils/degisiklik.js` (`aciklamaOku`, `tarihZorunlu`, `yaz`) ve `models/DegisiklikKaydi` günlüğüne yazılır (akreditasyon formunda ve ekip sayfasında "Değişiklik geçmişi"). Yeni modüllerdeki önemli değişiklikler de aynı düzeni kullanır.
- **Ayarlar düzeni (kural):** tüm ayarlar tek `/settings` ana sayfasında, **her modül için ayrı bölümde** (Organizasyon, Personel, Akreditasyon ve Ekipler, KKD, Ekipman); kenar çubuğunda tek "Ayarlar" bağlantısı vardır, alt ayar sayfalarında üst çubukta "← Ayarlar" görünür. Yeni modülün ayarı kendi bölümüne eklenir; "Genel Ayarlar" sayfası yoktur (`/settings/general` → Personel ayarlarına yönlenir).
- **Ekip görevleri (3A):** Ayarlar'dan yönetilen `EkipGorevi` listesi (seed: Ekip Lideri [en fazla 1], Ekip Lideri Yardımcısı, Tim Lideri, Üye); her görevde isteğe bağlı **enFazla** (bir alt birimde o görevi taşıyabilecek kişi sayısı, boş = sınırsız). Bir kişiye **birden çok görev** verilebilir (`EkipUyelik.gorevler`). Üye çıkarma = pasife alma (`cikis` yazılır).
- **Yetki katmanı (3B, ekip kapsamlı, yapıldı):** `utils/yetki.js`; app.js'de `Y.yukle` her istekte `req.yetki` ve görünümlere `yetki`/`yeter` verir. Kimlik: giriş kullanıcı adı = aktif personelin `kullaniciAdi`; **eşleşme yoksa tam yetki** (geliştirme aşaması, şifresiz giriş; şifre/rol yönetimi gelince kaldırılacak), `Personel.rol = 'yonetici'` ("Sistem yöneticisi" onay kutusu) tam yetki; kişi kendi kullanıcı adını yönetici işaretlemeden bağlayamaz (kilitlenme koruması). Yetki **ekip görevinden** türer: `EkipGorevi.yetki` = `yok` (yalnız kendi ekip sayfası, `oku`) | `duzenle` | `yonet` (seed: Ekip Lideri yonet, Yardımcı/Tim Lideri duzenle, Üye yok; Ayarlar › Ekip Görevleri'nden değişir). **Mentör** her zaman `duzenle`. Kişi düzeyi: tam→yonet; kişi, benim ≥duzenle olduğum bir ekibin aktif üyesiyse o ekip düzeyi; kendi kaydı `oku`. Kurallar: `oku` görüntüler; `duzenle` kişiyi, belge/KKD/kişisel akreditasyonu ekler-düzenler; `yonet` ayrıca **pasife alır (kişi, belge, KKD, akreditasyon durumu), TC/pasaport gösterir**, ekip üyelik/mentör/ekip akreditasyonunu yönetir. Yeni personel, `/settings` ve `/data` yalnız tam yetkili; kişi listesi, Belge Takibi, Ekipler, Akreditasyon Takibi kapsama göre süzülür. Rota korumaları: `Y.kisiGerek(düzey)`, `Y.ekipGerek`, `Y.akrGerek`, `Y.akrHedefGerek`, `Y.tamGerek`; yeni kişiye bağlı rota eklenirken bunlardan biri **zorunlu** (multer'dan önce). Görünümlerde düğmeler `typeof yeter === 'undefined' || yeter(duzey, ...)` ile gizlenir (asıl koruma rotadadır). Ekipman, Depo, Sarf/Aksesuar ve Panel henüz yetkiye bağlı değildir.
- **Mentörlük uygulaması (3A):** `EkipMentor` ekip bazlıdır; yalnız akredite olmayan ekibe, etkin kişisel akreditasyonu olan ve o ekibin üyesi olmayan kişi atanır; ekip akredite olunca mentör kayıtları kendiliğinden biter (`aktif:false`, `bitis`).
- **Toplu aktarım (3A):** `akreditasyonlar` (hedef ekip|kisi; eşleşme: hedef + ekip/kişi + hizmet alanı + başlangıç; mevcutta yalnız belge no/bitiş/durum/not/aktif güncellenir; geçmiş durumlu yeni kayıt tarihçe olarak eklenir), `ekip_uyeleri` (görevler virgülle), `ekip_mentorleri`.
- **Belge yükleme (aşama 2A):** yalnız **PDF, JPEG, PNG**; tür dosya adından değil **içerik imzasından** anlaşılır; en çok 5 dosya. Boyut sınırı (varsayılan 10 MB) ve süre uyarısı eşiği (varsayılan 60 gün) **Ayarlar › Personel**'dedir (`Ayar` modeli, çalışma anında okunur). Kişisel belgeler `uploads/_ozel/` altında rastgele adla durur; **`/uploads` statik sunumundan çıkarılmıştır** (`utils/ozelEngel.js`), yalnız kimlik doğrulamalı rotadan `nosniff` + `no-store` ile sunulur. Yeni kişisel/özel dosya türü de `_ozel` altına konur, statik sunuma konmaz. Belge/dosya kaldırma = pasife alma (dosya diskte kalır).
- **Aşama 2 yetkisizdir:** giriş yapan herkes tüm personel belgelerini görür; yetki katmanı gelince ekip kapsamına bağlanacak (bkz. aşağı).
- **Herkese açık üye kimliği sayfası:** yapıldı (`/k/<kod>`), kurallar §3'teki "Karekod sayfası" maddesindedir.
- **Ekip kapsamlı yetki (henüz yapılmadı):** kimlik sayfası dışındaki her şey yetkilidir. Ekip liderleri ve diğer sorumlular kendi ekibindeki kişileri görür/düzenler; **mentör**, mentörlük yaptığı ekibin kişilerini görür, kayıt girer/düzenler, dosya ekler/çıkarır ama **pasife alamaz** — pasife almayı yalnız asıl ekip lideri yapar. Kişinin yetkisi, hangi ekipte hangi göreve sahip olduğuna bağlıdır. TC "göster" ve belge görünürlüğü de bu katmana bağlanır.
- **Aşamalar:** (1) personel kaydı, hesap, Ayarlar listeleri — yapıldı; (2A) belgeler + süre takibi + Belge Takibi sayfası + Personel ayarları — yapıldı; (2B) KKD zimmet ve tutanak — yapıldı; (3A) akreditasyon + ekip içi görev + mentorluk — yapıldı; (3B) ekip kapsamlı yetki katmanı — yapıldı; kimlik kartı ve herkese açık karekod sayfası — yapıldı. O zamana dek giriş yalnız kullanıcı adıyladır.
