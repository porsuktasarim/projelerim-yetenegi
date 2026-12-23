---
name: projelerim-genel
description: Uğur'un (porsuktasarim) web uygulaması projelerinde ortak kurallar. "App yapacağım", "kodlama yapalım", "bir sistem tasarlayalım", yeni modül/proje başlatma veya porsuktasarim depolarından birinde kod yazma isteklerinde kullanılır.
---

# Projelerim — ortak kurallar

Bu kurallar porsuktasarim hesabındaki bütün web uygulaması projeleri için geçerlidir
(AKEKOS, MİS, Uruğ, GEMİS, Tarımsal Proje Takip Sistemi ve yenileri).
Projeye özel bir yetenek varsa (ör. `projelerim-akekos`) önce bu dosya, sonra o dosya
uygulanır; çelişkide projeye özel kural geçerlidir.

## 1. Çalışmaya başlarken

- **Önce depodaki kodu oku.** Model, route, view ve dil dosyasının gerçek hâli,
  hafızadaki veya konuşmadaki plandan önce gelir. Planlanan şema ile koddaki şema
  farklıysa kodu esas al, farkı kullanıcıya bir cümleyle söyle.
- Depo adı biliniyorsa doğrudan klonla; bilinmiyorsa `porsuktasarim` hesabındaki
  depoları listeleyip proje adına göre bul, gerekirse sor.
- "Sistem tasarlayalım" türü isteklerde kod yazmadan önce kısa bir tasarım çıkar:
  modüller, koleksiyonlar/şemalar, roller, iş akışı, ayarlar sayfasına gidecekler.
  Kullanıcı onaylamadan büyük kod üretme.
- Kullanıcı bir soru sorduysa ya da "bak" dediyse yalnız cevap ver veya bak;
  istenmeyen dosyayı üretme, yeniden yazma.

## 2. Teknoloji yığını (varsayılan)

- Node.js + Express, MongoDB (Mongoose), EJS görünümler, Bootstrap 5, Docker.
- Yönetim teması projeye göre değişir (Gentelella, AdminLTE 4, Tabler…). Projede
  hangisi seçildiyse ona sadık kal; yeni projede sor.
- Dağıtım: Coolify (Hetzner), alan adları Cloudflare'de. Coolify GitHub'daki depodan
  dağıtır; **değişiklik depoya gönderilmeden canlıya çıkmaz.**
- Uygulama portu: proje adının **ebced değeri** (ör. Görev Emri İcmal Sistemi → 1138,
  Tarımsal Proje Takip Sistemi → 1763). Yeni projede port önerirken bunu hesapla.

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
  kuralı varsa (ör. `urug###`, `misweb proje ###`) ona uy; her 10. pakette README'yi
  (ve varsa mimari rehberini) güncelle.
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
