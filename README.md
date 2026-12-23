# projelerim-yetenegi

porsuktasarim projeleri için Claude yetenekleri (skills). Her klasör tek bir yetenektir;
içindeki `SKILL.md` dosyası Claude'a o konuda hangi kurallarla çalışacağını söyler.

| Klasör | Ne zaman kullanılır | İçerik |
|---|---|---|
| [`projelerim-genel`](projelerim-genel/SKILL.md) | "App yapacağım", "kodlama yapalım", "bir sistem tasarlayalım" gibi isteklerde ve porsuktasarim depolarındaki her kod işinde | Yeni projede sohbet şeklinde tanışma (konu, ad, ebced port, Bootstrap sürümü, tema, Docker ve dağıtım aracı) ve bütün projelerde ortak kurallar: dil dosyası, pasife alma, toplu içe/dışa aktarım, teslim, commit ve her 5 push'ta README güncellemesi |
| [`projelerim-akekos`](projelerim-akekos/SKILL.md) | "AKEKOS'a devam ediyoruz" ve AKEKOS (aramakurtarma.istanbul, `porsuktasarim/akekos`) ile ilgili her işte | AKEKOS'un kod yapısı, değişmez kuralları, alan modeli ve yol haritası. Kullanılmadan önce `projelerim-genel`'i yüklemek zorunludur |

## İlişki

```
projelerim-genel      ← her projede
   └── projelerim-akekos   ← AKEKOS'ta genelin üstüne eklenir (çelişkide bu geçerli)
```

Yeni bir proje için yetenek eklerken aynı düzen kullanılır: `projelerim-<proje>/SKILL.md`,
ilk bölümde "Önce `projelerim-genel` yeteneğini uygula" cümlesi.

## Kurulum

**Claude (claude.ai / uygulama):** Ayarlar → Yetenekler (Skills) bölümünden her klasörü
ayrı yetenek olarak yükleyin. Klasörü zip'leyip yüklemek yeterlidir; zip içinde
`SKILL.md` klasörün kökünde olmalıdır.

**Claude Code:** Klasörleri `~/.claude/skills/` (kişisel) ya da bir projenin
`.claude/skills/` klasörüne kopyalayın:

```bash
git clone https://github.com/porsuktasarim/projelerim-yetenegi
cp -r projelerim-yetenegi/projelerim-genel projelerim-yetenegi/projelerim-akekos ~/.claude/skills/
```

## Güncelleme

- Claude bir yeteneği güncelleyip bu depoya gönderdiğinde "Skill'i güncelle: <ad>" der;
  yüklü yetenek o klasörden yeniden yüklenir.

- Bir projede yeni bir kural kesinleştiğinde ilgili `SKILL.md` güncellenir; bütün
  projeleri ilgilendiren kural `projelerim-genel`'e, tek projeyi ilgilendiren kural o
  projenin dosyasına yazılır.
- Bu depo herkese açık olabilir: yeteneklere kişisel veri, sunucu adresi, şifre veya
  gerçek kayıt örneği yazılmaz.
