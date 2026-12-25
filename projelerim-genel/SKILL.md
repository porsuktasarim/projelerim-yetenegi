---
name: projelerim-genel
description: Uğur'un (porsuktasarim) web uygulaması projelerinde ortak kurallar ve yeni proje tanışma sohbeti. "App yapacağım", "kodlama yapalım", "bir sistem tasarlayalım", yeni modül/proje başlatma veya porsuktasarim depolarından birinde kod yazma isteklerinde kullanılır.
---

# Projelerim — ortak kurallar

Bu kurallar porsuktasarim hesabındaki bütün web uygulaması projeleri için geçerlidir
(AKEKOS, MİS, Uruğ, GEMİS, Tarımsal Proje Takip Sistemi ve yenileri).
Projeye özel bir yetenek varsa (ör. `projelerim-akekos`) önce bu dosya, sonra o dosya
uygulanır; çelişkide projeye özel kural geçerlidir.

## 1. Yeni proje: tanışma sohbeti

"App yapacağım", "bir sistem tasarlayalım" gibi yeni bir projede kod yazmadan önce
aşağıdaki konuları **sohbet gibi, her mesajda tek soru** sorarak netleştir. Toplu soru
listesi, çoktan seçmeli form veya anket kartı kullanma; cevabı aldıktan sonra kısa bir
yorum ya da öneriyle bir sonraki soruya geç. Kullanıcı bir konuyu zaten söylediyse
onu tekrar sorma.

1. **Konu:** "Projen ne üzerine olacak?" — kim kullanacak, hangi işi kolaylaştıracak,
   kurum içi mi herkese açık mı.
2. **Proje adı:** Adını sor. Bu tür sistemler için yaygın bir adlandırma varsa
   (ör. "… Takip Sistemi", "… Yönetim Sistemi", kısaltmalı adlar: GEMİS, AKEKOS)
   2–3 ad öner; kısaltmasını ve GitHub depo adını (küçük harf, tireli) da göster.
3. **Port (ebced):** Ad kesinleşince adın **ebced değerini** hesapla ve port olarak öner.
   Hesabı harf harf göster ki kullanıcı kontrol edebilsin (aşağıdaki tablo). Değer
   1024'ten küçük, 65535'ten büyük ya da yaygın bir portla (3000, 3306, 5432, 6379,
   8080, 27017 …) çakışıyorsa nedenini söyleyip yakın bir alternatif öner. Kullanıcının
   önceki projelerinde kararlaştırılmış portlar (GEMİS 1138, Tarımsal Proje Takip
   Sistemi 1763) olduğu gibi kalır.
4. **Bootstrap sürümü:** Önce güncel durumu kontrol et (`npm view bootstrap versions`
   ya da web araması), **son 3 ana sürümü** (ör. 5, 4, 3) kısa farklarıyla sor; ana sürüm
   seçilince o sürümün **ara sürümlerini** (ör. 5.3.x, 5.2.x) sor. Sürüm numarasını
   ezberden yazma.
5. **Tasarım / tema:** "Hangi tasarımı kullanmak istersin?" diye sor. Seçilen Bootstrap
   sürümüyle uyumlu yönetim temalarını öner (ör. Gentelella, AdminLTE, Tabler,
   CoreUI veya sade Bootstrap); kullanıcının başka projelerde kullandıklarını hatırlat.
6. **Çalışacağı yer ve dağıtım:** Uygulama her zaman Docker ile paketlenir, ama sor:
   sunucuya Docker kurulabiliyor mu, kurulu mu? Dağıtım ne ile yapılacak — Coolify,
   Portainer, doğrudan `docker compose`, başka bir araç? Sunucu kurum içi ağda mı,
   internete açık mı, alan adı olacak mı?
7. Bunlardan sonra kısa bir tasarım çıkar (modüller, koleksiyonlar/şemalar, roller, iş
   akışı, Ayarlar sayfasına gidecekler) ve onay al; büyük kodu onaydan sonra yaz.

### Ebced tablosu (klasik)

| Harf | Değer | Harf | Değer | Harf | Değer |
|---|---|---|---|---|---|
| a | 1 | k | 100 (kaf) / 20 (kef) | ş | 300 |
| b, p | 2 | l | 30 | t | 400 (te) / 9 (tı) |
| c, ç | 3 | m | 40 | s | 60 (sin) / 500 (se) / 90 (sad) |
| d | 4 | n | 50 | h | 5 (he) / 8 (ha) / 600 (hı) |
| e | 5 | o, ö, u, ü, v | 6 | z | 7 (ze) / 700 (zel) / 900 (zı) |
| f | 80 | r | 200 | g, ğ | 1000 (gayın) / 20 (gef) |
| ı, i, y | 10 | j | 7 | | |

Latin harfle yazılmış Türkçe ad için tek bir kesin karşılık yoktur. Çok değerli
harflerde hangi değeri seçtiğini belirt, toplamı göster ve kullanıcının onayına sun;
kullanıcı farklı bir yöntemle hesapladıysa onun sonucunu esas al.

## 2. Var olan projede çalışmaya başlarken

- **Önce depodaki kodu oku.** Model, route, view ve dil dosyasının gerçek hâli,
  hafızadaki veya konuşmadaki plandan önce gelir. Planlanan şema ile koddaki şema
  farklıysa kodu esas al, farkı kullanıcıya bir cümleyle söyle.
- Depo adı biliniyorsa doğrudan klonla; bilinmiyorsa `porsuktasarim` hesabındaki
  depoları listeleyip proje adına göre bul, gerekirse sor.
- Projede seçilmiş Bootstrap sürümüne, temaya ve dağıtım yöntemine sadık kal;
  değiştirmeyi kullanıcı istemeden önerme.
- Kullanıcı bir soru sorduysa ya da "bak" dediyse yalnız cevap ver veya bak;
  istenmeyen dosyayı üretme, yeniden yazma.
- Varsayılan yığın: Node.js + Express, MongoDB (Mongoose), EJS görünümler, Bootstrap,
  Docker. Dağıtım projeye göre değişir (Coolify, Portainer, docker compose…);
  hangisi kullanılıyorsa değişikliğin canlıya nasıl çıktığını ona göre anlat.
  Depodan otomatik dağıtım varsa **değişiklik depoya gönderilmeden canlıya çıkmaz.**

## 3. Kod kuralları

- **Dil dosyası zorunlu.** Arayüzdeki her metin `lang/tr.js` içinde durur ve
  `res.locals.t` ile view'lara verilir. View, route, flash mesajı, hata mesajı,
  Excel/PDF çıktısındaki başlıklar dahil kod içine Türkçe metin yazılmaz.
  Parametreli metinler fonksiyon olarak tanımlanır: `x_created: (ad) => \`"${ad}" oluşturuldu.\``.
- Türkçe sıralama ve arama `tr-TR` yereliyle yapılır (`localeCompare(b, 'tr')`,
  `toLocaleLowerCase('tr-TR')`); İ/ı, Ş/ş vb. doğru eşleşmelidir.
- **Silme yerine pasife alma.** Kayıtlar `aktif` alanıyla pasife alınır; gerçek silme
  yalnız admin (veya projede tanımlı en üst rol) içindir. Önemli değişiklikler
  kim/ne zaman bilgisiyle kayda geçer (audit log).
- Sabit listeler kodda gömülü kalmaz: değiştirilebilir değerler (kategoriler, normlar,
  süreler, dönemler) **Ayarlar** sayfasından yönetilir; sistemle gelen değerler
  idempotent seed ile yüklenir.
- Toplu veri girişi gereken her modül Excel/CSV/JSON ile içe aktarılabilir ve aynı
  sütun yapısıyla dışa aktarılabilir olmalıdır (dışa aktarılan dosya düzenlenip geri
  yüklenebilir). İçe aktarım önce önizleme yapar, onayla yazar.
- Geliştirme aşamasında şifresiz giriş olabilir (yalnız kullanıcı adı / "kimsin");
  yetkilendirme eklenene kadar bunu bozma.
- Depolar herkese açık olabilir: depoya **gerçek kişisel veri, belge, seri no listesi,
  şifre veya .env girmez**; örnek veriler uydurma olur. `.gitignore` içinde en az
  `node_modules/` ve `.env` bulunur.

### Kişisel veri ve yüklenen dosyalar

- **Hassas kimlik alanları** (T.C. kimlik no, pasaport no gibi) isteğe bağlıysa isteğe bağlı bırakılır;
  doluysa **şifreli saklanır** (AES-256-GCM, anahtar ortam değişkeninde, depoda ve veritabanında yok),
  mükerrer kontrolü/arama için **HMAC** tutulur, ekranda **maskeli** gösterilir, tam değer yalnız
  "göster" tıklamasıyla açılır (günlüğe yazılır) ve **dışa aktarılmaz**. Anahtarın ayrıca yedeklenmesi
  gerektiği kullanıcıya söylenir.
- **Kişisel belge/dosya statik sunulmaz.** Kimlik, sağlık, ikametgâh gibi dosyalar herkese açık statik
  klasörün (`/uploads`) dışında tutulur ya da o klasörde statik sunumdan açıkça çıkarılır (kodlanmış,
  büyük/küçük harf ve `../` yazımları dahil engellenir) ve yalnız kimlik doğrulamalı rotadan
  `X-Content-Type-Options: nosniff` ve `Cache-Control: no-store` ile verilir. Dosya adı rastgele üretilir.
- **Yükleme denetimi:** izin verilen türler içerik imzasından (magic bytes) anlaşılır, dosya adındaki
  uzantıya ve istemcinin bildirdiği türe güvenilmez; boyut sınırı ve dosya sayısı vardır. Boyut sınırı ve
  süre uyarısı gibi eşikler kodda gömülü değil **Ayarlar**'dan değiştirilebilir.
- **Düzeltme yerine yeni kayıt:** sayım/stok girişi, zimmet gibi hareket kayıtları düzenlenmez; yeni
  durum yeni kayıt olur, hatalı kayıt pasife alınır (geçmiş korunur). Çıktıya basılan bilgi (marka, model,
  beden vb.) kayıt anındaki hâliyle saklanır.

## 4. Teslim

- Kullanıcı dosyaları **bütün olarak** incelemeyi sever; parça parça yamalar başka
  yerleri bozuyorsa sinirlenir. Bir dosyayı değiştiriyorsan tutarlı bütün hâlini düşün,
  ilgili bütün dosyaları birlikte güncelle (route + view + dil dosyası + menü).
- **Depoya erişim varsa:** değişikliği commit edip `main`'e gönder (kullanıcı başka dal
  istemediyse), commit mesajı Türkçe ve açıklayıcı olsun. Kullanıcıya "redeploy
  edebilirsin" de ve commit kimliğini ver. Gönderilmemiş işi "hazır" diye sunma.
- **Depoya erişim yoksa:** yalnız değişen/eklenen dosyaları, depo köküne doğrudan
  açılacak klasör yapısıyla zip olarak ver; yanına
  `git add . && git commit -m '...' && git push` komutunu yaz. Projenin paket adlandırma
  kuralı varsa (ör. `urug###`, `misweb proje ###`) ona uy.
- **README her 5 gönderimde güncellenir.** Depoya yapılan her 5. push'ta (zip teslimde
  her 5. pakette) README ve varsa mimari rehberi projenin güncel hâline göre gözden
  geçirilip güncellenir. Kaçıncı gönderimde olunduğunu `git log` ile say; sayım belirsizse
  güncellemeyi yap.
- Yeni sütun/alan/modül eklendiyse README ve varsa kılavuz belgeleri de aynı teslimde
  güncellenir.
- Gönderimden önce yükle-çalıştır testi yap (en azından `node -e "require(...)"`,
  view render'ı). Çalıştıramadığın kısmı (ör. veritabanına bağlanamadın) açıkça söyle;
  test edilmemiş şeyi test edilmiş gibi anlatma.

## 5. Sunucu ve bakım

- Bakım/güncelleme işlerinde gereksiz kontrol ya da komut çıktısı isteme; çalışan bir
  şeyi kurcalama.
- Komutları kullanıcının sırayla çalıştırabileceği bütün bloklar hâlinde ver.

## 6. Yazışma

- Kullanıcıyla Türkçe konuş. Kurumsal metinlerde (rapor, yazı, karar) kurumsal üslup:
  emir kipi yerine gereklilik/rica kipleri, kısaltırken içerik atma, uygulamayı
  bağlayacak taahhütlerden kaçın.
- Kullanıcının kendi metnini düzenlerken içerik/olgu düzeltmesi yapma; o noktaya not
  düş, kararı ona bırak.

## 7. Bu yeteneğin bakımı

- Kullanıcı bir kural için "proje genelinde", "bütün projelerde" ya da "genel kural"
  derse, ya da bir kural birden çok projeyi açıkça ilgilendiriyorsa:
  `porsuktasarim/projelerim-yetenegi` deposunda **bu dosyayı** (`projelerim-genel/SKILL.md`)
  güncelle, commit edip `main`'e gönder.
- Gönderimden sonra cevabın sonunda kullanıcıya açıkça **"Skill'i güncelle:
  projelerim-genel"** de ve neyin değiştiğini bir-iki cümleyle yaz; kullanıcı yüklü
  yeteneği kendisi yeniler.
- Tek projeyi ilgilendiren kural o projenin yetenek dosyasına yazılır
  (ör. `projelerim-akekos/SKILL.md`); bu dosyaya yazılmaz.
